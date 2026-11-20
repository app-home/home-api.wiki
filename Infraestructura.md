# Infraestructura (Auth0 como código)

La carpeta `infra/` crea en tu tenant de Auth0 todo lo que necesita la API, con **dos implementaciones equivalentes**. Elige una:

| Herramienta               | Carpeta             | Cuándo elegirla                                                                |
| ------------------------- | ------------------- | ------------------------------------------------------------------------------ |
| **Terraform**             | `infra/terraform`   | Quieres `terraform plan` para ver los cambios antes de aplicarlos.             |
| **Auth0 Deploy CLI**      | `infra/deploy-cli`  | Prefieres no instalar Terraform: es un paquete de npm y la config va en YAML.  |

> **Usa solo una por tenant.** Ambas definen los mismos recursos. Gestionarlos con las dos sobre el mismo tenant provoca conflictos. Si usas las dos, que sea en tenants distintos (por ejemplo Terraform en `dev` y Deploy CLI en `prod`) o con otro nombre y _audience_.

> **Estado:** la API y sus tests están verificados. El Terraform y el YAML del Deploy CLI **todavía no se han ejecutado contra un tenant real**. Revisa siempre el plan y prueba primero en un tenant de desarrollo.

## Qué crea

| Recurso                       | Detalle                                                                                          |
| ----------------------------- | ------------------------------------------------------------------------------------------------ |
| API (_resource server_)       | `home-api`, firma RS256, tokens de 3600 s, RBAC activado con permisos en el token.               |
| Scopes de la API              | `read:messages` y `write:messages`.                                                              |
| Aplicación **SPA**            | Para frontends. _Authorization code_ con refresh tokens rotativos.                               |
| Aplicación **M2M**            | Para otros sistemas. _Client credentials_, con concesión de `read:messages` por defecto.         |
| Roles                         | `home-api-reader` (`read:messages`) y `home-api-writer` (`read:messages`, `write:messages`).      |

## Requisito previo (una sola vez, a mano)

Ni Terraform ni el Deploy CLI pueden crear la credencial con la que ellos mismos se autentican. En el Dashboard de Auth0 crea una aplicación **Machine-to-Machine dedicada a IaC** y autorízala contra la **Auth0 Management API**.

Scopes mínimos recomendados de la Management API:

- `read`, `create`, `update` y `delete` sobre `clients`, `client_grants`, `resource_servers` y `roles`
- `read:client_keys`
- `read`, `create` y `update` sobre `client_credentials`
- `read:tenant_settings`

Si el plan o el despliegue falla por falta de permisos, el error indica cuál añadir.

De esa aplicación necesitas tres valores: `AUTH0_DOMAIN`, `AUTH0_CLIENT_ID` y `AUTH0_CLIENT_SECRET`.

## Opción A: Terraform

Requisitos: Terraform 1.9 o superior (u OpenTofu compatible).

```bash
cd infra/terraform

export AUTH0_DOMAIN="mi-tenant.us.auth0.com"
export AUTH0_CLIENT_ID="<client id de la app M2M de IaC>"
export AUTH0_CLIENT_SECRET="<client secret>"

cp terraform.tfvars.example terraform.tfvars   # ajusta api_identifier y las URLs
terraform init
terraform plan
terraform apply
```

Después de `terraform init` se genera `.terraform.lock.hcl`: **versiónalo** en git.

### Variables principales (`terraform.tfvars`)

| Variable            | Descripción                                                               |
| ------------------- | ------------------------------------------------------------------------- |
| `api_identifier`    | _Audience_ de la API. Debe coincidir con `AUTH0_AUDIENCE` (obligatoria).  |
| `api_name`          | Nombre de la API y prefijo de los demás recursos (por defecto `home-api`). |
| `spa_callbacks`, `spa_logout_urls`, `spa_web_origins` | URLs permitidas de la SPA.                        |
| `m2m_scopes`        | Scopes concedidos a la aplicación M2M (por defecto `["read:messages"]`).  |

### Valores de salida

```bash
terraform output api_audience             # -> AUTH0_AUDIENCE
terraform output spa_client_id
terraform output m2m_client_id
terraform output -raw m2m_client_secret   # secreto: no lo compartas
```

### El state contiene secretos

El `state` incluye los _client secrets_. **No lo subas a git** (ya está en `.gitignore`) y usa un backend remoto cifrado: hay un ejemplo en `infra/terraform/backend.tf.example`.

## Opción B: Auth0 Deploy CLI

La configuración vive en `infra/deploy-cli/tenant.yaml`. Los valores que cambian por entorno (nombre, _audience_, URLs) están en `config.dev.json` y `config.prod.json` y se sustituyen al desplegar.

```bash
export AUTH0_DOMAIN="mi-tenant.us.auth0.com"
export AUTH0_CLIENT_ID="<client id de la app M2M de IaC>"
export AUTH0_CLIENT_SECRET="<client secret>"

# Ajusta API_AUDIENCE y las URLs en config.dev.json / config.prod.json
npm run deploy-cli:import:dev      # o deploy-cli:import:prod
```

Notas:

- `AUTH0_ALLOW_DELETE` está en `false`: el CLI crea y actualiza, pero **no borra** lo que no aparezca en el YAML. Auth0 advierte de que esta herramienta puede ser destructiva, así que pruébala primero en un tenant de desarrollo.
- Los _client secrets_ no están en el YAML: cógelos del Dashboard de Auth0.
- `npm run deploy-cli:export` descarga el estado actual del tenant a `infra/deploy-cli/export/` (ignorado por git), útil para comparar.

## Despliegue desde GitHub Actions

Ambas opciones tienen un workflow manual (_Run workflow_ en la pestaña Actions):

| Workflow                | Qué hace                                                                                                    | Configuración en GitHub                                                                                       |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `Infra / Terraform`     | En PRs que tocan `infra/terraform`: `fmt` y `validate`. Manual: `plan` o `apply`.                           | Environment `auth0-terraform` (con aprobación manual), variable `API_IDENTIFIER` y un **backend remoto**.     |
| `Infra / Auth0 Deploy CLI` | Manual: despliega a `dev` o `prod`.                                                                      | Environments `dev` y `prod` (`prod` con aprobación manual).                                                    |

En ambos casos, define los **secrets** `AUTH0_DOMAIN`, `AUTH0_CLIENT_ID` y `AUTH0_CLIENT_SECRET` en el Environment correspondiente.

> Terraform en Actions **requiere un backend remoto**: sin él, el state se perdería al terminar el job.

## Al cambiar los scopes

Si cambias scopes o roles, actualiza **la infraestructura y el código**: `local.scopes` en `infra/terraform/main.tf` (o `tenant.yaml`) y las rutas en `src/app.ts`. Ver [Autenticación con Auth0](Autenticacion-con-Auth0).
