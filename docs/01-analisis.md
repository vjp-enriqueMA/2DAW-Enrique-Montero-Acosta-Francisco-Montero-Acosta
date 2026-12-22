# 01. Análisis de requisitos

## 1. Contexto del proyecto

Una pequeña empresa necesita implantar una infraestructura tecnológica que le permita poner en marcha su página web y disponer de un sistema de gestión interna.

Para ello, se plantea el despliegue de una infraestructura basada en la pila LAMP, incorporando herramientas de seguridad, monitorización y copias de seguridad.

Nuestro equipo actuará como el departamento de sistemas de una consultora, encargándose de analizar las necesidades del cliente, diseñar la infraestructura y documentar todo el proceso.

## 2. Objetivo del proyecto

El objetivo principal es planificar y documentar una infraestructura LAMP que permita a la empresa disponer de un servidor web y un sistema de bases de datos para sus aplicaciones.

Además, se pretende garantizar una administración remota segura, disponer de mecanismos de monitorización y establecer una estrategia de copias de seguridad para proteger la información.

## 3. Necesidades del cliente

A partir del escenario planteado, se identifican las siguientes necesidades:

- **Servidor web:** disponer de Apache con PHP sobre un sistema operativo Linux para alojar la aplicación web.
- **Bases de datos:** contar con MySQL o MariaDB y disponer de dos bases de datos independientes, una para la web y otra para la gestión interna.
- **Acceso remoto:** permitir la administración del servidor mediante SSH de forma segura.
- **Firewall:** configurar UFW para controlar el tráfico de red y proteger el servidor.
- **Monitorización:** disponer de una herramienta como Netdata o un script personalizado que permita comprobar el estado del sistema.
- **Copias de seguridad:** establecer copias automáticas mediante mysqldump y rsync, incluyendo un sistema de rotación.
- **Mantenimiento:** proporcionar una guía con las tareas necesarias para mantener la infraestructura.
- **Recuperación:** documentar un plan de recuperación ante posibles fallos o desastres.

## 4. Requisitos funcionales

Los requisitos funcionales describen las funcionalidades y servicios que debe ofrecer la infraestructura.

| Código | Requisito | Descripción |
|---|---|---|
| RF01 | Servidor web | Disponer de Apache y PHP para alojar la aplicación web. |
| RF02 | Bases de datos | Disponer de MySQL o MariaDB con dos bases de datos independientes. |
| RF03 | Acceso remoto | Permitir la administración del servidor mediante SSH. |
| RF04 | Firewall | Configurar UFW para controlar las conexiones de red. |
| RF05 | Monitorización | Incorporar una herramienta para supervisar el estado del sistema. |
| RF06 | Copias de seguridad | Automatizar las copias mediante mysqldump y rsync con rotación. |
| RF07 | Mantenimiento | Disponer de una guía de mantenimiento de la infraestructura. |
| RF08 | Recuperación | Contar con un plan de recuperación ante posibles incidencias. |

## 5. Requisitos no funcionales

Los requisitos no funcionales establecen características que debe cumplir la infraestructura.

- **Seguridad:** proteger el acceso al servidor y controlar las conexiones mediante SSH y UFW.
- **Mantenimiento:** facilitar las tareas de administración mediante documentación clara y organizada.
- **Monitorización:** permitir detectar posibles problemas en el funcionamiento del sistema.
- **Protección de datos:** disponer de copias de seguridad automáticas para reducir el riesgo de pérdida de información.

## 6. Alcance del proyecto

El proyecto incluye el análisis, diseño y documentación de una infraestructura LAMP, así como la planificación de su seguridad, monitorización, copias de seguridad y mantenimiento.

También se elaborará un plan de recuperación ante posibles fallos.

El trabajo se centrará en documentar detalladamente los procedimientos necesarios para que la empresa pueda realizar la implantación.

No se llevará a cabo la instalación real de la infraestructura, ya que el objetivo es planificar y documentar todo el proceso.

## 7. Decisiones técnicas adoptadas

Durante el desarrollo del proyecto se han concretado las siguientes decisiones técnicas para la infraestructura:

- **Sistema operativo:** se utilizará Ubuntu Server 22.04 como referencia para los servidores.
- **Servidor web:** se utilizará Apache 2.4.60 junto con PHP para alojar y ejecutar la aplicación web.
- **Certificados SSL/TLS:** se contempla utilizar Certbot 2.9 para gestionar los certificados.
- **Bases de datos:** se utilizará MySQL 8.0, con dos bases de datos independientes: una para la web y otra para la gestión interna.
- **Acceso remoto y seguridad:** se utilizarán SSH y UFW para administrar y proteger los servidores.
- **Monitorización:** se utilizará Netdata para supervisar el estado de la infraestructura.
- **Copias de seguridad:** se utilizarán mysqldump, rsync, SSH y Cron. Se ha definido un usuario específico, denominado `usuario_backup`, con permisos limitados a las dos bases de datos.
- **Rotación de copias:** se propone una copia diaria a las 2:00 y una conservación inicial de 7 días, pendiente de validación según las necesidades de la empresa.
- **Balanceo de carga:** se incorporará HAProxy como punto de entrada de las peticiones web, utilizando un frontend HTTP y un backend Apache con el algoritmo Round Robin y comprobaciones de disponibilidad.