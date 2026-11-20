# home-api

API REST protegida con JWT de [Auth0](https://auth0.com). Cualquier frontend o sistema puede consumirla presentando un **access token** emitido para el _audience_ de la API.

| Componente     | Tecnología                                                                                    |
| -------------- | --------------------------------------------------------------------------------------------- |
| Runtime        | Node.js 26.13.0 (LTS "Lithium"), ESM                                                          |
| Lenguaje       | TypeScript (Node ejecuta los `.ts` directamente en desarrollo y tests)                        |
| Framework      | Express 5                                                                                     |
| Autenticación  | [`@auth0/auth0-express-api`](https://www.npmjs.com/package/@auth0/auth0-express-api)          |
| Infraestructura | Auth0 como código con Terraform **o** Auth0 Deploy CLI (carpeta `infra/`)                    |

## Documentación

- [[Desarrollo local y despliegue|Desarrollo-local-y-despliegue]]: requisitos, scripts, tests, contenedor, CI y Dependabot.
- [[Variables de entorno|Variables-de-entorno]]: qué configurar y cómo se valida.
- [[Autenticación con Auth0|Autenticacion-con-Auth0]]: endpoints, scopes, cómo obtener un token y errores típicos.
- [[Infraestructura|Infraestructura]]: crear los recursos en Auth0 con Terraform o con el Deploy CLI.

## Inicio rápido

```bash
node --version          # v26.13.0 (ver .nvmrc)
npm install
cp .env.example .env    # completa AUTH0_DOMAIN y AUTH0_AUDIENCE
npm run dev
```

Antes de arrancar necesitas tener creada la API en tu tenant de Auth0: mira [[Infraestructura|Infraestructura]].

## Endpoints

| Método | Ruta            | Acceso                 |
| ------ | --------------- | ---------------------- |
| GET    | `/health`       | Público                |
| GET    | `/api/public`   | Público                |
| GET    | `/api/private`  | Access token válido    |
| GET    | `/api/messages` | Scope `read:messages`  |
| POST   | `/api/messages` | Scope `write:messages` |

## Enlaces

- Código: [app-home/home-api](https://github.com/app-home/home-api)
- Incidencias: [Issues](https://github.com/app-home/home-api/issues)
