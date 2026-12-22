# Plan de recuperación ante desastres

## 1. Introducción

Este documento describe el procedimiento que se seguirá para recuperar la infraestructura de la empresa ante posibles fallos, pérdidas de información o interrupciones de los servicios.

El objetivo es reducir el tiempo de inactividad y recuperar los datos utilizando las copias de seguridad disponibles.

La infraestructura cuenta con un balanceador HAProxy, un servidor web Apache y PHP, un servidor de bases de datos MySQL y un sistema de monitorización mediante Netdata.

## 2. Posibles situaciones de desastre

Se contemplan las siguientes situaciones:

- **Fallo del servidor web:** Apache o PHP dejan de funcionar y la página web no está disponible.
- **Fallo del balanceador HAProxy:** deja de recibir las peticiones web o no consigue enviarlas al servidor Apache.
- **Fallo del servidor de bases de datos:** MySQL deja de funcionar o no permite acceder a la información.
- **Pérdida o corrupción de datos:** se producen errores que afectan a la información almacenada.
- **Fallo del servidor:** el sistema operativo o el hardware dejan de funcionar correctamente.
- **Problemas de seguridad:** se detecta un acceso no autorizado o una posible manipulación de los datos.

## 3. Recursos disponibles para la recuperación

Para recuperar la infraestructura se utilizarán los siguientes recursos:

- Copias de seguridad de las bases de datos realizadas mediante `mysqldump`.
- Almacenamiento local en `/var/backups/mysql`.
- Copias remotas transferidas mediante `rsync` y SSH.
- Repositorio GitHub con la documentación y los archivos del proyecto.
- Documentación de instalación de Apache, PHP, MySQL y HAProxy.
- Netdata para consultar el estado de los servidores.

Se propone realizar las copias de seguridad diariamente a las 2:00 y conservar inicialmente las copias de los últimos 7 días. El periodo definitivo deberá validarse según las necesidades de la empresa.

## 4. Procedimiento inicial ante una incidencia

Cuando se detecte un problema, se realizarán las siguientes acciones:

1. Identificar qué servicio o servidor está afectado.
2. Comprobar el estado de los servicios implicados.
3. Consultar los registros para localizar el posible origen del problema.
4. Evitar realizar cambios que puedan provocar una mayor pérdida de información.
5. Determinar qué elementos necesitan ser recuperados.
6. Seleccionar una copia de seguridad válida cuando sea necesario restaurar datos.

Para comprobar los servicios se podrán utilizar los siguientes comandos:

```bash
sudo systemctl status apache2
sudo systemctl status mysql
sudo systemctl status ssh
sudo systemctl status haproxy
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

También se podrán consultar los registros de Apache, MySQL y HAProxy para localizar errores.

## 5. Recuperación del servidor web

Si el servidor web deja de funcionar, se comprobará primero el estado de Apache:

```bash
sudo systemctl status apache2
```

Se revisará la configuración:

```bash
sudo apache2ctl configtest
```

Si el servicio está detenido, se intentará iniciar:

```bash
sudo systemctl start apache2
```

Si el servidor ha sufrido una avería grave y es necesario reinstalarlo, se seguirá el procedimiento descrito en el documento de instalación de Apache y PHP.

También se recuperarán los archivos de la aplicación desde el repositorio Git correspondiente o desde las copias de los archivos disponibles.

Una vez recuperado el servidor, se comprobará que la página web responde correctamente.

## 6. Recuperación del balanceador HAProxy

Si el balanceador deja de funcionar, se comprobará primero el estado del servicio:

```bash
sudo systemctl status haproxy
```

Se revisará la configuración para comprobar que no contiene errores:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Si la configuración es correcta, se reiniciará el servicio:

```bash
sudo systemctl restart haproxy
```

Si continúa sin funcionar, se consultarán los registros para localizar el problema:

```bash
sudo journalctl -u haproxy -n 50 --no-pager
```

Si el servidor ha sufrido una avería grave y es necesario reinstalar HAProxy, se utilizará:

```bash
sudo apt update
sudo apt install --reinstall haproxy
```

Después se recuperará la configuración del balanceador siguiendo el procedimiento descrito en el documento de instalación y configuración de HAProxy.

Se habilitará e iniciará el servicio:

```bash
sudo systemctl enable --now haproxy
```

Finalmente, se comprobará que las peticiones llegan correctamente al servidor Apache:

```bash
curl -I http://localhost
```

## 7. Recuperación del servidor de bases de datos

Si se produce una pérdida o corrupción de información, se utilizarán las copias SQL generadas mediante `mysqldump`.

Antes de restaurar una copia se comprobará que corresponde a una fecha válida y que el archivo no está dañado.

### 7.1. Recuperar las copias de seguridad

Las copias se encuentran inicialmente en:

```text
/var/backups/mysql
```

Si no están disponibles en el servidor de bases de datos, se podrán recuperar desde el servidor remoto de almacenamiento mediante SSH y `rsync`.

### 7.2. Restaurar la base de datos web

Para restaurar la base de datos web se utilizará el siguiente comando:

```bash
sudo sh -c 'mysql < /var/backups/mysql/copia_web_AAAA-MM-DD.sql'
```

Se sustituirá `AAAA-MM-DD` por la fecha de la copia que se desea recuperar.

### 7.3. Restaurar la base de datos interna

Para recuperar la base de datos de gestión interna:

```bash
sudo sh -c 'mysql < /var/backups/mysql/copia_interna_AAAA-MM-DD.sql'
```

En ambos casos se utilizará el acceso administrativo a MySQL mediante `sudo mysql`, que permitirá restaurar las bases de datos.

No será necesario restaurar las dos bases de datos si el problema solamente afecta a una de ellas.

## 8. Comprobaciones después de la recuperación

Una vez recuperados los servicios, se realizarán las siguientes comprobaciones:

- Verificar que HAProxy está funcionando correctamente.
- Verificar que Apache y MySQL están funcionando.
- Comprobar que las bases de datos están disponibles.
- Revisar que la aplicación web puede conectarse a MySQL.
- Comprobar que la página web responde correctamente.
- Revisar los registros para detectar posibles errores.
- Consultar Netdata para comprobar el estado general de los servidores.

Desde el servidor HAProxy se podrá comprobar la respuesta del servidor web mediante:

```bash
curl -I http://localhost
```

También se podrá acceder a MySQL para comprobar que las bases de datos están disponibles:

```sql
SHOW DATABASES;
```

## 9. Prevención y mantenimiento

Para reducir el riesgo de futuros incidentes se llevarán a cabo las siguientes medidas:

- Realizar copias de seguridad automáticas diariamente.
- Conservar copias en un servidor remoto.
- Comprobar periódicamente que las copias se generan correctamente.
- Realizar pruebas de restauración.
- Mantener actualizados los servidores.
- Supervisar los servicios mediante Netdata.
- Revisar los registros para detectar errores.
- Proteger el acceso remoto y limitar los permisos de los usuarios.

La estrategia de copias de seguridad se encuentra detallada en el documento [Copias de seguridad](04-instalacion/backups.md).

## 10. Documentación relacionada

Para llevar a cabo las tareas de recuperación se consultarán también los siguientes documentos:

- [Servidor web Apache y PHP](04-instalacion/servidor-web.md).
- [Base de datos MySQL](04-instalacion/base-de-datos.md).
- [Copias de seguridad](04-instalacion/backups.md).
- [Monitorización](04-instalacion/monitorizacion.md).
- [Guía de operación](05-operacion.md).

## 11. Conclusión

Disponer de un plan de recuperación permite actuar de forma organizada ante posibles incidencias y reducir el impacto sobre la actividad de la empresa.

La combinación de copias de seguridad, documentación técnica y monitorización facilitará la recuperación de los servicios y de la información almacenada.