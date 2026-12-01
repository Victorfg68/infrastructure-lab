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

## 16. Consulta del journal de Tomcat

Para consultar los mensajes del servicio Tomcat gestionados por systemd:

```bash
sudo journalctl -u tomcat -f
```

El journal de systemd no equivale automáticamente al Access Log HTTP de Tomcat.

Puede mostrar:

- Eventos de arranque y parada del servicio.
- Errores durante la ejecución.
- Mensajes generados por el proceso.
- Mensajes de Tomcat enviados a `stdout` o `stderr`.

No necesariamente aparece una línea por cada petición HTTP recibida. Para consultar las peticiones HTTP es necesario revisar el mecanismo de registro de accesos configurado en Tomcat, si está habilitado.

## 17. Troubleshooting por capas

Ante una incidencia en una aplicación publicada mediante Apache y Tomcat, es importante realizar un diagnóstico progresivo, comprobando cada componente de la arquitectura.

Flujo de comunicación:

```text
Cliente
   |
   v
Apache
   |
   v
Reverse Proxy
   |
   v
Conectividad
   |
   v
Tomcat
   |
   v
Aplicación
   |
   v
Base de datos / dependencias
```

### Comprobaciones realizadas

**1. Estado de Apache**

```bash
systemctl status httpd
```

**2. Estado de Tomcat**

```bash
systemctl status tomcat
```

**3. Comprobación de puertos**

```bash
ss -lntp | grep -E ':80|:8080'
```

**4. Acceso directo a Tomcat**

```bash
curl -i http://localhost:8080/empresa-web/
```

**5. Acceso a través de Apache**

```bash
curl -i http://webapp.local/empresa-web/
```

**6. Logs de Apache**

```bash
sudo tail -f /var/log/httpd/webapp_access.log
sudo tail -f /var/log/httpd/webapp_error.log
```

**7. Journal de Tomcat**

```bash
sudo journalctl -u tomcat -f
```

**8. Eventos de SELinux**

```bash
sudo ausearch -m avc -ts recent
```

### Metodología de diagnóstico

La idea es aislar progresivamente el origen del problema:

- Si Apache no está activo, comprobar su servicio y configuración.
- Si Tomcat no está activo, revisar el servicio y sus mensajes.
- Si Tomcat responde directamente, pero Apache no consigue acceder, investigar el reverse proxy, la conectividad y SELinux.
- Si ambos servidores responden, pero la aplicación falla, continuar el diagnóstico en Tomcat, la aplicación y sus dependencias.

Este enfoque evita centrarse únicamente en el componente donde aparece el error y ayuda a localizar la capa que realmente está fallando.

## 18. Simulacro de Tomcat caído

Se realizó una prueba controlada para comprobar el comportamiento de Apache cuando el backend Tomcat deja de estar disponible.

### 1. Detener Tomcat

```bash
sudo systemctl stop tomcat
```

Apache continuó funcionando, pero al intentar acceder a la aplicación a través del reverse proxy:

```bash
curl -i http://webapp.local/empresa-web/
```

se obtuvo:

```http
HTTP/1.1 503 Service Unavailable
```

### 2. Comprobar el Access Log de Apache

El registro de accesos mostró:

```text
"GET /empresa-web/ HTTP/1.1" 503 299
```

Apache seguía atendiendo las peticiones, pero no podía establecer la conexión con el backend Tomcat.

### 3. Recuperar Tomcat

```bash
sudo systemctl start tomcat
```

Tras iniciar nuevamente el servicio, se repitió la petición:

```bash
curl -i http://webapp.local/empresa-web/
```

La respuesta volvió a ser:

```http
HTTP/1.1 200
```

El Access Log reflejó la recuperación:

| Situación | Respuesta |
|---|---:|
| Tomcat detenido | 503 |
| Tomcat recuperado | 200 |

### Conclusión

Un error `503 Service Unavailable` recibido a través de un reverse proxy puede indicar que Apache no consigue comunicarse con el backend.

No significa necesariamente que la aplicación esté fallando internamente. Es necesario comprobar la conectividad entre componentes y revisar los registros de ambos servidores.

## 19. Apache y Tomcat en la misma máquina

En el laboratorio actual, ambos servicios se ejecutan sobre la misma máquina Rocky Linux.

```text
+-----------------------------+
|         Rocky Linux         |
|                             |
|       Apache :80            |
|           |                 |
|           | ProxyPass       |
|           v                 |
|       Tomcat :8080          |
|           |                 |
|           v                 |
|      empresa-web.war        |
|                             |
+-----------------------------+
```

Por este motivo, el backend configurado en Apache utiliza:

```text
http://localhost:8080
```

### Arquitectura con servidores separados

En un entorno real, Apache y Tomcat también pueden estar instalados en máquinas diferentes y comunicarse mediante una red interna.

```text
Servidor Apache
       |
       | Red interna
       |
       v
Servidor Tomcat
```

En ese escenario, `ProxyPass` podría apuntar a una dirección IP o, preferiblemente, a un nombre DNS interno:

```apache
ProxyPass /empresa/ http://tomcat-prod-01:8080/empresa/
```

Esto permite separar las responsabilidades y desplegar cada componente en su propio servidor.

## 20. Tomcat directamente con HTTPS

Tomcat puede configurarse para utilizar directamente HTTPS mediante un conector TLS y un certificado digital.

Una arquitectura posible sería:

```text
Cliente
   |
   | HTTPS :443
   v
Tomcat :443
   |
   v
empresa.war
```

En este escenario, Tomcat recibe directamente las conexiones HTTPS, sin necesidad de Apache delante.

### Arquitectura con terminación TLS en Apache

Otra configuración habitual consiste en utilizar Apache como punto de entrada HTTPS y mantener la comunicación interna con Tomcat mediante HTTP:

```text
Cliente
   |
   | HTTPS :443
   v
Apache :443
   |
   | HTTP interno
   v
Tomcat :8080
```

En esta arquitectura Apache realiza la **terminación TLS**: recibe las conexiones cifradas de los clientes y gestiona el certificado, mientras que la comunicación con Tomcat se realiza mediante HTTP dentro de la red interna.

La elección depende de los requisitos de seguridad y de la arquitectura de cada entorno.

## 21. Forward Proxy vs Reverse Proxy

Aunque ambos utilizan servidores proxy, su función es diferente.

### Forward Proxy

El proxy representa al cliente y actúa como intermediario para acceder a servidores externos.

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

Usos habituales:

- Control de navegación.
- Filtrado de contenido.
- Autenticación.
- Ocultación de las direcciones de los clientes internos.
- Caché de contenido.

### Reverse Proxy

El proxy representa a los servidores y recibe las peticiones de los clientes para dirigirlas a los backends correspondientes.

```text
Cliente
   |
   v
Reverse Proxy
   |
   v
Backend
```

Usos habituales:

- Punto de entrada para las aplicaciones.
- Terminación TLS.
- Enrutamiento de peticiones.
- Balanceo de carga.
- Caché.
- Funciones de seguridad.
- Ocultación de los servidores backend.
- Centralización de registros de acceso.

## 22. Nginx y Reverse Proxy

Nginx puede desempeñar funciones similares a Apache como servidor web y reverse proxy.

Existen conceptos equivalentes entre ambas tecnologías, aunque no siempre tienen exactamente el mismo comportamiento o sintaxis.

| Apache | Nginx | Función aproximada |
|---|---|---|
| `ProxyPass` | `proxy_pass` | Envío de peticiones al backend |
| `ProxyPassReverse` | `proxy_redirect` | Modificación de determinadas cabeceras de redirección |
| `VirtualHost` | `server` | Definición de servidores virtuales |

Nginx puede utilizarse para:

- Reverse proxy.
- Servir contenido estático.
- Terminación TLS.
- Caché.
- Balanceo de carga.
- Enrutamiento de peticiones.

Apache también ofrece muchas de estas funcionalidades.

### Criterios para elegir Apache o Nginx

No existe una regla universal que permita afirmar que Nginx siempre es mejor que Apache para actuar como proxy.

La decisión depende de factores como:

- Requisitos de la aplicación.
- Volumen de tráfico.
- Número de conexiones concurrentes.
- Necesidades de caché.
- Funcionalidades específicas.
- Arquitectura existente.
- Conocimientos del equipo.
- Mantenimiento e integración con otros componentes.

Como orientación inicial, Nginx es una opción muy interesante cuando necesitamos una capa frontal dedicada principalmente a reverse proxy. Apache puede resultar más apropiado cuando necesitamos funcionalidades específicas de su ecosistema o un servidor web con determinadas capacidades.

Más adelante se realizarán prácticas comparativas para analizar distintos escenarios y justificar técnicamente la elección.

## 23. Evolución prevista de la arquitectura

El laboratorio actual dispone de una arquitectura funcional con Apache y Tomcat:

```text
Apache
   |
   v
Tomcat
   |
   v
Aplicación
```

### Integración con base de datos

El siguiente paso será incorporar MySQL como backend de datos:

```text
Apache
   |
   v
Tomcat
   |
   v
Aplicación
   |
   v
MySQL
```

### Separación de componentes

Posteriormente se estudiará una arquitectura con diferentes máquinas virtuales:

```text
[Servidor Nginx]
        |
        v
[Servidor Apache]
        |
        v
[Servidor Tomcat]
        |
        v
[Servidor MySQL]
```

### Arquitectura con balanceo de carga

En una fase más avanzada se trabajará con varios servidores Tomcat detrás de una capa de entrada y balanceo:

```text
             Nginx / Load Balancer
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Tomcat 1  Tomcat 2  Tomcat 3
             |         |         |
             +---------+---------+
                       |
                       v
                     MySQL
```

El objetivo es aprender no solo a instalar las tecnologías, sino también a decidir cuándo utilizarlas, cómo integrarlas y cómo diagnosticar problemas de comunicación entre las distintas capas.

## Próximos bloques de trabajo

Una vez consolidada la integración Apache + Tomcat, se continuará ampliando la infraestructura.

### HTTPS y seguridad web

```text
HTTPS
  |
  v
mod_ssl
  |
  v
Certificados TLS
  |
  v
Redirección HTTP -> HTTPS
  |
  v
Terminación TLS
  |
  v
Apache -> Tomcat
```

Se trabajará con certificados, configuración HTTPS, redirecciones y comunicación segura entre componentes.

### Nginx

Posteriormente se instalará y configurará Nginx para practicar:

- Reverse proxy.
- Integración con Tomcat.
- Enrutamiento.
- Balanceo de carga.
- Comparación con Apache.

### Consolidación y troubleshooting

Apache y Tomcat volverán a utilizarse en posteriores prácticas para consolidar los conocimientos adquiridos mediante:

- Nuevos despliegues de aplicaciones.
- Diagnóstico de incidencias.
- Simulacros de caída de servicios.
- Problemas de conectividad entre capas.
- Análisis de logs.
- Comparación de arquitecturas.

El objetivo es mantener los conocimientos mediante la práctica y desarrollar una visión global de la administración de infraestructura web y middleware.
