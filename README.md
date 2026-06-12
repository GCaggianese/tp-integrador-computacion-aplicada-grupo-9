# Trabajo Práctico Integrador - Computación Aplicada

## Datos

**Universidad:** Universidad de Palermo
**Materia:** Computación Aplicada
**Grupo:** 9

## Integrante

* Germán Caggianese - Legajo 0161550

## Descripción

Este repositorio contiene la entrega del Trabajo Práctico Integrador de Computación Aplicada.

Configuramos una máquina virtual GNU/Linux Debian con la imagen proporcionada, red, servicios, almacenamiento, backups y empaquetado final siguiendo la consigna.
La configuración fue realizada sobre Debian GNU/Linux 12 (bookworm), con hostname `TPServer`, acceso SSH mediante clave pública/privada, servidor Apache con PHP, base de datos MariaDB y montado de almacenamiento adicional en los directorios pedidos.

## Configuración del sistema

Primero se realizó el blanqueo de la contraseña de `root` desde GRUB, iniciando el sistema en modo de recuperación y modificando la contraseña inicial. Luego, la contraseña de `root` fue configurada como `palermo`, según lo solicitado en la consigna.

La máquina fue actualizada a Debian GNU/Linux 12.

Verificación:

```bash
cat /etc/os-release
```

Resultado:

```text
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"
NAME="Debian GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

El hostname fue configurado como:

```text
TPServer
```

Verificación:

```bash
hostname
```

Resultado:

```text
TPServer
```

## Configuración de red

Se configuró la interfaz de red con IP estática en el mismo rango de red que la máquina física.

Configuración:

```text
ADDRESS=192.168.1.50
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
```

Verificaciones:

```bash
ip a
ip route
ping -c3 192.168.1.1
ping -c3 deb.debian.org
```

La máquina quedó accesible en la red mediante la IP:

```text
192.168.1.50
```

## Servicio SSH

Se instaló y habilitó el servicio SSH.

```bash
apt install openssh-server
systemctl enable --now ssh
```

El acceso al usuario `root` fue configurado mediante clave pública/privada.

La clave pública fue instalada en:

```text
/root/.ssh/authorized_keys
```

Configuración adicional de SSH en `/etc/ssh/sshd_config.d/tp-root-key.conf`:

```text
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

## Almacenamiento

Se agregó un disco adicional de 10 GB a la VM.

Se le crearon dos particiones tipo Linux (`83`):

```text
/dev/sdc1    3G    /www_dir
/dev/sdc2    6G    /backup_dir
```

Ambas formateadas como `ext4`.

```bash
mkfs.ext4 /dev/sdc1
mkfs.ext4 /dev/sdc2
```

Puntos de montaje:

```bash
mkdir -p /www_dir /backup_dir
```

Configuración del montaje automático en `/etc/fstab` usando UUID.

```bash
df -hT /www_dir /backup_dir
fdisk -l /dev/sdc
```

Además fue creado el archivo pedido en `/opt` con el contenido de `/proc/partitions`:

```bash
cat /proc/partitions > /opt/particion
```

## Servidor web Apache con PHP

Se instaló Apache con soporte PHP:

```bash
apt install apache2 php libapache2-mod-php php-mysql
```

Luego fueron copiados los archivos del material adicional:

```bash
cp ~/Material_Adicional_TPVMCA/index.php /www_dir/
cp ~/Material_Adicional_TPVMCA/logo.png /www_dir/
```

Permisos:

```bash
chown -R www-data:www-data /www_dir
chmod 755 /www_dir
chmod 644 /www_dir/index.php /www_dir/logo.png
```

Setup de Apache para usar `/www_dir` como `DocumentRoot`.

```text
/etc/apache2/sites-available/000-default.conf
```

```apache
DocumentRoot /www_dir
```

Agregamos autorización para el directorio `/www_dir` en la configuración de Apache:

```apache
<Directory /www_dir/>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

Verificamos:

```bash
apache2ctl configtest
systemctl enable --now apache2
systemctl restart apache2
curl http://localhost/
curl -I http://localhost/logo.png
```

Desde otra máquina en la red:

```bash
curl http://192.168.1.50/
curl -I http://192.168.1.50/logo.png
```

El sitio respondió bien con código HTTP `200 OK`.

## MariaDB

Se instaló y habilitó MariaDB:

```bash
apt install mariadb-server
systemctl enable --now mariadb
```

Se cargó la DB desde el archivo `db.sql`:

```bash
mariadb < ~/Material_Adicional_TPVMCA/db.sql
```

Verificamos:

```bash
mariadb -e "SHOW DATABASES;"
mariadb -e "SELECT table_schema, table_name FROM information_schema.tables WHERE table_schema NOT IN ('information_schema','mysql','performance_schema','sys');"
```

El sitio PHP funciona, mostrando los datos de alumnos cargados en la DB.

## Backups

Script de backups en:

```text
/opt/scripts/backup_full.sh
```

Acepta origen y destino como argumentos:

```bash
/opt/scripts/backup_full.sh ORIGEN DESTINO
```

También incluye opción de ayuda:

```bash
/opt/scripts/backup_full.sh -help
```

Ejemplos:

```bash
/opt/scripts/backup_full.sh /var/log /backup_dir
/opt/scripts/backup_full.sh /www_dir /backup_dir
```

Nos genera archivos `.tar.gz` con fecha en formato ANSI `YYYYMMDD`.

Ejemplos:

```text
log_bkp_20260612.tar.gz
www_dir_bkp_20260612.tar.gz
```

Nota: la consigna dice `/var/logs`, pero en Debian el directorio estándar de logs del sistema es `/var/log`. Por lo que se utilizó `/var/log` como origen del backup de logs en su lugar.

## Tareas programadas

Se configuraron las tareas automáticas mediante `cron`.

Verificación:

```bash
crontab -l
```

Entradas agregadas:

```cron
0 0 * * * /opt/scripts/backup_full.sh /var/log /backup_dir
0 23 * * 1,3,5 /opt/scripts/backup_full.sh /www_dir /backup_dir
```

La primera ejecuta diariamente el backup de `/var/log` a las 00:00.

La segunda se ejecuta los lunes, miércoles y viernes a las 23:00 haciendo backup de `/www_dir`.

## Archivos entregados

```bash
tar -czf root.tar.gz -C / root
tar -czf etc.tar.gz -C / etc
tar -czf opt.tar.gz -C / opt
tar -czf www_dir.tar.gz -C / www_dir
tar -czf backup_dir.tar.gz -C / backup_dir
```

También se comprimió `/var` y se dividió en partes:

```bash
tar -czf var.tar.gz -C / var
split -b 90M var.tar.gz var.tar.gz.part-
```
