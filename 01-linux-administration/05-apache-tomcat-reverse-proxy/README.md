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

## 24. Publicación del servidor en Internet

Hasta este momento, el laboratorio funcionaba principalmente dentro de la red local.

La arquitectura inicial era:

```text
Internet
   |
   v
Router
   |
   v
Rocky Linux
   |
   v
Apache :80
   |
   v
Tomcat :8080
   |
   v
Aplicación
```

Para poder acceder al servidor desde Internet fue necesario configurar correctamente varios elementos:

- La red de la máquina virtual.
- La dirección IP privada del servidor.
- La dirección IP pública del router.
- Las reglas NAT y port forwarding.
- El firewall del servidor.

El objetivo fue publicar Apache y permitir que las peticiones externas llegasen hasta la aplicación desplegada en Tomcat, sin exponer directamente el puerto de Tomcat.

## 25. VMware: NAT vs Bridged

Inicialmente, la máquina virtual Rocky Linux utilizaba el modo **NAT** de VMware.

En este modo, la arquitectura de red era:

```text
Internet
   |
   v
Router
   |
   v
Windows
   |
   v
VMware NAT
   |
   v
Rocky Linux
```

Rocky Linux tenía una dirección IP perteneciente a una red privada de VMware, diferente de la red LAN real.

Ejemplo:

```text
Windows  -> 192.168.1.x
Rocky   -> 192.168.204.x
```

Esto introduce una capa adicional de NAT entre la máquina virtual y la red local.

### Cambio a modo Bridged

Posteriormente se cambió la configuración de red de VMware a **Bridged**.

En este modo, la máquina virtual se comporta como otro dispositivo conectado directamente a la red local:

```text
              Router
                 |
          +------+------+
          |             |
       Windows       Rocky Linux
```

Rocky Linux obtuvo una dirección IP perteneciente a la misma red LAN:

```text
IP Rocky: 192.168.1.131/24
Gateway:  192.168.1.1
```

También se configuró una reserva DHCP en el router para que la máquina Rocky conserve esa dirección IP.

### Ventajas del modo Bridged

La arquitectura resulta más sencilla para publicar servicios:

```text
Internet
   |
   v
Router
   |
   v
192.168.1.131
   |
   v
Rocky Linux
```

La máquina virtual pasa a ser un dispositivo más de la red local, lo que facilita la configuración de reglas de redirección de puertos en el router.

## 26. IP pública y CG-NAT

Para publicar un servidor desde Internet es necesario que el router disponga de una dirección IP pública accesible desde el exterior.

Se comparó la dirección observada desde Internet:

```bash
curl -4 ifconfig.me
```

con la dirección WAN mostrada en la configuración del router.

Inicialmente, la dirección WAN del router pertenecía al rango reservado para CG-NAT:

```text
100.64.0.0/10
```

La dirección pública observada desde Internet era diferente.

Esto indicaba que existía otra capa NAT fuera de nuestra red:

```text
Servidor
   |
   v
Router
   |
   v
CG-NAT del operador
   |
   v
Internet
```

En esta situación, configurar un port forwarding normal en el router no es suficiente, porque el tráfico entrante también tendría que atravesar el NAT del operador.

### Desactivación de CG-NAT

Posteriormente se solicitó al operador la desactivación de CG-NAT.

Tras realizar el cambio, la dirección WAN del router pasó a coincidir con la dirección pública observada desde Internet:

```text
Router WAN = IP pública
```

De esta forma, el router pasó a poder recibir conexiones entrantes desde Internet y redirigirlas hacia los servicios de la red local.

**Nota:** la dirección pública real se ha omitido de esta documentación.

## 27. Port Forwarding / Virtual Server

Para publicar Apache se configuró una regla de redirección de puertos en el router, dentro del apartado **NAT → Virtual Servers**.

Configuración utilizada:

| Parámetro | Valor |
|---|---|
| Interfaz WAN | `pppoe_20_0` |
| Puerto externo | 80 TCP |
| IP interna | `192.168.1.131` |
| Puerto interno | 80 TCP |

### Flujo de la conexión

```text
Internet
   |
   | TCP 80
   v
Router
   |
   | NAT / Port Forwarding
   v
192.168.1.131:80
   |
   v
Apache
```

El router tenía habilitada una opción para permitir el acceso HTTP desde WAN a su propia interfaz de administración utilizando el puerto 80.

Para poder utilizar ese puerto para Apache fue necesario desactivar el acceso HTTP WAN del propio router.

Así, las conexiones entrantes al puerto 80 podían redirigirse al servidor Rocky Linux.

## 28. Primera prueba desde Internet

Se realizó una prueba utilizando un dispositivo conectado mediante datos móviles, evitando así que el acceso se produjera desde la propia red LAN.

Se accedió a la dirección pública del router:

```text
http://<IP_PUBLICA>/
```

Apache respondió con el contenido:

```text
Bienvenido a WEB1
```

Esto permitió comprobar que toda la cadena de comunicación funcionaba correctamente:

```text
Internet
   |
   v
IP pública
   |
   v
Router
   |
   v
NAT / Port Forwarding
   |
   v
192.168.1.131:80
   |
   v
Apache
   |
   v
VirtualHost
   |
   v
WEB1
```

Por tanto, Apache dejó de ser únicamente un servidor accesible desde la red local y pasó a estar realmente expuesto a Internet.

## 29. Logs y tráfico real de Internet

La petición externa apareció en el Access Log del VirtualHost:

```text
/var/log/httpd/web1_access.log
```

Ejemplo de registro:

```text
"GET / HTTP/1.1" 200
```

La dirección IP registrada correspondía al dispositivo externo desde el que se realizó la prueba.

Esto permitió comprobar que la petición había llegado realmente hasta Apache y que el servidor había respondido correctamente.

### Peticiones inesperadas

También apareció una petición similar a:

```text
"\x16\x03\x01..."
```

que recibió una respuesta:

```text
400
```

Este patrón probablemente corresponde a un cliente intentando iniciar una conexión TLS/HTTPS contra un puerto que está atendiendo HTTP sin cifrar.

Es un ejemplo de algo habitual en un servidor expuesto a Internet:

> Un servidor público puede recibir tráfico que no necesariamente corresponde a usuarios legítimos.

Por este motivo, es importante revisar los registros de acceso y error, identificar comportamientos inesperados y mantener los servicios correctamente protegidos.

## 30. DNS y VirtualHosts

Se repasó la diferencia entre el funcionamiento de DNS y la selección de VirtualHosts en Apache.

### DNS

DNS se encarga de resolver un nombre de dominio a una dirección IP:

```text
web.example.com
       |
       v
   DNS
       |
       v
   IP pública
```

DNS no decide qué aplicación debe recibir la petición.

### Apache VirtualHost

Una vez que la petición llega a Apache, el servidor puede utilizar información de la solicitud HTTP, como la cabecera `Host`, para seleccionar el VirtualHost correspondiente.

Ejemplo:

```text
web1.example.com
       |
       v
      DNS
       |
       v
  IP pública
       |
       v
     Apache
       |
       v
Host: web1.example.com
       |
       v
  VirtualHost web1
```

De esta forma, varios dominios pueden apuntar a una misma dirección IP pública y Apache puede servir contenidos diferentes según el nombre solicitado.

## 31. Host header

En HTTP/1.1, una petición incluye normalmente una cabecera `Host` que identifica el nombre de dominio solicitado.

Ejemplo:

```http
GET / HTTP/1.1
Host: web1.example.com
```

Apache utiliza esta información para determinar qué VirtualHost debe atender la petición.

Por este motivo, fue posible realizar pruebas locales utilizando:

```bash
curl -H "Host: web1.local" http://127.0.0.1/
```

Y también:

```bash
curl -H "Host: web2.local" http://127.0.0.1/
```

Aunque ambas peticiones utilizan la misma dirección IP:

```text
127.0.0.1
```

Apache puede servir contenidos diferentes porque el valor de la cabecera `Host` es distinto.

Esto permite probar múltiples VirtualHosts sin necesidad de disponer de dominios públicos ni modificar la configuración DNS.

## 32. HTTP Host vs HTTPS SNI

Se diferenciaron dos mecanismos relacionados con la identificación del nombre de dominio solicitado.

### HTTP

En HTTP, el nombre del servidor se transmite mediante la cabecera:

```http
Host: web.example.com
```

### HTTPS

En HTTPS, antes de que pueda intercambiarse HTTP cifrado, durante el handshake TLS el cliente puede enviar el nombre del servidor mediante:

**SNI (Server Name Indication)**.

Secuencia simplificada:

```text
Cliente
   |
   | TCP
   v
Apache
   |
   | TLS ClientHello + SNI
   v
Apache selecciona certificado/configuración
   |
   v
TLS establecido
   |
   v
HTTP cifrado + Host
```

Por tanto:

| Mecanismo | Momento | Función |
|---|---|---|
| SNI | Durante el handshake TLS | Permite identificar el hostname solicitado para seleccionar la configuración TLS y el certificado |
| Host | Dentro de HTTP | Identifica el hostname de la petición HTTP |

Normalmente ambos contienen el mismo hostname, pero técnicamente son mecanismos diferentes.

SNI es especialmente importante cuando varios dominios HTTPS comparten una misma dirección IP y un mismo puerto.

## 33. IPv4 vs IPv6 en el servidor

Rocky Linux también dispone de conectividad IPv6.

Durante las comprobaciones se identificaron direcciones de distintos tipos.

Ejemplo de dirección IPv6 global:

```text
2a0c:5a82:9400:fc01:20c:29ff:fe1f:ec
```

Ejemplo de dirección link-local:

```text
fe80::20c:29ff:fe1f:ec
```

### Direcciones y rangos importantes

| Dirección o rango | Significado |
|---|---|
| `127.0.0.1` | Localhost IPv4 |
| `::1` | Localhost IPv6 |
| `fe80::/10` | Direcciones IPv6 link-local |
| `2a0c:...` | Ejemplo de dirección IPv6 global |

A diferencia de IPv4, IPv6 no necesita NAT para que un dispositivo pueda disponer de una dirección global.

Por este motivo, el firewall adquiere especial importancia para controlar qué servicios pueden recibir conexiones desde Internet.

Se decidió **no publicar IPv6 del servidor por ahora**, manteniéndolo para aprendizaje y uso interno.

## 34. Firewalld: exposición real del servidor

Antes de endurecer la configuración del servidor se revisó el firewall mediante:

```bash
sudo firewall-cmd --get-active-zones
```

Y:

```bash
sudo firewall-cmd --list-all
```

La zona activa era `public`, asociada a la interfaz `ens160`.

Configuración relevante:

```text
public
  interfaces: ens160

  services:
    dhcpv6-client
    http
    https

  rich rules:
    SSH TCP/22 únicamente desde 192.168.1.0/24
```

También se consultó específicamente la configuración de la zona:

```bash
sudo firewall-cmd --zone=public --list-all
```

### Política de acceso resultante

| Servicio | Puerto | Acceso |
|---|---:|---|
| HTTP | 80 TCP | Público |
| HTTPS | 443 TCP | Público |
| SSH | 22 TCP | Únicamente desde la LAN |
| Tomcat | 8080 TCP | No permitido por firewalld |
| Cockpit | 9090 TCP | No permitido |

### Restringir SSH a la red local

Se configuró una regla para permitir conexiones SSH únicamente desde la red `192.168.1.0/24`:

```bash
sudo firewall-cmd --permanent \
  --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="22" protocol="tcp" accept'
```

Después se eliminó el servicio SSH general de la zona:

```bash
sudo firewall-cmd --permanent --remove-service=ssh
```

Y se aplicaron los cambios:

```bash
sudo firewall-cmd --reload
```

De esta forma, SSH dejó de estar permitido de forma general en la zona pública y quedó restringido mediante la regla de origen.

**Importante:** después de modificar el acceso SSH es necesario comprobar que se mantiene la conectividad desde la LAN antes de cerrar la sesión administrativa actual.

## 35. Runtime vs Permanent en firewalld

Se diferenció entre las dos configuraciones que gestiona firewalld:

- Runtime: configuración que está activa actualmente.
- Permanent: configuración persistente que se conserva después de reiniciar el servicio o el sistema.

Los cambios realizados únicamente sobre la configuración runtime pueden desaparecer después de reiniciar.

Para realizar cambios persistentes se utiliza:

```bash
firewall-cmd --permanent ...
```

Después se aplica la configuración mediante:

```bash
sudo firewall-cmd --reload
```

Conceptualmente:

```text
Configuración permanente
          |
          v
        reload
          |
          v
Configuración runtime
          |
          v
    Firewall activo
```

Es importante distinguir ambas configuraciones para evitar que una regla aparentemente aplicada deje de funcionar después de reiniciar el servidor.

## 36. Auditoría de servicios y puertos

Antes de modificar servicios se realizó una auditoría de los puertos en escucha.

Comando utilizado:

```bash
sudo ss -tulpn
```

Entre los resultados relevantes aparecieron:

```text
0.0.0.0:22
[::]:22
*:80
*:8080
[::ffff:127.0.0.1]:8005
```

### Interpretación

| Puerto | Servicio o función |
|---|---|
| 22 | SSH |
| 80 | Apache HTTP |
| 8080 | Tomcat HTTP |
| 8005 | Puerto de shutdown de Tomcat |

También aparecieron:

```text
127.0.0.1:323
::1:323
```

Estas direcciones corresponden a `chronyd`, el servicio de sincronización horaria basado en chrony.

El puerto UDP 323 es el utilizado habitualmente por chrony para su servicio de control.

Esta auditoría permitió identificar qué procesos estaban escuchando en el sistema y en qué direcciones.

## 37. Tomcat está escuchando en 8080

Durante la auditoría se comprobó que Tomcat estaba escuchando en:

```text
*:8080
```

Esto significa que el proceso está preparado para aceptar conexiones en todas las interfaces de red disponibles, no únicamente en localhost.

Sin embargo, esto no significa necesariamente que Internet pueda acceder a Tomcat.

Hay que distinguir entre el servicio y las reglas de filtrado:

```text
Tomcat
   |
   v
Escucha en :8080
   |
   v
firewalld
   |
   v
¿Permite la conexión?
```

Actualmente, firewalld no permite públicamente el puerto 8080.

Por tanto:

```text
Internet -> :8080 -> Bloqueado

Apache -> localhost:8080 -> Permitido
```

Esto es un ejemplo de **defensa en profundidad**: aunque el servicio esté escuchando en todas las interfaces, el firewall limita quién puede establecer conexiones.

### Mejora prevista

Más adelante se puede mejorar todavía más esta arquitectura haciendo que Tomcat escuche únicamente en localhost.

De esta forma, ni siquiera otros dispositivos de la red local podrían conectarse directamente al puerto 8080.

La comunicación con Tomcat quedaría reservada al propio servidor Apache.

## 38. Servicios activos

También se revisaron los servicios que se encontraban en ejecución:

```bash
sudo systemctl --type=service --state=running
```

Entre los servicios identificados estaban:

```text
auditd
chronyd
crond
dbus-broker
firewalld
httpd
NetworkManager
polkit
rsyslog
sshd
systemd-journald
systemd-logind
systemd-udevd
tomcat
vmtoolsd
vgauthd
```

### Concepto importante

Que un servicio esté activo no significa que esté expuesto a Internet.

Es necesario distinguir tres situaciones:

```text
Servicio activo
      |
      ≠
      |
Puerto escuchando
      |
      ≠
      |
Puerto accesible desde Internet
```

Por ejemplo:

```text
Tomcat activo
   |
   v
Puerto 8080 escuchando
   |
   v
firewalld bloquea 8080
   |
   v
No está públicamente accesible
```

Por eso, una auditoría de seguridad debe realizarse por capas y no limitarse a comprobar qué servicios están en ejecución.

## 39. systemctl vs ss

Se repasó la diferencia entre dos herramientas utilizadas habitualmente durante el diagnóstico de servicios.

### ¿Está funcionando el servicio?

Para comprobar el estado de Tomcat:

```bash
systemctl status tomcat
```

Puede devolver un estado como:

```text
active (running)
```

### ¿Está escuchando algún proceso en un puerto?

Para comprobar los puertos TCP en escucha:

```bash
sudo ss -lntp
```

Por ejemplo:

```bash
sudo ss -lntp | grep 8080
```

Puede mostrar que existe un proceso escuchando en:

```text
*:8080
```

Ambas comprobaciones responden a preguntas diferentes:

- `systemctl`: permite comprobar el estado del servicio gestionado por systemd.
- `ss`: permite comprobar los sockets y puertos abiertos por los procesos.

Para determinar si el servicio también es accesible desde Internet hay que añadir otras comprobaciones:

- Reglas de firewalld.
- Configuración NAT y port forwarding del router.
- Dirección y ruta de red.
- Posibles restricciones del operador.

## 40. Arquitectura actual del laboratorio

Tras las prácticas de publicación y auditoría, la arquitectura del laboratorio queda de la siguiente manera:

```text
                       INTERNET
                           |
                           | TCP 80
                           v
                    +-------------+
                    |   Router    |
                    | NAT / WAN   |
                    +------+------+
                           |
                           |
                     192.168.1.131
                           |
                           v
                  +-----------------+
                  |   Rocky Linux   |
                  |                 |
                  |    Firewall     |
                  |        |        |
                  |        v        |
                  |    Apache :80   |
                  |        |        |
                  |        | Proxy  |
                  |        v        |
                  |   Tomcat :8080  |
                  |        |        |
                  |        v        |
                  |   empresa-web   |
                  +-----------------+
```

### Estado de exposición de los servicios

- Apache está publicado mediante el puerto 80 del router.
- Las peticiones externas llegan a Apache a través de la IP pública y la dirección privada del servidor.
- Tomcat continúa funcionando como backend de Apache.
- El puerto 8080 no está permitido por firewalld para conexiones externas.
- SSH está restringido a la red local.
- IPv6 no se ha publicado externamente.

Por tanto, **el punto de entrada público de la arquitectura es Apache**, mientras que Tomcat permanece detrás del reverse proxy.

Esta práctica permitió pasar de un servidor web accesible únicamente desde la red local a una infraestructura realmente publicada en Internet, incorporando además conceptos de NAT, DNS, VirtualHosts, IPv4/IPv6, firewalld y auditoría de servicios.

El siguiente objetivo será reforzar la seguridad de la publicación mediante HTTPS, certificados TLS, redirección HTTP → HTTPS y revisión de la configuración de Apache y Tomcat.
