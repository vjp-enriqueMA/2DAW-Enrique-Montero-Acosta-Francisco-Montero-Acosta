# Historial de cambios

## Sesión 1 – Creación del proyecto y documentación inicial

- Se creó el repositorio de GitHub y se configuró la protección de la rama `main`.
- Se creó la estructura de carpetas y archivos Markdown del proyecto.
- Se añadió el README inicial con la descripción del proyecto y sus autores.
- Se redactaron los documentos de análisis y diseño de la infraestructura.
- Se prepararon los documentos de monitorización y copias de seguridad.
- Se crearon las primeras ramas de trabajo y se abrieron las Pull Requests.

## Sesión 2 – Revisión, integración y primer conflicto

- Se revisaron y aprobaron las Pull Requests mediante revisión cruzada.
- Se integraron en `main` los documentos de análisis, diseño, monitorización y copias de seguridad.
- Se actualizó la versión de Apache a 2.4.60.
- Se añadió Certbot 2.9 a la planificación de tecnologías.
- Se produjo y resolvió un conflicto en la tabla de versiones mediante `git pull origin main` y resolución manual.
- Se integraron los cambios mediante Pull Requests.

## Sesión 3 – Intercambio de roles y segundo conflicto

- Se intercambiaron los roles de documentalista de plataforma y documentalista de operaciones.
- Se añadieron los documentos de instalación y configuración del servidor web Apache y PHP y de la base de datos MySQL.
- Se completó la configuración de SSH y del firewall UFW.
- Se redactaron la guía de operación y el plan de recuperación ante desastres.
- Se produjo un segundo conflicto en `ssh-firewall.md`.
- Se resolvió el conflicto mediante `git pull --rebase origin main`, resolución manual, `git rebase --continue` y `git push --force-with-lease`.
- Se revisaron y fusionaron las Pull Requests correspondientes.
- Se sincronizaron los dos equipos con la rama `main`.

## Sesión 4 – Incorporación de HAProxy

- Se creó el Issue #9 para incorporar HAProxy como balanceador de carga.
- Se actualizó el diseño de la infraestructura y el diagrama de red.
- Se incorporó el diagrama de Gantt a la planificación del proyecto.
- Se documentaron la instalación y configuración de HAProxy.
- Se añadieron las tareas de mantenimiento y supervisión del balanceador.
- Se crearon y revisaron las Pull Requests de los dos integrantes.
- Se integraron los cambios en la rama main mediante Pull Requests.

## Mejoras posteriores a las sesiones

- Hemos completado la documentación de SSH y mejorado las reglas de UFW.
- Hemos añadido la configuración del usuario de copias de seguridad y sus permisos en MySQL.
- Hemos actualizado las decisiones del análisis de requisitos.
- Hemos corregido el orden de las tareas y sus dependencias en el diagrama de Gantt.
- Hemos añadido HAProxy al plan de recuperación.
- Hemos completado el seguimiento de tareas y añadido el enlace en el README.

## Revisiones adicionales

### PR #20 - Mejora del diagrama de red

- Hemos mejorado el diagrama de red indicando los protocolos y puertos utilizados.
- Durante la revisión, hicimos comentarios sobre líneas concretas utilizando el botón "+" de GitHub y solicitamos cambios.
- Añadimos los puertos 80/TCP para HTTP, 3306/TCP para MySQL y 22/TCP para SSH.
- También añadimos un ejemplo para comprobar el estado del firewall UFW.
- Después de realizar las correcciones, volvimos a revisar los cambios, los aprobamos y fusionamos la PR.

### PR #21 - Mejora de la monitorización con Netdata

- Hemos mejorado el apartado de comprobaciones de Netdata.
- Durante la revisión, solicitamos cambios mediante comentarios sobre líneas concretas utilizando el botón "+" de GitHub.
- Aclaramos que el acceso a Netdata desde el navegador se realiza desde un equipo de la oficina.
- También explicamos que el comando curl con localhost se ejecuta directamente en el servidor.
- Después de realizar las correcciones, volvimos a revisar los cambios, los aprobamos y fusionamos la PR.

En estas dos revisiones intercambiamos los papeles de autor y revisor, realizando el mismo proceso de revisión y corrección en ambas Pull Requests.
