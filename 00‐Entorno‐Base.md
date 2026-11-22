![alt](url)## 01 Arquitectura y Requisitos
El servidor base del laboratorio opera sobre una distribución Linux (CentOS / RHEL) con el nombre de host srv-hensumi y el dominio interno hensumi.lab, administrado desde la cuenta henry. El equipo cuenta con la dirección IP estática 192.168.1.8 y centraliza en /root/backups_interciclo/ las copias de seguridad creadas antes de intervenir los servicios de red (named, httpd y sshd).

| Parámetro | Valor asignado |
| :--- | :--- |
| Rol del nodo | Servidor base de infraestructura de red (CentOS / RHEL) |
| Hostname | srv-hensumi |
| Usuario de trabajo | henry |
| Dirección IP | 192.168.1.8 |
| Dominio de laboratorio | hensumi.lab |
| Directorio de respaldos | /root/backups_interciclo/ |

## 02 Despliegue y Configuración
Durante la preparación inicial se configuró el nombre de host srv-hensumi y se verificó la dirección IP estática 192.168.1.8. Antes de modificar archivos de configuración de los servicios, se generaron copias de seguridad con marca de tiempo dentro de /root/backups_interciclo/ (named.conf.2026-11-22_1033, noindex_index.html.2026-11-22_1253 y sshd_config.2026-11-22_1312).

sudo ls -la /root/backups_interciclo/

## 03 Aseguramiento Seguridad SELinux/Firewall
La seguridad del servidor se mantuvo activa conservando firewalld habilitado únicamente con los puertos y servicios necesarios para el laboratorio, sin abrir accesos innecesarios. De igual forma, SELinux se mantuvo en modo Enforcing durante todo el proceso, conservando sus mecanismos de protección sin deshabilitarlos.

getenforce
sudo firewall-cmd --list-all


## 04 Pruebas de Aceptación y Troubleshooting

### Conectividad hacia Internet
Se validó la salida a Internet desde el servidor enviando 10 paquetes ICMP hacia google.com por IPv4 desde el prompt henry@srv-hensumi, comprobando respuesta sin pérdidas.

ping -4 -c 10 google.com

<img width="767" height="306" alt="Captura de pantalla 2026-11-22 163040" src="https://github.com/user-attachments/assets/deef0ad4-fc6d-44b9-9e8c-d154ba7d89f5" />

### Verificación de respaldos previos
Se comprobó la existencia de los archivos respaldados en /root/backups_interciclo/ mediante listado detallado en terminal.

sudo ls -la /root/backups_interciclo/

<img width="860" height="137" alt="Captura de pantalla 2026-11-22 162857" src="https://github.com/user-attachments/assets/059006a4-98a8-4101-bc99-aed569949b88" />

### Verificación de firewall y SELinux
Se comprobó que SELinux permanece en modo Enforcing y se listaron las reglas activas en firewalld.

sudo firewall-cmd --list-all

<img width="467" height="345" alt="Captura de pantalla 2026-11-22 163002" src="https://github.com/user-attachments/assets/d4ece16e-0241-4ab3-ba06-16a5a54de231" />

### Incidente y solución: Interferencia de IPv6 (fe80::1) en Windows
Durante las pruebas desde el equipo cliente en Windows, la interfaz de red priorizaba direccionamiento IPv6 (fe80::1), lo que generaba conflictos o desvíos al intentar realizar pruebas locales hacia 192.168.1.8. Se resolvió desactivando temporalmente el protocolo IPv6 en el adaptador de red de Windows, permitiendo que las pruebas locales se cursaran por IPv4 sin interferencias