# Linux Server Administration Lab

Laboratorio práctico de **Administración de Sistemas Linux** enfocado en la configuración, normalización y gestión de un servidor **Ubuntu Server 24.04 LTS** en un entorno virtualizado.

El objetivo del proyecto es simular tareas reales que realiza un **Sysadmin Junior**, incluyendo configuración de acceso remoto, gestión de usuarios, automatización, backups y manejo de logs.

---

# Objetivos del Proyecto

Este laboratorio busca desarrollar habilidades prácticas en:

* Instalación y configuración de **Ubuntu Server**
* Acceso remoto seguro mediante **SSH**
* Normalización y configuración base del sistema
* Gestión de **usuarios y permisos**
* Implementación de **banners administrativos**
* Automatización de tareas con **cron**
* Implementación de **backups con rsync**
* Gestión y rotación de **logs con logrotate**
* Configuración de **almacenamiento adicional**
* Prácticas básicas de **hardening del sistema**

---

# Entorno del Laboratorio

El entorno utilizado para el laboratorio fue:

| Componente        | Tecnología                |
| ----------------- | ------------------------- |
| Sistema Operativo | Ubuntu Server 24.04.4 LTS |
| Virtualización    | VirtualBox                |
| Acceso Remoto     | SSH                       |
| Cliente SSH       | MobaXterm                 |
| Kernel            | 6.8.x                     |
| Arquitectura      | x86_64                    |

La máquina virtual se configuró con red en **modo Bridge**, permitiendo acceso remoto desde la red local.

---

# Estructura del Proyecto

La documentación del laboratorio se encuentra organizada en archivos Markdown dentro del repositorio.

```
linux-server-admin-lab/

README.md

docs/

01-instalacion-servidor.md
02-configuracion-red-ssh.md
03-normalizacion-servidor.md
04-shh-hardening.md
05-Gestion-de-usuarios-y-grupos.md
06-Configuracion-de-mensajes-institucionales.md
07-Control-de-permisos-y-accesos.md
08-Gestión-de-Almacenamiento-y-Montaje-de-Discos.md
09-Automatización-de-Tareas-con-Cron.md 
10-Gestión-y-Rotación-de-Logs-con-Logrotate.md
```

Cada documento describe el procedimiento realizado, comandos utilizados y validaciones correspondientes.

---

# Configuraciones Implementadas

## Instalación del Servidor

Se instaló **Ubuntu Server 24.04 LTS** sobre VirtualBox utilizando una configuración mínima orientada a administración remota.

---

## Configuración de Red

Se configuró el adaptador de red en modo:

```
Bridge Adapter
```

Esto permite que la máquina virtual obtenga una IP dentro de la red local y pueda ser administrada remotamente mediante SSH.

---

## Acceso Remoto SSH

Se habilitó el servicio SSH para administración remota del servidor.

Comandos principales utilizados:

```
sudo systemctl enable ssh
sudo systemctl start ssh
```

Validación del servicio:

```
systemctl status ssh
```

---

## Hardening Básico SSH

Se aplicaron configuraciones básicas de seguridad:

* Verificación de acceso por usuario
* Uso de autenticación por llave
* Restricción de accesos innecesarios

Archivo configurado:

```
/etc/ssh/sshd_config
```

---

## Gestión de Usuarios

Se realizaron pruebas de administración de usuarios incluyendo:

* creación de usuarios
* asignación de permisos
* uso de `sudo`
* verificación de políticas de contraseña

Comandos utilizados:

```
useradd
passwd
usermod
sudo
```

---

## Banner Administrativo

Se configuró un mensaje de advertencia para accesos al sistema mediante SSH.

Archivo utilizado:

```
/etc/motd
```

Ejemplo del mensaje mostrado:

```
Sistema administrado por el área de infraestructura.
Acceso restringido a personal autorizado.
Toda actividad puede ser monitoreada.
```

---

## Automatización con Cron

Se implementaron tareas programadas mediante `cron`.

Ejemplo de tarea:

```
* * * * * echo "Cron funcionando $(date)" >> /var/log/cron-test.log
```

Esto permitió validar la ejecución automática de tareas en el sistema.

---

## Backups con rsync

Se implementó un sistema básico de respaldo utilizando:

```
rsync
```

Ejemplo:

```
rsync -a /srv/empresa /srv/backups
```

Este mecanismo permite replicar información entre directorios manteniendo estructura y permisos.

---

## Gestión de Logs

Se configuró rotación automática de logs utilizando:

```
logrotate
```

Configuración aplicada:

```
/var/log/cron-test.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
```

Esto permite controlar el crecimiento de archivos de log en el sistema.

---

## Gestión de Almacenamiento

Se simuló la adición de un disco adicional al servidor y su posterior configuración.

Proceso realizado:

1. detección del disco (`lsblk`)
2. creación de filesystem (`mkfs`)
3. creación de punto de montaje
4. montaje manual (`mount`)
5. persistencia en `/etc/fstab`

Esto permite que el disco sea montado automáticamente al reiniciar el servidor.

---

# Comandos Clave Practicados

Durante el laboratorio se utilizaron múltiples herramientas de administración de sistemas:

```
lsblk
df
mount
systemctl
journalctl
rsync
crontab
logrotate
chmod
chown
useradd
passwd
```

---

# Resultados del Laboratorio

El laboratorio permitió implementar un entorno funcional de administración Linux que incluye:

* servidor accesible remotamente
* automatización de tareas
* gestión de usuarios
* respaldo de información
* rotación de logs
* almacenamiento persistente

Estas prácticas reflejan tareas comunes en la administración de servidores Linux en entornos empresariales.

---

# Posibles Mejoras Futuras

Algunas mejoras que podrían implementarse a futuro incluyen:

* monitoreo del sistema
* implementación de firewall avanzado
* centralización de logs
* automatización mediante scripts
* uso de herramientas de configuración como Ansible

---

# Autor

Sebastian Santos
Laboratorio personal de aprendizaje en administración de sistemas Linux.

---

# Licencia

Este proyecto se publica con fines educativos.
