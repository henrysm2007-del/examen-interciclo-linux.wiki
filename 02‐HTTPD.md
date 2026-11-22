## 01 Arquitectura y Requisitos
El servidor web opera mediante Apache HTTP Server (httpd) sobre el nodo srv-hensumi con dirección IP 192.168.1.8 y usuario henry, accesible desde el cliente a través del dominio resuelto por DNS (web.hensumi.lab / hensumi.lab). El servicio escucha en el puerto 80 (HTTP), utiliza el paquete httpd con configuración en /etc/httpd/conf/httpd.conf y respaldo previo en /root/backups_interciclo/noindex_index.html.2026-11-22_1253.

| Parámetro | Detalle técnico |
| :--- | :--- |
| Servicio y paquete | Apache HTTP Server (httpd) |
| Hostname e IP del servidor | srv-hensumi — 192.168.1.8 |
| Dominio y puerto | web.hensumi.lab / hensumi.lab — Puerto 80 |
| Configuración y respaldo | /etc/httpd/conf/httpd.conf y /root/backups_interciclo/noindex_index.html.2026-11-22_1253 |

## 02 Despliegue y Configuración
Previo a cualquier modificación, se resguardó el archivo base en /root/backups_interciclo/noindex_index.html.2026-11-22_1253. En modalidad individual se mantuvo la página de prueba/por defecto de Apache con el identificador y logo institucional correspondientes, y se habilitó e inició el servicio httpd.

sudo systemctl enable --now httpd
sudo systemctl status httpd --no-pager

[CAPTURA 1: Estado activo de httpd y respaldo en /root/backups_interciclo/ mostrando henry@srv-hensumi]

## 03 Aseguramiento Seguridad SELinux/Firewall
Se habilitó el servicio http (puerto 80) de forma permanente en firewalld y se mantuvo SELinux en modo Enforcing sin deshabilitar los controles de seguridad del sistema.

sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
getenforce

[CAPTURA 2: Reglas de firewalld con http habilitado y SELinux en Enforcing]

## 04 Pruebas de Aceptación y Troubleshooting

### Carga de la página en el navegador desde el cliente
Desde el navegador del equipo cliente o hospedadora se accedió mediante el nombre de dominio resuelto por DNS (http://web.hensumi.lab o http://hensumi.lab), verificando la carga de la página de Apache con el identificador y logo institucional.

[CAPTURA 3: Navegador cargando el dominio con la página de Apache, identificador y logo institucional]