# 03 - Normalización del Servidor

## Objetivo

Establecer una configuración base estandarizada del sistema para garantizar coherencia operativa, correcta identificación del servidor y estabilidad en tareas administrativas.

Este proceso define el baseline inicial del laboratorio.

---

## 1. Actualización del Sistema

Se actualizaron los repositorios y paquetes instalados:

sudo apt update
sudo apt upgrade -y

Justificación:

Mantener el sistema actualizado reduce vulnerabilidades y asegura compatibilidad con versiones recientes del kernel y servicios.

---

## 2. Configuración de Zona Horaria

Se verificó la configuración inicial mediante:

timedatectl

Inicialmente el sistema se encontraba en:

Time zone: Etc/UTC (UTC, +0000)

Se decidió configurar la zona horaria local para coherencia con logs y auditoría:

sudo timedatectl set-timezone America/Bogota

Validación posterior:

timedatectl

Resultado esperado:

Time zone: America/Bogota (-0500)

Importancia:

Una zona horaria correcta es crítica para:
- Análisis de logs
- Troubleshooting
- Correlación de eventos

---

## 3. Identificación del Sistema (Hostname)

Se verificó el hostname actual:

hostnamectl

Hostname inicial:

tnsrv01

Se definió un nombre más descriptivo para el laboratorio:

sudo hostnamectl set-hostname Ubuntu-lab-ssh

Después de reiniciar el sistema:

sudo reboot

El prompt quedó:

sebastian@Ubuntu-lab-ssh:~$

Importancia:

Un hostname claro facilita:
- Identificación en entornos multi-servidor
- Gestión remota
- Organización documental

---

## 4. Información del Sistema Base

Se validó información general del sistema:

hostnamectl

Datos relevantes:

Sistema Operativo:
Ubuntu 24.04.4 LTS

Virtualización:
Oracle VM VirtualBox

Arquitectura:
x86_64

Kernel activo:

uname -r

Resultado:

6.8.0-101-generic

Esta información define el baseline técnico del entorno.

---

## 5. Sincronización de Hora (NTP)

Se validó el estado del servicio de sincronización:

timedatectl

Confirmando:

NTP service: active
System clock synchronized: yes

La sincronización de hora es crítica para consistencia operativa.

---

## Resultado Final

Servidor Ubuntu 24.04 LTS con:

- Sistema actualizado
- Zona horaria correctamente configurada
- Hostname estandarizado
- Kernel validado
- Sincronización NTP activa
- SSH operativo y persistente

El sistema queda listo para aplicar configuraciones de seguridad y endurecimiento.