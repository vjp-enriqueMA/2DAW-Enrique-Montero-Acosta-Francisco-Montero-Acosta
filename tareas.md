# Seguimiento de tareas del proyecto

En este documento recogemos las tareas que hemos ido realizando durante el proyecto para analizar, diseñar y documentar la infraestructura LAMP.

## 1. Preparación del repositorio

- [x] Crear el repositorio en GitHub.
- [x] Añadir al compañero como colaborador.
- [x] Proteger la rama `main` mediante Pull Requests y una aprobación.
- [x] Crear la estructura inicial de archivos Markdown.
- [x] Preparar el README inicial.

## 2. Sesión 1: análisis y diseño inicial

- [x] Documentar los requisitos de la empresa.
- [x] Diseñar la infraestructura inicial.
- [x] Documentar la monitorización con Netdata.
- [x] Definir la estrategia de copias de seguridad.
- [x] Crear las primeras ramas de trabajo.
- [x] Abrir y revisar las primeras Pull Requests.

## 3. Sesión 2: revisión y resolución de conflictos

- [x] Revisar y fusionar las primeras Pull Requests.
- [x] Actualizar la versión de Apache.
- [x] Simular el conflicto en el archivo `02-diseno.md`.
- [x] Resolver el conflicto conservando Apache 2.4.60 y añadiendo Certbot 2.9.

## 4. Sesión 3: intercambio de roles

- [x] Intercambiar los roles de plataforma y operaciones.
- [x] Documentar la instalación del servidor web y la base de datos.
- [x] Documentar SSH y las reglas iniciales de UFW.
- [x] Preparar la guía de operación.
- [x] Preparar el plan de recuperación.
- [x] Resolver el segundo conflicto mediante rebase.
- [x] Actualizar el `CHANGELOG.md`.

## 5. Sesión 4: incorporación de HAProxy

- [x] Crear la Issue #9.
- [x] Incorporar HAProxy al diseño de la infraestructura.
- [x] Actualizar la planificación mediante un diagrama de Gantt.
- [x] Documentar la instalación y configuración de HAProxy.
- [x] Añadir las tareas de mantenimiento del balanceador.
- [x] Revisar y fusionar las Pull Requests #10 y #11.
- [x] Realizar la revisión final de la documentación.
- [x] Crear `REVISION.md`.
- [x] Publicar la Release `v1.0`.
- [x] Cerrar la Issue #9.

## 6. Mejoras posteriores a la revisión

- [x] Completar la documentación de instalación y configuración de SSH.
- [x] Ampliar las reglas de UFW para HAProxy, Apache y MySQL.
- [x] Corregir las direcciones de origen de los usuarios de MySQL.
- [x] Revisar y fusionar la Pull Request #13.

## 7. Mejoras completadas tras la revisión

- [x] Documentar la creación del usuario de copias de seguridad y sus permisos en MySQL.
- [x] Actualizar las decisiones definitivas en el análisis de requisitos.
- [x] Revisar el orden de las tareas en el diagrama de Gantt.
- [x] Incorporar la recuperación de HAProxy al plan de recuperación.
- [x] Añadir el enlace a `tareas.md` en el `README.md`.

## 8. Revisiones complementarias de feedback

- [x] Crear la Pull Request #20 para mejorar el diagrama de red (Francisco).
- [x] Revisar la PR #20 mediante comentarios sobre líneas concretas utilizando el botón "+" (Enrique).
- [x] Solicitar cambios en la PR #20.
- [x] Incorporar los puertos 80/TCP, 3306/TCP y 22/TCP y añadir la comprobación de UFW.
- [x] Registrar las correcciones mediante un segundo commit.
- [x] Aprobar y fusionar la PR #20.

- [x] Crear la Pull Request #21 para mejorar las comprobaciones de Netdata (Enrique).
- [x] Revisar la PR #21 mediante comentarios sobre líneas concretas utilizando el botón "+" (Francisco).
- [x] Solicitar cambios en la PR #21.
- [x] Diferenciar el acceso desde un equipo de la oficina y la comprobación local desde el servidor.
- [x] Registrar las correcciones mediante un segundo commit.
- [x] Aprobar y fusionar la PR #21.

- [x] Intercambiar los roles de autor y revisor en ambas revisiones.
