# Práctica de servicios de red: FTP, SFTP, SSH, HTTP/HTTPS, DNS, DHCP, SMTP, IMAP y NTP

Práctica de FP DAM en la que se configuran y comprueban los principales servicios y protocolos de red. El enunciado está pensado para Windows (XAMPP, CMD), pero **todo se ha realizado en Debian GNU/Linux**, usando las herramientas equivalentes de Linux.

- **Autor:** Elmer Menjivar 
- **Sistema operativo:** Debian GNU/Linux
- **Fecha:** diciembre de 2026

## Índice

1. [FTP: transferencia de archivos](#1-ftp--transferencia-de-archivos)
2. [SFTP: transferencia segura de archivos](#2-sftp--transferencia-segura-de-archivos)
3. [SSH: acceso remoto](#3-ssh--acceso-remoto)
4. [HTTP: servidor web](#4-http--servidor-web)
5. [HTTPS: navegación segura](#5-https--navegación-segura)
6. [DNS: resolución de nombres](#6-dns--resolución-de-nombres)
7. [DHCP: asignación automática de direcciones IP](#7-dhcp--asignación-automática-de-direcciones-ip)
8. [SMTP: envío de correo electrónico](#8-smtp--envío-de-correo-electrónico)
9. [IMAP: recepción y sincronización de correo](#9-imap--recepción-y-sincronización-de-correo)
10. [NTP: sincronización horaria](#10-ntp--sincronización-horaria)
11. [Equivalencias Windows y Linux](#equivalencias-windows-y-linux)
12. [Estructura del repositorio](#estructura-del-repositorio)

---

## 1. FTP – Transferencia de archivos

**Herramientas:** FileZilla Server y FileZilla Client.
**Capturas:** [`1_ftp_capturas`](./1_ftp_capturas)

### Qué se ha hecho

1. Instalación de FileZilla Server (paquete `.deb`) y FileZilla Client. Para resolver la dependencia `libgtk2.0-0` se instaló `libgtk2.0-0t64`, que es su nombre en Debian reciente.
2. Creación del usuario `alumno` desde la administración del servidor, con contraseña.
3. Creación de la carpeta `FTP` y configuración como directorio compartido (punto de montaje `/` → ruta nativa de la carpeta `FTP`).
4. Asignación de permisos de lectura, escritura y creación de directorios.
5. Conexión desde FileZilla Client con `localhost`, usuario `alumno` y puerto `21`.
6. Subida de un archivo de prueba, descarga y comprobación de su contenido.
7. Creación de una carpeta nueva desde el cliente.

### Comandos útiles

```bash
sudo mkdir -p /srv/ftp/FTP
sudo chmod 777 /srv/ftp/FTP        # solo para la práctica
sudo systemctl status filezilla-server
echo "Hola FTP" > ~/prueba.txt
diff ~/prueba.txt ~/descargas_ftp/prueba.txt && echo "Son idénticos"
```

### Problemas encontrados

- **Dependencia `libgtk2.0-0`:** el paquete se llama `libgtk2.0-0t64` en Debian 13.
- **`550 Permission denied` al subir:** se debía a los permisos del sistema sobre la carpeta (el servicio corre con su propio usuario, que no podía entrar en `/home`) y al modo de acceso del punto de montaje en FileZilla Server. Se solucionó moviendo la carpeta a `/srv/ftp/FTP` y poniendo el acceso en lectura y escritura.

### Conclusión

El **servidor** es el programa que ofrece los archivos y gestiona usuarios y permisos. El **cliente** es la herramienta con la que el usuario se conecta y transfiere archivos. En esta práctica ambos están en la misma máquina, por eso se usa `localhost`.

---

## 2. SFTP – Transferencia segura de archivos

**Herramientas:** OpenSSH Server y FileZilla Client.
**Capturas:** [`2_sftp_capturas`](./2_sftp_capturas)

### Qué se ha hecho

1. Comprobación de si OpenSSH Server está instalado e instalación en caso necesario.
2. Inicio y habilitación del servicio SSH.
3. En FileZilla Client, creación de un sitio en el Gestor de sitios con protocolo **SFTP - SSH File Transfer Protocol**, servidor `localhost` y puerto `22`.
4. Conexión con el usuario y la contraseña del propio equipo, aceptando la clave de host la primera vez.
5. Subida de un archivo, descarga y comprobación.

### Comandos útiles

```bash
dpkg -l | grep openssh-server
sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh
sudo systemctl status ssh
ss -tlnp | grep :22
```

### Diferencia entre FTP y SFTP

| | FTP | SFTP |
|---|---|---|
| Puerto | 21 | 22 |
| Cifrado | No por defecto (usuario y contraseña viajan en claro) | Sí, todo va cifrado sobre SSH |
| Autenticación | Usuarios propios del servidor FTP | Cuentas del sistema (o claves SSH) |
| Base | Protocolo propio | Subsistema de SSH |

---

## 3. SSH – Acceso remoto

**Herramienta:** OpenSSH.
**Capturas:** [`3_ssh_capturas`](./3_ssh_capturas)

### Qué se ha hecho

1. Comprobación de que el servidor SSH está instalado y activo.
2. Conexión a la propia máquina con `ssh tu_usuario@localhost` e introducción de la contraseña.
3. Ejecución de comandos a través de la sesión SSH.
4. Comprobación de que los comandos se ejecutan correctamente de forma remota.

### Comandos usados (equivalentes en Linux)

| Comando de Windows | Comando en Linux | Función |
|---|---|---|
| `whoami` | `whoami` | Muestra el usuario |
| `hostname` | `hostname` | Muestra el nombre del equipo |
| `ipconfig` | `ip a` | Muestra la configuración de red |
| `mkdir prueba_ssh` | `mkdir prueba_ssh` | Crea una carpeta |
| `dir` | `ls -l` | Muestra archivos y carpetas |

```bash
ssh tu_usuario@localhost
whoami
hostname
ip a
mkdir prueba_ssh
ls -l
exit
```

### Conclusión

SSH permite administrar un equipo remoto desde una terminal con todo el tráfico cifrado. Sustituye a protocolos antiguos como Telnet, que enviaban todo en texto plano.

---

## 4. HTTP – Servidor web

**Herramientas:** Apache y navegador web (en lugar de XAMPP).
**Capturas:** [`4_http_capturas`](./4_http_capturas)

XAMPP es un paquete que incluye Apache para Windows. En Debian se usa directamente **Apache2** desde los repositorios, que ofrece el mismo servicio.

### Qué se ha hecho

1. Instalación e inicio de Apache2.
2. Acceso a `http://localhost` y comprobación de la página de bienvenida de Apache.
3. Acceso a la carpeta raíz del servidor web (equivalente a `htdocs` de XAMPP).
4. Creación de un archivo `index.html` con un título y el nombre del autor.
5. Acceso a `http://localhost/index.html`.
6. Modificación del archivo y comprobación de que los cambios aparecen al recargar el navegador.

### Comandos útiles

```bash
sudo apt install apache2
sudo systemctl start apache2
sudo systemctl status apache2
ls /var/www/html
sudo nano /var/www/html/index.html
```

### Conclusión

HTTP es el protocolo con el que el navegador solicita páginas a un servidor web. Viaja sin cifrar por el puerto 80.

---

## 5. HTTPS – Navegación segura

**Herramientas:** Apache, OpenSSL y navegador web.
**Capturas:** [`5_https_capturas`](./5_https_capturas)

### Qué se ha hecho

1. Uso del servidor Apache de la práctica anterior.
2. Estudio de cómo habilitar HTTPS: hace falta el módulo `ssl`, un certificado con su clave privada y un VirtualHost en el puerto 443.
3. Creación de un certificado autofirmado con OpenSSL.
4. Activación del módulo `ssl` y del sitio `default-ssl`, apuntando a los ficheros del certificado.
5. Comprobación de que Apache escucha en el puerto 443.
6. Acceso a `https://localhost` y aceptación del aviso del navegador.
7. Consulta del certificado desde el navegador: nombre (CN), emisor y periodo de validez.
8. Comparación entre HTTP y HTTPS.

### Comandos útiles

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt \
  -subj "/C=ES/O=Practica DAM/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

sudo a2enmod ssl
sudo a2ensite default-ssl
# En /etc/apache2/sites-available/default-ssl.conf:
#   SSLCertificateFile    /etc/ssl/certs/apache-selfsigned.crt
#   SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
sudo apache2ctl configtest
sudo systemctl restart apache2
ss -tlnp | grep -E ':80|:443'

openssl x509 -in /etc/ssl/certs/apache-selfsigned.crt -noout -subject -issuer -dates
curl -I http://localhost
curl -Ik https://localhost
```

### Datos del certificado

- **Nombre (CN):** `localhost`
- **Emisor:** `localhost` (autofirmado: emisor y sujeto coinciden)
- **Validez:** 365 días desde la fecha de creación

### Comparación HTTP y HTTPS

| | HTTP | HTTPS |
|---|---|---|
| Puerto | 80 | 443 |
| Cifrado | No | Sí, con TLS |
| Certificado | No usa | Sí (aquí autofirmado) |
| Aviso del navegador | "No seguro" | Aviso por certificado no fiable (con una CA real, aparecería el candado) |
| Riesgo | El tráfico se puede leer o modificar en la red | El tráfico va cifrado y se verifica la identidad del servidor |

---

## 6. DNS – Resolución de nombres

**Herramientas:** `nslookup` y `resolvectl` (systemd-resolved).
**Capturas:** [`6_dns_capturas`](./6_dns_capturas)

### Qué se ha hecho

1. Consulta con `nslookup google.com` e identificación de la IP obtenida.
2. Repetición con tres dominios diferentes.
3. Identificación del servidor DNS que responde (línea `Server` de la salida).
4. Visualización de la caché DNS y vaciado de la misma.
5. Nueva consulta DNS tras vaciar la caché.

Debian no mantiene una caché DNS local por defecto, así que se instaló y habilitó `systemd-resolved` para poder ver y vaciar la caché.

### Comandos útiles

```bash
nslookup google.com
sudo apt install systemd-resolved
sudo systemctl enable --now systemd-resolved
resolvectl query google.com
resolvectl show-cache
sudo resolvectl flush-caches
resolvectl statistics
```

### Conclusión

DNS traduce nombres de dominio en direcciones IP. Las respuestas se guardan temporalmente en una caché para acelerar consultas posteriores, y al vaciarla la siguiente consulta se vuelve a resolver contra el servidor DNS.

---

## 7. DHCP – Asignación automática de direcciones IP

**Herramientas:** `ip`, `nmcli` y `journalctl`.
**Capturas:** [`7_dhcp_capturas`](./7_dhcp_capturas)

### Qué se ha hecho

1. Consulta de la configuración de red (equivalente a `ipconfig /all`).
2. Localización de la dirección IPv4, la máscara de subred y la puerta de enlace.
3. Identificación del servidor DHCP.
4. Comprobación de que la asignación es automática (`ipv4.method` en `auto`).
5. Liberación y renovación de la concesión DHCP (bajando y subiendo la conexión).
6. Nueva comprobación de la configuración y del registro de DHCP.

### Comandos útiles

```bash
ip -br a
nmcli device show INTERFAZ
ip -4 addr show INTERFAZ
ip route | grep default
nmcli connection show --active
nmcli -f ipv4.method connection show "NOMBRE_CONEXION"

nmcli connection down "NOMBRE_CONEXION"; nmcli connection up "NOMBRE_CONEXION"
sudo journalctl -u NetworkManager -b | grep -i dhcp4 | tail -10
```

### Notas

- La máscara en Linux se muestra como prefijo CIDR (por ejemplo `/24` equivale a `255.255.255.0`).
- NetworkManager no tiene `release` y `renew` separados: bajar y subir la conexión libera la IP y vuelve a pedirla al servidor DHCP.

---

## 8. SMTP – Envío de correo electrónico

**Herramienta:** Thunderbird.
**Capturas:** [`8_smtp_capturas`](./8_smtp_capturas)

### Qué se ha hecho

1. Instalación de Thunderbird.
2. Configuración de una cuenta de correo que permite clientes externos (autenticación OAuth2 o contraseña de aplicación).
3. Localización de los parámetros del servidor SMTP en *Configuración de la cuenta → Servidor de salida (SMTP)*.
4. Identificación del nombre del servidor, el puerto y el tipo de seguridad.
5. Envío de un correo a la propia dirección.
6. Comprobación en la carpeta *Enviados* y en la bandeja de entrada.

### Parámetros SMTP

| Campo | Valor |
|---|---|
| Servidor | `smtp.gmail.com` (ejemplo con Gmail) |
| Puerto | 465 (SSL/TLS) o 587 (STARTTLS) |
| Seguridad | SSL/TLS o STARTTLS |

> Completar con los valores reales de la cuenta utilizada.

### Conclusión

SMTP es el protocolo de **envío** de correo. SSL/TLS cifra la conexión desde el inicio (465), mientras que STARTTLS empieza sin cifrar y pasa a una conexión cifrada (587).

---

## 9. IMAP – Recepción y sincronización de correo

**Herramienta:** Thunderbird.
**Capturas:** [`9_imap_capturas`](./9_imap_capturas)

### Qué se ha hecho

1. Uso de la cuenta configurada en la práctica anterior.
2. Comprobación de que el acceso es por IMAP en *Configuración del servidor*.
3. Consulta de los mensajes de la bandeja de entrada.
4. Creación de la carpeta `Practica_IMAP`.
5. Movimiento de un correo a esa carpeta.
6. Marcado de un mensaje como leído.
7. Comprobación en la web del proveedor de que los cambios se han sincronizado con el servidor.

### Parámetros IMAP

| Campo | Valor |
|---|---|
| Servidor | `imap.gmail.com` (ejemplo con Gmail) |
| Puerto | 993 |
| Seguridad | SSL/TLS |

> Completar con los valores reales de la cuenta utilizada.

### Conclusión

Con IMAP los mensajes permanecen en el servidor y los clientes muestran una copia sincronizada. Los cambios (mover, marcar como leído, crear carpetas) se reflejan en todos los dispositivos. Con POP3, en cambio, los mensajes se descargan y normalmente se eliminan del servidor.

---

## 10. NTP – Sincronización horaria

**Herramientas:** `timedatectl` y `systemd-timesyncd`.
**Capturas:** [`10_ntp_capturas`](./10_ntp_capturas)

### Qué se ha hecho

1. Consulta del estado de sincronización del reloj (equivalente a `w32tm /query /status`).
2. Identificación del servidor horario utilizado.
3. Consulta de la configuración del servicio de hora (equivalente a `w32tm /query /configuration`).

### Comandos útiles

```bash
systemctl status systemd-timesyncd
timedatectl
timedatectl timesync-status
timedatectl show-timesync
cat /etc/systemd/timesyncd.conf
systemctl is-enabled systemd-timesyncd
```

### Conclusión

NTP (*Network Time Protocol*) usa el puerto UDP 123 para mantener la hora de los equipos sincronizada con servidores de referencia. Es importante para certificados TLS, registros de logs y servicios de autenticación.

---

## Equivalencias Windows y Linux

| Apartado | Windows | Linux (Debian) |
|---|---|---|
| Servidor web | XAMPP | Apache2 (`apt`) |
| Carpeta web | `htdocs` | `/var/www/html` |
| Información de red | `ipconfig /all` | `nmcli device show`, `ip a` |
| Caché DNS | `ipconfig /displaydns` | `resolvectl show-cache` |
| Vaciar caché DNS | `ipconfig /flushdns` | `sudo resolvectl flush-caches` |
| Liberar y renovar IP | `ipconfig /release` y `/renew` | `nmcli connection down` y `up` |
| Estado de hora | `w32tm /query /status` | `timedatectl timesync-status` |
| Configuración de hora | `w32tm /query /configuration` | `/etc/systemd/timesyncd.conf` |
| Servidor SSH | Característica opcional de Windows | `openssh-server` (`apt`) |

---

## Estructura del repositorio

```text
.
├── README.md
├── 1_ftp_capturas/
├── 2_sftp_capturas/
├── 3_ssh_capturas/
├── 4_http_capturas/
├── 5_https_capturas/
├── 6_dns_capturas/
├── 7_dhcp_capturas/
├── 8_smtp_capturas/
├── 9_imap_capturas/
└── 10_ntp_capturas/
```
