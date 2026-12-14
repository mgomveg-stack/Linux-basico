# 📁 Estructura de directorios en Linux

> En este apartado vamos a conocer cómo se organizan los archivos y directorios en GNU/Linux, para qué sirve cada carpeta y cómo podemos movernos por ellas desde la terminal.

## 📑 Índice

1. [Organización del sistema de archivos](#1-organizacion-del-sistema-de-archivos)
2. [Directorio raíz](#2-directorio-raiz)
3. [Directorios principales](#3-directorios-principales)
4. [Directorios importantes en administración](#4-directorios-importantes-en-administracion)
5. [Tipos de rutas](#5-tipos-de-rutas)
6. [Comandos para trabajar con directorios](#6-comandos-para-trabajar-con-directorios)
7. [Ejemplo práctico](#7-ejemplo-practico)
8. [Conclusión](#8-conclusion)

---

## 1. Organización del sistema de archivos

Linux organiza toda la información mediante una estructura de directorios en forma de árbol.

A diferencia de Windows, que utiliza unidades como `C:` o `D:`, Linux parte de un único directorio principal llamado raíz, representado por `/`.

Dentro de este directorio se encuentran las demás carpetas y archivos del sistema.

## 2. Directorio raíz (/)

El directorio raíz `/` es el punto de partida de todo el sistema de archivos.

De él dependen el resto de directorios, por lo que toda la estructura de Linux se encuentra organizada a partir de este punto.

Ejemplo de estructura:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

## 3. Directorios principales

Cada directorio tiene una función concreta dentro del sistema operativo.

| Directorio | Función |
|---|---|
| `/` | Directorio raíz del sistema. |
| `/bin` | Contiene comandos esenciales para los usuarios. |
| `/boot` | Guarda los archivos necesarios para iniciar el sistema. |
| `/dev` | Contiene archivos que representan dispositivos del equipo. |
| `/etc` | Almacena archivos de configuración del sistema. |
| `/home` | Contiene las carpetas personales de los usuarios. |
| `/lib` | Guarda bibliotecas necesarias para programas esenciales. |
| `/media` | Punto de montaje habitual para dispositivos extraíbles. |
| `/mnt` | Se utiliza para montar sistemas de archivos temporalmente. |
| `/opt` | Puede contener aplicaciones adicionales. |
| `/proc` | Proporciona información sobre procesos y el kernel. |
| `/root` | Es la carpeta personal del administrador root. |
| `/run` | Almacena información temporal del sistema durante su ejecución. |
| `/sbin` | Contiene herramientas importantes para la administración. |
| `/srv` | Guarda datos utilizados por servicios del sistema. |
| `/sys` | Proporciona información sobre dispositivos y el kernel. |
| `/tmp` | Almacena archivos temporales. |
| `/usr` | Contiene programas, bibliotecas y documentación. |
| `/var` | Guarda datos que cambian durante el funcionamiento del sistema. |

## 4. Directorios importantes en administración

Algunos directorios son especialmente importantes cuando trabajamos como administradores de sistemas.

### /etc

Contiene los archivos de configuración del sistema y de muchos servicios.

Algunos ejemplos son:

- `/etc/passwd`: información de las cuentas de usuario.
- `/etc/hostname`: nombre del equipo.
- `/etc/hosts`: asociación entre nombres de equipos y direcciones IP.
- `/etc/fstab`: información sobre los sistemas de archivos que se montan al iniciar.

### /home

Es el directorio donde se guardan las carpetas personales de los usuarios.

Por ejemplo:

```text
/home
├── maria
├── alumno
└── profesor
```

Cada usuario suele tener su propia carpeta para guardar documentos, imágenes y otros archivos.

### /var

Contiene información que puede cambiar mientras el sistema está funcionando.

Un ejemplo importante es `/var/log`, donde se almacenan registros del sistema y de diferentes servicios.

### /boot

Contiene los archivos necesarios para el arranque del sistema operativo, como los relacionados con el kernel y el gestor de arranque.

## 5. Tipos de rutas

En Linux podemos acceder a archivos y directorios utilizando diferentes tipos de rutas.

### 5.1. Ruta absoluta

Indica la ubicación completa de un archivo o directorio desde la raíz `/`.

Ejemplo:

```bash
/home/maria/documentos
```

Esta ruta permite localizar un archivo independientemente del directorio en el que nos encontremos.

### 5.2. Ruta relativa

Indica la ubicación de un archivo o directorio tomando como referencia la carpeta en la que nos encontramos.

Ejemplo:

```bash
documentos/actividad.txt
```

### 5.3. Símbolos importantes

| Símbolo | Significado |
|---|---|
| `/` | Directorio raíz. |
| `.` | Directorio actual. |
| `..` | Directorio superior. |
| `~` | Directorio personal del usuario. |

## 6. Comandos para trabajar con directorios

Estos son algunos de los comandos más utilizados para desplazarnos y consultar la estructura de directorios.

| Comando | Función | Ejemplo |
|---|---|---|
| `pwd` | Muestra la ruta del directorio actual. | `pwd` |
| `ls` | Muestra el contenido de un directorio. | `ls` |
| `ls -l` | Muestra información detallada. | `ls -l` |
| `ls -a` | Muestra también los archivos ocultos. | `ls -a` |
| `cd` | Permite cambiar de directorio. | `cd /home` |
| `cd ..` | Sube al directorio superior. | `cd ..` |
| `cd ~` | Accede al directorio personal. | `cd ~` |
| `mkdir` | Crea un directorio. | `mkdir practicas` |
| `rmdir` | Elimina un directorio vacío. | `rmdir practicas` |
| `tree` | Muestra la estructura en forma de árbol, si está instalado. | `tree` |

## 7. Ejemplo práctico

Vamos a realizar un pequeño ejercicio para entender cómo movernos por los directorios y crear carpetas desde la terminal.

**Paso 1. Comprobar dónde estamos:**

```bash
pwd
```

**Paso 2. Mostrar el contenido del directorio:**

```bash
ls
```

**Paso 3. Acceder a nuestra carpeta personal:**

```bash
cd ~
```

**Paso 4. Crear una carpeta llamada prácticas:**

```bash
mkdir practicas
```

**Paso 5. Entrar en la carpeta que acabamos de crear:**

```bash
cd practicas
```

**Paso 6. Comprobar nuestra ubicación:**

```bash
pwd
```

Si todo ha salido correctamente, estaremos dentro de la carpeta `practicas`, que acabamos de crear.

## 8. Conclusión

La estructura de directorios de Linux permite mantener organizados los archivos, programas y configuraciones del sistema.

Conocer la función de las carpetas principales y saber utilizar rutas absolutas y relativas es fundamental para trabajar desde la terminal y realizar tareas de administración de sistemas.

---

<p align="center">
  <i>Apuntes de clase · Módulo de Implantación de Sistemas Operativos (ISO)</i>
</p>
