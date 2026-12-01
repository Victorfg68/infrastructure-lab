# Apache + Tomcat – Configuración de Reverse Proxy

## 1. Objetivo de la práctica

En esta práctica se integraron Apache HTTP Server y Apache Tomcat mediante una arquitectura de proxy inverso (Reverse Proxy).

Apache se configuró para recibir las peticiones HTTP de los clientes y reenviarlas internamente a Tomcat, encargado de ejecutar la aplicación Java desplegada.

Durante el desarrollo se trabajó con los módulos de proxy de Apache, las directivas `ProxyPass` y `ProxyPassReverse`, la configuración de VirtualHosts y el diagnóstico de problemas de comunicación entre servicios.

También se identificó y solucionó una denegación de SELinux que impedía a Apache establecer conexiones con Tomcat. Finalmente, se comprobó experimentalmente el funcionamiento de `ProxyPassReverse` mediante una redirección HTTP generada desde la aplicación.

## 2. Comprobación de los módulos de proxy de Apache

Apache dispone de diferentes módulos que permiten implementar funcionalidades de proxy y comunicación con servidores backend.

Para consultar los módulos cargados se utilizó:

```bash
httpd -M | grep proxy
```

Entre los módulos identificados se encuentran:

- `proxy_module`
- `proxy_http_module`
- `proxy_ajp_module`
- `proxy_balancer_module`
- `proxy_fcgi_module`
- `proxy_wstunnel_module`

Para nuestra arquitectura Apache → Tomcat se utilizan principalmente:

| Módulo | Función |
|---|---|
| `mod_proxy` | Proporciona la funcionalidad general de proxy |
| `mod_proxy_http` | Permite realizar proxy mediante HTTP |

También se revisó el archivo de configuración de los módulos:

```bash
grep -vE '^[[:space:]]*#|^[[:space:]]*$' /etc/httpd/conf.modules.d/00-proxy.conf
```

Este comando permite consultar las líneas de configuración sin comentarios ni líneas vacías.

## 3. Concepto de Reverse Proxy

Un Reverse Proxy o proxy inverso es un servidor que recibe las peticiones de los clientes y las reenvía a uno o varios servidores backend.

El cliente se comunica con el proxy inverso, que actúa como intermediario frente a los servidores internos.

Arquitectura general:

```text
Cliente
   |
   v
Reverse Proxy
   |
   v
Backend
```

### Diferencias entre Forward Proxy y Reverse Proxy

Se estudiaron las diferencias entre ambos tipos de proxy.

**Forward Proxy**

Representa a los clientes frente a los servidores externos.

```text
Cliente
   |
   v
Forward Proxy
   |
   v
Internet
   |
   v
Servidor
```

**Reverse Proxy**

Representa a los servidores backend frente a los clientes.

```text
Cliente
   |
   v
Reverse Proxy
   |
   v
Backend
```

La diferencia principal está en qué lado representa el proxy y qué función desempeña dentro de la arquitectura.

## 4. Apache como servidor web y Reverse Proxy

Apache HTTP Server puede desempeñar diferentes funciones dentro de una infraestructura:

- Servidor web.
- Servidor de contenido estático.
- Proxy inverso.
- Balanceador de carga.
- Terminador TLS.

Por tanto, que Apache funcione como servidor web no impide que también actúe como proxy inverso.

Se estudió cómo diferentes VirtualHosts pueden desempeñar funciones distintas dentro de una misma instancia de Apache.

Por ejemplo:

```text
Apache
   |
   ├── web1.local
   |      └── /srv/www/web1
   |
   ├── web2.local
   |      └── /srv/www/web2
   |
   └── webapp.local
          └── Reverse Proxy → Tomcat
```

También es posible combinar contenido estático y proxy inverso dentro de un mismo VirtualHost:

```text
https://www.empresa.com/
          |
          v
        Apache
          |
          v
   Contenido estático


https://www.empresa.com/app/
          |
          v
        Apache
          |
          v
        Tomcat
```

## 5. Directiva ProxyPass

La directiva `ProxyPass` indica a Apache que debe reenviar determinadas peticiones hacia un servidor backend.

Ejemplo:

```apache
ProxyPass /empresa-web/ http://localhost:8080/empresa-web/
```

Esta configuración establece que las peticiones recibidas en la ruta `/empresa-web/` se envíen internamente a Tomcat, utilizando el puerto 8080.

El recorrido de una petición es:

```text
Cliente
   |
   | /empresa-web/
   v
Apache :80
   |
   | ProxyPass
   v
Tomcat :8080/empresa-web/
```

Es importante destacar que no se trata de una redirección HTTP.

El navegador no recibe una respuesta 302 para conectarse directamente a `localhost:8080`.

Apache realiza la comunicación con el backend internamente y devuelve al cliente la respuesta obtenida.

## 6. Directiva ProxyPassReverse

La directiva `ProxyPassReverse` complementa a `ProxyPass` y permite adaptar determinadas cabeceras de respuesta generadas por el servidor backend, especialmente la cabecera `Location`.

Ejemplo:

```apache
ProxyPassReverse /empresa-web/ http://localhost:8080/empresa-web/
```

Su utilidad se aprecia especialmente cuando Tomcat genera una redirección HTTP.

Por ejemplo, el backend podría devolver:

```http
Location: http://localhost:8080/empresa-web/
```

Sin una configuración adecuada de `ProxyPassReverse`, esa dirección interna podría llegar al cliente.

Con la directiva configurada, Apache puede adaptar la cabecera para utilizar la dirección pública:

```http
Location: http://webapp.local/empresa-web/
```

### Diferencia entre ProxyPass y ProxyPassReverse

Ambas directivas cumplen funciones diferentes:

```text
ProxyPass
    |
    v
Petición del cliente
    |
    v
Apache
    |
    v
Tomcat


ProxyPassReverse
    |
    v
Respuesta de Tomcat
    |
    v
Apache
    |
    v
Adaptación de determinadas
cabeceras de respuesta
    |
    v
Cliente
```

Es importante no confundir ambos conceptos:

- `ProxyPass` establece el reenvío de las peticiones al backend.
- `ProxyPassReverse` adapta determinadas cabeceras de respuesta.
- El Reverse Proxy es la función que desempeña Apache dentro de la arquitectura, no una directiva concreta.

## 7. Configuración del VirtualHost

Se creó un archivo independiente para configurar la integración entre Apache y Tomcat:

```text
/etc/httpd/conf.d/tomcat-proxy.conf
```

Su contenido era:

```apache
<VirtualHost *:80>
    ServerName webapp.local

    ProxyPass        /empresa-web/ http://localhost:8080/empresa-web/
    ProxyPassReverse /empresa-web/ http://localhost:8080/empresa-web/

    ErrorLog logs/webapp_error.log
    CustomLog logs/webapp_access.log combined
</VirtualHost>
```

La configuración establece un VirtualHost para `webapp.local` que utiliza Apache como punto de entrada y Tomcat como servidor backend.

Se definieron también archivos de registro específicos para facilitar el seguimiento de las peticiones y la identificación de errores.

### Configuración del archivo hosts

Para resolver el nombre `webapp.local` desde el propio servidor, se añadió la siguiente entrada en `/etc/hosts`:

```text
127.0.0.1   webapp.local
```

Se comprobó la resolución mediante:

```bash
getent hosts webapp.local
```

De esta forma, las peticiones dirigidas a `webapp.local` podían resolverse localmente sin necesidad de configurar un servidor DNS.

## 8. Validación y recarga de Apache

Antes de aplicar la configuración se comprobó su sintaxis:

```bash
sudo apachectl configtest
```

El resultado esperado era:

```text
Syntax OK
```

Una vez validada la configuración, se aplicaron los cambios mediante:

```bash
sudo systemctl reload httpd
```

La recarga permite que Apache vuelva a leer su configuración sin detener completamente el servicio.

## 9. Diagnóstico de un problema de comunicación entre Apache y Tomcat

Durante las primeras pruebas de integración apareció un error al acceder a la aplicación a través del proxy inverso.

Se realizó la siguiente petición:

```bash
curl -i http://webapp.local/empresa-web/
```

La respuesta obtenida fue:

```http
HTTP/1.1 503 Service Unavailable
```

Sin embargo, al acceder directamente a Tomcat:

```bash
curl -i http://localhost:8080/empresa-web/
```

se obtuvo:

```http
HTTP/1.1 200
```

Esto permitió descartar inicialmente un problema de disponibilidad de la aplicación en Tomcat y centrar el diagnóstico en la comunicación entre Apache y el backend.

### Análisis de los logs de Apache

Al consultar el archivo de errores se encontraron mensajes como:

```text
AH00957: http: attempt to connect to 127.0.0.1:8080 failed
AH01114: HTTP: failed to make connection to backend
```

Estos mensajes indicaban que Apache no podía establecer la conexión con Tomcat.

### Comprobación de SELinux

A continuación, se consultaron los registros de auditoría de SELinux mediante `ausearch`.

Se encontró una denegación AVC:

```text
avc: denied { name_connect }
dest=8080
scontext=system_u:system_r:httpd_t:s0
```

La información permitió identificar el problema:

SELinux estaba impidiendo que el proceso Apache, identificado con el tipo `httpd_t`, realizase conexiones de red hacia Tomcat.

Por tanto, el problema no estaba en la configuración de `ProxyPass` ni en la disponibilidad del backend, sino en las políticas de seguridad de SELinux.

## 10. Solución mediante el booleano httpd_can_network_connect

Para permitir que Apache pudiera establecer conexiones de red hacia el backend se identificó el booleano de SELinux:

```text
httpd_can_network_connect
```

Primero se consultó su estado:

```bash
getsebool httpd_can_network_connect
```

El resultado inicial fue:

```text
httpd_can_network_connect --> off
```

También se consultó su descripción:

```bash
sudo semanage boolean -l | grep httpd_can_network_connect
```

### Activación permanente

Para permitir las conexiones de red desde Apache se activó el booleano de forma persistente:

```bash
sudo setsebool -P httpd_can_network_connect on
```

La opción `-P` permite conservar el cambio después de reiniciar el sistema.

Se volvió a comprobar su estado:

```bash
getsebool httpd_can_network_connect
```

Resultado:

```text
httpd_can_network_connect --> on
```

### Verificación de la solución

Después de aplicar el cambio, Apache pudo establecer correctamente la comunicación con Tomcat.

El flujo quedó así:

```text
Cliente
   |
   v
Apache
   |
   v
SELinux permite la conexión
   |
   v
Tomcat :8080
   |
   v
empresa-web.war
   |
   v
HTTP 200
```

La incidencia se resolvió modificando una política concreta de SELinux, sin desactivar el mecanismo de seguridad.

## 11. Comprobación práctica de ProxyPassReverse

Una vez funcionando el proxy inverso, se realizó una prueba específica para comprobar el comportamiento de `ProxyPassReverse`.

Para ello se creó temporalmente un archivo `redirect.jsp` dentro de la aplicación.

Su contenido era:

```jsp
<%
    response.sendRedirect("http://localhost:8080/empresa-web/");
%>
```

Este código provoca que Tomcat genere una respuesta de redirección HTTP.

### Prueba directa contra Tomcat

Se comprobó primero el comportamiento accediendo directamente al backend.

Tomcat devolvía:

```http
HTTP/1.1 302
Location: http://localhost:8080/empresa-web/
```

Esto confirmaba que la aplicación estaba generando una redirección hacia la dirección interna de Tomcat.

### Prueba a través de Apache sin ProxyPassReverse

Se realizó una petición mediante Apache:

```bash
curl -i http://webapp.local/empresa-web/redirect.jsp
```

La respuesta obtenida fue:

```http
HTTP/1.1 302
Location: http://localhost:8080/empresa-web/
```

Apache estaba realizando correctamente el proxy, pero la cabecera `Location` generada por Tomcat llegaba al cliente con la dirección interna del backend.

### Prueba con ProxyPassReverse

Después de añadir la directiva:

```apache
ProxyPassReverse /empresa-web/ http://localhost:8080/empresa-web/
```

se repitió la misma petición:

```bash
curl -i http://webapp.local/empresa-web/redirect.jsp
```

Esta vez la respuesta fue:

```http
HTTP/1.1 302
Location: http://webapp.local/empresa-web/
```

Apache había adaptado la cabecera `Location`, sustituyendo la dirección interna de Tomcat por la dirección pública utilizada por el cliente.

Esta prueba permitió comprobar experimentalmente la función de `ProxyPassReverse` y entender por qué resulta importante en arquitecturas con proxy inverso.

## 12. Configuración y consulta de logs del Reverse Proxy

Para facilitar el seguimiento de las peticiones se configuraron registros independientes para el VirtualHost:

```apache
ErrorLog logs/webapp_error.log
CustomLog logs/webapp_access.log combined
```

Los archivos se encuentran en:

```text
/var/log/httpd/
```

Se utilizaron los siguientes comandos para consultar los registros en tiempo real:

### Access Log

```bash
sudo tail -f /var/log/httpd/webapp_access.log
```

Permite observar las peticiones HTTP recibidas por el VirtualHost y sus correspondientes códigos de respuesta.

### Error Log

```bash
sudo tail -f /var/log/httpd/webapp_error.log
```

Permite consultar los errores relacionados con el procesamiento de las peticiones y la comunicación con los servidores backend.

## 13. Diferencias entre Access Log y Error Log

Durante las pruebas se analizaron las diferencias entre los registros de acceso y los registros de errores.

### Access Log

Registra las peticiones HTTP recibidas y el resultado de cada una.

Por ejemplo:

```text
"GET /empresa-web/ HTTP/1.1" 200 79
```

Esta entrada representa:

| Campo | Valor |
|---|---|
| Método HTTP | GET |
| Recurso solicitado | /empresa-web/ |
| Protocolo | HTTP/1.1 |
| Código de respuesta | 200 |
| Tamaño de respuesta | 79 bytes |

También se comprobó el comportamiento ante una petición a un recurso inexistente:

```text
"GET /empresa-web/noexiste HTTP/1.1" 404 712
```

### Error Log

Registra incidencias y errores producidos durante el procesamiento de las peticiones.

Un código HTTP 404 en el Access Log no implica necesariamente un error interno de Apache.

Por ejemplo, Tomcat puede recibir una petición correctamente y devolver un 404 porque el recurso solicitado no existe.

El flujo sería:

```text
Cliente
   |
   v
Apache
   |
   v
Tomcat
   |
   v
Recurso inexistente
   |
   v
HTTP 404
```

En este escenario, Apache ha realizado correctamente su función de proxy y el código 404 es una respuesta válida del backend.

Por este motivo, una petición con respuesta 404 puede aparecer en el Access Log sin generar necesariamente una entrada en el Error Log.

## 14. Arquitectura final del laboratorio

Después de completar la integración, la arquitectura quedó organizada de la siguiente manera:

```text
              Cliente
                 |
                 | HTTP :80
                 |
                 v
          +-------------+
          |   Apache    |
          |    :80      |
          +------+------+
                 |
           Reverse Proxy
                 |
           ProxyPass
                 |
                 v
          +-------------+
          |   Tomcat    |
          |    :8080    |
          +------+------+
                 |
                 v
          empresa-web.war
                 |
                 v
             Aplicación
```

Apache recibe las peticiones externas y las reenvía a Tomcat mediante HTTP local.

Tomcat continúa ejecutando la aplicación Java, mientras Apache actúa como punto de entrada de las peticiones de los clientes.

## 15. Conocimientos trabajados

- Identificación y comprobación de módulos de proxy de Apache.
- Diferencias entre Forward Proxy y Reverse Proxy.
- Funcionamiento de Apache como proxy inverso.
- Configuración de VirtualHosts para aplicaciones backend.
- Utilización de `ProxyPass` y `ProxyPassReverse`.
- Integración de Apache HTTP Server con Apache Tomcat.
- Configuración de nombres locales mediante `/etc/hosts`.
- Validación de configuración con `apachectl configtest`.
- Recarga de Apache mediante systemd.
- Diagnóstico de errores HTTP 503 en arquitecturas con proxy inverso.
- Análisis de logs de Apache y registros AVC de SELinux.
- Identificación de denegaciones `name_connect`.
- Gestión de booleanos SELinux mediante `getsebool`, `semanage` y `setsebool`.
- Comprobación experimental de redirecciones HTTP mediante `curl`.
- Diferencias entre Access Log y Error Log.
- Identificación de respuestas generadas por el backend frente a errores internos del proxy.
