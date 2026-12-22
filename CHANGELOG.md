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