# Monitorización del sistema

## 1. Introducción

La monitorización permite comprobar el estado de los servidores y detectar posibles problemas en el funcionamiento de la infraestructura.

Para este proyecto se utilizará Netdata, una herramienta que permite supervisar diferentes recursos del sistema mediante una interfaz web.

## 2. Herramienta seleccionada

La herramienta elegida es Netdata.

Se instalará Netdata Agent en los servidores que se quieran monitorizar para recoger información sobre sus recursos y funcionamiento.

Entre los elementos que se pretenden controlar se encuentran:

- Uso de CPU.
- Consumo de memoria RAM.
- Espacio disponible en disco.
- Actividad de red.
- Funcionamiento de los servicios del servidor.

## 3. Instalación de Netdata

La instalación se realizará en los servidores Linux de la infraestructura.

Netdata dispone de un instalador que detecta el sistema operativo y selecciona el método de instalación adecuado.

### 3.1. Descargar el instalador

Se utilizará el siguiente comando para descargar el instalador oficial:

```bash
wget -O /tmp/netdata-kickstart.sh https://get.netdata.cloud/kickstart.sh
```

### 3.2. Ejecutar la instalación

Una vez descargado, se ejecutará el instalador seleccionando la versión estable:

```bash
sh /tmp/netdata-kickstart.sh --stable-channel
```

El instalador comprobará el sistema y realizará la instalación correspondiente.

Este procedimiento se repetirá en los servidores que se quieran supervisar.

## 4. Acceso a la interfaz web

Netdata proporciona una interfaz web desde la que el administrador puede consultar las métricas recogidas.

Por defecto, la interfaz utiliza el puerto TCP 19999.

Para acceder se utilizará la siguiente dirección:

```text
http://IP_DEL_SERVIDOR:19999
```

Se sustituirá IP_DEL_SERVIDOR por la dirección IP del servidor donde esté instalado Netdata.

El acceso estará limitado al personal autorizado.

## 5. Seguridad de la monitorización

Para proteger la información de monitorización se tendrán en cuenta las siguientes medidas:

- Limitar el acceso a la interfaz de Netdata.
- Permitir el acceso al puerto 19999 únicamente desde la red de administración autorizada.
- Evitar exponer directamente la interfaz de monitorización a Internet.
- Mantener actualizada la herramienta.
- Revisar periódicamente los accesos y la configuración.

Como ejemplo, se podría utilizar la siguiente regla UFW, sustituyendo la dirección por la red de administración real:

```bash
sudo ufw allow from DIRECCION_IP_O_RED_DE_ADMINISTRACION to any port 19999 proto tcp
```

## 6. Comprobaciones del funcionamiento

Una vez instalada la herramienta, se realizarán diferentes comprobaciones.

### 6.1. Comprobar el servicio

Se utilizará el siguiente comando para consultar el estado del servicio:

```bash
sudo systemctl status netdata
```

### 6.2. Comprobar la interfaz web

Se comprobará que la interfaz web está disponible desde un navegador de un equipo de la oficina conectado a la red de administración, utilizando la dirección IP del servidor y el puerto 19999.

### 6.3. Comprobar la respuesta del agente

Para comprobar la respuesta del agente se utilizará el siguiente comando:

```bash
curl http://localhost:19999/api/v1/info
```

Esta comprobación se ejecutará directamente en el servidor donde está instalado Netdata. La dirección localhost hace referencia al propio servidor, no al ordenador desde el que se accede mediante el navegador.

### 6.4. Comprobar las métricas

Se revisará que Netdata recoge correctamente información sobre:

- Procesador.
- Memoria RAM.
- Almacenamiento.
- Tráfico de red.
- Recursos del sistema.

## 7. Mantenimiento

Para garantizar el correcto funcionamiento de la herramienta se realizarán las siguientes tareas:

- Comprobar periódicamente que el servicio está activo.
- Revisar las métricas recogidas.
- Revisar posibles incidencias.
- Mantener Netdata actualizado.
- Comprobar que el acceso a la interfaz continúa estando protegido.

Si fuera necesario reiniciar el servicio se utilizará:

```bash
sudo systemctl restart netdata
```

## 8. Conclusión

Netdata permitirá supervisar el funcionamiento de los servidores y facilitará la detección de posibles problemas en la infraestructura.

Su interfaz web permitirá al administrador consultar las métricas y comprobar el estado general de los recursos del sistema.

## 9. Referencias

- [Documentación oficial de instalación de Netdata](https://learn.netdata.cloud/docs/netdata-agent/installation/linux)
- [Seguridad de Netdata](https://learn.netdata.cloud/docs/netdata-agent/configuration/securing-agents)
- [Control del servicio Netdata](https://learn.netdata.cloud/docs/netdata-agent/maintenance/service-control)