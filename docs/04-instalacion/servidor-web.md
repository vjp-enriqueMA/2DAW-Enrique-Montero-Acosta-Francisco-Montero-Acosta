# Servidor web Apache y PHP

## 1. Introducción

Este documento describe el procedimiento previsto para instalar y configurar el servidor web de la infraestructura.

El servidor utilizará Apache para recibir y atender las peticiones web y PHP para ejecutar la aplicación.

La infraestructura estará basada en Ubuntu Server 22.04.

## 2. Requisitos previos

Antes de comenzar la instalación se comprobará que el servidor dispone de:

- Ubuntu Server 22.04.
- Acceso a Internet.
- Un usuario con permisos de administración.
- Acceso mediante SSH.
- Espacio suficiente en disco.

También será necesario disponer de la configuración de red y del firewall.

## 3. Instalación de Apache

En primer lugar se actualizará la información de los paquetes del sistema:

```bash
sudo apt update
```

A continuación, se instalará Apache:

```bash
sudo apt install apache2
```

Se habilitará el servicio para que se inicie automáticamente:

```bash
sudo systemctl enable --now apache2
```

Para comprobar su funcionamiento:

```bash
sudo systemctl status apache2
```

También se podrá comprobar la configuración del servidor:

```bash
sudo apache2ctl configtest
```

## 4. Instalación de PHP

PHP permitirá ejecutar el código de la aplicación web.

Para instalar PHP y el módulo de conexión con MySQL se utilizará:

```bash
sudo apt install php libapache2-mod-php php-mysql
```

Para comprobar la versión instalada:

```bash
php -v
```

Una vez instalado, Apache podrá interpretar los archivos PHP.

## 5. Configuración del sitio web

Los archivos de la página web se almacenarán inicialmente en:

```text
/var/www/empresa
```

Se utilizará una carpeta denominada `public` para almacenar los archivos públicos de la aplicación.

```bash
sudo mkdir -p /var/www/empresa/public
```

Se configurarán permisos adecuados para que Apache pueda acceder a los archivos sin conceder permisos innecesarios.

Se evitará utilizar permisos excesivos como `777`.

## 6. Configuración del VirtualHost

Apache permite alojar diferentes sitios web mediante configuraciones VirtualHost.

Se creará un archivo de configuración:

```text
/etc/apache2/sites-available/empresa.conf
```

El contenido será el siguiente:

```apache
<VirtualHost *:80>
    ServerName www.empresa.local
    DocumentRoot /var/www/empresa/public

    <Directory /var/www/empresa/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/empresa-error.log
    CustomLog ${APACHE_LOG_DIR}/empresa-access.log combined
</VirtualHost>
```

El nombre de dominio utilizado es un ejemplo y deberá sustituirse por el dominio definitivo.

Para habilitar el sitio:

```bash
sudo a2ensite empresa.conf
```

Después se comprobará que la configuración es correcta:

```bash
sudo apache2ctl configtest
```

Si no aparecen errores, se recargará Apache:

```bash
sudo systemctl reload apache2
```

## 7. Comprobación del funcionamiento

Para comprobar que Apache responde correctamente se utilizará:

```bash
curl -I http://localhost
```

También se podrá crear un archivo PHP temporal para comprobar que el intérprete funciona:

```php
<?php
echo "PHP funcionando correctamente";
```

Una vez realizada la comprobación, se eliminará el archivo temporal.

## 8. Seguridad del servidor web

Para proteger el servidor se tendrán en cuenta las siguientes medidas:

- Mantener Apache y PHP actualizados.
- Evitar conceder permisos innecesarios.
- No mostrar listados de directorios.
- Proteger los archivos de configuración.
- Utilizar HTTPS para proteger las comunicaciones.
- Mantener abiertos únicamente los puertos necesarios.

Para configurar HTTPS se contempla utilizar Certbot, que permitirá gestionar los certificados SSL/TLS.

La configuración de SSH y UFW se encuentra en el documento correspondiente.

## 9. Registros del servidor

Apache almacena registros que permiten analizar el funcionamiento del servidor y detectar errores.

Los principales archivos son:

- `/var/log/apache2/access.log`: registra las peticiones recibidas.
- `/var/log/apache2/error.log`: registra los errores del servidor.

Para consultar los últimos errores:

```bash
sudo tail -n 50 /var/log/apache2/error.log
```

## 10. Instalación y configuración de HAProxy

HAProxy se incorporará como balanceador de carga delante del servidor Apache.

Se instalará en un servidor independiente basado en Ubuntu Server 22.04.

### 10.1. Instalación

En primer lugar se actualizará la información de los paquetes:

```bash
sudo apt update
```

A continuación, se instalará HAProxy:

```bash
sudo apt install haproxy
```

Se habilitará el servicio para que se inicie automáticamente:

```bash
sudo systemctl enable --now haproxy
```

Para comprobar su funcionamiento:

```bash
sudo systemctl status haproxy
```

### 10.2. Configuración del balanceador

El archivo principal de configuración de HAProxy será:

```text
/etc/haproxy/haproxy.cfg
```

Se editará este archivo para configurar el frontend y el backend del balanceador.

Se utilizará la siguiente configuración como ejemplo, añadiendo las secciones al archivo sin duplicar otras que ya existan:

```haproxy
frontend web_frontend
    bind *:80
    mode http
    default_backend apache_servers

backend apache_servers
    mode http
    balance roundrobin
    server apache1 <IP_PRIVADA_APACHE>:80 check
```

Se sustituirá `<IP_PRIVADA_APACHE>` por la dirección IP privada del servidor Apache.

El frontend recibirá las peticiones HTTP a través del puerto 80 y las enviará al backend correspondiente.

El backend utilizará Round Robin para distribuir las peticiones entre los servidores configurados.

El parámetro `check` permitirá comprobar la disponibilidad del servidor Apache.

La configuración inicial contempla una instancia Apache. Para repartir realmente la carga entre varios servidores será necesario incorporar más instancias al backend.

### 10.3. Comprobación de la configuración

Antes de reiniciar el servicio se comprobará que la configuración no contiene errores:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Si la comprobación es correcta, se reiniciará HAProxy:

```bash
sudo systemctl restart haproxy
```

Para comprobar que el servicio está funcionando:

```bash
sudo systemctl status haproxy
```

También se podrá comprobar que responde a las peticiones HTTP:

```bash
curl -I http://localhost
```

### 10.4. Seguridad y comunicación

El servidor HAProxy será el punto de entrada de las peticiones web.

Se permitirá el tráfico HTTP desde los usuarios hacia HAProxy y se controlarán las conexiones entre el balanceador y el servidor Apache mediante la red privada.

Se deberán mantener protegidos los accesos administrativos y limitar los puertos abiertos a los necesarios.

## 11. Conclusión

Apache y PHP proporcionarán el servicio necesario para alojar y ejecutar la página web de la empresa.

La configuración propuesta permitirá disponer de un servidor web organizado, seguro y preparado para integrarse con el servidor MySQL.