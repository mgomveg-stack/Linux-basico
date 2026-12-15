# 🐧 Práctica 01 – Administración Básica de Linux

## 📌 Introducción

En esta práctica trabajaremos diferentes tareas de administración básica de sistemas Linux utilizando Debian. Aprenderemos a instalar y configurar el sistema, gestionar usuarios, trabajar con directorios y permisos, utilizar comandos de administración y poner en funcionamiento distintos servicios.

La práctica está dividida en diez apartados que iremos realizando y documentando paso a paso.

---

## 📚 Índice

1. [Instalación de Debian](#1-instalación-de-debian)
2. [Acceso remoto](#2-acceso-remoto)
3. [Características del servidor remoto](#3-características-del-servidor-remoto)
4. [Configuración de red](#4-configuración-de-red)
5. [Directorios, ficheros y permisos](#5-directorios-ficheros-y-permisos)
6. [Filtros: análisis de registros](#6-filtros-análisis-de-registros)
7. [Filtros: gestión de información](#7-filtros-gestión-de-información)
8. [Instalación y puesta en marcha de un servidor web](#8-instalación-y-puesta-en-marcha-de-un-servidor-web)
9. [Despliegue de una página web](#9-despliegue-de-una-página-web)
10. [Instalación de software desde repositorios externos](#10-instalación-de-software-desde-repositorios-externos)

---

## 1. Instalación de Debian

### Objetivo

Instalar Debian mediante su instalador gráfico y realizar la configuración inicial del sistema.

### Actividades realizadas

- Instalación de Debian con el nombre `Debian-Hanoi`.
- Creación de los usuarios `usuario` y `root`.
- Configuración de las particiones:
  - `/`: directorio raíz.
  - `/home`: directorio personal de los usuarios.
  - `Swap`: espacio de intercambio.
- Instalación del servidor SSH.
- Comprobación de los usuarios creados durante la instalación.
- Modificación del nombre del equipo (hostname).

### Comandos utilizados

```bash
nano /etc/hostname
```

Otra opción para cambiar el nombre del equipo:

```bash
hostnamectl set-hostname TuNombre
```

### Capturas de pantalla

- Instalación de Debian.
- Configuración de usuarios y particiones.
- Instalación del servidor SSH.
- Comprobación del nombre del equipo.

---

## 2. Acceso remoto

### Objetivo

Aprender a acceder a una máquina virtual Debian desde el equipo anfitrión mediante SSH y gestionar diferentes sesiones de usuario.

### Actividades realizadas

- Acceso remoto desde el equipo anfitrión.
- Creación de un nuevo usuario llamado `heidi`.
- Comprobación de los usuarios conectados.
- Cierre de la sesión actual.
- Inicio de sesión con el usuario `heidi`.
- Identificación del terminal utilizado.

### Comandos utilizados

```bash
adduser heidi
```

```bash
who
```

```bash
tty
```

### Capturas de pantalla

- Acceso remoto mediante SSH.
- Creación del usuario `heidi`.
- Usuarios conectados.
- Acceso con el nuevo usuario.
- Identificación del terminal.

---

## 3. Características del servidor remoto

### Objetivo

Conocer las características principales del servidor Debian y aprender a consultar información sobre el sistema, la memoria, el procesador y el almacenamiento.

### Datos que se deben obtener

- Fecha actual en formato día-mes-año.
- Versión de Debian.
- Versión del núcleo.
- Memoria RAM libre.
- Tipo de CPU y número de núcleos.
- Disco duro y capacidad.
- Espacio libre en `/`.
- Espacio libre en `/home`.
- Espacio ocupado por los usuarios `usuario` y `heidi`.

### Comandos utilizados

```bash
date +%d-%m-%Y
```

```bash
cat /etc/debian_version
```

```bash
uname -r
```

```bash
free -h
```

```bash
lscpu
```

```bash
lsblk
```

```bash
df -h
```

```bash
du -sh /home/usuario /home/heidi
```

### Capturas de pantalla

- Información general del sistema.
- Memoria RAM y procesador.
- Información de los discos.
- Espacio disponible y ocupado.

---

## 4. Configuración de red

### Objetivo

Identificar los principales parámetros de configuración de red del servidor y comprobar que existe conectividad.

### Datos que se deben obtener

- Dirección IP.
- Tipo de dirección IP: estática o dinámica.
- Puerta de enlace.
- Servidores DNS.
- Resultado de las pruebas de conectividad.

### Comprobaciones

Se realizarán tres pruebas de conectividad:

1. Ping a la puerta de enlace.
2. Ping a la dirección `8.8.8.8`.
3. Ping al dominio `google.es`.

### Comandos utilizados

```bash
ip addr
```

```bash
ip route
```

```bash
cat /etc/resolv.conf
```

```bash
ping DIRECCION_PUERTA_ENLACE
```

```bash
ping 8.8.8.8
```

```bash
ping google.es
```

### Capturas de pantalla

- Configuración de la dirección IP.
- Puerta de enlace y DNS.
- Resultados de las pruebas de conectividad.

---

## 5. Directorios, ficheros y permisos

### Objetivo

Trabajar con archivos ocultos, configuraciones de Bash, alias, historial de comandos, permisos y scripts de administración.

### 5.1. Archivos ocultos de Heidi

Desde el directorio personal de `heidi`, se mostrarán todos los archivos, incluidos los ocultos.

Se estudiará la función de los siguientes archivos:

- `.bash_logout`
- `.bashrc`
- `.profile`

### 5.2. Modificación del archivo .bashrc

Se realizará una copia del archivo original con el nombre `.bashrc.ORIGINAL`.

Posteriormente, se modificará para mostrar un saludo y la fecha actual al iniciar la terminal.

Ejemplo del contenido que se añadirá:

```bash
echo "Hola, $USER. ¿Cómo estás?"
echo "Bienvenido al servidor $(hostname)"
echo "Hoy es $(date +%d/%m/%Y)"
```

Para volver a cargar la configuración:

```bash
source ~/.bashrc
```

### 5.3. Creación de alias

Se crearán dos alias:

- `Fecha`: muestra la fecha en formato día-mes-año.
- `Limpiar`: limpia la pantalla y el historial.

Se comprobará su funcionamiento desde la terminal.

### 5.4. Historial de comandos

Se visualizará el historial y se estudiará el contenido del archivo `.bash_history`.

Comandos utilizados:

```bash
history
```

```bash
cat ~/.bash_history
```

También se comprobará el funcionamiento de:

```bash
history -c
```

```bash
history -w
```

### 5.5. Personalización del prompt

Se analizará el prompt actual y se localizará la variable `PS
