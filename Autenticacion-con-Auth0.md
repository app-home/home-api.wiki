# Autenticación con Auth0

`home-api` es un _resource server_: no inicia sesión de usuarios, solo **valida access tokens JWT** emitidos por tu tenant de Auth0. Usa el SDK [`@auth0/auth0-express-api`](https://www.npmjs.com/package/@auth0/auth0-express-api).

## Cómo funciona

1. El cliente (una SPA, otro servicio…) obtiene un **access token** de Auth0 pidiéndolo para el _audience_ de la API.
2. Lo envía en cada petición: `Authorization: Bearer <token>`.
3. La API descarga la configuración y las claves públicas (JWKS) de `https://<AUTH0_DOMAIN>/` y valida la firma, el `iss`, el `aud` y la expiración.
4. Si la ruta exige scopes, comprueba que estén en el claim **`scope`** del token.

## Endpoints y permisos

| Método | Ruta            | Requiere                          |
| ------ | --------------- | --------------------------------- |
| GET    | `/health`       | Nada                              |
| GET    | `/api/public`   | Nada                              |
| GET    | `/api/private`  | Access token válido               |
| GET    | `/api/messages` | Token con el scope `read:messages`  |
| POST   | `/api/messages` | Token con el scope `write:messages` |

### Respuestas de error

| Código | Cuándo                                                           | Cabecera                                                       |
| ------ | ---------------------------------------------------------------- | -------------------------------------------------------------- |
| `401`  | No hay token, está mal firmado, caducado o es para otra API      | `WWW-Authenticate: Bearer`                                     |
| `403`  | El token es válido pero le falta un scope                        | `WWW-Authenticate: Bearer error="insufficient_scope", ...`     |
| `400`  | El cuerpo del `POST /api/messages` no es válido                  | —                                                              |

## Scopes, roles y aplicaciones

La infraestructura de Auth0 define dos scopes en la API, `read:messages` y `write:messages`, y dos roles para usuarios:

| Rol               | Permisos                           |
| ----------------- | ---------------------------------- |
| `home-api-reader` | `read:messages`                    |
| `home-api-writer` | `read:messages`, `write:messages`  |

También crea dos aplicaciones de ejemplo:

- **SPA** (`home-api SPA`): para frontends. Usa el flujo _authorization code_ con refresh tokens rotativos.
- **M2M** (`home-api M2M`): para otros sistemas. Usa _client credentials_ y, por defecto, solo tiene concedido `read:messages` (variable `m2m_scopes` en Terraform).

Detalles en [[Infraestructura|Infraestructura]].

## Obtener un token

### Desde un frontend (SPA)

Con [`@auth0/auth0-spa-js`](https://www.npmjs.com/package/@auth0/auth0-spa-js). **Importante:** hay que pedir los scopes explícitamente; Auth0 solo incluye en el claim `scope` los que se solicitan (y que el usuario tiene por su rol).

```ts
import { createAuth0Client } from '@auth0/auth0-spa-js';

const auth0 = await createAuth0Client({
  domain: 'mi-tenant.us.auth0.com',
  clientId: '<spa_client_id>',
  authorizationParams: {
    audience: 'https://home-api.example.com',
    scope: 'openid profile read:messages write:messages',
    redirect_uri: window.location.origin,
  },
});

const token = await auth0.getTokenSilently();

const res = await fetch('http://localhost:3001/api/messages', {
  headers: { Authorization: `Bearer ${token}` },
});
```

El `spa_client_id` se obtiene con `terraform output spa_client_id` o en el Dashboard de Auth0. El usuario debe tener asignado el rol `home-api-reader` o `home-api-writer`.

### Desde otro sistema (Machine-to-Machine)

```bash
TOKEN=$(curl -s --request POST "https://$AUTH0_DOMAIN/oauth/token" \
  --header 'content-type: application/json' \
  --data '{"client_id":"<m2m_client_id>","client_secret":"<m2m_client_secret>","audience":"'"$AUTH0_AUDIENCE"'","grant_type":"client_credentials"}' \
  | jq -r .access_token)

curl -H "Authorization: Bearer $TOKEN" http://localhost:3001/api/messages
```

Los valores salen de `terraform output m2m_client_id` y `terraform output -raw m2m_client_secret`. **Trata el secreto como una contraseña**: guárdalo en un gestor de secretos, no en el código.

### Probar rápido con un token de prueba

En el Dashboard de Auth0: **Applications → APIs → home-api → pestaña _Test_**. Ahí hay un token de ejemplo y el comando `curl` listo para usar.

## Errores típicos

| Síntoma                                           | Causa probable                                                                                              |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `401` aunque el token parece correcto             | Es un **ID token** en lugar de un access token, o se pidió el token **sin `audience`**.                     |
| `401` con un token válido                         | `AUTH0_AUDIENCE` no coincide con el _identifier_ de la API, o `AUTH0_DOMAIN` apunta a otro tenant.          |
| `403 insufficient_scope` desde la SPA             | No se pidió el scope en `authorizationParams.scope`, o el usuario no tiene el rol que lo concede.           |
| `403 insufficient_scope` con M2M                  | El grant de la aplicación M2M no incluye ese scope. Añádelo en `m2m_scopes` y vuelve a aplicar la infra.    |
| La API no arranca                                 | Falta o es inválida una variable de entorno. Ver [Variables de entorno](Variables-de-entorno).              |
| Error de CORS en el navegador                     | El origen del frontend no está en `CORS_ORIGINS`.                                                           |

Nota sobre el `iss`: el emisor de los tokens **incluye barra final** (`https://mi-tenant.us.auth0.com/`), mientras que `AUTH0_DOMAIN` va **sin** ella ni `https://`.

## Añadir un scope nuevo

1. Declara el scope en la infraestructura: `local.scopes` en `infra/terraform/main.tf` **y** en `infra/deploy-cli/tenant.yaml` (uno u otro según el que uses).
2. Concédelo a los roles o al grant M2M que corresponda.
3. Protege la ruta en `src/app.ts` con `requiresAuth({ scopes: 'tu:scope' })`.
4. Añade el test correspondiente en `test/api.test.ts`.
5. Aplica la infraestructura. Ver [[Infraestructura|Infraestructura]].
