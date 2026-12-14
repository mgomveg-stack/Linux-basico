# Permisos en Linux

## 1. ¿Qué son los permisos?

En Linux, los permisos indican qué usuarios pueden acceder a los archivos y directorios y qué acciones pueden realizar sobre ellos.

Gracias a este sistema, podemos proteger la información y controlar quién puede modificar o ejecutar determinados archivos.

## 2. Tipos de permisos

Linux utiliza tres permisos principales:

| Permiso | Símbolo | Significado |
|---|---|---|
| Lectura | `r` | Permite leer el contenido de un archivo. |
| Escritura | `w` | Permite modificar un archivo. |
| Ejecución | `x` | Permite ejecutar un archivo o acceder a un directorio. |

## 3. Tipos de usuarios

Los permisos se organizan en tres grupos:

- **Propietario (u):** usuario dueño del archivo.
- **Grupo (g):** usuarios que pertenecen al grupo del archivo.
- **Otros (o):** resto de usuarios del sistema.

## 4. Comando ls -l

El comando `ls -l` permite consultar los permisos de los archivos y directorios.

Ejemplo:

```bash
ls -l
```

Una salida podría ser:

```bash
-rwxr-xr-- 1 usuario usuario 1200 archivo.txt
```

Los primeros caracteres indican el tipo de archivo y sus permisos.

## 5. Modificar permisos con chmod

El comando `chmod` permite cambiar los permisos de archivos y directorios.

Ejemplo:

```bash
chmod 755 archivo.txt
```

También podemos utilizar letras:

```bash
chmod u+x archivo.sh
```

Este comando añade el permiso de ejecución al propietario.

## 6. Cambiar el propietario con chown

El comando `chown` permite cambiar el propietario de un archivo o directorio.

Ejemplo:

```bash
chown usuario archivo.txt
```

## 7. Resumen de comandos

| Comando | Función |
|---|---|
| `ls -l` | Muestra los permisos. |
| `chmod` | Modifica los permisos. |
| `chown` | Cambia el propietario. |
| `chgrp` | Cambia el grupo propietario. |

## 8. Conclusión

Los permisos son una parte fundamental de Linux, ya que permiten controlar el acceso a los archivos y directorios. Conocer comandos como `chmod`, `chown` y `ls -l` facilita la administración y seguridad del sistema.
