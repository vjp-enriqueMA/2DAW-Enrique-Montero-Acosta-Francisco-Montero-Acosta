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

## 3. Diagrama de red

El siguiente diagrama representa la comunicación entre los diferentes elementos de la infraestructura.

```mermaid
graph TD
    usuarios[Usuarios] --> internet[Internet]
    internet -->|HTTP/HTTPS| firewall_web[UFW del servidor web]
    firewall_web --> apache[Apache]
    apache --> php[PHP]

    php -->|Conexión a MySQL| firewall_bd[UFW del servidor de bases de datos]
    firewall_bd --> mysql[Servidor MySQL]

    mysql --> bd_web[Base de datos web]
    mysql --> bd_interna[Base de datos de gestión interna]

    administrador[Administrador] -->|SSH| firewall_web
    administrador -->|SSH| firewall_bd

    firewall_web --> monitorizacion[Monitorización]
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

## 7. Monitorización y copias de seguridad

La infraestructura contará con Netdata para supervisar el estado de los servidores y detectar posibles problemas.

También se establecerá una estrategia de copias de seguridad mediante mysqldump y rsync, incluyendo una política de rotación para gestionar las copias almacenadas.

## 8. Consideraciones finales

El diseño propuesto permitirá organizar los componentes necesarios para proporcionar a la empresa una infraestructura web basada en LAMP.

La configuración detallada de cada servicio, las medidas de seguridad y los procedimientos de mantenimiento se desarrollarán en los documentos correspondientes.