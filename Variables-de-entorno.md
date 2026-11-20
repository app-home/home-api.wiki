# Variables de entorno

La API se configura solo con variables de entorno. Se validan con [Zod](https://zod.dev) al arrancar: **si falta una obligatoria o tiene un formato inválido, la API no inicia** y muestra qué variable falló.

## Referencia

| Variable               | Obligatoria | Por defecto   | Descripción                                                                      |
| ---------------------- | ----------- | ------------- | -------------------------------------------------------------------------------- |
| `AUTH0_DOMAIN`         | Sí          | —             | Dominio del tenant, **sin** `https://` y **sin** barra final.                    |
| `AUTH0_AUDIENCE`       | Sí          | —             | _Identifier_ de la API en Auth0 (el `audience` de los access tokens).            |
| `NODE_ENV`             | No          | `development` | `development`, `test` o `production`.                                            |
| `PORT`                 | No          | `3001`        | Puerto HTTP (0 a 65535).                                                         |
| `CORS_ORIGINS`         | No          | _(vacío)_     | Orígenes permitidos, separados por comas. Vacío = ningún origen.                 |
| `RATE_LIMIT_WINDOW_MS` | No          | `60000`       | Ventana del límite de peticiones, en milisegundos.                               |
| `RATE_LIMIT_MAX`       | No          | `100`         | Máximo de peticiones por IP dentro de la ventana.                                |
| `TRUST_PROXY`          | No          | `false`       | `true` solo si corres detrás de un proxy o balanceador **de confianza**.         |

### Detalles importantes

- **`AUTH0_DOMAIN`** debe ser algo como `mi-tenant.us.auth0.com`. Si incluyes `https://` o terminas con `/`, la validación falla ("debe ir sin https:// y sin barra final").
- **`AUTH0_AUDIENCE`** tiene que coincidir exactamente con el _identifier_ de la API en Auth0. No tiene por qué ser una URL real. Con Terraform lo obtienes con `terraform output api_audience`.
- **`CORS_ORIGINS`** acepta varios valores: `http://localhost:5173,https://app.example.com`. Solo esos orígenes recibirán cabeceras CORS.
- **`TRUST_PROXY`**: actívalo únicamente si hay un proxy propio delante. Si lo activas sin proxy, un cliente podría falsear su IP y saltarse el límite de peticiones.

## Archivo `.env`

Copia la plantilla y completa los valores. `.env` está en `.gitignore`: **nunca lo subas al repositorio**.

```bash
cp .env.example .env
```

```ini
AUTH0_DOMAIN=mi-tenant.us.auth0.com
AUTH0_AUDIENCE=https://home-api.example.com

PORT=3001
NODE_ENV=development

CORS_ORIGINS=http://localhost:5173

RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX=100

TRUST_PROXY=false
```

Los scripts `npm run dev` y `npm start` cargan `.env` automáticamente (con `--env-file-if-exists`); si el archivo no existe, usan las variables del entorno del sistema.

## En contenedor y en producción

- **Contenedor:** pasa las variables con `--env-file .env` o `-e`. Ver [[Desarrollo local y despliegue|Desarrollo-local-y-despliegue]].
- **Producción:** define las variables en el sistema de despliegue (secretos del orquestador, GitHub Environments, etc.), no en un archivo dentro de la imagen.

> Estas variables son **distintas** de las credenciales que usa la infraestructura como código (`AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET`). Esas son de la aplicación M2M de IaC y no las lee la API. Ver [[Infraestructura|Infraestructura]].
