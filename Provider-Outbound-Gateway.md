# Provider Outbound Gateway

Una arquitectura practica para llamar APIs externas sin duplicar plomeria en
cada modulo de negocio.

La idea central:

```txt
El modulo de negocio pide una accion.
El gateway valida, mide, limita y ejecuta la llamada HTTP.
El provider externo nunca se llama directo desde el dominio.
```

Este documento sirve para plataformas SaaS, CRMs, herramientas de mensajeria,
marketplaces, sistemas de marketing, asistentes internos o cualquier producto
que integre APIs externas con tokens, costos, rate limits o riesgo operativo.

## Problema

Muchas plataformas empiezan llamando providers asi:

```txt
modulo de instagram
  -> axios.post('https://graph.facebook.com/...')

modulo de marketplace
  -> axios.get('https://api.mercadolibre.com/...')

modulo de email
  -> fetch('https://api.sendgrid.com/...')
```

Ese enfoque parece simple al principio, pero se vuelve peligroso cuando la
llamada puede:

- consumir saldo o generar costo variable;
- duplicar una accion por timeout;
- fallar por token vencido;
- pegarle muchas veces a un provider caido;
- exceder rate limits del provider;
- requerir auditoria;
- necesitar trazabilidad por tenant;
- tener datos sensibles en headers o payloads;
- requerir retry con backoff;
- afectar reputacion del negocio.

La solucion es separar negocio, plomeria HTTP y control operativo.

## Objetivo

Construir un gateway outbound que:

- centralice llamadas a APIs externas;
- refresque tokens antes de llamar;
- aplique idempotencia;
- aplique retry con backoff;
- corte por circuit breaker;
- aplique rate limit por tenant y provider;
- registre costos;
- persista attempts auditables;
- devuelva errores uniformes;
- permita agregar providers nuevos sin tocar el core;
- haga que los modulos de negocio sean simples de testear.

## Principio

No llamar una API externa directo desde un modulo de dominio.

Nunca:

```txt
Service de negocio -> axios/fetch -> API externa
```

Siempre:

```txt
Service de negocio
  -> providerHttpGateway.call()
  -> Provider Registry
  -> ProviderAccount / token refresh
  -> idempotency
  -> circuit breaker
  -> rate limit
  -> retry/backoff
  -> ProviderHttpAttempt
  -> ApiCostLedger / Audit
  -> API externa
```

El caller declara intencion. El gateway se encarga de la infraestructura.

## Arquitectura

```txt
provider-specific module
  -> llama providerHttpGateway.call()

providerHttpGateway
  -> resuelve manifest del Provider Registry
  -> resuelve ProviderAccount
  -> obtiene token vigente con getValidToken()
  -> revisa idempotency key
  -> revisa circuit breaker
  -> revisa rate limit
  -> construye request HTTP
  -> aplica retry/backoff
  -> persiste ProviderHttpAttempt
  -> registra costo en ApiCostLedger si aplica
  -> devuelve resultado uniforme
```

## Componentes

### 1. Provider Registry

Registro de manifests por provider.

Cada manifest declara:

```txt
provider
apiName
description
capabilities
requiredScopes
optionalScopes
webhookEvents
signatureScheme
signatureSecretEnvVar
verifyTokenEnvVar
rateLimitPolicy
costModel
http
tokenRefresh
```

El registry convierte cada provider en un contrato declarativo.

Regla:

```txt
agregar provider nuevo = agregar manifest nuevo
```

No deberia requerir cambiar el gateway.

### 2. Manifest HTTP

El bloque `http` le dice al gateway como hablar con la API externa.

```js
module.exports = {
  provider: 'meta_instagram',
  apiName: 'graph_v18_instagram',

  http: {
    baseUrl: 'https://graph.facebook.com/v18.0',
    authHeader: 'Authorization',
    authFormat: 'Bearer {accessToken}',
    timeoutMs: 20000,
    retryPolicy: {
      maxAttempts: 3,
      backoffMs: [500, 2000, 5000],
      retryOn: [408, 429, 500, 502, 503, 504],
    },
  },

  rateLimitPolicy: {
    perHour: 200,
  },

  costModel: {
    hasVariableCost: false,
  },
};
```

El caller no deberia conocer `baseUrl`, formato de auth, timeout o retry.

### 3. ProviderAccount

Modelo unico para cuentas conectadas.

Responsabilidad:

```txt
guardar cuenta conectada por tenant
guardar providerAccountId
guardar tokens cifrados
guardar scopes solicitados
guardar permissions efectivos
guardar status operativo
guardar expiresAt
guardar metadata provider-specific
```

Estados recomendados:

```txt
not_connected
connecting
connected
missing_permissions
token_expired
restricted
disabled
disconnected
error
```

Regla:

```txt
los tokens nunca se devuelven a UI, logs o respuestas API
```

### 4. getValidToken

Servicio que devuelve un access token usable.

Flujo:

```txt
1. Recibe ProviderAccount o lookup.
2. Si el token esta vivo, lo devuelve.
3. Si esta vencido o por vencer, busca manifest.tokenRefresh.refresh.
4. Si hay refresher, intercambia refreshToken por accessToken nuevo.
5. Persiste tokens nuevos cifrados.
6. Si falla, marca la cuenta como token_expired.
7. Devuelve { accessToken, account, refreshed }.
```

Si no hay token valido:

```txt
providerHttpGateway devuelve token_unavailable
```

El caller decide si pide reconexion, reintenta mas tarde o bloquea la accion.

### 5. providerHttpGateway

Entrypoint universal para llamadas salientes.

Contrato:

```js
const result = await providerHttpGateway.call({
  account,
  method: 'POST',
  path: '/{igUserId}/messages',
  pathParams: { igUserId: account.providerAccountId },
  query: {},
  body: {
    recipient: { id: recipientId },
    message: { text: 'Hola' },
  },
  idempotencyKey: `ig_dm_${eventId}`,
  sourceModule: 'instagram',
  sourceType: 'dm_send',
  sourceId: eventId,
});
```

Respuesta:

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

Regla:

```txt
el gateway no deberia tirar excepciones por fallos del provider
```

Debe devolver `{ ok: false, error }` y dejar que el caller decida.

### 6. Idempotencia

Cuando el caller pasa `idempotencyKey`, el gateway revisa si ya existe un
`ProviderHttpAttempt` exitoso con esa key.

Si existe:

```txt
no llama al provider
devuelve el resultado persistido
attempts = 0
```

Esto evita duplicar acciones cuando:

- el provider recibio la request pero no respondio;
- el worker reinicio;
- hubo timeout despues de ejecutar;
- el caller reintenta el mismo job.

Clave recomendada:

```txt
provider + idempotencyKey
```

Ejemplos:

```txt
ig_dm_<eventId>
ml_question_reply_<questionId>
shopify_inventory_sync_<productId>_<version>
payment_capture_<invoiceId>
```

### 7. ProviderHttpAttempt

Modelo auditable de llamadas salientes.

Responsabilidad:

```txt
guardar que se intento llamar
guardar provider y endpoint normalizado
guardar origen interno
guardar cantidad de intentos
guardar status final
guardar httpStatus
guardar snapshot de respuesta sanitizado
guardar errorCode y errorMessage
guardar costo estimado
guardar latencyMs
guardar correlationId
permitir TTL
permitir idempotencia
```

Campos recomendados:

```txt
clientId
provider
apiName
providerAccountId
method
endpoint
idempotencyKey
sourceModule
sourceType
sourceId
status
httpStatus
responseSnapshot
errorCode
errorMessage
attempts
refreshedToken
costEstimateUSD
apiCostLedgerId
latencyMs
correlationId
occurredAt
```

Estados:

```txt
pending
success
error
timeout
circuit_open
rate_limited
token_unavailable
```

Indices:

```txt
unique(provider, idempotencyKey) cuando idempotencyKey existe
clientId + provider + occurredAt
sourceModule + sourceType + sourceId + occurredAt
provider + status + occurredAt
occurredAt TTL
```

### 8. Circuit Breaker

El breaker corta por `(provider, endpoint)`.

Estados:

```txt
closed
open
half_open
```

Flujo:

```txt
closed:
  llamadas normales

open:
  el gateway devuelve circuit_open sin pegar al provider

half_open:
  permite una llamada de prueba despues del cooldown
  si sale bien, vuelve a closed
  si falla, vuelve a open
```

Por que el scope es endpoint:

```txt
Meta /messages puede fallar mientras /media funciona.
MercadoLibre /questions puede degradarse sin afectar /items.
```

### 9. Rate Limit

Rate limit por `(clientId, provider)`, consumiendo `manifest.rateLimitPolicy`.

Politicas tipicas:

```txt
perSecond
perMinute
perHour
perDay
burst
```

Si excede:

```txt
providerHttpGateway devuelve rate_limited
ProviderHttpAttempt.status = rate_limited
no llama al provider
```

Implementacion inicial:

```txt
in-memory token bucket
```

Implementacion al escalar:

```txt
Redis token bucket atomico por tenant/provider/window
```

### 10. Retry y backoff

El retry se define en el manifest.

Ejemplo:

```js
retryPolicy: {
  maxAttempts: 3,
  backoffMs: [500, 2000, 5000],
  retryOn: [408, 429, 500, 502, 503, 504],
}
```

Reglas:

```txt
2xx:
  success

4xx no retryable:
  no reintentar

408 / 429 / 5xx retryable:
  backoff y reintentar

timeout:
  reintentar hasta maxAttempts

maxAttempts agotado:
  ProviderHttpAttempt error o timeout
```

### 11. ApiCostLedger

Ledger normalizado para costos de APIs externas.

El gateway escribe costo cuando:

```txt
manifest.costModel.hasVariableCost = true
manifest.costModel.perCallCostUSD > 0
skipCostTracking != true
```

Campos utiles:

```txt
clientId
apiName
provider
sourceModule
sourceType
sourceId
operation
units
unitType
currency
estimatedCost
actualCost
costStatus
occurredAt
metadata
```

Para providers con costos complejos, el gateway registra una estimacion simple
o delega el costo real a un service provider-specific.

## Estructura sugerida

La estructura puede adaptarse a cualquier stack.

```txt
src/
  modules/
    providers/
      index.js

      registry/
        providerCapability.registry.js
        manifests/
          index.js
          meta_whatsapp.manifest.js
          meta_instagram.manifest.js
          mercadolibre.manifest.js
          shopify.manifest.js
          tiendanube.manifest.js

      models/
        ProviderAccount.model.js
        ProviderHttpAttempt.model.js
        RawProviderEvent.model.js
        ProviderSyncState.model.js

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

    meta/
      auth/
        metaOAuth.refresh.js

    marketplace/
      auth/
        mercadolibreOAuth.refresh.js
```

## Manifest ejemplo

```js
'use strict';

const { CAPABILITIES } = require('../providerCapability.registry');

module.exports = {
  provider: 'mercadolibre',
  apiName: 'api_v1',
  description: 'MercadoLibre marketplace.',

  capabilities: [
    CAPABILITIES.READ_ORDERS,
    CAPABILITIES.REPLY_QUESTION,
    CAPABILITIES.PUBLISH_PRODUCT,
    CAPABILITIES.SYNC_STOCK,
  ],

  requiredScopes: ['offline_access', 'read', 'write'],

  webhookEvents: [
    'questions',
    'orders_v2',
    'items',
  ],

  rateLimitPolicy: {
    perMinute: 200,
  },

  costModel: {
    hasVariableCost: false,
  },

  http: {
    baseUrl: 'https://api.mercadolibre.com',
    authHeader: 'Authorization',
    authFormat: 'Bearer {accessToken}',
    timeoutMs: 20000,
    retryPolicy: {
      maxAttempts: 3,
      backoffMs: [500, 2000, 5000],
      retryOn: [408, 429, 500, 502, 503, 504],
    },
  },

  tokenRefresh: {
    refresh: require('../../../marketplace/auth/mercadolibreOAuth.refresh'),
  },
};
```

## Refresh de tokens

Cada provider implementa su propio refresher.

Contrato:

```js
module.exports = async function refresh({
  provider,
  providerAccountId,
  refreshToken,
  scopes,
  metadata,
}) {
  return {
    accessToken: 'new-access-token',
    refreshToken: 'optional-new-refresh-token',
    expiresInSec: 3600,
  };
};
```

Reglas:

```txt
no loguear tokens
no persistir tokens sin cifrar
si falla el refresh, marcar cuenta token_expired
si el provider rota refreshToken, persistir el nuevo
```

## Como agregar un provider nuevo

Receta esperada:

```txt
1. Crear manifest.
2. Registrar manifest.
3. Crear refresher OAuth si hace falta.
4. Crear controller OAuth provider-specific.
5. Guardar cuenta con ProviderAccount.upsert().
6. Llamar APIs externas usando providerHttpGateway.call().
7. Exponer webhook entrante por webhookGateway si aplica.
```

No crear de nuevo:

```txt
HTTP client con retry
token refresh generico
idempotencia
circuit breaker
rate limit
cost ledger
attempt model
```

## Errores uniformes

Errores recomendados:

```txt
missing_required_fields
account_not_found
unknown_provider
manifest_missing_http_config
token_unavailable
circuit_open
rate_limited
timeout
network_error
http_400
http_401
http_403
http_404
http_429
http_500
```

El caller no deberia parsear errores nativos de Axios, Fetch o SDKs externos.

## Observabilidad

Puntos minimos a instrumentar:

```txt
inicio de llamada outbound
provider y endpoint normalizado
idempotency hit/miss
token refreshed true/false
circuit breaker available/open
rate limit allowed/blocked
attempt count
latency por intento
httpStatus final
errorCode final
apiCostLedgerId
correlationId
```

Metricas utiles:

```txt
provider_http_requests_total{provider,endpoint,status}
provider_http_latency_ms{provider,endpoint}
provider_http_retries_total{provider,endpoint}
provider_http_circuit_open_total{provider,endpoint}
provider_http_rate_limited_total{provider}
provider_http_token_unavailable_total{provider}
provider_http_idempotency_hits_total{provider}
provider_http_cost_estimated_total{provider}
```

Alertas recomendadas:

```txt
token_unavailable alto por provider
circuit_open sostenido
429 alto en una ventana corta
latency p95 alta
errores 5xx altos
rate_limited alto por tenant
costo estimado mensual alto
```

## Admin / ROOT

Endpoints sugeridos:

```txt
GET /api/admin/providers/capabilities
GET /api/admin/providers/accounts
GET /api/admin/providers/raw-events
GET /api/admin/providers/http-attempts
GET /api/admin/providers/http-attempts/:id
GET /api/admin/providers/sync-state
```

El listado de attempts no deberia incluir responses grandes por defecto.
El detalle por ID puede incluir el snapshot sanitizado.

## Modos de rollout

### documentation

Definir contrato, manifests y estructura sin cambiar runtime.

### shadow

Registrar attempts en paralelo o simular llamadas sin afectar produccion.

### advisory

Usar el gateway para algunos callers de bajo riesgo.

### enforced

Prohibir llamadas directas a providers desde modulos de negocio.

Regla:

```txt
cuando el modo enforced esta activo, axios/fetch directo a providers externos
deberia aparecer como deuda tecnica o fallo de lint/review
```

## Tests

No testear que el provider externo funciona. Testear que el gateway se comporta
bien bajo respuestas controladas.

Casos minimos:

```txt
token vigente:
  no llama refresher
  llama provider

token vencido con refresher:
  llama refresher
  persiste token nuevo
  llama provider

token vencido sin refresher:
  no llama provider
  devuelve token_unavailable

idempotency success previo:
  no llama provider
  devuelve responseSnapshot

circuit breaker abierto:
  no llama provider
  persiste attempt circuit_open

rate limit excedido:
  no llama provider
  persiste attempt rate_limited

429 retryable:
  reintenta hasta success o maxAttempts

500 retryable:
  reintenta con backoff

400 no retryable:
  no reintenta
  devuelve http_400

timeout:
  reintenta
  si agota, devuelve timeout

response grande:
  persiste snapshot truncado

costo variable:
  crea ApiCostLedger
  vincula apiCostLedgerId al attempt
```

### Como mockear

Mockear el cliente HTTP, no el provider real.

```js
jest.spyOn(axios, 'request').mockResolvedValue({
  status: 200,
  data: { ok: true },
});
```

Mockear `providerAccount.getValidToken()` para controlar token vivo,
refresh o token_unavailable.

## Que NO testear

```txt
que Meta esta disponible
que MercadoLibre acepta credenciales reales
que el precio externo es correcto
que el provider respeta su propia documentacion
```

Eso es monitoreo o pruebas contractuales, no test unitario del gateway.

## Relacion con un AI Decision Engine

El Decision Engine decide si una accion puede o debe ejecutarse.

El Provider Outbound Gateway ejecuta una llamada externa de forma controlada.

Flujo recomendado:

```txt
AI Decision Engine
  -> produce decision validada
  -> executor recibe decision
  -> executor llama providerHttpGateway
  -> providerHttpGateway llama API externa
```

Nunca:

```txt
AI Router -> API externa directo
```

La IA no deberia tener tokens, URLs internas ni capacidad de llamar providers.

## Checklist de implementacion

Primer corte:

- Crear ProviderAccount.
- Crear Provider Registry.
- Crear manifests iniciales.
- Crear providerAccount.getValidToken.
- Crear ProviderHttpAttempt.
- Crear providerBreaker.
- Crear providerRateLimit.
- Crear providerHttpGateway.call.
- Integrar ApiCostLedger.
- Exponer vista admin de attempts.
- Agregar tests unitarios del rate limit, breaker e idempotencia.

Segundo corte:

- Crear refreshers provider-specific.
- Crear OAuth controllers provider-specific.
- Agregar healthcheck de cuentas conectadas.
- Agregar metricas.
- Agregar dashboard ROOT.
- Migrar callers existentes al gateway.

Tercer corte:

- Reemplazar token bucket in-memory por Redis si hay multiples workers.
- Agregar lint/regla de review contra llamadas directas a providers.
- Agregar reconciliacion de costos reales.
- Agregar backfill/sync con cursor provider-specific.

## Bugs comunes

### 1. Idempotency key demasiado generica

Problema:

```txt
idempotencyKey = sourceId
```

Puede colisionar entre acciones distintas.

Mejor:

```txt
idempotencyKey = provider + action + sourceId + version
```

### 2. Persistir endpoint con IDs concretos

Problema:

```txt
/123456/messages
```

Hace dificil agrupar metricas.

Mejor:

```txt
/{igUserId}/messages
```

### 3. Loguear headers

Los headers suelen tener tokens.

Regla:

```txt
no persistir Authorization, cookies, accessToken, refreshToken, secrets
```

### 4. Reintentar 4xx permanentes

Un 400 por payload invalido no se arregla con retry.

Regla:

```txt
solo retryOn explicito desde el manifest
```

### 5. Abrir breaker global por provider

Si se corta todo el provider por un endpoint fallando, se pierde capacidad
innecesariamente.

Mejor:

```txt
breaker por provider + endpoint normalizado
```

## Beneficios

- Cero plomeria duplicada.
- Menos tokens vencidos rompiendo flujos.
- Menos acciones duplicadas por timeout.
- Menos cascadas contra providers caidos.
- Mejor control de rate limits.
- Costos medibles por tenant y provider.
- Debug mas simple.
- Tests mas chicos.
- Nuevos providers con menos archivos.
- Menos acoplamiento entre dominio e infraestructura.

## Regla final

```txt
Los modulos de negocio no llaman providers.
Declaran intencion.
El gateway controla la salida.
Cada llamada queda medida, limitada, idempotente y auditable.
```
