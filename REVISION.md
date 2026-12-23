# Revisión final del proyecto

## 1. Conflictos que hemos tenido y cómo los resolvimos

Durante el proyecto hemos tenido dos conflictos principales trabajando con Git.

**Primer conflicto: archivo 02-diseno.md**

En la sesión 2 trabajamos en dos ramas diferentes y modificamos la misma parte del archivo `02-diseno.md`. En una rama actualizamos Apache a la versión 2.4.60 y en la otra modificamos esa misma versión a 2.4.59 y añadimos Certbot 2.9.

Al intentar juntar los cambios, Git detectó un conflicto porque habíamos modificado la misma línea.

Para solucionarlo utilizamos `git pull origin main` y revisamos el archivo manualmente. Finalmente, dejamos Apache en la versión 2.4.60 y mantuvimos Certbot 2.9.

**Segundo conflicto: archivo ssh-firewall.md**

En la sesión 3 volvimos a tener un conflicto porque modificamos la misma parte del archivo `ssh-firewall.md` con configuraciones diferentes de UFW.

Uno de los cambios incluía las reglas para permitir SSH desde la red de la oficina y el tráfico web. El otro incluía la configuración para bloquear las conexiones entrantes por defecto y activar el firewall.

Esta vez resolvimos el conflicto utilizando `git rebase`. Ejecutamos `git pull --rebase origin main`, combinamos manualmente los cambios de ambos y continuamos con `git rebase --continue`.

Después utilizamos `git push --force-with-lease` para actualizar la rama en GitHub.

Estos dos conflictos nos han servido para aprender a resolver problemas cuando trabajamos sobre los mismos archivos.

## 2. Comandos Git que más hemos utilizado

Los comandos que más hemos utilizado durante el proyecto han sido:

- `git clone`, para descargar el repositorio en nuestros ordenadores.
- `git status`, para comprobar si teníamos archivos modificados.
- `git checkout` y `git checkout -b`, para cambiar de rama y crear ramas nuevas.
- `git add`, para preparar los archivos antes de hacer un commit.
- `git commit`, para guardar los cambios.
- `git push`, para subir nuestras ramas a GitHub.
- `git pull`, para actualizar nuestra copia local del repositorio.
- `git pull --rebase`, para incorporar los cambios de main manteniendo un historial más ordenado.

También hemos utilizado las Pull Requests para revisar el trabajo del otro y aprobar los cambios antes de incorporarlos a main.

## 3. Qué haríamos diferente en otro proyecto

Si volviéramos a realizar un proyecto parecido, intentaríamos organizarnos mejor desde el principio y repartir las tareas con más claridad.

También actualizaríamos nuestras ramas con más frecuencia para evitar tantos conflictos al juntar los cambios.

Otra cosa que mejoraríamos sería hacer commits más pequeños y específicos, para que fuera más fácil saber qué habíamos cambiado en cada momento.

Por último, revisaríamos los archivos antes de subirlos a GitHub para detectar posibles errores y evitar tener que hacer correcciones después.

## 4. Cómo nos ha funcionado el intercambio de roles

El intercambio de roles de la sesión 3 nos ha parecido positivo porque nos ha permitido trabajar en partes diferentes del proyecto y conocer mejor el trabajo realizado en los documentos.

Al principio repartimos el trabajo entre plataforma y operaciones. Después intercambiamos los papeles y cada uno pasó a trabajar en los documentos que antes había preparado el compañero.

Gracias a este intercambio, hemos podido conocer mejor las diferentes partes del proyecto y aprender cosas nuevas sobre la infraestructura.

## 5. Conclusión

En general, estamos satisfechos con el trabajo realizado porque hemos conseguido completar la documentación y trabajar de forma colaborativa utilizando Git y GitHub.

Durante el proyecto hemos aprendido a crear ramas, realizar commits, abrir Pull Requests, revisar los cambios del compañero y resolver conflictos utilizando merge y rebase.

También nos hemos dado cuenta de que la comunicación y la organización son importantes cuando trabajamos varias personas en un mismo proyecto.

## 6. Revisiones adicionales mediante Pull Requests

Después de completar las cuatro sesiones, hemos realizado dos revisiones más para mejorar algunos documentos del proyecto.

**Primera revisión: diagrama de red (PR #20)**

En esta Pull Request mejoramos el diagrama de red añadiendo los puertos utilizados por los diferentes servicios. Durante la revisión, uno de nosotros solicitó cambios mediante comentarios sobre líneas concretas utilizando el botón "+" de GitHub.

Después añadimos los puertos 80/TCP para HTTP, 3306/TCP para MySQL y 22/TCP para SSH. También incorporamos un ejemplo para comprobar el estado del firewall UFW.

Una vez realizadas las correcciones, volvimos a revisar los cambios, los aprobamos y fusionamos la Pull Request.

**Segunda revisión: monitorización con Netdata (PR #21)**

En esta ocasión mejoramos la documentación de las comprobaciones de Netdata. Durante la revisión se solicitaron cambios mediante comentarios sobre líneas concretas utilizando el botón "+".

Aclaramos que el acceso a la interfaz web se realiza desde un equipo de la oficina y que el comando `curl` con `localhost` se ejecuta directamente en el servidor.

Después de realizar las correcciones, volvimos a revisar los cambios, los aprobamos y fusionamos la Pull Request.

En estas dos revisiones intercambiamos los papeles de autor y revisor. Así hemos podido practicar el proceso completo de revisión, solicitud de cambios, corrección y aprobación utilizando GitHub.
