# 02. Diseño de la infraestructura

## 1. Introducción

En este documento se describe el diseño de la infraestructura tecnológica propuesta para la empresa.

La solución estará basada en una pila LAMP, formada por Linux, Apache, MySQL y PHP. También se incorporarán mecanismos de seguridad, monitorización y copias de seguridad.

## 2. Arquitectura de la infraestructura

La infraestructura estará formada por los siguientes componentes:

- **Servidor web:** utilizará Ubuntu Server, Apache y PHP para alojar y ejecutar la aplicación web.
- **Servidor de bases de datos:** utilizará MySQL para almacenar la información de la página web y del sistema de gestión interna.
- **Firewall:** se utilizará UFW para controlar las conexiones permitidas.
- **Acceso remoto:** se habilitará SSH para administrar los servidores.
- **Monitorización:** se utilizará Netdata para supervisar el estado de los servidores.
- **Copias de seguridad:** se utilizarán mysqldump y rsync para realizar y almacenar copias de seguridad.
- **Balanceador de carga:** se utilizará HAProxy para recibir las peticiones web y dirigirlas hacia el servidor Apache.

## 3. Diagrama de red

El siguiente diagrama representa la comunicación entre los diferentes elementos de la infraestructura, indicando los protocolos y puertos utilizados.

```mermaid
graph TD
    usuarios[Usuarios] --> internet[Internet]
    internet -->|"HTTP (80/TCP)"| firewall_haproxy[UFW del servidor HAProxy]
    firewall_haproxy --> haproxy[HAProxy]
    haproxy -->|"HTTP (80/TCP)"| firewall_web[UFW del servidor web]
    firewall_web --> apache[Apache]
    apache --> php[PHP]

    php -->|"MySQL (3306/TCP)"| firewall_bd[UFW del servidor de bases de datos]
    firewall_bd --> mysql[Servidor MySQL]

    mysql --> bd_web[Base de datos web]
    mysql --> bd_interna[Base de datos de gestión interna]

    administrador[Administrador] -->|"SSH (22/TCP)"| haproxy
    administrador -->|"SSH (22/TCP)"| firewall_web
    administrador -->|"SSH (22/TCP)"| firewall_bd

    haproxy --> monitorizacion[Monitorización]
    firewall_web --> monitorizacion
    firewall_bd --> monitorizacion

    mysql --> copias[Copias de seguridad]
```

## 4. Componentes y tecnologías

| Componente | Tecnología | Función |
|---|---|---|
| Sistema operativo | Ubuntu Server 22.04 | Gestionar los servidores. |
| Servidor web | Apache 2.4.60 | Recibir y atender las peticiones web. |
| Certbot | 2.9 | Automatización de certificados SSL/TLS. |
| Lenguaje de programación | PHP | Ejecutar la aplicación web. |
| Gestor de bases de datos | MySQL 8.0 | Almacenar y gestionar la información. |
| Acceso remoto | SSH | Administrar los servidores de forma remota. |
| Firewall | UFW | Controlar el tráfico de red. |
| Monitorización | Netdata | Supervisar el funcionamiento del sistema. |
| Copias de seguridad | mysqldump y rsync | Realizar y almacenar copias de seguridad. |
| Balanceador de carga | HAProxy | Recibir las peticiones web y dirigirlas al servidor Apache. |

Las versiones indicadas representan la planificación inicial del proyecto y podrán actualizarse durante su desarrollo.

## 5. Distribución de las bases de datos

El servidor MySQL dispondrá de dos bases de datos independientes:

- **Base de datos web:** almacenará la información necesaria para el funcionamiento de la página web.
- **Base de datos de gestión interna:** almacenará los datos utilizados por la empresa para sus tareas internas.

Esta separación permitirá organizar la información según su finalidad.

## 6. Seguridad de la infraestructura

Para proteger la infraestructura se tendrán en cuenta las siguientes medidas:

- Utilizar SSH para la administración remota.
- Configurar UFW para permitir únicamente las conexiones necesarias.
- Restringir el acceso a las bases de datos.
- Mantener actualizados los componentes del sistema.
- Realizar copias de seguridad periódicas.

### Comprobación del firewall

Para consultar el estado de UFW y las reglas configuradas en el servidor se utilizará el siguiente comando:

```bash
sudo ufw status verbose
```

Este comando permite comprobar si el firewall está activo y consultar las reglas de entrada y salida configuradas.

## 7. Monitorización y copias de seguridad

La infraestructura contará con Netdata para supervisar el estado de los servidores y detectar posibles problemas.

También se establecerá una estrategia de copias de seguridad mediante mysqldump y rsync, incluyendo una política de rotación para gestionar las copias almacenadas.

## 8. Incorporación de HAProxy

Se incorporará HAProxy como punto de entrada de las peticiones web, situándolo delante del servidor Apache.

El balanceador utilizará un frontend para recibir las conexiones HTTP y un backend para dirigirlas hacia las instancias Apache disponibles.

Se utilizará el algoritmo Round Robin para distribuir las peticiones entre los servidores disponibles y se realizarán comprobaciones para detectar posibles fallos.

La configuración permitirá ampliar la infraestructura incorporando nuevas instancias Apache al backend cuando sea necesario.

## 9. Consideraciones finales

El diseño propuesto permitirá organizar los componentes necesarios para proporcionar a la empresa una infraestructura web basada en LAMP.

La configuración detallada de cada servicio, las medidas de seguridad y los procedimientos de mantenimiento se desarrollarán en los documentos correspondientes.
