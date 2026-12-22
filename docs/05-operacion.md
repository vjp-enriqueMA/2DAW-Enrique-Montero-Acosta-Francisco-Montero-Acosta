# 05. Guía de operación y mantenimiento

## 1. Introducción

Este documento recoge los procedimientos necesarios para mantener correctamente la infraestructura tecnológica de la empresa.

El objetivo es garantizar el funcionamiento de los servidores, detectar posibles problemas y mantener los servicios disponibles y seguros.

## 2. Comprobaciones diarias

Se realizarán comprobaciones periódicas para verificar el estado de los servicios principales.

Entre las tareas diarias se encuentran:

- Comprobar que Apache funciona correctamente.
- Comprobar el estado del servicio MySQL.
- Revisar el estado de la conexión SSH.
- Comprobar el funcionamiento de Netdata.
- Revisar el espacio disponible en disco.
- Comprobar que las copias de seguridad se generan correctamente.

Para consultar el estado de los servicios se utilizarán los siguientes comandos:

```bash
sudo systemctl status apache2
sudo systemctl status mysql
sudo systemctl status ssh
sudo systemctl status netdata
```

Para comprobar los recursos del sistema:

```bash
df -h
free -h
uptime
```

## 3. Mantenimiento semanal

Una vez a la semana se realizarán tareas de mantenimiento para prevenir problemas.

Las principales tareas serán:

- Revisar los registros de errores de Apache.
- Revisar los registros del servidor MySQL.
- Comprobar los intentos de acceso SSH.
- Revisar las alertas de Netdata.
- Comprobar la integridad de las copias de seguridad.
- Revisar las actualizaciones disponibles.

Para consultar los registros de Apache:

```bash
sudo tail -n 50 /var/log/apache2/error.log
```

Para consultar los registros del sistema:

```bash
sudo journalctl -p warning -n 50
```

## 4. Actualización del sistema

Es importante mantener actualizados los servidores para corregir errores y solucionar posibles vulnerabilidades de seguridad.

Antes de realizar una actualización se comprobará que existen copias de seguridad recientes.

Los comandos utilizados serán:

```bash
sudo apt update
sudo apt list --upgradable
sudo apt upgrade
```

Después de actualizar el sistema se comprobará que los servicios principales siguen funcionando correctamente.

## 5. Monitorización

La infraestructura utilizará Netdata para supervisar el estado de los servidores.

Se controlarán principalmente:

- Uso de CPU.
- Consumo de memoria RAM.
- Espacio disponible en disco.
- Actividad de red.
- Funcionamiento de los servicios.

El administrador revisará periódicamente el panel de Netdata para detectar posibles problemas.

La configuración detallada se encuentra en [Monitorización del sistema](04-instalacion/monitorizacion.md).

## 6. Copias de seguridad

Las copias de seguridad son fundamentales para evitar la pérdida de información.

Se comprobará periódicamente que las copias de las bases de datos se realizan correctamente y que los archivos se transfieren al servidor remoto.

También se revisará la política de rotación para evitar acumular copias antiguas innecesariamente.

El procedimiento completo está descrito en [Copias de seguridad](04-instalacion/backups.md).

## 7. Seguridad y accesos

El administrador deberá comprobar periódicamente las medidas de seguridad de la infraestructura.

Entre las tareas se encuentran:

- Revisar los usuarios que tienen acceso a los servidores.
- Comprobar que SSH funciona correctamente.
- Revisar las reglas del firewall UFW.
- Mantener actualizados los servicios.
- Comprobar que los puertos abiertos son únicamente los necesarios.

La configuración se encuentra en [SSH y firewall](04-instalacion/ssh-firewall.md).

## 8. Gestión de incidencias

Cuando se detecte una incidencia se seguirá el siguiente procedimiento:

1. Identificar el problema.
2. Comprobar los registros del sistema.
3. Determinar qué servicio está afectado.
4. Aplicar una solución.
5. Comprobar que el servicio vuelve a funcionar.
6. Registrar la incidencia y la solución aplicada.

Las incidencias importantes deberán quedar documentadas para facilitar su resolución en el futuro.

## 9. Mantenimiento del balanceador HAProxy

La infraestructura contará con HAProxy para gestionar las peticiones web y dirigirlas hacia los servidores Apache disponibles.

Para garantizar su correcto funcionamiento se realizarán las siguientes tareas de mantenimiento.

### 9.1. Comprobaciones diarias

Se comprobará que el servicio HAProxy está funcionando correctamente:

```bash
sudo systemctl status haproxy
```

También se revisará que el balanceador responde a las peticiones web:

```bash
curl -I http://localhost
```

### 9.2. Revisión de registros

Para detectar posibles errores se consultarán los registros del servicio:

```bash
sudo journalctl -u haproxy -n 50
```

Se comprobarán posibles problemas de conexión entre HAProxy y los servidores Apache.

### 9.3. Actualización y configuración

Antes de aplicar cambios en la configuración se comprobará que no existen errores:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Después de realizar modificaciones se podrá recargar el servicio:

```bash
sudo systemctl reload haproxy
```

También se mantendrá HAProxy actualizado mediante las tareas habituales de actualización del sistema.

### 9.4. Comprobaciones de disponibilidad

Se revisará periódicamente que los servidores Apache configurados en el backend están disponibles.

Si alguno deja de responder, se investigará la incidencia y se comprobará su estado antes de incorporarlo de nuevo al servicio.

## 10. Conclusión

La aplicación de estas tareas de mantenimiento permitirá conservar la infraestructura en buenas condiciones, mejorar su seguridad y reducir el riesgo de interrupciones en los servicios.