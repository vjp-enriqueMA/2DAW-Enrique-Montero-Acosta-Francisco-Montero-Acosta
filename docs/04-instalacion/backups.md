# Copias de seguridad

## 1. Introducción

Las copias de seguridad permiten proteger la información de la empresa frente a posibles fallos, pérdidas de datos o problemas en los servidores.

Para este proyecto se establecerá una estrategia de copias de seguridad automáticas utilizando mysqldump y rsync.

## 2. Herramientas utilizadas

Se utilizarán las siguientes herramientas:

- **mysqldump:** permite realizar copias de seguridad de las bases de datos MySQL o MariaDB.
- **rsync:** permite copiar y sincronizar archivos entre servidores.
- **Cron:** permitirá programar la ejecución automática de las copias de seguridad.
- **SSH:** permitirá transferir las copias de forma segura entre servidores.

## 3. Preparación del almacenamiento

Las copias de seguridad se almacenarán inicialmente en el directorio `/var/backups/mysql` del servidor de bases de datos.

Para crear el directorio se utilizará:

```bash
sudo mkdir -p /var/backups/mysql
```

También se establecerán permisos adecuados para proteger los archivos:

```bash
sudo chmod 700 /var/backups/mysql
```

El script de copias de seguridad se ejecutará en el servidor de bases de datos. De esta forma, la conexión con MySQL se realizará localmente. Una vez generadas las copias, se transferirán mediante rsync y SSH a un servidor independiente destinado a su almacenamiento.

## 4. Copias de seguridad de las bases de datos

Se realizarán copias independientes de las dos bases de datos de la empresa:

- Base de datos web.
- Base de datos de gestión interna.

Para realizar estas copias se utilizará mysqldump.

### 4.1. Creación del usuario y permisos para las copias

Para realizar las copias de seguridad se creará un usuario específico en MySQL denominado `usuario_backup`.

Como las copias se ejecutarán desde el propio servidor de bases de datos, el usuario permitirá conexiones locales.

Se accederá a MySQL:

```bash
sudo mysql
```

Se creará el usuario:

```sql
CREATE USER 'usuario_backup'@'localhost'
IDENTIFIED BY 'CONTRASEÑA_SEGURA';
```

Se concederán los permisos necesarios para realizar las copias de las dos bases de datos:

```sql
GRANT SELECT, SHOW VIEW, TRIGGER, LOCK TABLES
ON basedatos_web.*
TO 'usuario_backup'@'localhost';

GRANT SELECT, SHOW VIEW, TRIGGER, LOCK TABLES
ON basedatos_interna.*
TO 'usuario_backup'@'localhost';
```

Estos permisos permitirán consultar las tablas, las vistas y los disparadores, además de bloquear las tablas durante la realización de las copias.

Para comprobar los permisos concedidos:

```sql
SHOW GRANTS FOR 'usuario_backup'@'localhost';
```

El usuario tendrá únicamente los permisos necesarios sobre las dos bases de datos, sin disponer de privilegios administrativos.

### 4.2. Configuración de las credenciales

Para evitar introducir la contraseña manualmente en cada ejecución, se utilizará un archivo de configuración protegido.

Se creará el archivo `/root/.my.cnf` con el siguiente contenido:

```ini
[mysqldump]
user=usuario_backup
password=CONTRASEÑA_SEGURA
host=localhost
```

Se establecerán permisos para que solamente el usuario administrador pueda acceder al archivo:

```bash
sudo chown root:root /root/.my.cnf
sudo chmod 600 /root/.my.cnf
```

El archivo contendrá las credenciales de un usuario de MySQL dedicado a realizar las copias de seguridad.

### 4.3. Copia de la base de datos web

Se utilizará el siguiente comando:

```bash
FECHA=$(date +%F)

mysqldump --defaults-extra-file=/root/.my.cnf --no-tablespaces --databases basedatos_web > "/var/backups/mysql/copia_web_${FECHA}.sql"
```

### 4.4. Copia de la base de datos de gestión interna

Se utilizará el siguiente comando:

```bash
mysqldump --defaults-extra-file=/root/.my.cnf --no-tablespaces --databases basedatos_interna > "/var/backups/mysql/copia_interna_${FECHA}.sql"
```

El parámetro `--defaults-extra-file` permite utilizar el archivo de configuración donde se encuentran las credenciales.

La opción `--databases` permite incluir la información necesaria para identificar la base de datos durante su posterior restauración.

La opción `--no-tablespaces` evita incluir instrucciones para crear espacios de tablas en la copia. De esta forma, no es necesario conceder el privilegio global `PROCESS` al usuario de copias de seguridad.

Se mantiene el permiso `LOCK TABLES`, necesario porque los comandos no utilizan la opción `--single-transaction`.

De esta manera, se evita introducir la contraseña directamente en los comandos o en las tareas programadas.

## 5. Almacenamiento de las copias con rsync

Una vez generadas las copias de las bases de datos, se utilizará rsync para transferir los archivos a un servidor destinado al almacenamiento de las copias de seguridad.

Primero se creará el directorio de destino en el servidor remoto:

```bash
ssh usuario@servidor-copias 'mkdir -p /ruta/copias'
```

A continuación, se utilizará el siguiente comando:

```bash
rsync -av -e ssh /var/backups/mysql/ usuario@servidor-copias:/ruta/copias/
```

En este comando:

- `-a`: mantiene los atributos de los archivos y copia los directorios de forma recursiva.
- `-v`: muestra información durante la transferencia.
- `-e ssh`: utiliza SSH para realizar la conexión segura.
- La primera ruta indica dónde están almacenadas las copias.
- La segunda ruta indica el destino donde se guardarán.

Para que la transferencia pueda realizarse automáticamente, se configurará previamente la autenticación SSH mediante claves, evitando tener que introducir una contraseña en cada ejecución.

## 6. Automatización de las copias de seguridad

Para evitar realizar las copias manualmente, se utilizará Cron, que permite programar tareas en Linux.

Se propone realizar una copia de seguridad diaria a las 2:00 de la madrugada.

### 6.1. Crear el script de copias de seguridad

Se creará el archivo `/usr/local/bin/backup-lamp.sh`, que contendrá los comandos necesarios para realizar las copias y transferirlas al servidor remoto.

Contenido del script:

```bash
#!/bin/bash

set -e

umask 077

FECHA=$(date +%F)
DESTINO_LOCAL="/var/backups/mysql"
SERVIDOR_COPIAS="usuario@servidor-copias"
RUTA_REMOTA="/ruta/copias"

# Crear el directorio local
mkdir -p "$DESTINO_LOCAL"

# Copia de la base de datos web
mysqldump --defaults-extra-file=/root/.my.cnf --no-tablespaces --databases basedatos_web > "$DESTINO_LOCAL/copia_web_${FECHA}.sql"

# Copia de la base de datos interna
mysqldump --defaults-extra-file=/root/.my.cnf --no-tablespaces --databases basedatos_interna > "$DESTINO_LOCAL/copia_interna_${FECHA}.sql"

# Crear el directorio remoto
ssh "$SERVIDOR_COPIAS" "mkdir -p '$RUTA_REMOTA'"

# Transferir las copias al servidor remoto
rsync -av -e ssh "$DESTINO_LOCAL/" "${SERVIDOR_COPIAS}:${RUTA_REMOTA}/"

# Eliminar copias locales con más de 7 días
find "$DESTINO_LOCAL" -type f -name "*.sql" -mmin +10080 -delete

# Eliminar copias remotas con más de 7 días
ssh "$SERVIDOR_COPIAS" "find '$RUTA_REMOTA' -type f -name '*.sql' -mmin +10080 -delete"
```

El parámetro `set -e` permite detener el script cuando se produce un error en alguno de sus comandos.

El comando `umask 077` establece permisos restrictivos para los archivos que se generen durante la ejecución del script.

Para permitir su ejecución, se establecerán los permisos correspondientes:

```bash
sudo chmod 700 /usr/local/bin/backup-lamp.sh
```

El script se ejecutará con permisos de administrador, por lo que podrá utilizar el archivo de credenciales protegido de MySQL.

También será necesario configurar las claves SSH para el usuario administrador que ejecutará la tarea automática.

### 6.2. Programar la tarea con Cron

Para configurar la tarea programada se utilizará:

```bash
sudo crontab -e
```

Se añadirá la siguiente línea:

```bash
0 2 * * * /usr/local/bin/backup-lamp.sh
```

Esta configuración permitirá ejecutar el script todos los días a las 2:00 de la madrugada.

## 7. Rotación de copias de seguridad

La rotación permite eliminar las copias antiguas y evitar que el espacio de almacenamiento se llene.

Como propuesta inicial, se conservarán las copias de los últimos 7 días.

Antes de eliminar archivos se podrá comprobar cuáles tienen más de 7 días de antigüedad.

Para consultar las copias locales:

```bash
find /var/backups/mysql -type f -name "*.sql" -mmin +10080 -print
```

Para consultar las copias del servidor remoto:

```bash
ssh usuario@servidor-copias 'find /ruta/copias -type f -name "*.sql" -mmin +10080 -print'
```

Una vez comprobado que los archivos pueden eliminarse, se utilizará el parámetro `-delete` para realizar la limpieza.

Esta tarea también estará incluida en el script de copias de seguridad para automatizar la rotación.

El parámetro `-mmin +10080` permite localizar archivos con una antigüedad superior a 10.080 minutos, que equivalen a siete días.

El periodo de conservación definitivo deberá acordarse con la empresa según sus necesidades.

## 8. Comprobaciones de las copias

Para comprobar que las copias de seguridad se realizan correctamente se tendrán en cuenta las siguientes tareas:

- Verificar que se han generado los archivos SQL.
- Comprobar que los archivos se han transferido correctamente mediante rsync.
- Revisar que las copias tienen un tamaño adecuado.
- Comprobar que se eliminan las copias antiguas según la política de rotación.
- Realizar pruebas periódicas de restauración para comprobar que los datos se pueden recuperar.

## 9. Mantenimiento

Se revisará periódicamente el funcionamiento del sistema de copias de seguridad.

También se comprobará el espacio disponible en los servidores de almacenamiento y se revisarán posibles errores durante las transferencias.

Además, se realizarán pruebas de restauración para verificar que las copias permiten recuperar correctamente la información.

## 10. Conclusión

La combinación de mysqldump, rsync, SSH y Cron permitirá realizar copias de seguridad automáticas de las bases de datos y almacenarlas en otro servidor.

La política de rotación ayudará a gestionar el espacio disponible y a conservar las copias necesarias para recuperar la información en caso de problemas.

## 11. Referencias

- [Documentación oficial de MySQL: mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)
- [Documentación oficial de MySQL: archivos de configuración](https://dev.mysql.com/doc/refman/8.0/en/option-files.html)
- [Documentación oficial de rsync](https://rsync.samba.org/documentation.html)
- [Documentación de Cron](https://man7.org/linux/man-pages/man5/crontab.5.html)