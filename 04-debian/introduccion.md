# Debian GNU/Linux

## 1. ¿Qué es Debian?

Debian es una distribución de GNU/Linux de código abierto. Es un sistema operativo libre que destaca por su estabilidad, seguridad y fiabilidad.

Se utiliza tanto en ordenadores personales como en servidores y entornos profesionales.

## 2. Características principales

- Es un sistema operativo de código abierto.
- Es gratuito y permite su modificación.
- Destaca por su estabilidad y seguridad.
- Dispone de una gran cantidad de paquetes de software.
- Cuenta con una amplia comunidad de usuarios y desarrolladores.
- Permite utilizar diferentes entornos de escritorio.

## 3. Instalación de Debian

Para instalar Debian es necesario disponer de una imagen ISO del sistema operativo y preparar una máquina física o virtual.

Durante la instalación se realizan diferentes pasos:

1. Seleccionar el idioma.
2. Configurar la ubicación y la zona horaria.
3. Configurar el teclado.
4. Establecer el nombre del equipo.
5. Crear los usuarios y establecer las contraseñas.
6. Configurar el disco y las particiones.
7. Instalar el sistema base.
8. Seleccionar los programas y el entorno de escritorio.
9. Finalizar la instalación y reiniciar el equipo.

## 4. Primeros pasos después de instalar Debian

Una vez instalado el sistema, podemos realizar algunas comprobaciones y tareas básicas desde la terminal.

Actualizar la lista de paquetes:

```bash
sudo apt update
```

Actualizar los paquetes instalados:

```bash
sudo apt upgrade
```

Consultar la versión de Debian:

```bash
cat /etc/debian_version
```

Consultar la información del sistema:

```bash
hostnamectl
```

Mostrar el espacio disponible en disco:

```bash
df -h
```

## 5. Gestión de paquetes

Debian utiliza APT como herramienta para gestionar los paquetes del sistema.

Algunos comandos habituales son:

| Comando | Función |
|---|---|
| `sudo apt update` | Actualiza la lista de paquetes. |
| `sudo apt upgrade` | Actualiza los paquetes instalados. |
| `sudo apt install paquete` | Instala un programa. |
| `sudo apt remove paquete` | Desinstala un programa. |
| `sudo apt search paquete` | Busca un paquete. |
| `sudo apt autoremove` | Elimina dependencias que ya no se necesitan. |

## 6. Conclusión

Debian es una distribución muy utilizada en la administración de sistemas. Su estabilidad, seguridad y variedad de herramientas hacen que sea una opción adecuada para aprender Linux y trabajar con servidores.
