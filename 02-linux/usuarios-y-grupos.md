# Usuarios y grupos en Linux

## 1. Introducción

Linux es un sistema operativo multiusuario, lo que significa que varias personas pueden utilizar el mismo sistema con cuentas diferentes.

Cada usuario tiene sus propios permisos y puede pertenecer a uno o varios grupos.

La administración de usuarios y grupos permite organizar el sistema y controlar el acceso a los archivos y directorios.

## 2. Tipos de usuarios

En Linux podemos encontrar diferentes tipos de usuarios:

- **Root:** es el superusuario y tiene todos los permisos del sistema.
- **Usuarios normales:** utilizan el sistema y tienen permisos limitados.
- **Usuarios de sistema:** son cuentas utilizadas por servicios y procesos internos.

## 3. Comandos para gestionar usuarios

| Comando | Función |
|---|---|
| `whoami` | Muestra el usuario actual. |
| `who` | Muestra los usuarios conectados. |
| `id` | Muestra información del usuario y sus grupos. |
| `adduser` | Crea un usuario nuevo. |
| `userdel` | Elimina un usuario. |
| `passwd` | Permite cambiar una contraseña. |
| `usermod` | Modifica la configuración de un usuario. |

### Ejemplos

Consultar el usuario actual:

```bash
whoami
```

Consultar información del usuario:

```bash
id
```

Crear un usuario:

```bash
sudo adduser alumno
```

Cambiar la contraseña:

```bash
sudo passwd alumno
```

## 4. Gestión de grupos

Los grupos permiten reunir varios usuarios para administrar sus permisos de forma conjunta.

Algunos comandos importantes son:

| Comando | Función |
|---|---|
| `groups` | Muestra los grupos del usuario. |
| `groupadd` | Crea un grupo. |
| `groupdel` | Elimina un grupo. |
| `groupmod` | Modifica un grupo. |
| `gpasswd` | Administra los miembros de un grupo. |

### Ejemplos

Consultar los grupos:

```bash
groups
```

Crear un grupo:

```bash
sudo groupadd alumnos
```

Añadir un usuario a un grupo:

```bash
sudo usermod -aG alumnos alumno
```

## 5. Archivos importantes

Linux almacena información relacionada con los usuarios y grupos en diferentes archivos:

| Archivo | Contenido |
|---|---|
| `/etc/passwd` | Información de las cuentas de usuario. |
| `/etc/shadow` | Información protegida de las contraseñas. |
| `/etc/group` | Información de los grupos del sistema. |

## 6. Diferencia entre usuarios y grupos

- Un usuario representa una cuenta individual del sistema.
- Un grupo reúne a varios usuarios para compartir permisos y facilitar la administración.

## 7. Conclusión

La gestión de usuarios y grupos es fundamental para administrar correctamente un sistema Linux. Gracias a estos comandos podemos crear cuentas, modificar sus características y organizar los permisos de acceso.
