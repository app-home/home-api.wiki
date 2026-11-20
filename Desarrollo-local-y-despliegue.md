# Desarrollo local y despliegue

## Requisitos

- **Node.js 26.13.0** (versión fijada en `.nvmrc` y `.node-version`). El proyecto usa `engine-strict`, así que `npm install` falla con otra versión de Node.
  - En Windows, [fnm](https://github.com/Schniz/fnm), [nvm-windows](https://github.com/coreybutler/nvm-windows) o [Volta](https://volta.sh) leen esos archivos para cambiar de versión.
- Una API creada en tu tenant de Auth0: ver [Infraestructura](Infraestructura).

## Puesta en marcha

```bash
npm install
cp .env.example .env     # completa AUTH0_DOMAIN y AUTH0_AUDIENCE
npm run dev              # http://localhost:3001
```

Comprueba que funciona:

```bash
curl http://localhost:3001/health        # {"status":"ok"}
curl http://localhost:3001/api/private   # 401: necesita token
```

Variables disponibles: [Variables de entorno](Variables-de-entorno).

## Scripts

| Script                                  | Qué hace                                                       |
| --------------------------------------- | -------------------------------------------------------------- |
| `npm run dev`                           | Servidor con recarga automática (`node --watch`).              |
| `npm run build`                         | Compila a `dist/` con `tsc`.                                   |
| `npm start`                             | Ejecuta `dist/server.js` (requiere `build` previo).            |
| `npm test`                              | Tests con el runner nativo `node:test`.                        |
| `npm run lint`                          | ESLint con reglas que usan información de tipos.               |
| `npm run typecheck`                     | `tsc --noEmit`.                                                |
| `npm run format` / `format:check`       | Prettier (aplica / solo comprueba).                            |
| `npm run deploy-cli:import:dev` / `:prod` | Aplica `tenant.yaml` con el Auth0 Deploy CLI.                |
| `npm run deploy-cli:export`             | Exporta el estado actual del tenant.                           |

## TypeScript

Node 26 ejecuta los `.ts` directamente, por eso `dev` y `test` no necesitan compilar. Para que eso funcione, `tsconfig.json` usa `erasableSyntaxOnly`: evita sintaxis que Node no sabe «borrar» (por ejemplo `enum`) e importa siempre con extensión `.ts`.

### TypeScript 7 junto a TypeScript 6

El proyecto usa **TypeScript 7** para `tsc` (typecheck y build), pero `typescript-eslint` todavía **no es compatible** con TS 7 y necesita la API de TS 6. Por eso `package.json` tiene dos alias:

```json
"@typescript/native": "npm:typescript@~7.0.2",
"typescript": "npm:@typescript/typescript6@~6.0.2"
```

- `@typescript/native` aporta TypeScript 7 y el binario `tsc`.
- `typescript` es en realidad `@typescript/typescript6` y lo usa `typescript-eslint`.

No es un error: no «arregles» estas líneas a un solo `typescript`. Cuando `typescript-eslint` soporte TS 7 de forma nativa se podrá volver a un único paquete.

## Tests

`npm test` ejecuta los tests de `test/` **sin salir a la red**: Auth0 se simula con claves RSA generadas al vuelo y tokens firmados con `jose`. Cubren validación de token (firma, _audience_, _issuer_, expiración), scopes, validación del cuerpo, CORS y la carga de configuración.

## Contenedor

```bash
podman build -t home-api .
podman run --rm -p 3001:3001 --env-file .env home-api
```

(Con Docker, los mismos comandos cambiando `podman` por `docker`.)

La imagen:

- parte de `node:26.13.0-slim` con **build multi-stage**, y la final solo lleva las dependencias de producción y `dist/`;
- se ejecuta con el usuario **no root** `node`;
- expone el puerto `3001`;
- incluye un `HEALTHCHECK` que consulta `/health` cada 30 s.

## Integración continua

| Workflow                      | Cuándo                         | Qué hace                                                                 |
| ----------------------------- | ------------------------------ | ------------------------------------------------------------------------ |
| `ci.yml`                      | Push a `main` y cada PR        | `npm ci`, formato, lint, typecheck, tests y build con Node de `.nvmrc`.  |
| `infra-terraform.yml`         | PRs en `infra/terraform` / manual | `fmt` y `validate`; `plan`/`apply` manual.                            |
| `infra-deploy-cli.yml`        | Manual                         | Despliega `tenant.yaml` a `dev` o `prod`.                                |

Para fusionar un PR, el job `check` de `ci.yml` debe estar en verde. Ver detalles de los workflows de infraestructura en [Infraestructura](Infraestructura).

## Dependabot

Dependabot abre PRs **semanalmente** para npm, GitHub Actions, Terraform y Docker. Las actualizaciones _minor_ y _patch_ de npm llegan **agrupadas** en un solo PR.

- Si un PR de Dependabot no pasa el CI, suele ser por un conflicto de _peer dependencies_ (`npm ci` falla con `ERESOLVE`) o por un cambio incompatible: revisa los logs del job `check`.
- Un PR de Dependabot puede quedar con conflictos si `main` avanza; Dependabot lo cierra y abre uno nuevo.
- CodeRabbit marca esos PRs como _skipped_ porque no revisa PRs de bots. Es normal.

## Solución de problemas

| Síntoma                                           | Qué mirar                                                                                         |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `npm install` falla con `Unsupported engine`      | Estás usando otra versión de Node. Cambia a la de `.nvmrc`.                                       |
| La API no arranca y lista errores de configuración | Falta o es inválida una variable: [Variables de entorno](Variables-de-entorno).                  |
| `401` o `403` al llamar a la API                  | Ver la tabla de errores en [Autenticación con Auth0](Autenticacion-con-Auth0).                    |
| `npm run lint` se queja del compilador            | No cambies los alias de `typescript` (ver arriba).                                                |
