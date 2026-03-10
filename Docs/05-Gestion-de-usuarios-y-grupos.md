# 05 - Gestión de Usuarios y Grupos

---
## Objetivo

Implementar una estructura básica de usuarios y grupos que simule un entorno organizacional, permitiendo aplicar control de acceso y separación de responsabilidades dentro del servidor.

Este proceso permite administrar privilegios de forma estructurada.

---

## 1. Verificación de Usuarios del Sistema

Se verificaron los usuarios existentes en el sistema mediante:

cat /etc/passwd

También se listaron únicamente los nombres de usuario:

cut -d: -f1 /etc/passwd

Esto permitió identificar los usuarios del sistema y el usuario administrativo creado durante la instalación.

---

## 2. Creación de Grupos Organizacionales

Se crearon grupos que representan áreas dentro de una estructura empresarial:

sudo groupadd admins
sudo groupadd operaciones
sudo groupadd auditoria

Verificación:

cat /etc/group | grep admins
cat /etc/group | grep operaciones
cat /etc/group | grep auditoria

Importancia:

Los grupos permiten administrar permisos de forma centralizada para múltiples usuarios.

---

## 3. Creación de Usuarios Operativos

Se crearon usuarios que representan distintos roles dentro del sistema:

sudo adduser adminsys
sudo adduser operador
sudo adduser auditor

Durante el proceso se definieron contraseñas y se dejaron los campos informativos opcionales.

---

### 4. Asignación de Usuarios a Grupos

Se asignaron los usuarios a sus respectivos grupos:

Administrador del sistema:

sudo usermod -aG admins adminsys

Operador del sistema:

sudo usermod -aG operaciones operador

Auditor:

sudo usermod -aG auditoria auditor

Verificación:

id adminsys
id operador
id auditor

---

### 5. Asignación de Privilegios Administrativos

El usuario administrativo fue agregado al grupo sudo:

sudo usermod -aG sudo adminsys

Verificación:

groups adminsys

Resultado esperado:

El usuario pertenece a los grupos:

adminsys

admins

sudo

Resultado Final

El sistema cuenta ahora con una estructura básica de identidades:

Usuarios creados:

adminsys

operador

auditor

Grupos organizacionales:

admins

operaciones

auditoria

---

El usuario adminsys posee privilegios administrativos mediante sudo.