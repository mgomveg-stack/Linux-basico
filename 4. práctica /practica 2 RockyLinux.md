# Práctica 2: Ampliación – Estudio de Rocky Linux: instalación de paquetes

> **Tipo de documentación:** trabajo teórico. No se ha instalado Rocky Linux ni se han ejecutado los comandos de este documento. Los comandos aparecen como ejemplos para explicar cómo se administrarían los paquetes en un sistema Rocky Linux.

## Índice

1. [Introducción a Rocky Linux](#1-introducción-a-rocky-linux)
2. [Qué es un paquete y qué es RPM](#2-qué-es-un-paquete-y-qué-es-rpm)
3. [Repositorios de software](#3-repositorios-de-software)
4. [El gestor de paquetes DNF](#4-el-gestor-de-paquetes-dnf)
5. [Operaciones básicas con paquetes](#5-operaciones-básicas-con-paquetes)
6. [Actualizaciones y mantenimiento](#6-actualizaciones-y-mantenimiento)
7. [Dependencias, firmas y seguridad](#7-dependencias-firmas-y-seguridad)
8. [Ejemplo teórico de administración de un paquete](#8-ejemplo-teórico-de-administración-de-un-paquete)
9. [Diferencias entre DNF y APT](#9-diferencias-entre-dnf-y-apt)
10. [Conclusión](#10-conclusión)
11. [Fuentes consultadas](#11-fuentes-consultadas)

---

## 1. Introducción a Rocky Linux

Rocky Linux es un sistema operativo GNU/Linux de código abierto, orientado a servidores y entornos profesionales. Forma parte de la familia de distribuciones compatibles con Red Hat Enterprise Linux (RHEL).

Su objetivo es ofrecer una plataforma estable y adecuada para servicios como servidores web, bases de datos, aplicaciones empresariales y otros recursos de red.

Como en cualquier sistema operativo, es necesario instalar programas, corregir errores y mantener el software actualizado. Para estas tareas Rocky Linux utiliza un sistema de gestión de paquetes basado en **RPM** y administrado habitualmente mediante **DNF**.

## 2. Qué es un paquete y qué es RPM

Un paquete es un archivo que contiene un programa o componentes necesarios para que funcione. Puede incluir archivos ejecutables, bibliotecas, documentación y datos de configuración.

**RPM** significa *RPM Package Manager*. Es el formato y sistema de gestión de paquetes utilizado por Rocky Linux y otras distribuciones de la familia Red Hat.

Los paquetes RPM suelen tener la extensión `.rpm`. En su información se incluyen datos como:

- Nombre del programa.
- Versión y número de lanzamiento.
- Arquitectura del procesador compatible.
- Descripción del contenido.
- Dependencias necesarias.
- Información de firma y procedencia, cuando corresponda.

RPM permite consultar e instalar paquetes locales, mientras que DNF facilita la gestión de programas desde repositorios y resuelve automáticamente las dependencias.

## 3. Repositorios de software

Un repositorio es un almacén organizado de paquetes de software. Puede estar alojado en un servidor de Internet o en una ubicación local.

DNF consulta los repositorios configurados para encontrar programas, versiones y actualizaciones. En Rocky Linux se utilizan repositorios oficiales, entre ellos:

- **BaseOS:** contiene los componentes fundamentales del sistema operativo.
- **AppStream:** ofrece aplicaciones, lenguajes, entornos de ejecución y otros componentes.
- **CRB (CodeReady Builder):** proporciona paquetes adicionales que pueden ser necesarios para determinados programas o dependencias, según la versión de Rocky Linux.
- **EPEL:** repositorio adicional mantenido por la comunidad Fedora que ofrece paquetes complementarios para sistemas Enterprise Linux compatibles.

Los repositorios se configuran mediante archivos con extensión `.repo`, que normalmente se encuentran en:

```text
/etc/yum.repos.d/
```

En estos archivos se define, entre otros datos, el nombre del repositorio, su dirección, si está habilitado y la clave utilizada para verificar los paquetes.

Para consultar los repositorios configurados se utilizaría:

```bash
dnf repolist
dnf repolist --all
```

Es recomendable utilizar repositorios conocidos y fiables, ya que el software instalado puede tener acceso a partes importantes del sistema.

## 4. El gestor de paquetes DNF

**DNF** significa *Dandified YUM*. Es el gestor de paquetes utilizado en Rocky Linux para buscar, instalar, actualizar y eliminar software.

DNF facilita la administración del sistema porque:

1. Busca los paquetes disponibles en los repositorios.
2. Comprueba qué versión se puede instalar.
3. Identifica las dependencias necesarias.
4. Descarga los paquetes requeridos.
5. Presenta un resumen de los cambios antes de aplicarlos.
6. Ejecuta la operación cuando el administrador la confirma.

Para modificar los paquetes del sistema normalmente se necesitan permisos de administrador. Por eso se utiliza `sudo` delante de los comandos.

La forma general de una orden es:

```bash
sudo dnf operación nombre_del_paquete
```

## 5. Operaciones básicas con paquetes

A continuación se explican las operaciones más habituales. **Son ejemplos teóricos; no se han ejecutado en una máquina Rocky Linux.**

### 5.1. Buscar un paquete

Permite localizar un programa en los repositorios habilitados.

```bash
dnf search nombre_paquete
```

Por ejemplo, para buscar el editor de texto nano:

```bash
dnf search nano
```

### 5.2. Consultar información

Muestra información de un paquete, como su descripción, versión, arquitectura y repositorio de procedencia.

```bash
dnf info nombre_paquete
```

Ejemplo:

```bash
dnf info nano
```

### 5.3. Instalar un paquete

Instala un programa y, si es necesario, también los paquetes de los que depende.

```bash
sudo dnf install nombre_paquete
```

Ejemplo:

```bash
sudo dnf install nano
```

Antes de confirmar, DNF muestra un resumen de los paquetes que instalará y el espacio que ocuparán.

### 5.4. Consultar los paquetes instalados

Para mostrar los paquetes que ya están instalados:

```bash
dnf list installed
```

Para comprobar si un paquete concreto está instalado:

```bash
rpm -q nombre_paquete
```

### 5.5. Eliminar un paquete

Permite desinstalar un programa:

```bash
sudo dnf remove nombre_paquete
```

DNF informa de los paquetes que se eliminarán junto con el solicitado. Es importante revisar ese resumen antes de confirmar, para evitar retirar componentes que todavía sean necesarios.

### 5.6. Consultar qué paquete proporciona un comando

Cuando se conoce el nombre de un comando, pero no el paquete que lo instala, se puede consultar:

```bash
dnf provides */nombre_comando
```

Esta función ayuda a identificar qué paquete contiene un archivo o ejecutable.

## 6. Actualizaciones y mantenimiento

Mantener el software actualizado es importante para corregir errores, mejorar la estabilidad y recibir correcciones de seguridad.

### 6.1. Consultar actualizaciones

Para comprobar qué actualizaciones están disponibles:

```bash
dnf check-update
```

### 6.2. Actualizar los paquetes

Para aplicar las actualizaciones disponibles:

```bash
sudo dnf upgrade
```

DNF calcula qué paquetes deben actualizarse y resuelve las dependencias necesarias. Antes de continuar presenta un resumen para que el administrador pueda revisarlo.

### 6.3. Consultar el historial

DNF mantiene un historial de las operaciones realizadas. Para consultarlo:

```bash
dnf history
```

El historial permite revisar instalaciones, actualizaciones y eliminaciones anteriores.

### 6.4. Limpiar la caché

DNF guarda metadatos y archivos descargados temporalmente. Para limpiar la caché:

```bash
sudo dnf clean all
```

La limpieza puede liberar espacio, aunque DNF tendrá que descargar de nuevo los metadatos cuando los necesite.

## 7. Dependencias, firmas y seguridad

### 7.1. Dependencias

Una dependencia es un componente que un programa necesita para funcionar. Por ejemplo, una aplicación puede necesitar una biblioteca compartida o una herramienta adicional.

DNF comprueba estas relaciones y propone instalar las dependencias necesarias. Esto evita que el usuario tenga que localizar manualmente cada componente.

### 7.2. Firmas digitales y claves GPG

Los repositorios pueden utilizar firmas digitales para comprobar la autenticidad e integridad de los paquetes. GPG es una herramienta criptográfica que permite verificar esas firmas mediante claves públicas.

La verificación ayuda a detectar paquetes que no proceden de una fuente reconocida o que podrían haber sido modificados.

### 7.3. Buenas prácticas

Para administrar paquetes de forma segura se recomienda:

- Utilizar repositorios oficiales o de confianza.
- Mantener el sistema actualizado.
- Leer el resumen de operaciones antes de aceptar.
- No instalar archivos RPM descargados de páginas desconocidas.
- Comprobar la procedencia y la firma de los paquetes cuando corresponda.
- Evitar eliminar paquetes del sistema sin conocer su función.
- Utilizar una cuenta normal y recurrir a `sudo` solo cuando sea necesario.

## 8. Ejemplo teórico de administración de un paquete

Este ejemplo reúne el proceso que seguiría un administrador para localizar, estudiar, instalar, comprobar y retirar un programa. Se utiliza `tree` como paquete ilustrativo.

**Paso 1. Buscar el paquete**

```bash
dnf search tree
```

La búsqueda permite comprobar si existe un paquete con ese nombre en los repositorios habilitados.

**Paso 2. Consultar sus características**

```bash
dnf info tree
```

Se mostraría información como la descripción, la versión disponible y el repositorio de origen.

**Paso 3. Instalarlo**

```bash
sudo dnf install tree
```

DNF comprobaría las dependencias y pediría confirmación antes de realizar los cambios.

**Paso 4. Comprobar si está instalado**

```bash
rpm -q tree
```

Esta consulta indicaría si el paquete está instalado y mostraría su versión.

**Paso 5. Eliminarlo**

```bash
sudo dnf remove tree
```

DNF mostraría qué elementos se retirarían y solicitaría confirmación.

Este recorrido representa el ciclo básico de administración de un paquete. No significa que se haya realizado la instalación en un equipo.

## 9. Diferencias entre DNF y APT

DNF y APT son gestores de paquetes que cumplen funciones similares, pero se utilizan en familias de distribuciones diferentes.

| Característica | DNF | APT |
|---|---|---|
| Distribuciones habituales | Rocky Linux, Fedora y RHEL | Debian y Ubuntu |
| Formato de paquetes | RPM | DEB |
| Instalar | `dnf install` | `apt install` |
| Eliminar | `dnf remove` | `apt remove` |
| Buscar | `dnf search` | `apt search` |
| Información | `dnf info` | `apt show` |
| Actualizar paquetes | `dnf upgrade` | `apt upgrade` |
| Consultar repositorios | `dnf repolist` | Fuentes configuradas en APT |

Ambos gestores automatizan la resolución de dependencias y permiten mantener el sistema actualizado. La diferencia principal está en el formato de paquetes y en las herramientas utilizadas por cada familia de distribuciones.

## 10. Conclusión

Rocky Linux dispone de un sistema de administración de software basado en paquetes RPM y en el gestor DNF. Gracias a estas herramientas, un administrador puede localizar programas, consultar sus características, instalarlos, actualizarlos y eliminarlos de una forma organizada.

Los repositorios permiten acceder a software mantenido y clasificado, mientras que la gestión automática de dependencias simplifica las instalaciones. Las firmas digitales y el uso de fuentes fiables contribuyen a mantener la seguridad del sistema.

En conclusión, conocer RPM, DNF y los repositorios es fundamental para administrar Rocky Linux, especialmente cuando se utiliza como sistema operativo para servidores.

> **Alcance de este trabajo:** esta entrega es una ampliación teórica basada en documentación técnica. No se ha instalado Rocky Linux, no se han ejecutado los comandos y no se aportan capturas de una instalación real.

## 11. Fuentes consultadas

1. [Documentación oficial de Rocky Linux – DNF Package Manager](https://docs.rockylinux.org/guides/package_management/dnf_package_manager/)
2. [Documentación oficial de Rocky Linux – Software Management](https://docs.rockylinux.org/books/admin_guide/13-softwares/)
3. [Documentación de Rocky Linux](https://docs.rockylinux.org/)

