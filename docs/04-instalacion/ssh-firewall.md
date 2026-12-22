# Configuración de SSH y firewall UFW

## 1. Introducción

Este documento describe la configuración del acceso remoto mediante SSH y las reglas del firewall UFW para proteger los servidores de la infraestructura.

Se aplicarán medidas de seguridad en los tres servidores:

- Servidor HAProxy.
- Servidor web Apache y PHP.
- Servidor de bases de datos MySQL.

El objetivo es permitir únicamente las conexiones necesarias y restringir el acceso a los servicios.

## 2. Instalación y configuración de SSH

SSH permitirá administrar los servidores de forma remota mediante una conexión segura.

Se instalará el servicio OpenSSH Server en cada uno de los servidores.

Para actualizar los paquetes:

```bash
sudo apt update
```

Para instalar SSH:

```bash
sudo apt install openssh-server
```

Se habilitará el servicio para que se inicie automáticamente:

```bash
sudo systemctl enable --now ssh
```

Para comprobar su funcionamiento:

```bash
sudo systemctl status ssh
```

### 2.1. Medidas de seguridad

Para mejorar la seguridad del acceso remoto se tendrán en cuenta las siguientes medidas:

- Utilizar cuentas individuales para administrar los servidores.
- Evitar acceder mediante la cuenta `root`.
- Utilizar autenticación mediante claves SSH.
- Mantener el servicio SSH actualizado.
- Permitir conexiones únicamente desde la red administrativa autorizada.

Se revisará el archivo de configuración:

```text
/etc/ssh/sshd_config
```

Se establecerá la siguiente opción para impedir el acceso directo del usuario root:

```ini
PermitRootLogin no
```

También se comprobará que está habilitada la autenticación mediante claves públicas:

```ini
PubkeyAuthentication yes
```

Una vez configurado el acceso, se comprobará que no existen errores:

```bash
sudo sshd -t
```

Si la comprobación es correcta, se recargará el servicio:

```bash
sudo systemctl reload ssh
```

No se deshabilitará la autenticación mediante contraseña hasta comprobar que el acceso mediante claves SSH funciona correctamente.

### 2.2. Creación del usuario administrador y claves SSH

Se creará un usuario específico para administrar los servidores:

```bash
sudo adduser usuario_admin
```

Se le concederán permisos de administración:

```bash
sudo usermod -aG sudo usuario_admin
```

Desde el equipo del administrador se generará un par de claves SSH:

```bash
ssh-keygen -t ed25519
```

Se copiará la clave pública al servidor correspondiente:

```bash
ssh-copy-id usuario_admin@<IP_PRIVADA_SERVIDOR>
```

Una vez instalada la clave pública, se comprobará que el usuario puede acceder mediante SSH sin introducir la contraseña de su cuenta del servidor. Si la clave privada está protegida con una frase de paso, será necesario introducirla.

La copia de la clave pública se realizará en cada uno de los servidores que deban administrarse remotamente.

## 3. Configuración del firewall con UFW

UFW permitirá controlar las conexiones entrantes y salientes de los servidores.

Las reglas se configurarán de forma independiente en cada servidor, aplicando únicamente las que correspondan a su función dentro de la infraestructura.

En primer lugar, se instalará la herramienta:

```bash
sudo apt install ufw
```

Se establecerán las políticas generales:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

De esta forma se bloquearán las conexiones entrantes por defecto y se permitirá el tráfico saliente.

### 3.1. Acceso SSH

En los tres servidores se permitirá el acceso SSH únicamente desde la red administrativa de la oficina:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

La subred `192.168.1.0/24` se utiliza como ejemplo y deberá sustituirse por el rango real de la red administrativa de la empresa.

Esta regla limita las conexiones al puerto 22 a los equipos de la red autorizada.

### 3.2. Firewall del servidor HAProxy

El servidor HAProxy será el punto de entrada de las peticiones web.

Se permitirá el tráfico HTTP:

```bash
sudo ufw allow 80/tcp
```

Cuando se encuentre configurado HTTPS mediante certificados, también se permitirá:

```bash
sudo ufw allow 443/tcp
```

### 3.3. Firewall del servidor Apache

El servidor Apache recibirá las peticiones procedentes del balanceador HAProxy a través de la red privada.

Se permitirá el acceso al puerto 80 únicamente desde la dirección privada del servidor HAProxy:

```bash
sudo ufw allow from <IP_PRIVADA_HAPROXY> to any port 80 proto tcp
```

De esta forma se evita que equipos externos accedan directamente al servidor Apache.

### 3.4. Firewall del servidor MySQL

El servidor de bases de datos permitirá conexiones únicamente desde el servidor web autorizado.

Para ello se permitirá el acceso al puerto 3306 desde la dirección privada del servidor Apache:

```bash
sudo ufw allow from <IP_PRIVADA_APACHE> to any port 3306 proto tcp
```

Esta regla limita el acceso a MySQL y evita conexiones directas desde Internet.

Las direcciones IP privadas deberán sustituirse por las correspondientes a cada servidor.

## 4. Activación y comprobación del firewall

Antes de activar UFW se comprobará que la regla de acceso SSH está configurada correctamente para evitar perder la conexión de administración.

Para activar el firewall se utilizará:

```bash
sudo ufw enable
```

Para comprobar las reglas configuradas:

```bash
sudo ufw status verbose
```

También se podrá consultar el estado del firewall:

```bash
sudo ufw status
```

Si se realizan cambios posteriores en las reglas, se podrá recargar la configuración:

```bash
sudo ufw reload
```

## 5. Comprobaciones de seguridad

Para comprobar el acceso remoto se realizará una conexión SSH desde un equipo autorizado:

```bash
ssh usuario_admin@<IP_PRIVADA_SERVIDOR>
```

Se comprobará que los servicios necesarios son accesibles desde los servidores autorizados.

También se verificará que:

- SSH no permite el acceso directo mediante root.
- El acceso administrativo está limitado a la red autorizada.
- HAProxy recibe las conexiones web.
- Apache recibe las peticiones desde HAProxy.
- MySQL únicamente acepta conexiones desde el servidor web.
- No existen puertos abiertos innecesarios.

## 6. Mantenimiento

Se revisarán periódicamente las reglas del firewall y el estado del servicio SSH.

También se mantendrán actualizados los paquetes de seguridad y se revisarán los registros para detectar posibles intentos de acceso no autorizado.

## 7. Conclusión

La combinación de SSH y UFW permitirá administrar los servidores de forma remota y controlar las conexiones de red.

La separación de las reglas para HAProxy, Apache y MySQL ayudará a reducir los accesos innecesarios y proteger los servicios de la infraestructura.