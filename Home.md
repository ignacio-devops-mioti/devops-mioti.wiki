# Módulo DevOps · MIOTI

Documentación del repositorio **devops-mioti**: infraestructura como código en Azure con Terraform y despliegue continuo con GitHub Actions.

## Estructura

| Carpeta | Qué contiene |
|---|---|
| `terraform/azure-storage` | Cuenta de almacenamiento con contenedor privado y etiquetas |
| `.github/workflows` | Pipeline `terraform.yml` (plan en cada cambio; apply y destroy manuales) |

## Cómo desplegar

1. `az login --use-device-code`
2. `export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)`
3. `terraform init` → `terraform plan` → `terraform apply`
4. Al terminar: **`terraform destroy`** (lo que no se destruye, se paga)

## Pipeline

- Se ejecuta al hacer push o abrir un pull request que toque `terraform/azure-storage`.
- Credenciales: secretos del repositorio `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, `ARM_TENANT_ID`, `ARM_SUBSCRIPTION_ID` (service principal con rol Contributor sobre `rg-devops-mioti`).
- Estado remoto: contenedor `tfstate` en una cuenta de almacenamiento del mismo grupo.

## Incidencias conocidas

- *tenant ID was not specified*: faltan los secretos ARM_* (issue #4, resuelta).
- *You do not have the required permissions* al subir blobs: falta un rol de datos (Storage Blob Data Contributor).
