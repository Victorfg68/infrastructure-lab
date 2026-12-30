
# 06 - Internet Publication & Networking

Prácticas de configuración de red y publicación de servicios web en Internet utilizando Rocky Linux, VMware, Apache HTTP Server y Tomcat.

## Objetivos

- Comprender las diferencias entre NAT y Bridged en VMware.
- Configurar la conectividad de una máquina virtual dentro de la red local.
- Identificar la diferencia entre IP privada, IP pública y CG-NAT.
- Configurar la redirección de puertos (Port Forwarding).
- Publicar un servidor Apache desde Internet.
- Comprender la relación entre DNS y VirtualHosts.
- Analizar cabeceras HTTP y el mecanismo SNI de HTTPS.
- Diferenciar IPv4 e IPv6.
- Comprobar la exposición de servicios y puertos mediante firewalld.
- Analizar el tráfico externo mediante los logs de Apache.

---

## 1. Publicación del servidor en Internet

Hasta este punto, el laboratorio funcionaba principalmente dentro de la red local.

La arquitectura inicial era:

```text
Internet
   |
 Router
   |
Rocky Linux
   |
Apache :80
   |
Tomcat :8080
   |
Aplicación
```

Para permitir el acceso desde Internet fue necesario configurar:

- La red de la máquina virtual.
- La dirección IP privada del servidor.
- La IP pública del router.
- NAT y Port Forwarding.
- El firewall del servidor.

## 2. VMware: NAT vs Bridged

Inicialmente, la máquina virtual Rocky Linux utilizaba el modo NAT de VMware.

### NAT

En este modo, VMware crea una red privada independiente para las máquinas virtuales.

```text
Internet
   |
 Router
   |
 Windows
   |
VMware NAT
   |
Rocky Linux
```

Ejemplo de direccionamiento:

```text
Windows → 192.168.1.x
Rocky   → 192.168.204.x
```

La máquina virtual utiliza una dirección perteneciente a la red privada de VMware, diferente de la red LAN física.

Esto introduce una capa adicional de NAT.

### Bridged

Posteriormente se cambió la configuración de red de VMware a Bridged.

La máquina virtual pasa a comportarse como otro dispositivo conectado directamente a la red local.

```text
       Router
          |
    +-----+-----+
    |           |
 Windows      Rocky Linux
```

Configuración utilizada en el laboratorio:

```text
Rocky Linux → <IP_PRIVADA_SERVIDOR>/24
Gateway     → <GATEWAY_LAN>
```

Se configuró una reserva DHCP en el router para mantener la misma dirección IP privada del servidor.

La principal ventaja de Bridged es que simplifica la publicación de servicios, ya que la máquina virtual se encuentra directamente en la LAN.

## 3. IP pública y CG-NAT

Para publicar un servidor desde Internet es necesario que el router sea accesible desde una dirección IP pública.

Se comparó la IP pública observada desde Internet con la dirección WAN mostrada en el router.

Comando utilizado:

```bash
curl -4 ifconfig.me
```

Inicialmente, la dirección WAN del router pertenecía al rango utilizado por CG-NAT:

```text
100.64.0.0/10
```

Esto indicaba que existía otro NAT fuera de nuestra red local:

```text
Servidor
   |
 Router
   |
CG-NAT del operador
   |
 Internet
```

En esta situación, configurar una regla de Port Forwarding en el router no es suficiente, porque el tráfico también atraviesa el NAT del operador.

Posteriormente se desactivó CG-NAT con el operador.

La dirección WAN del router pasó a coincidir con la IP pública observada desde Internet:

```text
Router WAN = IP pública
```

Esto permitió publicar servicios del laboratorio mediante reglas de redirección de puertos.

## 4. Port Forwarding / Virtual Server

Para publicar Apache se configuró una regla de NAT en el apartado Virtual Servers del router.

Configuración inicial:

| Parámetro | Valor |
|---|---|
| Interfaz WAN | `<INTERFAZ_WAN>` |
| Puerto externo | TCP 80 |
| IP interna | `<IP_PRIVADA_SERVIDOR>` |
| Puerto interno | TCP 80 |

Arquitectura:

```text
Internet
   |
   | TCP 80
   v
Router
   |
   | NAT
   v
<IP_PRIVADA_SERVIDOR>:80
   |
   v
Apache
```

El router tenía habilitada una opción de administración HTTP desde WAN utilizando el puerto 80.

Para poder utilizar ese puerto en Apache se desactivó el acceso HTTP WAN del propio router.

## 5. Primera prueba desde Internet

Se realizó una prueba utilizando un dispositivo conectado mediante datos móviles, evitando así que el acceso se realizase desde la propia red LAN.

Se accedió a la IP pública:

```text
http://<IP_PUBLICA>/
```

Apache respondió correctamente:

```text
Bienvenido a WEB1
```

Esto confirmó el funcionamiento de toda la cadena:

```text
Internet
   |
IP pública
   |
Router
   |
NAT
   |
<IP_PRIVADA_SERVIDOR>:80
   |
Apache
   |
VirtualHost
   |
WEB1
```

Apache dejó de ser únicamente un servidor interno y pasó a estar realmente accesible desde Internet.

## 6. Logs y tráfico real de Internet

Se comprobó que las peticiones externas aparecían en los logs de Apache.

Archivo utilizado:

```bash
/var/log/httpd/web1_access.log
```

Ejemplo de petición:

```text
"GET / HTTP/1.1" 200
```

La dirección IP registrada correspondía al dispositivo externo utilizado para realizar la prueba.

También se observaron peticiones con secuencias como:

```text
"\x16\x03\x01..."
```

que probablemente correspondían a clientes intentando iniciar una conexión TLS/HTTPS contra un puerto HTTP.

Esto permitió observar que un servidor expuesto a Internet puede recibir tráfico que no necesariamente corresponde a usuarios legítimos.

## 7. DNS y VirtualHosts

Se diferenció entre la función de DNS y la de Apache VirtualHosts.

DNS permite asociar un nombre de dominio con una dirección IP:

```text
web.example.com
       |
       v
   IP pública
```

DNS no decide qué aplicación recibe la petición.

Una vez que la petición llega a Apache, este utiliza información de la solicitud HTTP, como la cabecera Host, para seleccionar el VirtualHost correspondiente.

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

## 8. HTTP Host Header

En HTTP/1.1 las peticiones incluyen normalmente una cabecera Host:

```http
GET / HTTP/1.1
Host: web1.example.com
```

Apache utiliza esta cabecera para determinar qué VirtualHost debe atender la petición.

Se realizaron pruebas locales utilizando diferentes valores de Host:

```bash
curl -H "Host: web1.local" http://127.0.0.1/

curl -H "Host: web2.local" http://127.0.0.1/
```

Aunque ambas peticiones utilizan la misma dirección IP (`127.0.0.1`), Apache puede devolver contenidos diferentes porque el valor de Host cambia.

## 9. HTTP Host vs HTTPS SNI

Se diferenciaron dos mecanismos utilizados para identificar el nombre del servidor solicitado.

### HTTP Host

El hostname se transmite dentro de la petición HTTP:

```http
Host: web.example.com
```

### HTTPS SNI

Antes de que exista HTTP cifrado, durante el handshake TLS, el cliente puede enviar el nombre del servidor mediante SNI (Server Name Indication).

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

- SNI: se envía durante el establecimiento de TLS.
- Host: forma parte de la petición HTTP.

Normalmente ambos contienen el mismo hostname, pero son mecanismos diferentes.

## 10. IPv4 vs IPv6

Se revisó la configuración IPv4 e IPv6 de Rocky Linux.

Ejemplos de direcciones:

```text
127.0.0.1
```

Loopback IPv4.

```text
::1
```

Loopback IPv6.

```text
fe80::/10
```

Rango de direcciones IPv6 link-local.

```text
2a0c:...
```

Ejemplo de dirección IPv6 global.

A diferencia de IPv4, IPv6 no necesita NAT para que un dispositivo tenga una dirección global.

Por este motivo, el firewall resulta especialmente importante para controlar qué servicios pueden recibir conexiones desde Internet.

Se decidió no publicar IPv6 del servidor en el laboratorio, manteniéndolo para aprendizaje y uso interno.

## 11. Firewalld: exposición de servicios

Se revisó la configuración del firewall para comprobar qué servicios estaban permitidos desde la red.

Comandos utilizados:

```bash
sudo firewall-cmd --get-active-zones

sudo firewall-cmd --list-all
```

También se consultó una zona concreta:

```bash
sudo firewall-cmd --zone=public --list-all
```

Configuración revisada:

```text
public

interfaces: ens160

services:
  dhcpv6-client
  http
  https
```

Se configuró una regla para permitir SSH únicamente desde la red local:

```bash
sudo firewall-cmd --permanent \
  --add-rich-rule='rule family="ipv4" source address="<RED_LAN>" port port="22" protocol="tcp" accept'
```

Se eliminó la autorización general del servicio SSH:

```bash
sudo firewall-cmd --permanent --remove-service=ssh
```

Se aplicaron los cambios:

```bash
sudo firewall-cmd --reload
```

Resultado esperado de la política revisada:

| Servicio | Acceso |
|---|---|
| HTTP 80 | Público |
| HTTPS 443 | Público |
| SSH 22 | Solo red local |
| Tomcat 8080 | No publicado directamente |
| Cockpit 9090 | No permitido |

## 12. Runtime vs Permanent en firewalld

Se estudió la diferencia entre las configuraciones runtime y permanent.

### Runtime

Son los cambios activos en el firewall en ese momento.

Los cambios realizados únicamente en runtime pueden desaparecer después de reiniciar o recargar la configuración.

### Permanent

Son los cambios guardados de forma persistente.

Para aplicar una modificación permanente se utiliza:

```bash
sudo firewall-cmd --permanent ...
```

Posteriormente se recarga la configuración:

```bash
sudo firewall-cmd --reload
```

Flujo:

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

## 13. Auditoría de servicios y puertos

Se realizó una revisión de los puertos y procesos que estaban escuchando en el servidor.

Comando:

```bash
sudo ss -tulpn
```

Entre los resultados observados:

```text
0.0.0.0:22
[::]:22
*:80
*:8080
[::ffff:127.0.0.1]:8005
```

Interpretación:

| Puerto | Servicio |
|---|---|
| 22 | SSH |
| 80 | Apache HTTP |
| 8080 | Tomcat |
| 8005 | Shutdown de Tomcat |

También se observaron conexiones locales de `chronyd` en el puerto UDP 323.

La auditoría permite identificar qué procesos están escuchando y en qué interfaces.

## 14. Servicio activo vs puerto accesible

Se comprobó que un servicio activo no implica necesariamente que sea accesible desde Internet.

Se revisó el estado de Tomcat:

```bash
sudo systemctl status tomcat
```

Y sus puertos de escucha:

```bash
sudo ss -lntp | grep 8080
```

Hay que diferenciar tres conceptos:

```text
Servicio activo
      |
      v
Puerto escuchando
      |
      v
Firewall y NAT
      |
      v
Accesibilidad desde la red
```

Por ejemplo, Tomcat puede estar funcionando y escuchando en el puerto 8080, pero firewalld puede bloquear las conexiones externas.

Esto permite mantener Apache como punto de entrada público y evitar publicar directamente Tomcat.

## 15. Servicios activos

Se revisaron los servicios que se encontraban en ejecución:

```bash
sudo systemctl --type=service --state=running
```

Entre los servicios observados:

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

Se comprobó que un servicio activo no significa necesariamente que esté expuesto a Internet.

Es necesario diferenciar entre:

- Servicio en ejecución.
- Proceso escuchando en un puerto.
- Puerto permitido por el firewall.
- Puerto accesible desde Internet.

## 16. Arquitectura del laboratorio

La arquitectura inicial de publicación quedó organizada de la siguiente manera:

```text
                  INTERNET
                     |
                     | TCP 80 / 443
                     v
               +-------------+
               |   Router    |
               |  NAT / WAN  |
               +------+------+
                      |
              <IP_PRIVADA_SERVIDOR>
                      |
                      v
             +-----------------+
             |   Rocky Linux   |
             |                 |
             |    Firewalld    |
             |        |        |
             |        v        |
             | Apache HTTP/S   |
             |        |        |
             |        | Proxy  |
             |        v        |
             |     Tomcat      |
             |        |        |
             |        v        |
             |  empresa-web    |
             +-----------------+
```

Tomcat no se publica directamente: Apache actúa como punto de entrada y comunica las peticiones con la aplicación desplegada en Tomcat.

---

## 17. Configuración de DNS dinámico con DuckDNS

Para acceder al laboratorio desde Internet se utilizó DuckDNS.

Dominio configurado:

```text
<DOMINIO_DDNS>
```

Como la conexión utiliza una IP pública dinámica, la dirección puede cambiar.

DuckDNS permite asociar el dominio con la IP pública actual.

Aspectos comprobados:

- El dominio debe resolver a la IP pública correcta.
- Si cambia la IP pública, es necesario actualizar el registro DNS.
- La resolución DNS y la conectividad de los puertos son aspectos diferentes.
- Un dominio puede resolver correctamente y, aun así, el servidor no ser accesible si el router o el firewall bloquean la conexión.

## 18. Configuración final de red y publicación de Apache

Se preparó el router para permitir el acceso externo a Apache mediante HTTP y HTTPS.

Configuración de redirección de puertos:

| Puerto externo | Destino | Servicio |
|---|---|---|
| TCP 80 | `<IP_PRIVADA_SERVIDOR>:80` | HTTP |
| TCP 443 | `<IP_PRIVADA_SERVIDOR>:443` | HTTPS |

La máquina Rocky Linux mantiene una dirección IP reservada dentro de la red local.

### Firewalld

Se comprobó que HTTP y HTTPS estaban permitidos en la zona `public`.

Servicios:

```text
dhcpv6-client
http
https
```

También se comprobó que Tomcat no estaba publicado directamente y que el puerto 8080 permanecía accesible únicamente desde localhost en la arquitectura final documentada.

### Arquitectura de publicación final

```text
Cliente externo
      |
      v
IP pública / DuckDNS
      |
      v
Router
      |
      | TCP 443
      v
Rocky Linux
      |
      v
Apache HTTPS
      |
      v
Tomcat 127.0.0.1:8080
      |
      v
Aplicación web
```

## Conocimientos y prácticas realizadas

- Configuración de redes virtuales VMware NAT y Bridged.
- Direccionamiento IPv4 e IPv6.
- Identificación de CG-NAT y comprobación de IP pública.
- Configuración de NAT y Port Forwarding en router.
- Publicación de Apache desde Internet.
- Configuración y comprobación de DNS dinámico con DuckDNS.
- Relación entre DNS, HTTP Host y Apache VirtualHosts.
- Diferencias entre HTTP Host y HTTPS SNI.
- Análisis de logs de acceso de Apache con tráfico externo real.
- Revisión de puertos y servicios con `ss` y `systemctl`.
- Configuración y auditoría de reglas firewalld.
- Restricción del acceso SSH a la red local.
- Diferenciación entre servicios activos, puertos escuchando y servicios accesibles desde Internet.
- Diseño de una arquitectura donde Apache actúa como frontal y Tomcat permanece sin publicación directa.
