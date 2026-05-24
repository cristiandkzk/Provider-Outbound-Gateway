# Provider Outbound Gateway

> Parte de [Safe Automation Control Plane](https://github.com/cristiandkzk/Safe-Automation-Control-Plane).
> Este componente se encarga de ejecutar llamadas externas de forma segura.
> Puede combinarse con [AI Routing Decision Engine](https://github.com/cristiandkzk/ai-routing-decision-engine-)
> para validar decisiones antes de ejecutar.

Patron de arquitectura para centralizar llamadas salientes a APIs externas:
Meta, Instagram, MercadoLibre, Shopify, Tiendanube, MercadoPago, SendGrid,
OCR, pasarelas de pago, proveedores de email o cualquier integracion externa.

La idea central:

```txt
El modulo de negocio declara la intencion.
El gateway aplica politicas, seguridad y observabilidad.
El provider recibe una llamada controlada, idempotente y auditable.
```

Este proyecto documenta el equivalente outbound de un webhook gateway. Si los
webhooks entrantes pasan por un unico punto de entrada, las llamadas salientes
a providers tambien deberian pasar por un unico punto de control.

## Inicio rapido

Este repositorio es documentacion de arquitectura. No requiere base de datos,
API keys ni servicios externos.

```bash
git clone https://github.com/cristiandkzk/Provider-Outbound-Gateway.git
cd Provider-Outbound-Gateway
```

Leer primero:

- [Provider-Outbound-Gateway.md](./Provider-Outbound-Gateway.md)

## Flujo principal

```mermaid
flowchart TD
    A([Modulo de negocio]) --> B[providerHttpGateway.call]

    B --> C[Resolver ProviderAccount]
    C --> D[getValidToken\nrefresh automatico si hace falta]
    D -->|sin token| Z1([token_unavailable])

    D --> E{Idempotency key?}
    E -->|success previo| OUT1([devolver resultado cacheado])
    E -->|nuevo| F[Circuit breaker\nprovider + endpoint]

    F -->|open| Z2([circuit_open])
    F -->|closed| G[Rate limit\ntenant + provider]

    G -->|excedido| Z3([rate_limited])
    G -->|ok| H[HTTP request\nmanifest.http]

    H -->|2xx| I[ProviderHttpAttempt\nsuccess]
    H -->|408/429/5xx| J[Retry + backoff]
    J --> H

    H -->|error final| K[ProviderHttpAttempt\nerror]
    I --> L[ApiCostLedger\nsi aplica]
    L --> OUT2([ok: true])
    K --> OUT3([ok: false])

    style Z1 fill:#ef4444,color:#fff
    style Z2 fill:#ef4444,color:#fff
    style Z3 fill:#ef4444,color:#fff
    style OUT1 fill:#22c55e,color:#fff
    style OUT2 fill:#22c55e,color:#fff
    style OUT3 fill:#f97316,color:#fff
```

## Por que existe

Sin un gateway comun, cada modulo que llama una API externa termina
reimplementando lo mismo:

- refresh de tokens;
- headers de autenticacion;
- retry ante 429 o 5xx;
- timeouts;
- idempotencia;
- circuit breaker;
- rate limit por tenant;
- tracking de costo;
- auditoria;
- sanitizacion de errores;
- logs y correlacion.

Eso produce duplicacion, bugs distintos por provider y poca visibilidad
operativa. El gateway concentra esa plomeria en una sola capa.

## Principio de diseno

Toda llamada saliente a una API externa pasa por `providerHttpGateway`.

Nunca:

```txt
Modulo de negocio -> axios/fetch directo al provider
```

Siempre:

```txt
Modulo de negocio
  -> providerHttpGateway
  -> ProviderAccount / token refresh
  -> idempotencia
  -> circuit breaker
  -> rate limit
  -> retry/backoff
  -> ProviderHttpAttempt
  -> ApiCostLedger / Audit
  -> provider externo
```

## Que resuelve

Esta estructura ayuda a:

- evitar llamadas duplicadas cuando hay timeout;
- cortar cascadas cuando un provider se cae;
- aplicar limites por tenant y provider;
- refrescar tokens de forma uniforme;
- medir costo real o estimado por API;
- auditar cada request saliente;
- agregar providers nuevos con pocos archivos;
- testear modulos de negocio mockeando un solo gateway;
- mantener las reglas de integracion fuera del codigo de dominio.

## Componentes principales

### Provider Registry

Cada provider declara un manifest con capacidades, scopes, webhook events,
politica de rate limit, modelo de costo y configuracion HTTP.

### ProviderAccount

Modelo comun de cuenta conectada. Guarda tokens cifrados, scopes, permisos,
estado operativo, `expiresAt` y metadata provider-specific.

### providerAccount.getValidToken

Devuelve un access token usable. Si esta por vencer, llama el refresher del
manifest y persiste los nuevos tokens.

### providerHttpGateway

Punto unico de salida HTTP. Resuelve cuenta, token, auth headers,
idempotencia, circuit breaker, rate limit, retry, costo y attempts.

### ProviderHttpAttempt

Registro auditable de llamadas salientes. Es el espejo outbound de un
`RawProviderEvent` entrante.

### providerBreaker

Circuit breaker por `(provider, endpoint)`. Evita seguir golpeando endpoints
que estan fallando.

### providerRateLimit

Rate limit por `(tenant, provider)` usando la politica declarada en el
manifest.

### ApiCostLedger

Ledger normalizado de costos cross-API.

## Estructura sugerida

```txt
src/
  modules/
    providers/
      registry/
        providerCapability.registry.js
        manifests/
          meta_whatsapp.manifest.js
          meta_instagram.manifest.js
          mercadolibre.manifest.js
      models/
        ProviderAccount.model.js
        ProviderHttpAttempt.model.js
        RawProviderEvent.model.js
      services/
        providerAccount.service.js
        providerHttpGateway.service.js
        providerBreaker.service.js
        providerRateLimit.service.js
        webhookGateway.service.js
      controllers/
        providersAdmin.controller.js
      routes/
        providersWebhook.routes.js
    costs/
      models/
        ApiCostLedger.model.js
```

## Como se usa

```js
const providerHttpGateway = require('./providerHttpGateway.service');

const result = await providerHttpGateway.call({
  account: {
    clientId,
    provider: 'meta_instagram',
    providerAccountId: igAccountId,
  },
  method: 'POST',
  path: '/{igUserId}/messages',
  pathParams: { igUserId: igAccountId },
  body: {
    recipient: { id: recipientId },
    message: { text: 'Hola' },
  },
  idempotencyKey: `ig_dm_${eventId}`,
  sourceModule: 'instagram',
  sourceType: 'dm_send',
  sourceId: eventId,
});

if (!result.ok) {
  // El caller decide: reintentar, pedir reconexion, reagendar o bloquear.
}
```

El gateway nunca deberia tirar una excepcion al caller por fallos del provider.
Devuelve un resultado estable:

```txt
ok
status
data
error
attempts
latencyMs
refreshedToken
correlationId
attemptId
apiCostLedgerId
```

## Como agregar un provider nuevo

Receta recomendada:

1. Crear un manifest en `providers/registry/manifests/<provider>.manifest.js`.
2. Declarar `http.baseUrl`, auth, retry policy, rate limit y cost model.
3. Crear un refresher OAuth si el provider usa refresh tokens.
4. Crear el flujo OAuth especifico del provider.
5. En el service de dominio, llamar `providerHttpGateway.call()`.

No crear una nueva mini-plomeria por provider.

## Modos de rollout

### shadow

Registrar attempts y simular decisiones sin afectar produccion.

### advisory

Usar el gateway para llamadas de bajo riesgo o aprobadas manualmente.

### enforced

Obligar a que todo caller use el gateway. Ideal cuando ya hay tests,
observabilidad y rate limits definidos.

## Tests minimos

Casos que deberian existir antes de usarlo en produccion:

- token vigente no refresca;
- token vencido refresca con `tokenRefresh.refresh`;
- token vencido sin refresher devuelve `token_unavailable`;
- idempotency key con success previo no vuelve a llamar al provider;
- circuit breaker abierto devuelve `circuit_open`;
- rate limit excedido devuelve `rate_limited`;
- 429/5xx reintentan con backoff;
- 4xx no retryable corta rapido;
- timeout persiste `ProviderHttpAttempt`;
- success crea attempt y costo cuando aplica;
- response grande se trunca antes de persistir;
- el caller no recibe excepciones por errores del provider.

## Documento completo

La version extendida esta en:

[Provider-Outbound-Gateway.md](./Provider-Outbound-Gateway.md)

## Licencia

MIT.

## Regla final

```txt
Los modulos declaran intencion.
El gateway aplica control operativo.
Los providers reciben llamadas idempotentes, medidas y auditables.
```
