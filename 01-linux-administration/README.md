
# 01 - Linux Administration

Esta sección recoge las prácticas realizadas sobre administración de sistemas Linux, desde los fundamentos del sistema operativo hasta la configuración, publicación y securización de servicios e infraestructuras.

El objetivo es adquirir y reforzar conocimientos prácticos de administración Linux mediante la instalación, configuración, operación, diagnóstico y resolución de incidencias en un entorno de laboratorio.

## Entorno de laboratorio

- **Sistema operativo:** Rocky Linux 10.2.
- **Virtualización:** VMware Workstation.
- **Acceso administrativo:** usuario con privilegios sudo.
- **Servicios:** Apache HTTP Server, Apache Tomcat y herramientas relacionadas.
- **Entorno de red:** red virtual, NAT, publicación de servicios y acceso desde Internet.

## Contenido

| Directorio | Descripción |
|---|---|
| `01-linux-fundamentals` | Fundamentos de Linux: usuarios, grupos, permisos, procesos, servicios, systemd, logs y administración básica. |
| `02-apache-http-server` | Instalación, configuración y administración de Apache HTTP Server. |
| `03-selinux` | Configuración y administración de SELinux, contextos, políticas y diagnóstico de restricciones. |
| `04-tomcat-java-maven-deployments` | Instalación y configuración de Java y Apache Tomcat, Maven y despliegue de aplicaciones WAR. |
| `05-apache-tomcat-reverse-proxy` | Integración de Apache con Tomcat mediante proxy inverso. |
| `06-internet-publication-networking` | Configuración de red, DNS, NAT, Port Forwarding y publicación de servicios en Internet. |
| `07-web-server-hardening` | Medidas de securización y hardening de servidores web. |
| `08-https-tls-security` | Configuración de HTTPS, certificados digitales y seguridad TLS. |

## Metodología

Las prácticas se desarrollan de forma progresiva, combinando configuración de servicios, ejecución de comandos, análisis de logs y comprobaciones de funcionamiento.

Se documentan tanto los procedimientos realizados como los problemas encontrados y las soluciones aplicadas, con el objetivo de disponer de una referencia técnica reutilizable.

## Objetivos de aprendizaje

- Administrar sistemas Linux en entornos de servidor.
- Gestionar usuarios, grupos, permisos y servicios.
- Instalar y mantener servicios web y middleware.
- Diagnosticar incidencias mediante logs y herramientas del sistema.
- Configurar comunicaciones entre servicios y redes.
- Aplicar medidas básicas de seguridad y hardening.
- Automatizar tareas administrativas mediante scripting.

---

**Nota:** Todo el contenido corresponde a prácticas realizadas en un laboratorio personal y no representa necesariamente experiencia de administración directa en entornos de producción.
