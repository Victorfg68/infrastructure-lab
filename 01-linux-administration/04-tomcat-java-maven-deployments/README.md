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
