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

## 10. Conclusión

Apache y PHP proporcionarán el servicio necesario para alojar y ejecutar la página web de la empresa.

La configuración propuesta permitirá disponer de un servidor web organizado, seguro y preparado para integrarse con el servidor MySQL.