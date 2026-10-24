# Reto final: máquina virtual en Azure

Solución de referencia del reto del módulo DevOps.

## Qué se despliega (`terraform/reto-vm`)

| Recurso | Detalle |
|---|---|
| Red virtual y subred | `vnet-reto` 10.20.0.0/16 · `snet-reto` 10.20.1.0/24 |
| Interfaz de red | `nic-reto`, solo IP privada (sin IP pública) |
| Máquina virtual | `vm-reto-mioti`, Ubuntu 24.04, Standard_B2ats_v2, acceso solo con clave SSH |
| Alerta | `alerta-cpu-vm-reto`: CPU media > 80 % en 5 min → correo |

Región: **Sweden Central**. En North Europe el primer intento falló con `SkuNotAvailable`: la suscripción gratuita no tiene tamaños pequeños disponibles allí.

## Cómo desplegar

1. Pull request con cambios en `terraform/reto-vm` → el workflow **Terraform Reto VM** hace `plan`.
2. Tras revisar y fusionar: Actions → Terraform Reto VM → Run workflow → `apply`.
3. Comprobar sin abrir SSH a Internet:
   `az vm run-command invoke -g rg-devops-mioti -n vm-reto-mioti --command-id RunShellScript --scripts 'hostname; uptime'`
4. Al terminar: Run workflow → **`destroy`**.

## Incidencias

- `SkuNotAvailable` en North Europe → cambio de región y tamaño (PR #7).
- `InvalidResourceReference` en el pipeline: la subred ya existía en la región anterior; se resolvió con un segundo `apply` (Terraform reconcilia el estado).
