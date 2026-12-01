# Apache HTTP Server – Instalación, configuración y VirtualHosts

## 1. Objetivo de la práctica

En esta práctica se instaló y configuró Apache HTTP Server sobre Rocky Linux, trabajando con la gestión del servicio, la estructura de configuración, la validación de directivas y el funcionamiento de los VirtualHosts.

También se analizaron los mecanismos que utiliza Apache para seleccionar el sitio web que debe atender, así como las restricciones de acceso a directorios y el procesamiento de peticiones HTTP.

## 2. Instalación y gestión del servicio

Se instaló Apache HTTP Server mediante el gestor de paquetes DNF:

```bash
sudo dnf install httpd
```

Una vez completada la instalación, se inició el servicio:

```bash
sudo systemctl start httpd
```

Para configurar su inicio automático durante el arranque del sistema:

```bash
sudo systemctl enable httpd
```

De esta forma, Apache queda configurado para iniciarse automáticamente cuando arranque Rocky Linux.

## 3. Verificación del funcionamiento

Para comprobar que Apache respondía correctamente, se realizó una petición HTTP desde el propio servidor:

```bash
curl http://localhost
```

Esta prueba permite verificar la respuesta del servidor web utilizando la interfaz local.

## 4. Estructura de configuración

Se identificaron los principales archivos y directorios utilizados por Apache en Rocky Linux:

| Ruta | Función |
|---|---|
| `/etc/httpd/conf/httpd.conf` | Archivo principal de configuración |
| `/etc/httpd/conf.d/` | Configuraciones adicionales |
| `/etc/httpd/conf.modules.d/` | Configuración de módulos |
| `/var/log/httpd/` | Registros de acceso y errores |
| `/var/www/html/` | Directorio web por defecto |

Apache organiza su configuración mediante un archivo principal y archivos adicionales que permiten separar las distintas configuraciones.

### Validación de la configuración

Antes de aplicar cambios, es importante comprobar que los archivos de configuración no contienen errores de sintaxis.

```bash
sudo httpd -t
```

Este comando permite detectar errores sintácticos antes de iniciar o recargar el servicio.

También se consultó la configuración de los VirtualHosts:

```bash
sudo httpd -S
```

Este comando muestra información sobre los VirtualHosts cargados, sus nombres, puertos, archivos de configuración y cuál actúa como predeterminado.

## 5. Procesamiento de la configuración

Se estudiaron los mecanismos mediante los que Apache carga e interpreta sus archivos de configuración.

Apache no consulta los archivos `.conf` en cada petición HTTP. Durante el inicio o la recarga del servicio, lee los archivos de configuración y construye una configuración en memoria que utiliza posteriormente para atender las solicitudes.

El proceso puede resumirse así:

1. Apache inicia o recarga el servicio.
2. Lee el archivo principal `httpd.conf`.
3. Procesa los archivos adicionales incluidos.
4. Construye la configuración efectiva en memoria.
5. Atiende las peticiones utilizando dicha configuración.

### Directivas Include e IncludeOptional

El archivo principal `httpd.conf` utiliza las directivas `Include` e `IncludeOptional` para incorporar configuraciones adicionales.

Entre los directorios habituales se encuentran:

- `/etc/httpd/conf.d/`
- `/etc/httpd/conf.modules.d/`

Una vez procesados los archivos, Apache utiliza la configuración resultante sin distinguir, durante el procesamiento de las peticiones, de qué archivo procede cada directiva.

## 6. VirtualHosts

Los VirtualHosts permiten alojar varios sitios web utilizando una misma instancia de Apache.

Por ejemplo, un servidor puede atender los siguientes dominios:

- `www.empresa.com`
- `intranet.empresa.com`
- `blog.empresa.com`

Todos ellos pueden compartir la misma dirección IP y el mismo puerto, diferenciándose mediante la información incluida en la petición HTTP.

### Selección del VirtualHost

Cuando Apache recibe una petición HTTP, utiliza la cabecera `Host` para determinar qué VirtualHost debe atenderla.

El proceso es el siguiente:

1. El cliente realiza una petición HTTP.
2. Incluye una cabecera `Host` con el nombre del dominio solicitado.
3. Apache busca un VirtualHost cuyo `ServerName` coincida.
4. Selecciona la configuración correspondiente y sirve el contenido del sitio.

### Significado de la directiva VirtualHost

Una configuración como:

```apache
<VirtualHost *:80>
```

indica que el VirtualHost atenderá peticiones recibidas por el puerto 80 en todas las interfaces de red a las que se aplique esa configuración.

El asterisco no representa la dirección IP del cliente, sino que indica que no se restringe a una dirección IP local concreta.

### VirtualHost predeterminado

Si Apache recibe una petición cuyo nombre de dominio no coincide con ningún `ServerName` configurado, utiliza el primer VirtualHost definido para la combinación de dirección IP y puerto correspondiente.

Por tanto, el orden de carga de las configuraciones puede influir en qué sitio actúa como predeterminado.

### Orden de carga de los archivos

Los archivos de configuración de `conf.d/` se procesan por orden alfabético.

Por este motivo, es habitual encontrar nombres como:

```text
000-default.conf
```

para situar una configuración al principio del orden de carga.

### Comprobación de VirtualHosts

Se utilizó el siguiente comando para consultar los VirtualHosts reconocidos por Apache:

```bash
sudo httpd -S
```

Esta comprobación permite identificar:

- El orden de los VirtualHosts.
- El VirtualHost predeterminado.
- Los valores de `ServerName`.
- Los directorios `DocumentRoot`.
- Los archivos de configuración asociados.

### Simulación de peticiones HTTP

También se estudió cómo simular una petición dirigida a un dominio concreto utilizando `curl` y modificando manualmente la cabecera `Host`:

```bash
curl -H "Host: web1.local" http://localhost
```

De esta forma, se puede comprobar qué VirtualHost selecciona Apache sin necesidad de configurar previamente un DNS para ese dominio.

## 7. Control de acceso a directorios

Se estudiaron las directivas `<Directory>`, utilizadas para establecer qué directorios puede servir Apache y qué permisos de acceso se aplican sobre ellos.

Estas directivas permiten establecer políticas de acceso independientes de los permisos tradicionales del sistema de archivos.

Una configuración habitual es:

```apache
<Directory />
    Require all denied
</Directory>
```

Esta directiva establece una política restrictiva por defecto, denegando el acceso HTTP a los directorios salvo que se autorice expresamente.

Por ejemplo, para permitir el acceso a un directorio web específico:

```apache
<Directory "/srv/www">
    Require all granted
</Directory>
```

Con esta configuración se permite el acceso HTTP al contenido de `/srv/www`, siempre que también se cumplan los permisos del sistema operativo y las restricciones adicionales aplicables.

## 8. Flujo de procesamiento de una petición

Se estudió el recorrido que sigue una petición HTTP desde que llega al servidor hasta que Apache intenta servir el recurso solicitado.

1. El cliente envía una petición HTTP.
2. Apache recibe la solicitud.
3. Selecciona el VirtualHost correspondiente.
4. Aplica las directivas de acceso `<Directory>`.
5. Intenta localizar y abrir el recurso solicitado.
6. Comprueba los permisos del sistema de archivos.
7. SELinux puede aplicar restricciones adicionales.
8. Si se cumplen las condiciones, Apache sirve el contenido al cliente.

Este flujo permite comprender que un error de acceso no depende únicamente de la configuración de Apache: también pueden intervenir los permisos Unix y las políticas de seguridad de SELinux.

## 9. Conocimientos trabajados

- Instalación y puesta en marcha de Apache HTTP Server en Rocky Linux.
- Gestión de servicios mediante systemd.
- Identificación de la estructura de configuración y directorios principales.
- Validación de sintaxis mediante `httpd -t`.
- Inspección de VirtualHosts mediante `httpd -S`.
- Funcionamiento de `Include` e `IncludeOptional`.
- Selección y orden de carga de VirtualHosts.
- Simulación de peticiones HTTP mediante `curl` y la cabecera `Host`.
- Control de acceso mediante directivas `<Directory>`.
- Relación entre Apache, permisos Unix y SELinux.
