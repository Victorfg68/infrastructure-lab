# SELinux – Contextos y control de acceso

## 1. Objetivo de la práctica

En esta práctica se trabajó con SELinux en Rocky Linux, estudiando su funcionamiento como mecanismo adicional de seguridad, la identificación de contextos de seguridad y la gestión de reglas para permitir el acceso de Apache a directorios específicos.

Se practicó la consulta del estado de SELinux, la identificación de posibles denegaciones y la configuración de etiquetas permanentes para contenido web ubicado fuera de las rutas predeterminadas.

## 2. Funcionamiento de SELinux

SELinux (Security-Enhanced Linux) proporciona una capa adicional de control de acceso en Linux.

No sustituye al sistema tradicional de permisos Unix, sino que trabaja conjuntamente con él. Para que un proceso pueda acceder a un archivo, deben cumplirse tanto los permisos Unix como las políticas de SELinux.

Por tanto, la decisión final de acceso depende de ambos mecanismos:

- Permisos tradicionales del sistema de archivos.
- Políticas y contextos de seguridad de SELinux.

## 3. Comprobar el estado de SELinux

Para consultar el modo de funcionamiento de SELinux se utilizó:

```bash
getenforce
```

El comando devuelve uno de los siguientes estados:

- **Enforcing:** aplica las políticas de seguridad y bloquea los accesos no permitidos.
- **Permissive:** registra las denegaciones, pero no bloquea los accesos.
- **Disabled:** SELinux está deshabilitado.

## 4. Identificación de denegaciones

Para localizar posibles accesos bloqueados por SELinux se utilizó `ausearch`:

```bash
sudo ausearch -m avc -ts today
```

Este comando permite consultar los registros de tipo AVC (Access Vector Cache) generados durante el día actual.

Las denegaciones AVC proporcionan información útil para diagnosticar problemas de acceso, identificando qué proceso intentó acceder a un recurso y qué operación fue rechazada.

## 5. Contextos de seguridad SELinux

SELinux utiliza contextos de seguridad para identificar los procesos, archivos y otros recursos del sistema.

Durante la práctica se utilizaron distintos comandos para consultar estos contextos.

### Consultar el contexto de archivos

```bash
ls -Z archivo
```

### Consultar el contexto de directorios

```bash
ls -Zd directorio
```

### Consultar los contextos de los procesos

```bash
ps -eZ
```

Para localizar específicamente los procesos de Apache:

```bash
ps -eZ | grep httpd
```

### Estructura de un contexto

Un contexto SELinux tiene el siguiente formato:

```text
usuario:rol:tipo:nivel
```

Por ejemplo:

```text
system_u:system_r:httpd_t:s0
```

En las tareas habituales de administración, uno de los campos más importantes es el **tipo (type)**, ya que interviene directamente en las decisiones de acceso.

## 6. Tipos SELinux relacionados con Apache

Se identificaron algunos tipos importantes para comprender cómo SELinux controla el acceso del servidor web:

| Tipo | Descripción |
|---|---|
| `httpd_t` | Tipo asociado a los procesos de Apache |
| `httpd_sys_content_t` | Tipo utilizado para contenido web |
| `var_t` | Tipo genérico asociado a determinados archivos y directorios |

SELinux aplica sus políticas comprobando si un proceso de un determinado tipo tiene autorización para acceder a un archivo de otro tipo.

Por ejemplo, un proceso Apache identificado como `httpd_t` necesita que las políticas permitan el acceso al contenido web correspondiente.

## 7. Reglas de contexto y rutas

SELinux mantiene reglas que relacionan determinadas rutas del sistema de archivos con tipos de seguridad.

Por ejemplo, una regla puede establecer que el contenido de:

```text
/var/www(/.*)?
```

utilice el tipo:

```text
httpd_sys_content_t
```

Esto permite que los archivos y directorios incluidos en esa ruta reciban el contexto adecuado para su utilización como contenido web.

Cuando se utiliza un directorio personalizado, como `/srv/www`, puede ser necesario definir una regla específica para que SELinux lo reconozca como contenido web.

## 8. Gestión de contextos permanentes con semanage

Para administrar las reglas de contexto se instalaron las herramientas adicionales de gestión de políticas:

```bash
sudo dnf install policycoreutils-python-utils
```

Este paquete proporciona herramientas como `semanage`, que permite consultar y modificar las reglas de SELinux.

### Añadir una regla permanente

Para asociar el directorio `/srv/www` y todo su contenido con el tipo `httpd_sys_content_t`, se utiliza:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/www(/.*)?"
```

Esta regla indica cómo deben etiquetarse los archivos y subdirectorios de esa ruta.

A diferencia de un cambio manual de contexto, la regla queda registrada de forma permanente en la configuración de SELinux.

### Consultar las reglas existentes

Para mostrar las reglas de contexto:

```bash
sudo semanage fcontext -l
```

También se puede filtrar la salida para localizar las reglas relacionadas con `/srv/www`:

```bash
sudo semanage fcontext -l | grep "/srv/www"
```

## 9. Aplicar las reglas con restorecon

Después de definir una regla permanente, es necesario aplicarla a los archivos existentes.

Para ello se utiliza:

```bash
sudo restorecon -Rv /srv/www
```

Este comando aplica los contextos correspondientes según las reglas actuales de SELinux.

Las opciones utilizadas son:

- `-R`: aplica el cambio de forma recursiva.
- `-v`: muestra información de los cambios realizados.

## 10. Diferencias entre chcon, semanage fcontext y restorecon

Durante la práctica se estudiaron las diferencias entre estas tres herramientas:

| Herramienta | Función |
|---|---|
| `chcon` | Modifica manualmente el contexto de un archivo o directorio, sin crear una regla permanente |
| `semanage fcontext` | Añade, modifica o consulta reglas permanentes de asociación entre rutas y contextos |
| `restorecon` | Aplica los contextos definidos por las reglas actuales a los archivos existentes |

La utilización de `semanage fcontext` junto con `restorecon` permite mantener una configuración persistente y coherente con las políticas de SELinux.

## 11. Metodología de diagnóstico de problemas de permisos

Se estableció un procedimiento de diagnóstico para investigar problemas de acceso relacionados con Apache.

Ante un error de permisos, es importante seguir un orden de comprobación:

1. Comprobar el estado y la configuración de Apache.
2. Revisar los permisos Unix de los archivos y directorios.
3. Consultar los contextos y el estado de SELinux.
4. Buscar posibles denegaciones en los registros.
5. Identificar la causa y corregir la configuración correspondiente.

El objetivo es solucionar los problemas mediante evidencias y ajustes específicos, evitando desactivar mecanismos de seguridad como solución general.

## 12. Conocimientos trabajados

- Funcionamiento de SELinux y su relación con los permisos Unix.
- Consulta de los modos Enforcing, Permissive y Disabled.
- Identificación de denegaciones AVC mediante `ausearch`.
- Consulta de contextos de archivos, directorios y procesos.
- Interpretación de los campos de un contexto SELinux.
- Tipos de seguridad relacionados con Apache.
- Gestión de reglas permanentes mediante `semanage fcontext`.
- Aplicación de contextos con `restorecon`.
- Diferencias entre `chcon`, `semanage` y `restorecon`.
- Diagnóstico de problemas de acceso en servidores web.
