# Práctica 1 – Administración básica de Linux

Documentación de la práctica de Administración Básica de Linux realizada sobre Debian. Esta documentación sigue el orden de los **10 apartados del enunciado**. Las capturas se enlazan desde la carpeta `img` que actualmente está en la raíz del repositorio, por eso las rutas comienzan por `../img/`.

> **Nota sobre las evidencias:** se incluyen las capturas disponibles. Cuando una actividad del enunciado no tiene una captura que la demuestre claramente, se indica como pendiente de acreditar; no se da por realizada sin evidencia.

## Índice

1. [Instalación de Debian](#1-instalación-de-debian)
2. [Acceso remoto](#2-acceso-remoto)
3. [Características del servidor remoto](#3-características-del-servidor-remoto)
4. [Red](#4-red)
5. [Directorios, ficheros y permisos](#5-directorios-ficheros-y-permisos)
6. [Filtros: análisis de registros](#6-filtros-análisis-de-registros)
7. [Filtros: combinación de información](#7-filtros-combinación-de-información)
8. [Instalación y puesta en marcha de Apache](#8-instalación-y-puesta-en-marcha-de-apache)
9. [Despliegue de una página web](#9-despliegue-de-una-página-web)
10. [Instalación desde repositorios externos: Brave](#10-instalación-desde-repositorios-externos-brave)

---

## 1. Instalación de Debian

**Objetivo:** instalar Debian en modo gráfico y realizar la configuración inicial.

Según el enunciado, este apartado incluye:

- Instalar Debian y asignar el nombre indicado a la máquina.
- Crear los usuarios solicitados (`usuario` y `root`).
- Comprobar que existen las particiones `/`, `/home` y `swap`.
- Instalar el servidor SSH y conocer su utilidad: permitir conexiones remotas seguras.
- Comprobar los usuarios creados durante la instalación.
- Cambiar el nombre del equipo, si procede, mediante `/etc/hostname` o `hostnamectl`.

Comandos de referencia:

```bash
sudo nano /etc/hostname
sudo hostnamectl set-hostname TuNombre
```

**Evidencias disponibles:** capturas 07–13. Estas muestran pantallas de instalación/configuración y consultas iniciales del sistema; no todas las acciones de este apartado quedan demostradas de forma individual.

![Captura 07](../img/07.png)
![Captura 08](../img/08.png)
![Captura 09](../img/09.png)
![Captura 10](../img/10.png)
![Captura 11](../img/11.png)
![Captura 12](../img/12.png)
![Captura 13](../img/13.png)

## 2. Acceso remoto

**Objetivo:** acceder a la máquina Debian desde el equipo anfitrión mediante SSH y trabajar con el usuario `heidi`.

El enunciado pide conectarse desde Windows o Ubuntu, crear el usuario `heidi`, consultar las sesiones abiertas con `who`, cerrar la sesión inicial, entrar como `heidi` y consultar el terminal con `tty`.

Comandos de referencia:

```bash
sudo adduser heidi
who
tty
```

**Evidencias disponibles:** capturas 14–16, relacionadas con la conexión y el trabajo en la terminal. La ejecución de cada uno de los comandos debe comprobarse en las propias imágenes.

![Captura 14](../img/14.png)
![Captura 15](../img/15.png)
![Captura 16](../img/16.png)

## 3. Características del servidor remoto

**Objetivo:** recoger información del sistema remoto.

El enunciado solicita anotar la fecha, versión de Debian, núcleo, memoria RAM libre, tipo y número de CPU, disco y capacidad, espacio libre en `/` y `/home`, y espacio ocupado por los directorios personales de `usuario` y `heidi`.

Comandos de consulta utilizados como referencia:

```bash
date +%d-%m-%Y
cat /etc/debian_version
uname -r
free -h
lscpu
lsblk
df -h
du -sh /home/usuario /home/heidi
```

**Evidencias disponibles:** capturas 18–20 y 24, con consultas de información del sistema y almacenamiento.

![Captura 18](../img/18.png)
![Captura 19](../img/19.png)
![Captura 20](../img/20.png)
![Captura 24](../img/24.png)

## 4. Red

**Objetivo:** identificar la configuración de red y comprobar la conectividad.

El enunciado pide averiguar la IP, si es estática o dinámica, puerta de enlace y DNS. También solicita probar la conectividad con la puerta de enlace, con `8.8.8.8` y con `google.es`.

Comandos de referencia:

```bash
ip addr
ip route
cat /etc/resolv.conf
ping DIRECCION_DE_LA_PUERTA_DE_ENLACE
ping 8.8.8.8
ping google.es
```

**Evidencia disponible:** captura 21, relacionada con consultas de red/conectividad. Si no aparecen en ella las tres pruebas solicitadas, habrá que añadir esas comprobaciones para completar el apartado.

![Captura 21](../img/21.png)

## 5. Directorios, ficheros y permisos

**Objetivo:** trabajar con los archivos ocultos de Bash, personalizar el entorno del usuario y realizar copias de seguridad como administrador.

### 5.1. Archivos de configuración de Heidi

Desde el directorio personal de `heidi` se muestran también los archivos ocultos. El enunciado pide explicar la función de:

- `.bash_logout`: comandos que se ejecutan al cerrar una shell de inicio de sesión.
- `.bashrc`: configuración de las shells Bash interactivas.
- `.profile`: configuración del entorno al iniciar sesión.

### 5.2. Personalización de Bash

Se solicita guardar una copia de `.bashrc` como `.bashrc.ORIGINAL`, añadir un saludo y mostrar la fecha. Para volver a cargar la configuración se puede ejecutar:

```bash
source ~/.bashrc
```

También se piden los alias `Fecha` y `Limpiar`, comprobarlos, consultar `history` y `.bash_history`, probar `history -c` y `history -w`, localizar la variable `PS1` y personalizar el prompt.

### 5.3. Copias de seguridad como root

El enunciado pide crear la estructura `/root/basesDatos` y `/root/CopiasSeguridad`, preparar archivos de ejemplo y crear un script `crearCopias.sh` que genere un archivo comprimido `.tar.gz` con fecha. Después se deben comprobar sus permisos, hacerlo ejecutable, ejecutarlo, borrar los archivos originales, listar el contenido del archivo y restaurar la copia.

Ejemplo de comando de empaquetado indicado en la práctica:

```bash
tar -czvf /root/CopiasSeguridad/copia-$(date +%H-%M-%d-%m-%Y).tar.gz /root/basesDatos/
```

**Evidencias disponibles:** capturas 22–23 y 25–26, relacionadas con archivos de usuario, configuración de Bash, estructura de directorios y copias de seguridad.

![Captura 22](../img/22.png)
![Captura 23](../img/23.png)
![Captura 25](../img/25.png)
![Captura 26](../img/26.png)

## 6. Filtros: análisis de registros

**Objetivo:** analizar el archivo `registros.log` para localizar información y errores.

El enunciado solicita:

1. Mostrar las cinco primeras y las cinco últimas líneas.
2. Contar los registros `INFO`, `WARNING` y `ERROR`.
3. Mostrar los errores relacionados con conexiones SSH.
4. Extraer los mensajes de error sin fecha, hora ni tipo, ordenarlos y eliminar duplicados.
5. Crear `informe_errores.txt` con la fecha, el total de errores y los mensajes sin duplicados.

**Evidencias disponibles:** capturas 27–29, relacionadas con la lectura, filtrado y tratamiento de registros.

![Captura 27](../img/27.png)
![Captura 28](../img/28.png)
![Captura 29](../img/29.png)

## 7. Filtros: combinación de información

**Objetivo:** combinar los archivos de datos de trabajadores indicados en el enunciado.

Se trabaja con `nombres.txt`, `correos.txt`, `trabajadores.txt` y `salarios.txt`. Las tareas son:

1. Combinar nombres y correos separados por `:` y guardar el resultado en `empleados.txt`.
2. Relacionar trabajadores y salarios mediante el identificador común y guardar `trabajadores_salarios.txt`.
3. Mostrar solamente nombres y salarios.
4. Ordenar por salario de mayor a menor.
5. Mostrar los trabajadores que cobran más de 1750 €.

**Evidencias disponibles:** capturas 30–31, relacionadas con la combinación y ordenación de los ficheros.

![Captura 30](../img/30.png)
![Captura 31](../img/31.png)

## 8. Instalación y puesta en marcha de Apache

**Objetivo:** preparar Debian como servidor web utilizando Apache.

El enunciado pide localizar y revisar los repositorios configurados, actualizar la información de paquetes, consultar los datos del paquete Apache, instalarlo, comprobar que el servicio está activo y acceder a la página predeterminada desde el equipo anfitrión. También solicita localizar y personalizar el HTML y detener y volver a iniciar el servicio para comprobar el resultado.

Comandos de referencia:

```bash
sudo apt update
apt show apache2
sudo apt install apache2
sudo systemctl status apache2
sudo systemctl stop apache2
sudo systemctl start apache2
```

**Evidencias disponibles:** capturas 32–35, relacionadas con la instalación/configuración del servidor y la comprobación de la página de Apache.

![Captura 32](../img/32.png)
![Captura 33](../img/33.png)
![Captura 34](../img/34.png)
![Captura 35](../img/35.png)

## 9. Despliegue de una página web

**Objetivo:** desplegar en Apache una plantilla HTML descargada y personalizar su contenido.

El enunciado propone elegir una plantilla descargable, obtenerla con `wget`, identificar su formato y descomprimirla, revisar su estructura (HTML, imágenes y CSS), copiarla al directorio del servidor conservando la estructura y comprobarla desde el navegador del equipo anfitrión. Finalmente, se debe modificar algún texto de `index.html` y comprobar el cambio.

**Evidencia disponible:** captura 36, que muestra una página personalizada servida por Apache. La descarga y despliegue de una plantilla con todos sus recursos debe acreditarse con capturas adicionales si el profesor exige evidencias de cada paso.

![Captura 36](../img/36.png)

## 10. Instalación de software desde repositorios externos: Brave

**Objetivo:** añadir un repositorio externo e instalar el navegador Brave siguiendo las instrucciones oficiales para Debian.

El enunciado solicita documentar la instalación, explicar los comandos, localizar la clave GPG y el archivo del repositorio, comprobar la versión y procedencia del paquete, retirar el repositorio, desinstalar Brave y su configuración, eliminar la clave, revisar dependencias y limpiar la caché.

**Evidencias:** no se ha identificado entre las 36 capturas disponibles una prueba clara de este apartado. Por tanto, queda pendiente añadir capturas de la instalación, comprobaciones y desinstalación de Brave si se ha realizado.

---

## Observaciones sobre las capturas

- Las capturas 01–06 parecen corresponder a operaciones de MySQL/Windows y no se han incluido en los apartados de esta práctica Debian porque no corresponden claramente a las actividades del PDF.
- Las capturas 07–36 se han distribuido por los apartados según el contenido visible y la secuencia de la práctica.
- Las capturas son evidencias del trabajo, pero no sustituyen los datos escritos que pide el enunciado (por ejemplo, IP, DNS, versión, memoria y capacidades).
- Los apartados que no tengan evidencia suficiente deberán completarse con nuevas capturas reales.

