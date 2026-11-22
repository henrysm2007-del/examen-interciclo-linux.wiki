# 00-Entorno-Base

## 01 Arquitectura y Requisitos
El servidor base del laboratorio opera sobre una distribución Linux (CentOS / RHEL) bajo el nombre de host `srv-hensumi` y el dominio interno `hensumi.lab`, utilizando la cuenta `henry` para la administración operativa[cite: 5, 6]. La máquina cuenta con la dirección IP estática `192.168.1.8` y mantiene centralizados los respaldos previos de configuración en `/root/backups_interciclo/`, garantizando trazabilidad antes de intervenir cualquiera de los servicios de red (`named`, `httpd` y `sshd`)[cite: 5, 6].

| Parámetro | Valor asignado |
| :--- | :--- |
| **Rol del nodo** | Servidor base de infraestructura de red (CentOS / RHEL)[cite: 5, 6] |
| **Hostname** | `srv-hensumi`[cite: 6] |
| **Usuario de trabajo** | `henry`[cite: 6] |
| **Dirección IP** | `192.168.1.8`[cite: 6] |
| **Dominio de laboratorio** | `hensumi.lab`[cite: 6] |
| **Directorio de respaldos** | `/root/backups_interciclo/`[cite: 6] |

## 02 Despliegue y Configuración
Durante la preparación inicial se estableció el hostname `srv-hensumi` y se verificó la configuración de red con la IP `192.168.1.8`[cite: 6]. Siguiendo la política de respaldos previos del laboratorio, antes de modificar archivos de configuración de los servicios se generaron copias de seguridad con marca de tiempo dentro de `/root/backups_interciclo/`[cite: 6]:

- `named.conf.2026-11-22_1033` (respaldo previo a la configuración del servicio DNS)[cite: 6]
- `noindex_index.html.2026-11-22_1253` (respaldo previo de la página base del servidor web)[cite: 6]
- `sshd_config.2026-11-22_1312` (respaldo previo a la configuración de acceso remoto SSH)[cite: 6]

```bash
sudo ls -la /root/backups_interciclo/