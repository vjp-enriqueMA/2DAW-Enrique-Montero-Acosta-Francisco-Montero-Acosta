# Instalación y configuración de la base de datos MySQL

## 1. Introducción

Este documento describe el procedimiento previsto para instalar y configurar el servidor de bases de datos de la infraestructura.

Se utilizará MySQL para almacenar la información de la página web y los datos del sistema de gestión interna de la empresa.

El servidor estará basado en Ubuntu Server 22.04 y utilizará MySQL 8.0, según el diseño inicial de la infraestructura.

## 2. Requisitos previos

Antes de comenzar la instalación se comprobará que el servidor dispone de:

- Ubuntu Server 22.04.
- Acceso a Internet.
- Un usuario con permisos de administración.
- Espacio suficiente en disco.
- Configuración de red adecuada.
- Acceso remoto mediante SSH.

También será necesario que el servidor web pueda comunicarse con el servidor de bases de datos a través de la red privada.

## 3. Instalación de MySQL

En primer lugar se actualizará la información de los paquetes:

```bash
sudo apt update
```

A continuación, se instalará MySQL Server:

```bash
sudo apt install mysql-server
```

Se habilitará el servicio para que se inicie automáticamente:

```bash
sudo systemctl enable --now mysql
```

Para comprobar que funciona correctamente:

```bash
sudo systemctl status mysql
```

También se podrá consultar la versión instalada:

```bash
mysql --version
```

## 4. Configuración inicial y seguridad

Después de la instalación se realizará una configuración inicial para mejorar la seguridad del servidor.

Se utilizará el siguiente comando:

```bash
sudo mysql_secure_installation
```

Este procedimiento permite revisar diferentes opciones de seguridad de MySQL, como la configuración de cuentas y la eliminación de elementos innecesarios.

Para acceder a la consola de administración de MySQL se utilizará:

```bash
sudo mysql
```

El acceso administrativo se reservará para los usuarios autorizados.

## 5. Creación de las bases de datos

El servidor dispondrá de dos bases de datos independientes:

- **basedatos_web:** almacenará la información necesaria para el funcionamiento de la página web.
- **basedatos_interna:** almacenará los datos utilizados por la empresa para su gestión interna.

Para crearlas se ejecutarán las siguientes instrucciones SQL:

```sql
CREATE DATABASE basedatos_web
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

CREATE DATABASE basedatos_interna
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

La separación de la información permitirá organizar los datos según su finalidad y controlar mejor los accesos.

## 6. Creación de usuarios y permisos

Para mejorar la seguridad se crearán usuarios diferentes para acceder a cada base de datos.

De esta forma, cada aplicación dispondrá únicamente de los permisos necesarios.

Se crearán los siguientes usuarios:

```sql
CREATE USER 'usuario_web'@'<IP_SERVIDOR_WEB>'
IDENTIFIED BY 'CONTRASEÑA_SEGURA';

CREATE USER 'usuario_interno'@'<IP_SERVIDOR_INTERNO>'
IDENTIFIED BY 'CONTRASEÑA_SEGURA';
```

Los valores entre los símbolos `<` y `>` deberán sustituirse por las direcciones IP autorizadas en la infraestructura.

Se concederán permisos sobre cada base de datos:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON basedatos_web.*
TO 'usuario_web'@'<IP_SERVIDOR_WEB>';

GRANT SELECT, INSERT, UPDATE, DELETE
ON basedatos_interna.*
TO 'usuario_interno'@'<IP_SERVIDOR_INTERNO>';
```

Los usuarios tendrán permisos únicamente sobre la base de datos que necesiten utilizar.

Las contraseñas definitivas serán seguras y no se almacenarán en el repositorio de GitHub.

## 7. Configuración de las conexiones de red

El servidor de bases de datos deberá permitir las conexiones necesarias desde los equipos autorizados de la red privada.

Para ello se revisará el archivo de configuración de MySQL:

```text
/etc/mysql/mysql.conf.d/mysqld.cnf
```

Se comprobará el parámetro `bind-address`:

```ini
bind-address = <IP_PRIVADA_SERVIDOR_BD>
```

Se sustituirá el valor por la dirección IP privada del servidor de bases de datos.

Después de modificar la configuración se reiniciará el servicio:

```bash
sudo systemctl restart mysql
```

El acceso al puerto 3306 se limitará mediante el firewall a los equipos autorizados. La configuración de estas reglas se describe en el documento de [SSH y firewall](ssh-firewall.md).

No se permitirá el acceso directo al servidor MySQL desde Internet.

## 8. Comprobación del funcionamiento

Para comprobar que las bases de datos se han creado correctamente se accederá a MySQL:

```bash
sudo mysql
```

Se ejecutará:

```sql
SHOW DATABASES;
```

Para comprobar los permisos de los usuarios se podrán consultar sus privilegios:

```sql
SHOW GRANTS FOR 'usuario_web'@'<IP_SERVIDOR_WEB>';

SHOW GRANTS FOR 'usuario_interno'@'<IP_SERVIDOR_INTERNO>';
```

También se podrá realizar una prueba de conexión desde el servidor autorizado:

```bash
mysql -h <IP_PRIVADA_SERVIDOR_BD> -u usuario_web -p basedatos_web
```

Se sustituirán las direcciones de ejemplo por las direcciones reales de la infraestructura.

## 9. Seguridad y mantenimiento

Para proteger la información almacenada se tendrán en cuenta las siguientes medidas:

- Utilizar contraseñas seguras.
- Crear usuarios independientes para cada aplicación.
- Conceder únicamente los permisos necesarios.
- Restringir las conexiones mediante la red privada y el firewall.
- No permitir conexiones desde equipos no autorizados.
- Mantener MySQL actualizado.
- Realizar copias de seguridad periódicas.
- Revisar los registros y el funcionamiento del servicio.

Las copias de seguridad de las bases de datos se realizarán mediante `mysqldump` y se almacenarán utilizando `rsync`, según lo descrito en el documento [Copias de seguridad](backups.md).

## 10. Conclusión

La instalación de MySQL permitirá almacenar y gestionar de forma organizada la información de la empresa.

La separación entre la base de datos web y la base de datos interna, junto con la creación de usuarios y permisos específicos, ayudará a proteger los datos y controlar los accesos al servidor.