
# 07 - Web Server Hardening

## Objetivo

Aplicar medidas de seguridad sobre los servicios expuestos del laboratorio, reduciendo la superficie de ataque y siguiendo el principio de mínimo privilegio.

El trabajo se centra en el endurecimiento de Apache HTTP Server, SSH y Apache Tomcat, además de la auditoría de servicios, puertos, permisos y reglas de cortafuegos.

## Entorno

- Sistema operativo: Rocky Linux 10.
- Servidor web: Apache HTTP Server.
- Servidor de aplicaciones: Apache Tomcat.
- Cortafuegos: Firewalld.
- Seguridad adicional: SELinux.
- Acceso remoto: OpenSSH.

---

## 1. Auditoría inicial de servicios y superficie de ataque

Antes de aplicar cambios se revisó qué servicios estaban activos y qué puertos permanecían a la escucha.

Comandos utilizados:

```bash
sudo systemctl --type=service --state=running
sudo ss -tulpn
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

Se diferenciaron tres conceptos:

- Servicio activo: el proceso está funcionando.
- Puerto escuchando: el proceso está aceptando conexiones en una dirección y puerto.
- Puerto accesible: el tráfico puede llegar al servicio teniendo en cuenta Firewalld y la configuración de red.

El objetivo fue identificar qué servicios necesitaban exposición y cuáles debían permanecer restringidos.

## 2. Configuración de VirtualHosts en Apache

Se trabajó con VirtualHosts para separar la configuración de los sitios web y controlar qué contenido sirve Apache en función del nombre solicitado.

Se revisó el funcionamiento de:

- VirtualHosts basados en nombre.
- Directiva `ServerName`.
- Directiva `DocumentRoot`.
- Selección del sitio mediante la cabecera HTTP `Host`.
- Comportamiento del VirtualHost por defecto.

También se configuró un VirtualHost por defecto para evitar que las peticiones con nombres de host no reconocidos terminasen sirviendo accidentalmente el sitio principal.

## 3. Reducción de información expuesta por Apache

Se aplicaron directivas para reducir la información que Apache proporciona sobre el servidor.

Configuración utilizada:

```apache
ServerTokens Prod
ServerSignature Off
TraceEnable Off
```

Estas directivas permiten:

- Reducir la información de versión y plataforma mostrada por Apache.
- Evitar que las páginas de error muestren información innecesaria sobre el servidor.
- Deshabilitar el método HTTP TRACE.

También se trabajó en la restricción del acceso a archivos sensibles mediante reglas de configuración.

Ejemplo:

```apache
<FilesMatch "^\.">
    Require all denied
</FilesMatch>
```

## 4. Deshabilitar el listado de directorios

Se revisó el comportamiento de Apache cuando un directorio no contiene un archivo índice.

Se utilizó la opción:

```apache
Options -Indexes
```

De esta forma se evita que Apache muestre automáticamente el contenido de un directorio cuando no existe un documento de inicio.

## 5. Usuario de ejecución y permisos de Apache

Se comprobó el usuario utilizado por los procesos de Apache.

Se revisó la separación entre:

- Proceso principal, ejecutado con privilegios para gestionar el servicio.
- Procesos hijos, ejecutados con el usuario de servicio `apache`.

También se comprobó que el usuario de Apache pudiera leer el contenido web sin disponer de permisos de escritura innecesarios.

Ejemplo de comprobación:

```bash
sudo -u apache touch /var/www/html/test.txt
```

La prueba permitió verificar los permisos efectivos del usuario de servicio sobre el directorio web.

## 6. SELinux y control de acceso obligatorio

Se trabajó con SELinux como mecanismo de control de acceso obligatorio (MAC).

Se revisaron los contextos de seguridad de los archivos y directorios utilizados por Apache.

Comandos utilizados:

```bash
getenforce
ls -Z /var/www/html
sudo semanage fcontext -l
```

También se practicó la modificación persistente de contextos mediante `semanage fcontext` y su aplicación con `restorecon`.

Ejemplo:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/ruta/web(/.*)?"
sudo restorecon -Rv /ruta/web
```

Se revisaron los registros de auditoría para identificar posibles bloqueos de SELinux:

```bash
sudo ausearch -m AVC -ts recent
```

El objetivo fue comprender cómo SELinux puede impedir determinadas operaciones aunque los permisos tradicionales de Linux parezcan correctos.

## 7. ModSecurity y WAF

Se estudiaron los conceptos de Web Application Firewall (WAF) y su relación con el cortafuegos del sistema.

Se diferenciaron las funciones de ambos mecanismos:

**Firewalld**
- Controla el tráfico de red.
- Permite o bloquea conexiones en función de direcciones, puertos y protocolos.
- Restringe el acceso a servicios como SSH o Tomcat.

**ModSecurity**
- Analiza peticiones HTTP.
- Puede detectar patrones relacionados con ataques web.
- Permite aplicar reglas para identificar o bloquear peticiones maliciosas.

Se revisaron ejemplos de amenazas:

- SQL Injection.
- Cross-Site Scripting (XSS).
- Path Traversal.
- Peticiones HTTP maliciosas.

Se estudió su posible integración con Apache y OWASP Core Rule Set (CRS).

**Estado:** concepto estudiado. Instalación y configuración de ModSecurity pendientes.

## 8. Hardening de SSH

Se auditó y endureció el acceso remoto SSH para reducir la posibilidad de accesos no autorizados.

### 8.1. Auditoría de la configuración inicial

Se revisaron los parámetros efectivos de SSH:

```bash
sudo sshd -T
```

Este comando permite consultar la configuración que realmente está utilizando el servicio, teniendo en cuenta los valores configurados y los valores por defecto.

Se revisaron especialmente:

- `PermitRootLogin`
- `PasswordAuthentication`
- `PubkeyAuthentication`
- `MaxAuthTries`
- `X11Forwarding`

### 8.2. Restricción del acceso SSH mediante Firewalld

Se eliminó el servicio SSH general de la zona pública:

```bash
sudo firewall-cmd --permanent --remove-service=ssh
```

Posteriormente se añadió una regla enriquecida (*rich rule*) para permitir conexiones SSH únicamente desde la red local `192.168.1.0/24`:

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="22" protocol="tcp" accept'
```

Se aplicaron los cambios:

```bash
sudo firewall-cmd --reload
```

Y se comprobó la configuración:

```bash
sudo firewall-cmd --zone=public --list-all
```

Configuración final relevante:

- HTTP: permitido.
- HTTPS: permitido.
- SSH TCP/22: permitido únicamente desde `192.168.1.0/24`.
- Tomcat TCP/8080: no expuesto mediante Firewalld.

### 8.3. Endurecimiento de la autenticación SSH

Se aplicaron medidas para reducir los métodos de acceso y limitar los intentos de autenticación.

Configuración efectiva final comprobada con `sshd -T`:

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
maxauthtries 3
x11forwarding no
```

Medidas aplicadas:

- Deshabilitar el acceso directo mediante `root`.
- Deshabilitar la autenticación mediante contraseña.
- Mantener habilitada la autenticación mediante claves públicas.
- Reducir el número máximo de intentos de autenticación a tres.
- Deshabilitar el reenvío gráfico X11, al no ser necesario en el servidor.

### 8.4. Comprobación de permisos de las claves SSH

Se revisaron los permisos del directorio SSH del usuario `Admin` y del archivo `authorized_keys`.

Comando:

```bash
sudo ls -la /home/Admin/.ssh/
```

Permisos comprobados:

```text
.ssh          700
authorized_keys 600
```

También se identificó la clave pública autorizada mediante:

```bash
sudo ssh-keygen -lf /home/Admin/.ssh/authorized_keys
```

### 8.5. Verificación final

Se volvió a consultar la configuración efectiva:

```bash
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|x11forwarding)'
```

El resultado permitió comprobar que los parámetros de seguridad estaban aplicados.

## 9. Hardening de Apache Tomcat

Se aplicaron medidas para reducir la superficie de ataque de Tomcat y limitar los permisos del usuario de servicio.

### 9.1. Eliminación de aplicaciones predeterminadas

Se identificaron aplicaciones web que no eran necesarias para el funcionamiento del laboratorio.

Se eliminaron las aplicaciones administrativas:

- Manager.
- Host Manager.

También se retiró la aplicación ROOT predeterminada.

El objetivo fue reducir los componentes disponibles y evitar mantener aplicaciones administrativas innecesarias.

### 9.2. Restricción de permisos del directorio webapps

Se revisaron los permisos del directorio `webapps`:

```bash
sudo chown root:tomcat /var/lib/tomcat/webapps
sudo chmod 750 /var/lib/tomcat/webapps
```

Se buscó que Tomcat pudiera acceder a las aplicaciones sin disponer de permisos innecesarios para modificar su contenido.

### 9.3. Permisos de la aplicación desplegada

Se ajustaron los propietarios y permisos de la aplicación:

```bash
sudo chown -R root:tomcat /var/lib/tomcat/webapps/empresa-web
```

Permisos aplicados:

- Directorios: `750`.
- Archivos: `640`.

De esta forma, el usuario de servicio `tomcat` puede leer el contenido de la aplicación, pero no modificar su código.

### 9.4. Protección de los logs

Se revisaron los permisos de los registros de Tomcat para restringir su acceso:

```bash
sudo chown tomcat:tomcat /var/log/tomcat
sudo chmod 750 /var/log/tomcat
```

Los archivos de log se mantuvieron con permisos restrictivos, evitando que usuarios no autorizados pudieran acceder a ellos.

### 9.5. Configuración de UMask

Se configuró una máscara de permisos para los archivos creados por el servicio Tomcat mediante un override de systemd.

Valor utilizado:

```ini
UMask=0027
```

Se verificó la configuración efectiva mediante:

```bash
sudo systemctl show tomcat -p UMask
```

También se revisó la máscara del proceso Java a través de `/proc`.

### 9.6. Directorios temporales y de trabajo

Se revisaron los directorios `work` y `temp` de Tomcat, comprobando que el usuario de servicio pudiera escribir en ellos para el funcionamiento normal del servidor.

Se mantuvieron permisos adecuados para evitar conceder acceso de escritura innecesario sobre el resto de la instalación.

### 9.7. Restricción de conectores y puertos

Se revisó la configuración de conectores en `server.xml`.

Se aplicaron las siguientes medidas:

- Conector HTTP 8080 limitado a `127.0.0.1`.
- Conector AJP 8009 deshabilitado.
- Conector HTTPS 8443 deshabilitado al no ser necesario en esta arquitectura.
- Puerto de shutdown 8005 deshabilitado.

Configuración del conector HTTP:

```xml
<Connector
    address="127.0.0.1"
    port="8080"
    protocol="HTTP/1.1"
/>
```

Deshabilitación del puerto de shutdown:

```xml
<Server port="-1" shutdown="SHUTDOWN">
```

El objetivo fue mantener Tomcat accesible únicamente desde el propio servidor, utilizando Apache como punto de entrada para las peticiones web.

## 10. Verificación final del hardening de Tomcat

Se comprobaron los puertos relevantes:

```bash
sudo ss -lntp | grep -E ':(8080|8005|8009|8443)\b'
```

Resultado esperado:

| Puerto | Estado |
|---|---|
| 8080 | Escuchando únicamente en 127.0.0.1 |
| 8005 | Deshabilitado |
| 8009 | Deshabilitado |
| 8443 | Deshabilitado |

Se comprobó que la aplicación ROOT ya no estaba disponible:

```bash
curl -I http://127.0.0.1:8080/
```

Resultado:

```text
HTTP/1.1 404
```

Se verificó que la aplicación propia continuaba funcionando:

```bash
curl -I http://127.0.0.1:8080/empresa-web/
```

Resultado:

```text
HTTP/1.1 200
```

Por último, se comprobó el funcionamiento de Apache como proxy inverso hacia Tomcat:

```bash
curl -I -H 'Host: webapp.local' http://127.0.0.1/empresa-web/
```

Resultado:

```text
HTTP/1.1 200
Server: Apache
```

## 11. Arquitectura final

La arquitectura resultante mantiene Apache como punto de entrada y Tomcat como servidor de aplicaciones interno.

```text
                 CLIENTE
                    |
                    | HTTP / HTTPS
                    v
          APACHE HTTP SERVER
             Puerto 80/443
                    |
                    | Reverse Proxy
                    v
              TOMCAT
          127.0.0.1:8080
                    |
                    v
              empresa-web
```

Tomcat no está publicado directamente en la red. Las peticiones externas llegan a Apache, que las reenvía a Tomcat mediante el proxy inverso.

## 12. Principios de seguridad aplicados

Durante este bloque se trabajaron los siguientes principios:

1. **Reducción de superficie de ataque:** eliminación de aplicaciones y servicios innecesarios.
2. **Mínimo privilegio:** restricción de permisos de archivos y directorios.
3. **Separación de privilegios:** ejecución de Tomcat mediante un usuario de servicio sin privilegios administrativos.
4. **Control de exposición:** restricción de SSH a la red local y Tomcat a localhost.
5. **Autenticación segura:** uso de claves SSH y deshabilitación del acceso directo de root y de las contraseñas.
6. **Defensa en profundidad:** combinación de Firewalld, SELinux y configuración de los servicios.
7. **Reducción de información:** limitación de la información expuesta por Apache.
8. **Verificación:** comprobación de los cambios mediante comandos y pruebas de conectividad.

---

## Estado del laboratorio

| Área | Estado |
|---|---|
| Auditoría de servicios y puertos | Realizado |
| Hardening de Apache | Realizado |
| Configuración de VirtualHosts | Realizado |
| Permisos y usuario de Apache | Realizado |
| SELinux | Realizado |
| Restricción SSH mediante Firewalld | Realizado |
| Hardening de autenticación SSH | Realizado |
| Permisos de claves SSH | Verificado |
| Hardening de Tomcat | Realizado |
| Restricción de conectores Tomcat | Realizado |
| Verificación de aplicación y proxy | Realizado |
| ModSecurity / WAF | Estudiado; instalación pendiente |
