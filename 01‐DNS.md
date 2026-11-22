## 01 Arquitectura y Requisitos
El servicio DNS se implementó mediante named (BIND) en el servidor srv-hensumi (192.168.1.8), administrado con la cuenta henry, para gestionar la resolución directa de la zona hensumi.lab Utiliza el puerto 53 (TCP/UDP), emplea los paquetes bind y bind-utils, y mantiene su configuración principal en /etc/named.conf, los archivos de zona en /var/named/ y el respaldo previo en /root/backups_interciclo/named.conf.2026-11-22_1033.

| Parámetro | Detalle técnico |
| :--- | :--- |
| Servicio y paquetes | named (bind, bind-utils) |
| Hostname e IP del servidor | srv-hensumi — 192.168.1.8 |
| Zona directa y puerto | hensumi.lab — Puerto 53 (TCP/UDP) |
| Configuración y respaldo | /etc/named.conf, /var/named/ y /root/backups_interciclo/named.conf.2026-11-22_1033 |

## 02 Despliegue y Configuración
Antes de editar la configuración de named, se generó el respaldo previo en /root/backups_interciclo/named.conf.2026-11-22_1033. A continuación se configuró la zona directa hensumi.lab con los registros NS y los registros A correspondientes al servidor y a los nombres de servicio (web.hensumi.lab y el nombre asignado a SSH/administración) apuntando a 192.168.1.8, validando la sintaxis y habilitando el servicio[cite: 2, 3, 4].

sudo named-checkconf
sudo named-checkzone hensumi.lab /var/named/hensumi.lab.zone
sudo systemctl enable --now named
sudo systemctl status named --no-pager

[CAPTURA 1: Validación de zona / estado activo de named mostrando henry@srv-hensumi]

## 03 Aseguramiento Seguridad SELinux/Firewall
En firewalld se habilitó el tráfico DNS (puerto 53) de manera permanente para atender las consultas desde el cliente sin abrir puertos innecesarios. Así mismo, SELinux se mantuvo en modo Enforcing conservando los contextos de seguridad de los archivos de zona.

sudo firewall-cmd --add-service=dns --permanent
sudo firewall-cmd --reload
getenforce

[CAPTURA 2: Reglas de firewalld y estado Enforcing de SELinux]

## 04 Pruebas de Aceptación y Troubleshooting

### Validación de resolución desde el cliente
Desde el equipo cliente o hospedadora se comprobó la resolución directa de hensumi.lab y de sus registros A apuntando al servidor DNS 192.168.1.8 mediante nslookup y dig.

nslookup web.hensumi.lab 192.168.1.8
dig @192.168.1.8 hensumi.lab

[CAPTURA 3: Salida de nslookup o dig resolviendo hacia 192.168.1.8 desde el cliente]

### Incidente y solución: Prioridad de IPv6 (fe80::1) en Windows
Al realizar consultas desde Windows, el direccionamiento IPv6 (fe80::1) podía desviar o interferir en las pruebas locales hacia la máquina virtual. Apuntando explícitamente hacia 192.168.1.8 y desactivando temporalmente IPv6 en el adaptador de red de Windows, las consultas se cursaron limpiamente por IPv4.