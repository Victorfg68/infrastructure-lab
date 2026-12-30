# Publicación del servidor en Internet y redes

VMware NAT/Bridged, CG-NAT, port forwarding, DNS, Host/SNI, IPv4/IPv6, firewalld y auditoría de puertos.

> Documentación de prácticas realizadas en un laboratorio personal virtualizado. Los comandos, rutas y resultados se conservan según los apuntes originales; los datos de red identificativos se han sustituido por marcadores genéricos.


## Publicación del servidor en Internet

Hasta este momento el laboratorio funcionaba principalmente dentro de la red local.
La arquitectura era:
Internet
```
│
```
Router
```
│
```
Rocky Linux
```
│
```
Apache :80
```
│
```
Tomcat :8080
```
│
```
Aplicación
Para poder acceder al servidor desde Internet fue necesario configurar correctamente:
la red de la máquina virtual;
la IP privada del servidor;
la IP pública del router;
el NAT/port forwarding;
el firewall del servidor.

## VMware: NAT vs Bridged

Inicialmente la máquina Rocky utilizaba NAT en VMware.
En ese modo:
Internet
```
│
```
Router
```
│
```
Windows
```
│
```
VMware NAT
```
│
```
Rocky Linux
Rocky tenía una IP perteneciente a una red privada de VMware, diferente de la red LAN real.
Por ejemplo:
```
Windows → <RED_LAN>
Rocky   → <RED_NAT_VMWARE>
```
Esto introduce una capa adicional de NAT.

#### Modo Bridged

Posteriormente se cambió VMware a Bridged.
La máquina virtual pasó a comportarse como otro dispositivo de la red local:
Router
```
│
├── Windows
│
└── Rocky Linux
```
Rocky obtuvo una IP de la misma red LAN:
```
Rocky → <IP_PRIVADA_SERVIDOR>/24
Gateway → <GATEWAY_LAN>
```
Se configuró una reserva DHCP en el router para que la máquina Rocky conserve esa IP.

#### Ventaja

La arquitectura resulta mucho más sencilla:
Internet
```
│
```
Router
```
│
<IP_PRIVADA_SERVIDOR>
│
```
Rocky

## IP pública y CG-NAT

Para publicar un servidor desde Internet es necesario que el router sea realmente accesible desde Internet.
Se comparó:
```
curl -4 ifconfig.me
```
con la dirección WAN mostrada por el router.
Inicialmente la dirección WAN del router pertenecía a un rango de CG-NAT:
100.64.0.0/10
y la IP pública observada desde Internet era diferente.
Esto significa que existía otro NAT situado fuera de nuestra red:
Servidor
```
↓
```
Router
```
↓
```
CG-NAT del operador
```
↓
```
Internet
En esa situación, un port forwarding normal del router no es suficiente.
Posteriormente se desactivó CG-NAT con el operador.
La IP WAN del router pasó a coincidir con la IP pública:
Router WAN = IP pública
Actualmente:
IP pública → <IP_PUBLICA>
Por tanto, el servidor puede publicarse mediante el router.

## Port Forwarding / Virtual Server

Para publicar Apache se configuró en el router una regla de NAT → Virtual Servers.
Configuración:
WAN:
```
<INTERFAZ_WAN>
```
Puerto externo:
80 TCP
IP interna:
```
<IP_PRIVADA_SERVIDOR>
```
Puerto interno:
80 TCP
Arquitectura:
Internet
```
│
│ TCP 80
▼
```
Router
```
│
│ NAT
▼
<IP_PRIVADA_SERVIDOR>:80
│
▼
```
Apache
El router tenía una opción de acceso HTTP desde WAN utilizando el puerto 80.
Para poder utilizar el puerto 80 para Apache se desactivó el acceso HTTP WAN del propio router.

## Primera prueba desde Internet

Se realizó una prueba utilizando un dispositivo conectado mediante datos móviles, para evitar que la prueba fuese simplemente un acceso desde la propia LAN.
Se accedió a:
```
http://<IP_PUBLICA>/
```
y Apache respondió:
Bienvenido a WEB1
Esto confirmó toda la cadena:
Internet
```
↓
```
IP pública
```
↓
```
Router
```
↓
```
NAT
```
↓
<IP_PRIVADA_SERVIDOR>:80
↓
```
Apache
```
↓
```
VirtualHost
```
↓
```
WEB1
Por tanto, Apache dejó de ser únicamente un servidor interno y pasó a estar realmente expuesto a Internet.

## Logs y tráfico real de Internet

La petición externa apareció en:
```
/var/log/httpd/web1_access.log
```
Ejemplo:
"GET / HTTP/1.1" 200
La dirección IP registrada correspondía al dispositivo externo.
Esto permitió comprobar que la petición había llegado realmente hasta Apache.
También apareció una petición como:
"\x16\x03\x01..."
con respuesta:
400
Esto probablemente corresponde a un cliente intentando iniciar una conexión TLS/HTTPS contra un puerto HTTP.
Es un ejemplo de algo habitual en un servidor expuesto a Internet:
Un servidor público recibe tráfico que no necesariamente corresponde a usuarios legítimos.

## DNS y VirtualHosts

Se repasó la diferencia entre:
DNS
y:
Apache VirtualHost
DNS realiza:
web.example.com
```
↓
```
IP pública
No decide qué aplicación recibe la petición.
Una vez que la petición llega a Apache, el servidor utiliza información como:
```
Host: web.example.com
```
para seleccionar el VirtualHost correspondiente.
Por ejemplo:
web1.example.com
```
↓
```
DNS
```
↓
<IP_PUBLICA>
↓
```
Apache
```
↓
Host: web1.example.com
↓
```
VirtualHost web1

## Host header

En HTTP/1.1 una petición contiene normalmente:
```
GET / HTTP/1.1
Host: web1.example.com
```
Apache utiliza el Host para determinar qué VirtualHost debe utilizar.
Por eso pudimos comprobar localmente:
```
curl -H "Host: web1.local" http://127.0.0.1/
```
y:
```
curl -H "Host: web2.local" http://127.0.0.1/
```
Aunque ambas peticiones utilizan:
```
127.0.0.1
```
Apache puede servir contenidos diferentes porque el Host es diferente.

## HTTP Host vs HTTPS SNI

Se diferenciaron dos conceptos importantes.

#### HTTP

El hostname se transmite mediante:
```
Host: web.example.com
```

#### HTTPS

Antes de que exista HTTP cifrado, durante el handshake TLS el cliente puede enviar:
SNI
(Server Name Indication)
con el hostname solicitado.
Secuencia simplificada:
Cliente
```
│
│ TCP
▼
```
Apache
```
│
│ TLS ClientHello + SNI
▼
```
Apache selecciona certificado/configuración
```
│
▼
```
TLS establecido
```
│
▼
```
HTTP cifrado + Host
Por tanto:
```
SNI  → durante TLS
Host → dentro de HTTP
```
Normalmente contienen el mismo hostname, pero técnicamente son mecanismos diferentes.

## IPv4 vs IPv6 en el servidor

Rocky también tiene IPv6.
Ejemplo de dirección global:
2a0c:5a82:9400:fc01:20c:29ff:fe1f:ec
Y una dirección link-local:
fe80::20c:29ff:fe1f:ec
Conceptos importantes:
```
127.0.0.1
```
→ localhost IPv4
```
::1
```
→ localhost IPv6
fe80::/10
→ IPv6 link-local
2a0c:...
→ IPv6 global
A diferencia de IPv4, IPv6 no necesita NAT para que un dispositivo tenga una dirección global.
Por eso:
En IPv6 el firewall es especialmente importante para controlar qué servicios pueden recibir conexiones desde Internet.
Se decidió no publicar IPv6 del servidor por ahora, manteniéndolo para aprendizaje y uso interno.

## Firewalld: exposición real del servidor

Antes de endurecer el servidor se revisó el firewall con sudo firewall-cmd --get-active-zones y  sudo firewall-cmd --list-all.
Configuración actual:
public
interfaces: ens160
services:
dhcpv6-client
http
https
rich rules:
SSH TCP/22
únicamente desde <RED_LAN>
Tambien se puede especificar la zona: sudo firewall-cmd --zone=public --list-all
Por tanto:
HTTP 80       → público
HTTPS 443     → público
SSH 22        → únicamente LAN
Tomcat 8080   → no permitido por firewalld
Cockpit 9090  → no permitido
La regla SSH es:
```
sudo firewall-cmd --permanent \
```
--add-rich-rule='rule family="ipv4" source address="<RED_LAN>" port port="22" protocol="tcp" accept'
Y se eliminó el servicio SSH general:
```
sudo firewall-cmd --permanent --remove-service=ssh
```
Después:
```
sudo firewall-cmd --reload
```
Sudo firewall-cm –list-all
Para listar

## Runtime vs Permanent en firewalld

Se diferenció entre:
runtime
y:
permanent
Los cambios realizados únicamente sobre la configuración runtime pueden desaparecer después de reiniciar.
Para hacerlos persistentes:
```
firewall-cmd --permanent ...
```
Después se aplica la configuración:
```
firewall-cmd --reload
```
Conceptualmente:
Configuración permanente
```
↓
```
reload
```
↓
```
Configuración runtime
```
↓
```
firewall activo

## Auditoría de servicios y puertos

Antes de modificar servicios se realizó una auditoría.
Comando:
```
sudo ss -tulpn
```
Resultado relevante:
```
0.0.0.0:22
[::]:22
*:80
*:8080
[::ffff:127.0.0.1]:8005
```
Interpretación:
```
22   → SSH
80   → Apache
8080 → Tomcat
8005 → shutdown de Tomcat
```
También aparecieron:
```
127.0.0.1:323
::1:323
```
correspondientes a chronyd.
El puerto UDP 323 es el puerto estándar utilizado por NTP/chrony.

## Tomcat está escuchando en 8080

Tomcat actualmente escucha:
```
*:8080
```
Esto significa que el proceso está preparado para aceptar conexiones en todas las interfaces.
Pero eso no significa necesariamente que Internet pueda acceder a él.
Hay dos capas:
Tomcat
```
↓
```
escucha en :8080
```
↓
```
firewalld
```
↓
```
¿permite la conexión?
Actualmente firewalld no permite públicamente el puerto 8080.
Por tanto:
```
Internet → :8080 → bloqueado
Apache → localhost:8080 → permitido
```
Esto es un ejemplo de defensa en profundidad.
Más adelante podemos mejorar aún más la arquitectura haciendo que Tomcat escuche únicamente en localhost, de forma que ni siquiera la red local pueda conectarse directamente a él.

## Servicios activos

Se revisaron los servicios activos:
```
sudo systemctl --type=service --state=running
```
Entre ellos:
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
Importante:
Que un servicio esté activo no significa que esté expuesto a Internet.
Hay que distinguir:
Servicio activo
≠
Puerto escuchando
≠
Puerto accesible desde Internet
Por ejemplo:
Tomcat activo
```
↓
```
8080 escuchando
```
↓
```
firewalld bloquea 8080
```
↓
```
no está públicamente accesible
Por eso la auditoría debe hacerse por capas.

## systemctl vs ss

Dos preguntas diferentes:

#### ¿Está funcionando el servicio?

```
systemctl status tomcat
```

#### ¿Está escuchando algún proceso en un puerto?

```
ss -lntp
```
Por ejemplo:
```
systemctl status tomcat
```
puede indicar:
active (running)
mientras:
```
ss -lntp | grep 8080
```
indica:
```
*:8080
```
Para determinar si además es accesible desde Internet necesitamos añadir otra capa:
firewalld + router/NAT

## Arquitectura actual del laboratorio

La arquitectura actual es:
INTERNET
```
│
│ TCP 80
▼
```
┌─────────────┐
```
│    Router   │
│ NAT / WAN   │
└──────┬──────┘
│
<IP_PRIVADA_SERVIDOR>
│
▼
```
┌─────────────────┐
```
│   Rocky Linux   │
│                 │
│    Firewall     │
│       │         │
│       ▼         │
│ Apache :80      │
│       │         │
│       │ Proxy   │
│       ▼         │
│ Tomcat :8080   │
│       │         │
│       ▼         │
│ empresa-web    │
└─────────────────┘
```
Tomcat no está publicado directamente.


## Reglas de redirección de puertos

| Puerto externo | Destino | Servicio |
| --- | --- | --- |
| TCP 80 | 192.168.1.131:80 | HTTP |
| TCP 443 | 192.168.1.131:443 | HTTPS |
