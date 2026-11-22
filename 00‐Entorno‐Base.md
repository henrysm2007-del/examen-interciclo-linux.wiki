## 01 Arquitectura y Requisitos
El servidor base del laboratorio opera sobre una distribución Linux (CentOS / RHEL) con el nombre de host srv-hensumi y el dominio interno hensumi.lab, administrado desde la cuenta henry[cite: 2, 3, 4]. El equipo cuenta con la dirección IP estática 192.168.1.8 y centraliza en /root/backups_interciclo/ las copias de seguridad creadas antes de intervenir los servicios de red (named, httpd y sshd)[cite: 2, 3, 4].

| Parámetro | Valor asignado |
| :--- | :--- |
| Rol del nodo | Servidor base de infraestructura de red (CentOS / RHEL)[cite: 2, 3, 4] |
| Hostname | srv-hensumi[cite: 3, 4] |
| Usuario de trabajo | henry[cite: 3, 4] |
| Dirección IP | 192.168.1.8[cite: 3, 4] |
| Dominio de laboratorio | hensumi.lab[cite: 3, 4] |
| Directorio de respaldos | /root/backups_interciclo/[cite: 3, 4] |

## 02 Despliegue y Configuración
Durante la preparación inicial se configuró el nombre de host srv-hensumi y se verificó la dirección IP estática 192.168.1.8[cite: 3, 4]. Antes de modificar archivos de configuración de los servicios, se generaron copias de seguridad con marca de tiempo dentro de /root/backups_interciclo/ (named.conf.2026-11-22_1033, noindex_index.html.2026-11-22_1253 y sshd_config.2026-11-22_1312)[cite: 3, 4].

sudo ls -la /root/backups_interciclo/[cite: 1, 3, 4]

## 03 Aseguramiento Seguridad SELinux/Firewall
La seguridad del servidor se mantuvo activa conservando firewalld habilitado únicamente con los puertos y servicios necesarios para el laboratorio, sin abrir accesos innecesarios[cite: 2, 3, 4]. De igual forma, SELinux se mantuvo en modo Enforcing durante todo el proceso, conservando sus mecanismos de protección sin deshabilitarlos[cite: 2, 3, 4].

getenforce[cite: 3, 4]
sudo firewall-cmd --list-all[cite: 3, 4]

## 04 Pruebas de Aceptación y Troubleshooting

### Conectividad hacia Internet
Se validó la salida a Internet desde el servidor enviando 10 paquetes ICMP hacia google.com por IPv4 desde el prompt henry@srv-hensumi, comprobando respuesta sin pérdidas[cite: 2, 3, 4].

ping -4 -c 10 google.com[cite: 3, 4]

### Verificación de respaldos previos
Se comprobó la existencia de los archivos respaldados en /root/backups_interciclo/ mediante listado detallado en terminal[cite: 3, 4].

sudo ls -la /root/backups_interciclo/[cite: 1, 3, 4]

### Incidente y solución: Interferencia de IPv6 (fe80::1) en Windows
Durante las pruebas desde el equipo cliente en Windows, la interfaz de red priorizaba direccionamiento IPv6 (fe80::1), lo que generaba conflictos o desvíos al intentar realizar pruebas locales hacia 192.168.1.8[cite: 3, 4]. Se resolvió desactivando temporalmente el protocolo IPv6 en el adaptador de red de Windows, permitiendo que las pruebas locales se cursaran por IPv4 sin interferencias