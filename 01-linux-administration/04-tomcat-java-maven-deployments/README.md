# Java, Maven y despliegues en Apache Tomcat

## 1. Objetivo de la práctica

En esta práctica se trabajó con el entorno de ejecución Java, Apache Maven y Apache Tomcat para comprender el ciclo básico de construcción y despliegue de una aplicación web Java.

Se creó un proyecto Maven, se configuró para generar un archivo WAR, se comprobó su contenido y posteriormente se desplegó en Tomcat.

El objetivo fue conocer el recorrido completo desde el proyecto fuente hasta la aplicación web disponible a través del servidor.

## 2. Entorno Java

En primer lugar, se comprobó la versión de Java instalada en el sistema:

```bash
java -version
```

El entorno disponía de OpenJDK 21 LTS.

También se verificó la versión del compilador:

```bash
javac -version
```

Se obtuvo la versión 21.0.12.

Java y Javac tienen funciones diferentes:

- `java`: permite ejecutar aplicaciones Java.
- `javac`: compila el código fuente `.java` y genera archivos de bytecode `.class`.

## 3. Apache Maven

Se comprobó la versión de Maven instalada:

```bash
mvn -version
```

El entorno utilizado disponía de:

- Apache Maven 3.9.9.
- Java 21.0.12.

Maven es una herramienta de construcción y gestión de proyectos Java. Permite centralizar diferentes tareas del ciclo de desarrollo:

- Gestión de dependencias.
- Compilación del código fuente.
- Ejecución de pruebas.
- Empaquetado de aplicaciones.
- Generación de artefactos como archivos JAR y WAR.

El archivo principal de configuración de un proyecto Maven es `pom.xml`, donde se definen sus características, dependencias y opciones de construcción.

## 4. Conceptos básicos de Maven

Durante la creación del proyecto se trabajó con los principales identificadores utilizados por Maven:

```xml
<groupId>com.victor.lab</groupId>
<artifactId>empresa</artifactId>
<version>1.0-SNAPSHOT</version>
```

Estos elementos permiten identificar el proyecto y el artefacto generado.

### groupId

Identifica el grupo u organización al que pertenece el proyecto.

Ejemplos:

```text
com.victor.lab
com.empresa
com.fujitsu
```

### artifactId

Identifica el nombre del proyecto o artefacto.

En nuestro caso:

```text
empresa
```

Maven utiliza este identificador para nombrar el artefacto generado.

### version

Identifica la versión del proyecto.

Durante la práctica se utilizó:

```text
1.0-SNAPSHOT
```

En un proyecto con versiones publicadas podría utilizarse, por ejemplo:

```text
2.4.1
```

### package

También se repasó el concepto de paquete Java, utilizado para organizar las clases dentro del proyecto.

Por ejemplo:

```text
com.victor.lab
```

## 5. Diferencias entre JAR y WAR

Durante la práctica se estudiaron los dos formatos de empaquetado habituales en proyectos Java.

### JAR (Java Archive)

Un archivo JAR puede contener:

- Clases Java compiladas.
- Dependencias.
- Recursos.
- Metadatos.
- Archivos de configuración.

Puede utilizarse como biblioteca o como aplicación ejecutable.

Por ejemplo:

```bash
java -jar empresa.jar
```

En determinadas aplicaciones, como las desarrolladas con Spring Boot, el JAR puede incorporar un servidor web embebido, como Tomcat.

Por tanto, un JAR no tiene por qué ser una aplicación web destinada a desplegarse en un Tomcat externo.

### WAR (Web Application Archive)

Un archivo WAR está destinado al empaquetado de aplicaciones web Java para su despliegue en un contenedor web o servidor de aplicaciones compatible, como Apache Tomcat.

Ejemplo:

```text
empresa-web.war
```

Su contenido puede incluir:

- `WEB-INF/`
- `META-INF/`
- Páginas JSP.
- Recursos estáticos.
- Clases y dependencias de la aplicación.

## 6. Estructura WEB-INF

Se estudió la estructura de una aplicación web Java y la función del directorio `WEB-INF`.

Ejemplo:

```text
empresa-web/
├── index.jsp
└── WEB-INF/
    └── web.xml
```

`WEB-INF` es un directorio especial de las aplicaciones web Java.

Su contenido no debe ser accesible directamente mediante peticiones HTTP de los usuarios.

Por ejemplo, una petición como:

```text
http://servidor/empresa-web/WEB-INF/web.xml
```

no debe permitir descargar directamente el archivo `web.xml`.

El contenedor web, en este caso Tomcat, se encarga de aplicar esta restricción.

## 7. Creación del proyecto Maven

Inicialmente se creó un proyecto utilizando el arquetipo:

```text
maven-archetype-quickstart
```

Los arquetipos de Maven proporcionan estructuras iniciales para crear proyectos con una organización predefinida.

El proyecto generado tenía una estructura similar a la siguiente:

```text
empresa/
├── pom.xml
└── src/
    ├── main/
    │   └── java/
    └── test/
        └── java/
```

El arquetipo incluye código de ejemplo, por lo que Maven compilaba inicialmente el proyecto de demostración generado.

## 8. Creación de una aplicación web Maven

Posteriormente se creó un proyecto específico para una aplicación web:

```text
empresa-web/
├── pom.xml
└── src/
    └── main/
        └── webapp/
            ├── index.jsp
            └── WEB-INF/
                └── web.xml
```

La carpeta `src/main/webapp/` contiene los recursos de la aplicación web.

Durante el empaquetado, Maven incorpora este contenido al archivo WAR generado.

## 9. Configuración del pom.xml

Se configuró el archivo `pom.xml` de la aplicación web utilizando los siguientes identificadores:

```xml
<groupId>com.victor.lab</groupId>
<artifactId>empresa-web</artifactId>
<version>1.0-SNAPSHOT</version>
<packaging>war</packaging>
```

La directiva:

```xml
<packaging>war</packaging>
```

indica a Maven que el formato de empaquetado del proyecto será WAR.

Por tanto, el resultado de la construcción será un archivo `.war`, preparado para desplegarse en un contenedor web como Tomcat.

## 10. Construcción del proyecto con Maven

Para generar el artefacto de la aplicación se ejecutó:

```bash
mvn package
```

Este comando ejecuta las fases necesarias del ciclo de construcción de Maven hasta llegar a `package`.

De forma simplificada, el proceso incluye:

```text
resources
    ↓
compile
    ↓
testResources
    ↓
testCompile
    ↓
test
    ↓
package
```

Durante nuestra ejecución, Maven indicó que no había código Java que compilar ni pruebas que ejecutar:

```text
No sources to compile
No tests to run
```

Finalmente, se generó el archivo:

```text
target/empresa-web.war
```

También se creó el directorio de trabajo:

```text
target/
├── empresa-web.war
├── empresa-web/
└── maven-archiver/
```

## 11. Inspección del contenido del WAR

Una vez generado el archivo WAR, se comprobó su contenido utilizando el comando:

```bash
jar tf target/empresa-web.war
```

Entre los elementos encontrados estaban:

```text
META-INF/
META-INF/MANIFEST.MF
WEB-INF/
WEB-INF/classes/
WEB-INF/web.xml
index.jsp
META-INF/maven/com.victor.lab/empresa-web/pom.xml
META-INF/maven/com.victor.lab/empresa-web/pom.properties
```

Esta comprobación permitió verificar la estructura interna del paquete y confirmar que contenía los recursos de la aplicación web.

También se consultó directamente el contenido del archivo `index.jsp` sin necesidad de extraer todo el WAR:

```bash
unzip -p target/empresa-web.war index.jsp
```

## 12. Generación del nombre del WAR

Se comprobó cómo Maven determina el nombre del artefacto generado.

Por defecto, utiliza la combinación:

```text
artifactId + version + .war
```

Por ejemplo, con los siguientes valores:

```text
artifactId = empresa
version = 2.4.1
```

El archivo generado sería:

```text
empresa-2.4.1.war
```

Esto explica por qué en los entornos empresariales es habitual recibir artefactos con el nombre de la aplicación y su versión, en lugar de un nombre genérico como `empresa.war`.

## 13. Despliegue del WAR en Apache Tomcat

Una vez generado el artefacto, se realizó su despliegue en Tomcat copiándolo al directorio de aplicaciones:

```bash
cp target/empresa-web.war /var/lib/tomcat/webapps/
```

Se comprobó la configuración del elemento `Host` de Tomcat:

```xml
<Host name="localhost"
      appBase="webapps"
      unpackWARs="true"
      autoDeploy="true">
```

Esta configuración indica que:

- `appBase="webapps"` establece el directorio donde Tomcat busca las aplicaciones.
- `unpackWARs="true"` permite descomprimir automáticamente los archivos WAR.
- `autoDeploy="true"` permite detectar cambios y nuevos despliegues en el directorio de aplicaciones mientras Tomcat está funcionando.

Después de copiar el WAR, Tomcat detectó automáticamente el nuevo artefacto.

En los registros se identificaron mensajes relacionados con:

```text
HostConfig.deployWAR
```

y:

```text
Deployment of web application archive
```

Estos mensajes permitieron comprobar que Tomcat había procesado el archivo WAR.

## 14. Descompresión automática del WAR

Al tener configurado:

```xml
unpackWARs="true"
```

Tomcat descomprimió automáticamente el archivo WAR y creó un directorio con el mismo nombre de la aplicación.

La estructura resultante fue:

```text
/var/lib/tomcat/webapps/
├── empresa-web.war
└── empresa-web/
```

Dentro del directorio desplegado se encontraba la estructura de la aplicación:

```text
empresa-web/
├── index.jsp
├── META-INF/
└── WEB-INF/
    └── web.xml
```

Esto permite a Tomcat acceder a los recursos de la aplicación durante su ejecución.

## 15. Context Path de la aplicación

Se comprobó la relación entre el nombre del archivo WAR y el contexto de la aplicación.

En este caso, el archivo:

```text
empresa-web.war
```

determina normalmente el siguiente contexto:

```text
/empresa-web
```

Por tanto, la aplicación queda disponible mediante:

```text
http://localhost:8080/empresa-web/
```

El nombre del WAR permite a Tomcat identificar el contexto de despliegue cuando no se ha definido uno diferente mediante una configuración específica.

## 16. Despliegue automático y actualización de aplicaciones

Durante la práctica se modificó y reemplazó el archivo WAR para comprobar cómo reaccionaba Tomcat ante un cambio en el artefacto desplegado.

En los registros se observaron los mensajes:

```text
HostConfig.undeploy
```

seguidos de:

```text
HostConfig.deployWAR
```

Este comportamiento está relacionado con la configuración:

```xml
autoDeploy="true"
```

En nuestro laboratorio, el flujo observado fue:

```text
Copiar o reemplazar WAR
        ↓
Tomcat detecta el cambio
        ↓
Undeploy de la aplicación anterior
        ↓
Deploy del nuevo WAR
        ↓
Aplicación disponible
```

Esto permite actualizar una aplicación mediante la sustitución de su artefacto en el directorio de despliegue, sin realizar manualmente todo el proceso desde la consola de administración.

## 17. Comprobación final del despliegue

Para verificar que la aplicación estaba disponible después del despliegue, se realizó una petición HTTP:

```bash
curl http://localhost:8080/empresa-web/
```

La respuesta obtenida fue:

```html
<html>
<body>
<h2>Hello World desde mi segundo despliegue</h2>
</body>
</html>
```

La respuesta confirmó que Tomcat estaba sirviendo el contenido de la aplicación desplegada y que el segundo despliegue se había aplicado correctamente.

## 18. Flujo completo de construcción y despliegue

El proceso realizado durante la práctica puede resumirse de la siguiente manera:

```text
Proyecto Java
      ↓
Configuración Maven (pom.xml)
      ↓
Construcción mediante mvn package
      ↓
Generación de empresa-web.war
      ↓
Copia al directorio webapps de Tomcat
      ↓
Detección automática del artefacto
      ↓
Despliegue de la aplicación
      ↓
Acceso mediante /empresa-web/
      ↓
Comprobación con curl
```

## 19. Conocimientos trabajados

- Comprobación del entorno Java y del compilador Javac.
- Instalación y utilización de Apache Maven.
- Identificación de los elementos principales de `pom.xml`.
- Diferencias entre los formatos JAR y WAR.
- Estructura de una aplicación web Java.
- Función del directorio `WEB-INF`.
- Creación de proyectos mediante arquetipos Maven.
- Configuración del empaquetado WAR.
- Construcción de aplicaciones mediante `mvn package`.
- Inspección del contenido de archivos WAR.
- Identificación de artefactos y versiones Maven.
- Despliegue de aplicaciones en Apache Tomcat.
- Funcionamiento de `appBase`, `unpackWARs` y `autoDeploy`.
- Relación entre el nombre del WAR y el Context Path.
- Identificación de operaciones de despliegue y actualización en los logs de Tomcat.
- Verificación de aplicaciones web mediante peticiones HTTP con `curl`.

## 20. Permisos del WAR y de la aplicación desplegada

Se comprobaron los permisos y propietarios del archivo WAR y del directorio generado por Tomcat durante el despliegue.

Para consultar los permisos del archivo WAR:

```bash
ls -lh /var/lib/tomcat/webapps/empresa-web.war
```

El resultado obtenido mostraba:

```text
-rw-r--r--. 1 root root ...
```

Por tanto, el archivo WAR pertenecía al usuario y grupo:

```text
root:root
```

A continuación, se consultaron los permisos del directorio desplegado:

```bash
ls -ld /var/lib/tomcat/webapps/empresa-web
```

En este caso, el resultado mostraba:

```text
drwxr-xr-x. 4 tomcat tomcat ...
```

El directorio de la aplicación pertenecía al usuario y grupo `tomcat`.

Esta diferencia está relacionada con el funcionamiento del servicio: Tomcat se ejecuta bajo el usuario `tomcat`, mientras que el archivo WAR se había copiado con propietario `root`.

Es importante distinguir entre el propietario del artefacto desplegado y el propietario de los archivos generados durante el despliegue.

## 21. Arquitectura actual del laboratorio

En este punto, la aplicación se encontraba desplegada directamente en Tomcat y era accesible mediante su conector HTTP en el puerto 8080.

La arquitectura actual era:

```text
              Cliente
                 |
                 | HTTP :8080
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
             empresa-web
                 |
                 v
              index.jsp
```

Como siguiente paso del laboratorio, se planteó incorporar Apache HTTP Server como proxy inverso delante de Tomcat.

La arquitectura prevista sería:

```text
              Cliente
                 |
                 | HTTP :80
                 |
                 v
          +-------------+
          |   Apache    |
          |     :80     |
          +------+------+
                 |
           Reverse Proxy
                 |
                 v
          +-------------+
          |   Tomcat    |
          |    :8080    |
          +------+------+
                 |
                 v
          empresa-web.war
```

De esta forma, Apache recibiría las peticiones de los clientes y las reenviaría a Tomcat, que continuaría encargándose de ejecutar la aplicación Java.

## 22. Archivo principal de configuración: server.xml

Se comenzó a estudiar la configuración principal de Tomcat, ubicada en:

```text
/etc/tomcat/server.xml
```

Para visualizar las líneas de configuración sin comentarios ni líneas vacías se utilizó:

```bash
grep -vE '^[[:space:]]*#|^[[:space:]]*$' /etc/tomcat/server.xml
```

Este comando filtra las líneas que comienzan con `#` y las líneas vacías, facilitando la lectura del archivo.

Se identificó la siguiente estructura jerárquica:

```text
Server
└── Service "Catalina"
    ├── Connector :8080
    └── Engine "Catalina"
        └── Host "localhost"
            └── webapps/
```

Esta estructura permite comprender cómo se organizan los principales componentes de Tomcat.

## 23. Server

Se identificó la configuración del elemento `Server`:

```xml
<Server port="8005" shutdown="SHUTDOWN">
```

El puerto 8005 no corresponde al puerto HTTP utilizado por las aplicaciones.

Está relacionado con el mecanismo de shutdown de Tomcat, que permite solicitar la parada del servidor mediante el puerto de control configurado.

El tráfico HTTP de nuestra instalación se recibe a través del Connector del puerto 8080.

## 24. Service

Dentro de `server.xml` se encontró el siguiente elemento:

```xml
<Service name="Catalina">
```

Un `Service` agrupa los Connectors y el Engine que procesan las peticiones.

En nuestra instalación, la estructura principal es:

```text
Service Catalina
├── Connector :8080
└── Engine Catalina
```

El Connector recibe las conexiones y el Engine se encarga de procesar las peticiones y dirigirlas al Host correspondiente.

## 25. Connector

Se revisó la configuración del Connector HTTP:

```xml
<Connector port="8080"
           protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443"
           maxParameterCount="1000" />
```

Se identificaron los siguientes parámetros:

| Parámetro | Función |
|---|---|
| `port` | Puerto donde Tomcat recibe las conexiones HTTP |
| `protocol` | Protocolo utilizado por el Connector |
| `connectionTimeout` | Tiempo de espera de conexión, expresado en milisegundos |
| `redirectPort` | Puerto HTTPS asociado a determinadas redirecciones |
| `maxParameterCount` | Límite de parámetros procesados en una petición |

En nuestra configuración:

- Puerto HTTP: `8080`.
- Protocolo: `HTTP/1.1`.
- Tiempo de conexión: `20000 ms` (20 segundos).
- Puerto asociado a HTTPS: `8443`.

El Connector HTTPS de ejemplo se encontraba comentado, por lo que todavía no estaba habilitado.

### Restricción de escucha mediante address

También se estudió la configuración del atributo `address`:

```xml
<Connector address="127.0.0.1"
           port="8080"
           protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443"
           maxParameterCount="1000" />
```

El atributo `address` permite especificar la dirección IP local en la que Tomcat escucha las conexiones.

Al utilizar:

```text
127.0.0.1
```

el Connector queda limitado a la interfaz de loopback.

Esto significa que no acepta conexiones directas desde otros equipos de la red, aunque sí permite conexiones desde procesos locales del propio servidor.

Esta configuración resulta adecuada para una arquitectura en la que Apache actúa como proxy inverso local y se comunica con Tomcat a través de `localhost`.

## 26. HTTPS y AJP

Durante la revisión de `server.xml` se localizaron configuraciones de ejemplo para otros tipos de conectores:

- HTTPS mediante el puerto `8443`.
- AJP mediante el puerto `8009`.

Ambas configuraciones se encontraban comentadas.

Por tanto, en el estado actual del laboratorio se utilizaba:

```text
HTTP → Tomcat :8080
```

La incorporación de Apache como proxy inverso permitirá estudiar posteriormente otras posibilidades de comunicación y terminación TLS.

## 27. Engine

Se identificó el elemento `Engine`:

```xml
<Engine name="Catalina" defaultHost="localhost">
```

El Engine constituye el componente encargado de procesar las peticiones recibidas a través de los Connectors y dirigirlas al Host correspondiente.

En nuestra configuración:

- Nombre del Engine: `Catalina`.
- Host predeterminado: `localhost`.

## 28. Host

Se revisó la configuración del Host:

```xml
<Host name="localhost"
      appBase="webapps"
      unpackWARs="true"
      autoDeploy="true">
```

Se analizaron sus principales atributos:

**appBase**

Indica el directorio donde Tomcat busca las aplicaciones desplegadas.

En nuestra instalación corresponde a:

```text
/var/lib/tomcat/webapps/
```

**unpackWARs**

Cuando está establecido en `true`, Tomcat descomprime automáticamente los archivos WAR durante el despliegue.

**autoDeploy**

Permite detectar nuevos archivos WAR y determinados cambios en las aplicaciones mientras Tomcat está funcionando.

Estos parámetros están relacionados directamente con el comportamiento observado durante el despliegue y la actualización de nuestra aplicación `empresa-web`.

## 29. AccessLogValve

Dentro de la configuración del Host se encontró el siguiente componente:

```xml
<Valve className="org.apache.catalina.valves.AccessLogValve"
       directory="logs"
       prefix="localhost_access_log"
       suffix=".txt"
       ... />
```

`AccessLogValve` permite registrar las peticiones HTTP recibidas por Tomcat.

Se identificaron los siguientes parámetros:

- `directory`: directorio donde se almacenan los registros.
- `prefix`: prefijo utilizado para los nombres de los archivos.
- `suffix`: extensión de los archivos de registro.

Durante la práctica se comprobó su funcionamiento realizando diferentes peticiones mediante `curl` y consultando los registros generados.

## 30. StuckThreadDetectionValve

También se encontró la siguiente configuración:

```xml
<Valve className="org.apache.catalina.valves.StuckThreadDetectionValve" />
```

Este componente permite detectar hilos de ejecución que permanecen ocupados durante un periodo de tiempo superior al establecido.

Su finalidad es ayudar a identificar posibles problemas relacionados con peticiones bloqueadas, operaciones lentas o problemas de rendimiento en las aplicaciones.

Es especialmente interesante en entornos middleware donde una petición que permanece demasiado tiempo ocupando un hilo puede afectar a la capacidad de respuesta del servidor.

## 31. Realm y autenticación

En `server.xml` se localizaron las siguientes configuraciones:

```xml
<Realm className="org.apache.catalina.realm.LockOutRealm">
```

Y:

```xml
<Realm className="org.apache.catalina.realm.UserDatabaseRealm"
       resourceName="UserDatabase"/>
```

Estos componentes están relacionados con los mecanismos de autenticación y autorización de Tomcat.

`UserDatabaseRealm` utiliza un recurso de base de datos de usuarios configurado en Tomcat.

`LockOutRealm` proporciona protección frente a intentos repetidos de autenticación fallidos.

Este apartado quedó identificado durante la revisión de la configuración, sin profundizar todavía en su funcionamiento ni realizar cambios sobre él.

## 32. Configuración de ejecución: tomcat.conf

Además de `server.xml`, se revisó el archivo:

```text
/etc/tomcat/tomcat.conf
```

Este archivo contiene variables de entorno utilizadas por la instalación y el servicio Tomcat.

Entre las variables identificadas se encontraban:

```bash
JAVA_HOME="/usr/lib/jvm/jre"
CATALINA_HOME="/usr/share/tomcat"
CATALINA_TMPDIR="/var/cache/tomcat/temp"
SECURITY_MANAGER="false"
```

Estas variables permiten definir rutas y parámetros utilizados durante la ejecución del servidor.

## 33. JAVA_HOME

La variable `JAVA_HOME` indica la ubicación de la instalación Java utilizada por Tomcat.

En nuestra instalación:

```bash
JAVA_HOME="/usr/lib/jvm/jre"
```

El entorno utilizado trabaja con Java 21.

Esta variable permite que los mecanismos de arranque de Tomcat localicen el entorno Java necesario para ejecutar la JVM.

## 34. CATALINA_HOME

La variable `CATALINA_HOME` identifica la ubicación de la instalación de Tomcat.

En nuestro laboratorio:

```bash
CATALINA_HOME="/usr/share/tomcat"
```

Conceptualmente:

```text
CATALINA_HOME
      |
      v
Instalación de Tomcat
```

Representa la ubicación de los componentes de la distribución instalada.

## 35. CATALINA_BASE

Se estudió también el concepto de `CATALINA_BASE`, aunque no estaba definido explícitamente en nuestra instancia actual.

Esta variable permite separar los archivos propios de una instancia de Tomcat de los componentes de su instalación.

De forma conceptual:

```text
CATALINA_HOME
      |
      v
Instalación de Tomcat

CATALINA_BASE
      |
      v
Instancia concreta de Tomcat
```

Esta separación permite utilizar una misma instalación para ejecutar diferentes instancias independientes.

Por ejemplo:

```text
Tomcat
├── DEV
├── PRE
└── PRO
```

Cada instancia puede disponer de su propia configuración, aplicaciones, logs y directorios de trabajo.

## 36. CATALINA_TMPDIR

Se identificó la variable:

```bash
CATALINA_TMPDIR="/var/cache/tomcat/temp"
```

Esta ruta corresponde al directorio temporal utilizado por Tomcat durante su ejecución.

## 37. JAVA_OPTS y memoria de la JVM

Se estudió la variable `JAVA_OPTS`, que permite proporcionar parámetros adicionales a la JVM durante el arranque.

Por ejemplo:

```bash
JAVA_OPTS="-Xms512m -Xmx2048m"
```

Los parámetros principales son:

- `-Xms`: tamaño inicial del heap de Java.
- `-Xmx`: tamaño máximo del heap de Java.

Estos parámetros son importantes para la administración de memoria y el análisis de rendimiento de las aplicaciones Java.

El ejemplo anterior es una configuración ilustrativa para comprender los parámetros, no un cambio aplicado a nuestra instancia.

## 38. Integración de Tomcat con systemd

Para estudiar cómo se inicia y administra Tomcat desde el sistema operativo, se consultó la definición del servicio:

```bash
systemctl cat tomcat
```

Se identificaron las siguientes directivas:

```ini
[Service]
Type=simple
EnvironmentFile=/etc/tomcat/tomcat.conf
Environment="NAME="
EnvironmentFile=-/etc/sysconfig/tomcat
ExecStart=/usr/libexec/tomcat/server start
SuccessExitStatus=143
User=tomcat
```

Esta configuración permite comprender cómo systemd prepara el entorno y ejecuta el servidor Tomcat.

## 39. EnvironmentFile

Se identificó la directiva:

```ini
EnvironmentFile=/etc/tomcat/tomcat.conf
```

Esta instrucción permite que systemd cargue las variables de entorno definidas en el archivo `tomcat.conf`.

También se encontró:

```ini
EnvironmentFile=-/etc/sysconfig/tomcat
```

El guion inicial indica que el archivo es opcional. Si no existe, systemd no considera su ausencia un error que impida iniciar el servicio.

## 40. ExecStart

La directiva:

```ini
ExecStart=/usr/libexec/tomcat/server start
```

define el comando que systemd utiliza para iniciar Tomcat.

El proceso puede representarse de la siguiente manera:

```text
systemd
   |
   v
tomcat.service
   |
   v
/usr/libexec/tomcat/server start
   |
   v
Java
   |
   v
Tomcat
```

Esto permite entender la relación entre el gestor de servicios de Linux y el proceso Java que ejecuta Tomcat.

## 41. Usuario de ejecución

Se identificó la directiva:

```ini
User=tomcat
```

Esto indica que systemd ejecuta el servicio utilizando el usuario del sistema `tomcat`, en lugar de hacerlo como `root`.

Ejecutar servicios con usuarios específicos y privilegios limitados es una medida de seguridad importante, ya que reduce el impacto potencial de una vulnerabilidad en el servicio o en una aplicación desplegada.

## 42. SuccessExitStatus

También se encontró la siguiente directiva:

```ini
SuccessExitStatus=143
```

El código de salida 143 corresponde habitualmente a la terminación de un proceso mediante `SIGTERM`:

```text
128 + 15 = 143
```

Tomcat puede finalizar mediante esta señal durante una parada controlada.

Esta directiva permite que systemd considere ese código de salida como una terminación correcta del servicio.

## 43. Estructura de la instalación de Tomcat

Finalmente, se estudió cómo consultar los archivos instalados por el paquete RPM de Tomcat.

Para ello se utilizó:

```bash
rpm -ql tomcat
```

Este comando muestra los archivos y directorios instalados por el paquete.

Se identificaron las siguientes ubicaciones principales:

### Configuración

```text
/etc/tomcat/
```

Contiene los archivos de configuración de Tomcat, entre ellos:

```text
server.xml
tomcat.conf
tomcat-users.xml
web.xml
context.xml
logging.properties
catalina.properties
conf.d/
```

### Instalación

```text
/usr/share/tomcat/
```

Contiene componentes de la instalación de Tomcat.

### Aplicaciones y datos

```text
/var/lib/tomcat/
```

Dentro de esta ubicación destaca:

```text
/var/lib/tomcat/webapps/
```

Directorio utilizado para alojar las aplicaciones desplegadas.

En nuestro laboratorio se encontraban:

```text
empresa-web.war
empresa-web/
```

### Logs

```text
/var/log/tomcat/
```

Directorio donde se almacenan los registros de Tomcat.

### Temporales y directorios de trabajo

```text
/var/cache/tomcat/
```

Incluye directorios utilizados para archivos temporales y de trabajo, como:

```text
temp/
work/
```

### Integración con systemd

También se identificaron los archivos relacionados con la definición de los servicios:

```text
/usr/lib/systemd/system/tomcat.service
/usr/lib/systemd/system/tomcat@.service
```

El segundo archivo corresponde a una plantilla de servicio que permite gestionar instancias de Tomcat mediante unidades parametrizadas.

## 44. Conocimientos trabajados

- Identificación de propietarios y permisos de archivos WAR y aplicaciones desplegadas.
- Comprensión de la arquitectura cliente-Tomcat.
- Identificación de los componentes principales de `server.xml`.
- Diferencias entre Server, Service, Connector, Engine y Host.
- Configuración de puertos y direcciones de escucha.
- Conceptos de HTTP, HTTPS y AJP.
- Funcionamiento de `AccessLogValve` y `StuckThreadDetectionValve`.
- Introducción a los mecanismos Realm de autenticación.
- Variables de entorno `JAVA_HOME`, `CATALINA_HOME`, `CATALINA_BASE` y `CATALINA_TMPDIR`.
- Parámetros de memoria de la JVM mediante `JAVA_OPTS`.
- Integración de Tomcat con systemd.
- Interpretación de `EnvironmentFile`, `ExecStart`, `User` y `SuccessExitStatus`.
- Identificación de la estructura de instalación de Tomcat en Rocky Linux mediante RPM.

## 45. Comandos RPM útiles para administrar Tomcat

Durante la práctica se utilizaron diferentes opciones de `rpm` para consultar información sobre el paquete de Tomcat y los archivos instalados.

### Consultar la versión instalada

```bash
rpm -q tomcat
```

Permite comprobar si el paquete está instalado y consultar su versión.

### Consultar los archivos instalados

```bash
rpm -ql tomcat
```

Muestra los archivos y directorios instalados por el paquete RPM.

### Consultar información del paquete

```bash
rpm -qi tomcat
```

Permite obtener información detallada del paquete, como versión, arquitectura, descripción y fecha de instalación.

### Averiguar a qué paquete pertenece un archivo

```bash
rpm -qf /ruta/al/archivo
```

Permite identificar qué paquete RPM instaló un archivo concreto.

Este comando resulta especialmente útil cuando se necesita averiguar el origen de un archivo de configuración, un ejecutable o una biblioteca del sistema.

## 46. Gestión de instancias de Tomcat

Durante la revisión de los archivos instalados se identificó la siguiente unidad de systemd:

```text
/usr/lib/systemd/system/tomcat@.service
```

Se trata de una plantilla de servicio que permite gestionar instancias independientes de Tomcat mediante unidades parametrizadas.

Por ejemplo:

```text
tomcat@dev.service
tomcat@pre.service
tomcat@pro.service
```

Cada instancia puede disponer de su propio `CATALINA_BASE`, permitiendo separar configuraciones, aplicaciones, logs y directorios de trabajo.

Esta arquitectura puede utilizarse para mantener diferentes entornos dentro de una misma instalación de Tomcat.

En nuestro laboratorio todavía utilizamos una única instancia, pero se estudió cómo podría organizarse una infraestructura con varios entornos.

## 47. Flujo de desarrollo y despliegue

A partir de las prácticas realizadas con Java, Maven y Tomcat, se identificó el flujo básico de construcción y despliegue de una aplicación web.

El proceso realizado manualmente en el laboratorio fue:

```text
Código fuente
      ↓
Proyecto Maven
      ↓
mvn package
      ↓
empresa-web.war
      ↓
/var/lib/tomcat/webapps/
      ↓
Tomcat detecta el WAR
      ↓
Undeploy / Deploy
      ↓
Aplicación disponible
```

Este procedimiento reproduce de forma simplificada algunas de las etapas habituales en los procesos de despliegue de aplicaciones empresariales.

### Evolución hacia CI/CD

En entornos profesionales, este proceso puede automatizarse mediante herramientas de integración y entrega continua.

Un flujo habitual puede incluir:

```text
Desarrollador
      ↓
Git
      ↓
Jenkins / CI
      ↓
Maven
      ↓
Generación del WAR
      ↓
Despliegue
      ↓
DEV / PRE / PRO
```

En estos procesos pueden existir etapas de validación y aprobación manual antes de promover una aplicación al siguiente entorno.

Este flujo queda identificado como objetivo de aprendizaje para futuras prácticas de automatización y CI/CD.

## 48. Separación de entornos: DEV, PRE y PRO

Se estudiaron los conceptos de separación de entornos utilizados habitualmente en el ciclo de vida de las aplicaciones.

Una organización puede disponer de diferentes entornos:

### DEV (Desarrollo)

Utilizado para desarrollar aplicaciones, realizar pruebas iniciales y validar cambios.

### PRE (Preproducción)

Entorno destinado a realizar pruebas y validaciones en condiciones similares a producción.

### PRO (Producción)

Entorno donde se ejecutan las aplicaciones utilizadas por los usuarios finales.

El flujo habitual de promoción puede representarse así:

```text
DEV
  ↓
PRE
  ↓
PRO
```

En organizaciones grandes pueden existir diferentes pipelines o varias etapas dentro de un mismo pipeline.

La promoción entre entornos puede incluir validaciones técnicas y aprobaciones antes de continuar con el despliegue.

## 49. Arquitectura web con base de datos

También se estudió cómo una aplicación web puede incorporar una base de datos como parte de su arquitectura.

Una arquitectura básica puede organizarse de la siguiente manera:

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
Aplicación
   |
   v
MySQL
```

En esta estructura:

- Apache recibe las peticiones HTTP.
- Tomcat ejecuta la aplicación Java.
- La aplicación utiliza MySQL para almacenar y consultar información.

### Separación de la infraestructura

En entornos empresariales, la base de datos no tiene por qué estar instalada en el mismo servidor que Apache o Tomcat.

Una arquitectura con infraestructura separada podría organizarse así:

```text
              +----------+
              |  Apache  |
              +----------+
                   |
                   v
              +----------+
Cliente ----> |  Tomcat  |
              +----------+
                   |
                   v
              +----------+
              | Servidor |
              |    BD    |
              |  MySQL   |
              +----------+
```

La separación de los componentes permite organizar la infraestructura teniendo en cuenta diferentes necesidades:

- Rendimiento.
- Seguridad.
- Disponibilidad.
- Escalabilidad.
- Administración.
- Copias de seguridad.

La integración de MySQL con la aplicación será objeto de una práctica posterior.

## 50. Próximos objetivos: integración de Apache y Tomcat

Una vez trabajados individualmente los principales componentes, el siguiente objetivo será integrarlos en una arquitectura web completa.

La arquitectura prevista es:

```text
              Cliente
                 |
                 | HTTP
                 v
          +-------------+
          |   Apache    |
          |     :80     |
          +------+------+
                 |
           Reverse Proxy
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

Posteriormente se ampliará la arquitectura incorporando una base de datos:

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

Y se trabajará en la automatización del proceso de construcción y despliegue:

```text
Git
  ↓
Jenkins
  ↓
Maven
  ↓
WAR
  ↓
Tomcat
```

## 51. Continuidad del aprendizaje

Tomcat, Apache y Maven no se consideran tecnologías cuyo aprendizaje haya finalizado con estas prácticas.

Se volverán a utilizar en ejercicios posteriores de integración, configuración, despliegue y resolución de incidencias (troubleshooting).

El objetivo es consolidar los conocimientos adquiridos mediante escenarios prácticos cada vez más completos, incorporando progresivamente nuevas tecnologías y procedimientos habituales en entornos de administración de sistemas y middleware.
