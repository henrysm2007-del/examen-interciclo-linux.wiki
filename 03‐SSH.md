## 01 Arquitectura y Requisitos
El acceso remoto seguro se configuró mediante OpenSSH (sshd) en el servidor srv-hensumi (192.168.1.8), administrado con la cuenta henry y accesible mediante el nombre de dominio de la zona DNS (hensumi.lab / nombre de servicio SSH). El demonio escucha en el puerto personalizado 2222 (TCP), utiliza el paquete openssh-server, mantiene su configuración principal en /etc/ssh/sshd_config y cuenta con respaldo previo en /root/backups_interciclo/sshd_config.2026-11-22_1312.

| Parámetro | Detalle técnico |
| :--- | :--- |
| Servicio y paquete | OpenSSH (sshd, openssh-server) |
| Hostname e IP del servidor | srv-hensumi — 192.168.1.8 |
| Dominio y puerto SSH | Dominio hensumi.lab — Puerto personalizado 2222 |
| Configuración y respaldo | /etc/ssh/sshd_config y /root/backups_interciclo/sshd_config.2026-11-22_1312 |

## 02 Despliegue y Configuración
Antes de modificar /etc/ssh/sshd_config, se generó la copia de seguridad en /root/backups_interciclo/sshd_config.2026-11-22_1312. Se ajustó la directiva Port 2222 en /etc/ssh/sshd_config, se comprobó la sintaxis de configuración y se reinició/habilitó el servicio sshd.

sudo sshd -t
sudo systemctl restart sshd
sudo systemctl status sshd --no-pager

<img width="1272" height="477" alt="Captura de pantalla 2026-11-22 172454" src="https://github.com/user-attachments/assets/ac9a9a9c-f943-4888-8d1a-5543381f0654" />

## 03 Aseguramiento Seguridad SELinux/Firewall
Para habilitar el acceso remoto en el puerto 2222/tcp sin deshabilitar las protecciones del sistema, se registró el puerto en SELinux mediante semanage port y se abrió 2222/tcp de forma permanente en firewalld.

sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo firewall-cmd --add-port=2222/tcp --permanent
sudo firewall-cmd --reload
getenforce

<img width="467" height="345" alt="Captura de pantalla 2026-11-22 163002" src="https://github.com/user-attachments/assets/d858aae7-631d-4e32-b65a-4b09cf51c50d" />

## 04 Pruebas de Aceptación y Troubleshooting

### Conexión remota SSH desde el cliente usando el dominio
Desde la máquina cliente o hospedadora se estableció la conexión SSH hacia el nombre de dominio en el puerto personalizado 2222, verificando el acceso con henry@srv-hensumi.

ssh -p 2222 henry@hensumi.lab

<img width="1920" height="1200" alt="Captura de pantalla 2026-11-22 172547" src="https://github.com/user-attachments/assets/cadd3e4c-0295-4dff-af8c-e88311fdc97f" />
