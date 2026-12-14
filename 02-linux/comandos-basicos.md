# 🐧 Manual de referencia técnica GNU/Linux

> Guía de consulta de los principales comandos de GNU/Linux.
>
> Incluye descripciones, opciones y ejemplos prácticos para trabajar con la terminal durante el curso de ASIR.

## 📑 Índice

1. [Primeros pasos y control del sistema](#1-primeros-pasos-y-control-del-sistema)
2. [Sistema de ayuda e historial](#2-sistema-de-ayuda-e-historial)
3. [Gestión de ficheros, directorios e ínodos](#3-gestión-de-ficheros-directorios-e-ínodos)
4. [Visualización, edición y filtros de texto](#4-visualización-edición-y-filtros-de-texto)
5. [Búsqueda, empaquetado y compresión](#5-búsqueda-empaquetado-y-compresión)
6. [Permisos, usuarios y seguridad SSH](#6-permisos-usuarios-y-seguridad-ssh)
7. [Diagnóstico del sistema, discos, red y servicios](#7-diagnóstico-del-sistema-discos-red-y-servicios)
8. [Gestión de paquetes y repositorios](#8-gestión-de-paquetes-y-repositorios)

---

# 1. Primeros pasos y control del sistema

## 1.1. Sesión, terminal e identidad

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `clear` | Limpia la pantalla de la terminal. | `-x`: limpia la pantalla manteniendo el historial visible. | `clear` |
| `pwd` | Muestra la ruta del directorio actual. | `-P`: muestra la ruta física. `-L`: muestra la ruta lógica. | `pwd` |
| `whoami` | Muestra el usuario que está utilizando la sesión. | `--help`: muestra ayuda. `--version`: muestra la versión. | `whoami` |
| `tty` | Muestra el terminal asociado a la sesión. | `-s`: modo silencioso. | `tty` |
| `who` | Muestra los usuarios conectados al sistema. | `-b`: último arranque. `-H`: muestra encabezados. `-a`: información completa. | `who -H` |
| `last` | Muestra el historial de conexiones de usuarios. | `-n N`: limita el número de resultados. `-x`: muestra también apagados y reinicios. | `last -n 5` |

## 1.2. Fecha, calendario y control del equipo

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `date` | Muestra la fecha y hora del sistema. | `-u`: muestra la hora UTC. `+%Y-%m-%d`: cambia el formato. | `date +%Y-%m-%d` |
| `cal` | Muestra un calendario. | `-y`: año completo. `-3`: tres meses. `-j`: días julianos. | `cal -3` |
| `passwd` | Cambia la contraseña de un usuario. | `-l`: bloquea la contraseña. `-u`: desbloquea la cuenta. `-S`: muestra su estado. | `passwd` |
| `exit` | Cierra la sesión de la terminal actual. | Puede utilizarse con un código de salida numérico. | `exit` |
| `shutdown` | Programa el apagado o reinicio del equipo. | `-r`: reiniciar. `-h`: apagar. `-c`: cancelar un apagado programado. | `shutdown -h +5` |
| `poweroff` | Envía una orden de apagado al equipo. | `-f`: fuerza el apagado. | `poweroff` |
| `reboot` | Reinicia el sistema operativo. | `-f`: fuerza el reinicio. | `reboot` |
| `uptime` | Muestra cuánto tiempo lleva encendido el sistema. | `-p`: formato legible. `-s`: fecha y hora del arranque. | `uptime -p` |
| `alias` | Crea atajos para ejecutar comandos. | `-p`: muestra los alias definidos. | `alias ll='ls -la'` |
| `unalias` | Elimina un alias creado anteriormente. | `-a`: elimina todos los alias. | `unalias ll` |

## 1.3. Variables de entorno

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `echo` | Muestra texto o el contenido de variables. | `-n`: evita el salto de línea. `-e`: interpreta caracteres especiales. | `echo $PATH` |
| `export` | Permite que una variable esté disponible para otros procesos. | `-p`: muestra las variables exportadas. `-n`: elimina la marca de exportación. | `export PATH=$PATH:/usr/local/bin` |

---

# 2. Sistema de ayuda e historial

## 2.1. Consulta de ayuda e historial de comandos

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `man` | Abre el manual de un comando. | Número de sección: selecciona una parte del manual. `-k`: busca palabras clave. | `man ls` |
| `whatis` | Muestra una descripción breve de un comando. | `-w`: permite comodines. `-r`: utiliza expresiones regulares. | `whatis ls` |
| `apropos` | Busca comandos relacionados con una palabra. | `-e`: coincidencia exacta. `-r`: expresiones regulares. | `apropos partition` |
| `history` | Muestra los comandos utilizados anteriormente. | `-c`: limpia el historial de la sesión. `-d N`: elimina una entrada. `-w`: guarda el historial. | `history` |

---

# 3. Gestión de ficheros, directorios e ínodos

## 3.1. Navegación, listado y gestión de archivos

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `cd` | Cambia el directorio actual. | `~`: directorio personal. `-`: directorio anterior. | `cd /home` |
| `ls` | Lista archivos y carpetas. | `-l`: listado detallado. `-a`: muestra ocultos. `-R`: recursivo. `-d`: muestra el directorio. `-i`: muestra el número de ínodo. | `ls -la` |
| `mkdir` | Crea directorios. | `-p`: crea carpetas intermedias. `-v`: muestra los directorios creados. | `mkdir -p documentos/apuntes` |
| `rmdir` | Elimina directorios vacíos. | `-p`: elimina también directorios superiores vacíos. | `rmdir carpeta` |
| `rm` | Elimina archivos y directorios. | `-r`: elimina directorios y su contenido. `-f`: fuerza la eliminación. `-i`: solicita confirmación. | `rm -i archivo.txt` |
| `cp` | Copia archivos y directorios. | `-r`: copia carpetas. `-p`: conserva permisos y fechas. `-v`: muestra el proceso. | `cp archivo.txt copia.txt` |

## 3.2. Movimiento, renombrado y enlaces

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `mv` | Mueve o cambia el nombre de archivos. | `-i`: pregunta antes de sobrescribir. `-n`: evita sobrescribir. `-v`: muestra las acciones. | `mv viejo.txt nuevo.txt` |
| `touch` | Crea un archivo vacío o actualiza su fecha. | `-a`: cambia el último acceso. `-m`: cambia la modificación. `-c`: evita crear archivos nuevos. | `touch prueba.txt` |
| `ln` | Crea enlaces entre archivos. | `-s`: crea un enlace simbólico. `-f`: fuerza la creación. | `ln -s archivo.txt acceso.txt` |

**Importante:** un enlace simbólico funciona como un acceso directo a otro archivo o directorio. Un enlace duro apunta al mismo contenido mediante otro nombre.

---

# 4. Visualización, edición y filtros de texto

## 4.1. Visualización y comparación de archivos

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `cat` | Muestra o concatena el contenido de archivos. | `-n`: numera todas las líneas. `-b`: numera las líneas con contenido. `-s`: agrupa líneas vacías. | `cat -n archivo.txt` |
| `head` | Muestra las primeras líneas de un archivo. | `-n N`: muestra N líneas. `-c N`: muestra N bytes. | `head -n 5 archivo.txt` |
| `tail` | Muestra las últimas líneas de un archivo. | `-n N`: muestra N líneas. `-f`: sigue los cambios en tiempo real. | `tail -n 5 archivo.txt` |
| `diff` | Compara dos archivos de texto. | `-y`: compara en dos columnas. `-u`: formato unificado. `-i`: ignora mayúsculas. | `diff -y archivo1.txt archivo2.txt` |

## 4.2. Conteo, edición y transformación de texto

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `wc` | Cuenta líneas, palabras y bytes. | `-l`: líneas. `-w`: palabras. `-c`: bytes. | `wc -l archivo.txt` |
| `nano` | Editor de texto sencillo para la terminal. | `-m`: activa el ratón. `-v`: modo de solo lectura. | `nano archivo.txt` |
| `vi / vim` | Editor de texto avanzado. | `-R`: solo lectura. `+N`: abre en una línea concreta. | `vim archivo.txt` |
| `sort` | Ordena líneas de texto. | `-t`: separador. `-k`: campo. `-n`: orden numérico. `-r`: orden inverso. | `sort -n numeros.txt` |
| `tr` | Sustituye o elimina caracteres. | `-d`: elimina caracteres. `-s`: agrupa caracteres repetidos. `-c`: utiliza el conjunto complementario. | `tr -s ' ' < archivo.txt` |
| `sed` | Modifica texto mediante instrucciones. | `s/cad1/cad2/`: sustituye texto. `g`: sustituye todas las apariciones. `-i`: modifica el archivo directamente. | `sed 's/debian/ubuntu/g' texto.txt` |

## 4.3. Búsqueda y manipulación de datos por campos

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `grep` | Busca palabras o patrones dentro de archivos. | `-i`: ignora mayúsculas. `-v`: muestra las líneas que no coinciden. `-c`: cuenta coincidencias. `-r`: búsqueda recursiva. `-w`: palabra completa. | `grep -i "error" archivo.txt` |
| `cut` | Extrae campos o columnas de un archivo. | `-d`: delimitador. `-f`: campos que se quieren mostrar. | `cut -d: -f1 archivo.txt` |
| `paste` | Une líneas de varios archivos. | `-d`: separador. `-s`: une las líneas de un mismo archivo. | `paste -d: archivo1.txt archivo2.txt` |
| `awk` | Analiza y procesa datos organizados por columnas. | `-F`: separador de campos. `$N`: selecciona un campo. | `awk -F: '{print $1}' archivo.txt` |
| `join` | Une archivos utilizando un campo común. | `-t`: separador. `-1`: campo del primer archivo. `-2`: campo del segundo. | `join -t: archivo1.txt archivo2.txt` |

---

# 5. Búsqueda, empaquetado y compresión

## 5.1. Búsqueda de archivos y compresión ZIP

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `find` | Busca archivos y directorios según diferentes criterios. | `-name`: busca por nombre. `-iname`: ignora mayúsculas. `-type f`: archivos. `-type d`: directorios. `-exec`: ejecuta una acción sobre los resultados. | `find . -name "*.txt"` |
| `zip` | Comprime archivos y carpetas en formato ZIP. | `-r`: incluye subdirectorios. `-q`: modo silencioso. `-v`: muestra información. | `zip -r copia.zip documentos/` |
| `unzip` | Extrae archivos ZIP. | `-d`: indica el destino. `-v`: muestra información. `-l`: lista el contenido. | `unzip copia.zip -d extraidos/` |

## 5.2. Empaquetado TAR y compresión

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `tar` | Agrupa archivos en un único paquete y permite comprimirlos. | `-c`: crear. `-x`: extraer. `-t`: listar contenido. `-v`: mostrar proceso. `-f`: indicar archivo. `-z`: usar gzip. `-j`: usar bzip2. `-C`: indicar destino. | `tar -czvf copia.tar.gz documentos/` |
| `gzip` | Comprime archivos utilizando el formato GZIP. | `-d`: descomprime. `-r`: recursivo. `-v`: muestra información. | `gzip documento.txt` |
| `gunzip` | Descomprime archivos GZIP. | `-v`: muestra información. `-k`: conserva el archivo comprimido. | `gunzip documento.txt.gz` |
| `bzip2` | Comprime archivos con el formato BZIP2. | `-d`: descomprime. `-v`: muestra información. `-k`: conserva el original. | `bzip2 archivo.txt` |
| `bunzip2` | Descomprime archivos BZIP2. | `-v`: muestra información. `-k`: conserva el archivo comprimido. | `bunzip2 archivo.txt.bz2` |

---

# 6. Permisos, usuarios y seguridad SSH

## 6.1. Identidad, permisos y propiedad de archivos

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `id` | Muestra el UID, GID y grupos de un usuario. | `-u`: UID. `-g`: GID principal. `-G`: todos los grupos. | `id usuario` |
| `groups` | Muestra los grupos a los que pertenece un usuario. | `--help`: ayuda. `--version`: versión. | `groups usuario` |
| `chmod` | Cambia los permisos de archivos y carpetas. | `-R`: aplica cambios recursivamente. `u`: usuario. `g`: grupo. `o`: otros. `a`: todos. `+`: añade. `-`: quita. `=`: establece. | `chmod 755 archivo.sh` |
| `umask` | Define los permisos por defecto de los nuevos archivos. | `-S`: muestra la máscara en formato simbólico. | `umask -S` |
| `chown` | Cambia el propietario de un archivo o carpeta. | `-R`: aplica el cambio recursivamente. `--reference`: utiliza otro archivo como referencia. | `chown usuario archivo.txt` |
| `chgrp` | Cambia el grupo propietario. | `-R`: aplica el cambio recursivamente. | `chgrp tecnicos archivo.txt` |

### Permisos en Linux

Los permisos básicos son:

| Permiso | Símbolo | Significado |
|---|---|---|
| Lectura | `r` | Permite consultar el contenido. |
| Escritura | `w` | Permite modificar el contenido. |
| Ejecución | `x` | Permite ejecutar archivos o acceder a directorios. |

Los permisos se pueden representar mediante números:

| Número | Permiso |
|---|---|
| 4 | Lectura |
| 2 | Escritura |
| 1 | Ejecución |
| 7 | Lectura, escritura y ejecución |
| 5 | Lectura y ejecución |
| 6 | Lectura y escritura |

Por ejemplo, `chmod 755 archivo.sh` establece permisos de lectura, escritura y ejecución para el propietario, y lectura y ejecución para el grupo y otros.

## 6.2. Cuentas, privilegios y acceso remoto SSH

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `adduser / useradd` | Crea usuarios en el sistema. | `-m`: crea el directorio personal. `-s`: asigna una shell. También permite añadir usuarios a grupos. | `sudo adduser tecnico01` |
| `groupadd` | Crea un nuevo grupo. | `-g`: establece un identificador GID. | `sudo groupadd tecnicos` |
| `sudo` | Ejecuta comandos con permisos de administrador. | `-u`: utiliza otro usuario. `-i`: inicia una sesión de administrador. | `sudo -u usuario whoami` |
| `ssh-keygen` | Genera claves para autenticarse mediante SSH. | `-t`: tipo de clave. `-b`: longitud. `-f`: ubicación del archivo. | `ssh-keygen -t ed25519` |
| `ssh-copy-id` | Copia una clave pública a un servidor remoto. | `-i`: indica el archivo de clave pública. | `ssh-copy-id usuario@192.168.1.50` |
| `ssh` | Permite conectarse de forma segura a otro equipo. | `-p`: puerto. `-i`: clave privada. También permite ejecutar comandos remotos. | `ssh usuario@192.168.1.50` |
| `scp` | Copia archivos entre equipos mediante SSH. | `-r`: copia carpetas. `-P`: indica el puerto. | `scp archivo.txt usuario@192.168.1.50:/home/usuario/` |

## 6.3. Transferencia interactiva por SFTP

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `sftp` | Permite enviar y recibir archivos de forma segura mediante SSH. | `-P`: especifica el puerto del servidor. | `sftp usuario@192.168.1.50` |

---

# 7. Diagnóstico del sistema, discos, red y servicios

## 7.1. Información del sistema y registros

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `journalctl` | Consulta los registros del sistema gestionados por systemd. | `-f`: seguimiento en tiempo real. `-u`: filtra por servicio. `-b`: registros del último arranque. | `journalctl -b` |
| `dmesg` | Muestra mensajes generados por el kernel. | `-T`: muestra fechas legibles. `-l`: filtra por nivel. | `dmesg -T` |
| `lsb_release` | Muestra información de la distribución Linux. | `-a`: muestra todos los datos disponibles. | `lsb_release -a` |
| `gnome-shell` | Permite consultar información del entorno gráfico GNOME. | `--version`: muestra la versión. | `gnome-shell --version` |
| `uname` | Muestra información del sistema y del kernel. | `-a`: toda la información. `-r`: versión del kernel. `-m`: arquitectura. | `uname -a` |

## 7.2. Memoria, discos y almacenamiento

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `free` | Muestra el uso de la memoria RAM y SWAP. | `-m`: megabytes. `-h`: unidades legibles. `-s N`: actualiza cada N segundos. | `free -h` |
| `df` | Muestra el espacio utilizado y disponible en los sistemas de archivos. | `-h`: unidades legibles. `-T`: tipo de sistema de archivos. `-a`: incluye todos. | `df -hT` |
| `du` | Calcula el espacio ocupado por archivos y carpetas. | `-h`: formato legible. `-s`: resumen. `-a`: incluye archivos. | `du -hs /home` |
| `lsblk` | Muestra discos y particiones en forma de árbol. | `-f`: muestra sistemas de archivos y UUID. `-a`: incluye dispositivos vacíos. | `lsblk -f` |
| `fdisk` | Permite consultar y gestionar tablas de particiones. | `-l`: lista las particiones. | `sudo fdisk -l` |
| `blkid` | Muestra información de los dispositivos y sus sistemas de archivos. | `-s UUID`: muestra el UUID. `-o value`: muestra solo el valor. | `sudo blkid` |

## 7.3. Sistemas de archivos, montaje y configuración

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `mkfs` | Crea un sistema de archivos en una partición. | `-F`: opción de fuerza en determinadas variantes. `-L`: establece una etiqueta. | `mkfs.ext4 -L datos /dev/sdb1` |
| `fsck` | Comprueba la consistencia de un sistema de archivos. | `-f`: fuerza la comprobación. `-y`: responde afirmativamente a las reparaciones. | `fsck /dev/sdb1` |
| `mount` | Monta un sistema de archivos en un directorio. | `-t`: tipo de sistema de archivos. `-o`: opciones. `-a`: monta los sistemas definidos en fstab. | `mount` |
| `umount` | Desmonta un sistema de archivos. | `-f`: fuerza el desmontaje en determinados casos. `-l`: desmontaje diferido. `-v`: información detallada. | `umount /mnt/datos` |
| `chroot` | Ejecuta procesos utilizando otro directorio como raíz. | Permite indicar el directorio y el comando que se ejecutará. | `chroot /mnt` |
| `hostname` | Muestra el nombre de red del equipo. | `-I`: muestra direcciones IP. `-f`: nombre de dominio completo. | `hostname` |

**Importante:** `fdisk`, `mkfs`, `fsck`, `mount` y `chroot` son herramientas de administración. Sus operaciones pueden afectar a los datos o al funcionamiento del sistema. Antes de utilizarlas hay que comprobar siempre el dispositivo y la operación que se va a realizar.

## 7.4. Servicios y configuración de red

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `hostnamectl` | Consulta y configura el nombre del equipo. | `set-hostname`: cambia el nombre del equipo. | `hostnamectl` |
| `systemctl` | Gestiona servicios y procesos de systemd. | `status`: consulta el estado. `start`: inicia. `stop`: detiene. `restart`: reinicia. `reload`: recarga la configuración. | `systemctl status ssh` |
| `netplan` | Gestiona la configuración de red en Ubuntu Server. | `apply`: aplica cambios. `try`: prueba la configuración. | `sudo netplan try` |
| `ip` | Gestiona interfaces, direcciones IP y rutas. | `a`: muestra direcciones. `link`: muestra interfaces. `route`: muestra rutas. | `ip a` |
| `ifup` | Activa una interfaz de red configurada. | `-a`: activa las interfaces configuradas para ello. | `sudo ifup enp0s3` |
| `ifdown` | Desactiva una interfaz de red. | `-a`: desactiva todas las interfaces configuradas. | `sudo ifdown enp0s3` |

## 7.5. DNS y descarga de archivos

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `nslookup` | Consulta servidores DNS para resolver nombres de dominio. | Permite indicar el dominio que se quiere consultar. | `nslookup google.com` |
| `resolvectl` | Consulta el estado de la resolución DNS en systemd. | `dns`: muestra servidores DNS. `status`: muestra información completa. | `resolvectl status` |
| `wget` | Descarga archivos desde servidores web o FTP. | `-O`: nombre de salida. `-c`: continúa una descarga. `-q`: modo silencioso. `-P`: directorio de destino. | `wget -O archivo.zip https://ejemplo.com/archivo.zip` |
| `curl` | Transfiere información desde o hacia servidores. | `-O`: conserva el nombre original. `-o`: indica nombre de salida. `-L`: sigue redirecciones. `-s`: modo silencioso. | `curl -L https://ejemplo.com` |

---

# 8. Gestión de paquetes y repositorios

## 8.1. Administración de paquetes APT

APT es el sistema de gestión de paquetes utilizado en distribuciones basadas en Debian. Permite instalar, actualizar, consultar y eliminar programas desde la terminal.

| Comando | Descripción | Opciones principales | Ejemplo |
|---|---|---|---|
| `apt update` / `apt-get update` | Actualiza la lista de paquetes disponibles en los repositorios. | No necesita opciones obligatorias. | `sudo apt update` |
| `apt upgrade` / `apt-get upgrade` | Actualiza los paquetes instalados. | Actualiza sin eliminar paquetes para resolver dependencias. | `sudo apt upgrade` |
| `apt full-upgrade` / `apt-get full-upgrade` | Actualiza el sistema y puede instalar o eliminar paquetes para resolver dependencias. | Realiza una actualización completa. | `sudo apt full-upgrade` |
| `apt install` / `apt-get install` | Instala un paquete y sus dependencias. | Se indica el nombre del paquete. | `sudo apt install curl` |
| `apt remove` / `apt-get remove` | Desinstala un paquete conservando su configuración. | Se indica el paquete que se quiere eliminar. | `sudo apt remove curl` |
| `apt purge` / `apt-get purge` | Desinstala un paquete y elimina también su configuración. | Se indica el paquete que se quiere eliminar. | `sudo apt purge curl` |
| `apt autoremove` / `apt-get autoremove` | Elimina dependencias que ya no son necesarias. | No necesita opciones obligatorias. | `sudo apt autoremove` |
| `apt search` / `apt-cache search` | Busca paquetes disponibles en los repositorios. | Se indica el término de búsqueda. | `apt search editor` |
| `apt show` / `apt-cache show` | Muestra información detallada de un paquete. | Se indica el nombre del paquete. | `apt show curl` |
| `apt policy` / `apt-cache policy` | Muestra las versiones disponibles de un paquete. | Se indica el nombre del paquete. | `apt policy curl` |
| `apt list --installed` | Muestra los paquetes instalados en el sistema. | `--installed`: limita el listado a los instalados. | `apt list --installed` |
| `apt clean` / `apt-get clean` | Limpia los paquetes descargados de la caché local. | No necesita opciones obligatorias. | `sudo apt clean` |
| `apt autoclean` / `apt-get autoclean` | Elimina paquetes obsoletos de la caché. | No necesita opciones obligatorias. | `sudo apt autoclean` |
| `add-apt-repository` | Añade o elimina repositorios externos. | `-r`: elimina un repositorio. `-y`: acepta automáticamente la confirmación. | `sudo add-apt-repository --help` |

---

## 📌 Consejos para trabajar con la terminal

- Comprueba siempre en qué directorio te encuentras con `pwd`.
- Utiliza `ls -la` para ver también los archivos ocultos.
- Consulta `man` cuando no conozcas un comando.
- Ten cuidado antes de modificar permisos o propietarios.
- Comprueba el espacio disponible con `df -h`.
- Utiliza `ip a` para consultar las direcciones IP.
- Antes de modificar discos o particiones, asegúrate de conocer qué dispositivo estás utilizando.
- No ejecutes comandos como administrador si no es necesario.

---

<p align="center">
  <i>Manual de referencia GNU/Linux · Módulo de Implantación de Sistemas Operativos (ISO)</i>
</p>
