# 03. Planificación de la infraestructura

## 1. Introducción

En este documento se recoge la planificación prevista para el despliegue de la infraestructura tecnológica de la empresa.

Se establecen las principales fases del proyecto, las tareas necesarias y su duración estimada.

La planificación contempla la incorporación de HAProxy como nuevo balanceador de carga delante del servidor Apache.

## 2. Fases del proyecto

El proyecto se organizará en las siguientes fases:

1. Análisis de los requisitos y planificación inicial.
2. Diseño de la arquitectura de la infraestructura.
3. Preparación de los servidores Ubuntu.
4. Instalación y configuración de Apache, PHP y MySQL.
5. Configuración de SSH y del firewall UFW.
6. Configuración de la monitorización y las copias de seguridad.
7. Instalación y configuración de HAProxy.
8. Comprobación del funcionamiento y revisión de la documentación.

## 3. Diagrama de Gantt

El siguiente diagrama representa la duración estimada de las tareas del proyecto.

```mermaid
gantt
    title Planificación del despliegue de la infraestructura LAMP
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Análisis y diseño
    Análisis de requisitos :a1, 2026-12-22, 2d
    Diseño de la arquitectura :a2, after a1, 3d

    section Preparación e instalación
    Preparación de servidores Ubuntu :b1, after a2, 2d
    Instalación de Apache, PHP y MySQL :b2, after b1, 4d
    Configuración de SSH y UFW :b3, after b2, 2d

    section Servicios adicionales
    Monitorización y copias de seguridad :c1, after b3, 3d
    Instalación y configuración de HAProxy :c2, after c1, 3d

    section Finalización
    Pruebas y comprobaciones :d1, after c2, 3d
    Revisión de documentación y entrega :d2, after d1, 2d
```

## 4. Consideraciones finales

La planificación permitirá organizar las tareas necesarias para desplegar la infraestructura de forma ordenada.

La incorporación de HAProxy amplía el diseño inicial y permitirá preparar la infraestructura para gestionar las peticiones web mediante un balanceador de carga.

Las duraciones indicadas son estimaciones y podrán modificarse según las necesidades de la empresa.