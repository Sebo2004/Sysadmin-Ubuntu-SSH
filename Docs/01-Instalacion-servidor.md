# 01 - Instalación del Entorno Base

## Objetivo

Implementar un servidor Linux minimalista utilizando virtualización local, con el propósito de simular un entorno real de administración remota vía SSH.

Este laboratorio se desarrolla sobre:

- Host: Windows
- Virtualización: Oracle VM VirtualBox
- Sistema Operativo: Ubuntu 24.04 LTS (Server)
- Acceso: SSH

---

## 1. Creación de la Máquina Virtual

Se creó una máquina virtual con las siguientes características:

- Tipo: Linux
- Versión: Ubuntu (64-bit)
- RAM asignada: 2 GB
- CPU: 1 núcleo
- Disco: 20 GB (dinámico)

Se eligió una configuración mínima, suficiente para administración de servidor sin entorno gráfico.

---

## 2. Configuración de Red

Inicialmente se configuró en modo NAT, lo que impidió conexiones entrantes desde el host.

Posteriormente se cambió a:

Adaptador Puente

Justificación:

El modo puente permite que la VM obtenga una IP directamente del router, ubicándose en la misma red local que el host, permitiendo así conexiones SSH directas.

---

## 3. Instalación del Sistema Operativo

Se instaló Ubuntu 24.04 LTS (Server) con configuración básica:

- Usuario administrador creado manualmente
- Sin entorno gráfico
- Sin paquetes adicionales innecesarios

El objetivo fue mantener el sistema lo más minimalista posible.

---

## 4. Verificación de Red

Se validó la asignación de IP mediante:

ip a

Se identificó correctamente:

- Interfaz loopback (lo) → 127.0.0.1
- Interfaz de red física (enp0s3) → 192.168.x.x

Se descartó la IP loopback por no ser accesible externamente.

---

## 5. Instalación de OpenSSH Server

El sistema solo tenía instalado el cliente SSH por defecto.

Se procedió a instalar el servidor:

sudo apt update
sudo apt install openssh-server -y

Luego se habilitó el servicio:

sudo systemctl enable ssh
sudo systemctl start ssh

Validación:

sudo systemctl status ssh
sudo ss -tulnp | grep 22

Resultado esperado:

- Servicio activo (active running)
- Puerto 22 escuchando en 0.0.0.0

---

## 6. Conexión Remota Exitosa

Desde el host Windows se realizó conexión vía:

ssh usuario@IP_DEL_SERVIDOR

Resultado:

Conexión establecida correctamente.
El acceso remoto quedó persistente tras reinicio del sistema.

---

## Problemas Encontrados

1. Error "Connection refused"
   - Causa: Adaptador en NAT
   - Solución: Cambio a Adaptador Puente

2. Pantalla negra tras reinicio
   - Causa: Controlador gráfico y aceleración 3D
   - Solución: Cambiar a VBoxSVGA y desactivar 3D

3. Layout de teclado incorrecto (US)
   - Impactó ingreso de credenciales y uso del símbolo |
   - Identificado mediante pruebas y corregido posteriormente

---

## Resultado Final

Servidor Ubuntu 24.04 LTS operativo con:

- Red configurada en modo puente
- SSH activo y persistente
- Acceso remoto funcional
- Entorno listo para continuar con tareas de administración