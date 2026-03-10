# 08 - Gestión de Almacenamiento y Montaje de Discos

---

Objetivo

Implementar almacenamiento adicional en el servidor mediante la creación de particiones, formateo del sistema de archivos y montaje persistente del disco dentro del sistema.

Este procedimiento simula la administración de almacenamiento en servidores empresariales donde se agregan discos para datos operativos, backups o servicios específicos.

---

## 1. Adición de Disco Virtual

Se agregó un nuevo disco virtual a la máquina utilizando VirtualBox.

Configuración utilizada:

Tipo de disco: VDI

Asignación: Dinámicamente asignado

Tamaño: 5 GB

Este procedimiento simula la incorporación de almacenamiento adicional a un servidor.

---

## 2. Detección del Disco en el Sistema

Una vez iniciado el sistema, se verificó la detección del nuevo dispositivo de almacenamiento mediante:

lsblk

Salida esperada:

sda    25G
├─sda1
└─sda2

sdb     5G

Donde:

sda corresponde al disco principal del sistema

sdb corresponde al nuevo disco agregado

Para validar información detallada del dispositivo se utilizó:

sudo fdisk -l

---

## 3. Creación de Partición

El disco agregado se encontraba sin particiones, por lo que se procedió a crear una mediante la herramienta:

sudo fdisk /dev/sdb

Dentro de la herramienta se ejecutaron las siguientes acciones:

n   → crear nueva partición
p   → partición primaria
1   → número de partición
enter → tamaño por defecto
w   → guardar cambios

Después del proceso se creó la partición:

/dev/sdb1

Verificación:

lsblk

---

## 4. Creación del Sistema de Archivos

La nueva partición fue formateada utilizando el sistema de archivos ext4, estándar en sistemas Linux:

sudo mkfs.ext4 /dev/sdb1

Este proceso prepara el dispositivo para almacenamiento de datos.

---

## 5. Creación del Punto de Montaje

Se creó un directorio dentro de la estructura del servidor para montar el nuevo almacenamiento:

sudo mkdir /srv/data

El directorio /srv es utilizado comúnmente para almacenar datos asociados a servicios del sistema.

---

## 6. Montaje Manual del Disco

Se montó la partición en el directorio creado mediante:

sudo mount /dev/sdb1 /srv/data

Verificación:

df -h

Salida esperada:

/dev/sdb1   5G   20M   4.8G   /srv/data

Esto confirma que el almacenamiento está disponible para uso.

---

## 7. Configuración de Montaje Persistente

Para asegurar que el disco se monte automáticamente en cada inicio del sistema se configuró el archivo:

/etc/fstab

Primero se obtuvo el identificador único del dispositivo:

sudo blkid

Ejemplo de resultado:

/dev/sdb1: UUID="a1b2c3d4-5678-90ab-cdef" TYPE="ext4"

Posteriormente se editó el archivo de configuración:

sudo nano /etc/fstab

Agregando la siguiente línea:

UUID=a1b2c3d4-5678-90ab-cdef /srv/data ext4 defaults 0 2

Esto permite que el sistema monte automáticamente el disco durante el arranque.

---

## 8. Validación de Configuración

Antes de reiniciar el sistema se validó la configuración ejecutando:

sudo mount -a

La ausencia de errores confirma que la configuración es correcta.

Finalmente se verificó el montaje mediante:

df -h
Resultado Final

El servidor cuenta ahora con almacenamiento adicional configurado correctamente.

Configuración implementada:

Disco virtual adicional de 5 GB

Partición creada en /dev/sdb1

Sistema de archivos ext4

Punto de montaje /srv/data

Montaje persistente configurado en /etc/fstab

El almacenamiento queda disponible para datos operativos, servicios o backups dentro del servidor.

