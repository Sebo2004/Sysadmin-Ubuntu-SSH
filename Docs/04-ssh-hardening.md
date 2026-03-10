# 04 - Hardening del Servicio SSH
Objetivo

Implementar medidas básicas de seguridad sobre el servicio SSH para garantizar acceso remoto controlado, reducir superficie de ataque y cumplir buenas prácticas de administración de servidores Linux.

Este proceso fortalece el acceso remoto del laboratorio.

---

## 1. Verificación del Servicio SSH

Se verificó la instalación y estado del servicio:

which ssh
systemctl status ssh

Se validó que el servicio estuviera en estado:

active (running)

Antes de aplicar cambios en la configuración se comprobó la sintaxis:

sudo sshd -t

Importancia:

Validar sintaxis evita interrupciones del servicio por errores de configuración.

---

## 2. Bloqueo de Acceso Root por SSH

Se verificó el estado de la cuenta root:

sudo passwd -S root

Resultado:

root L

La letra L indica que la cuenta está bloqueada.

Adicionalmente, se definió explícitamente en la configuración del servicio:

sudo nano /etc/ssh/sshd_config

Parámetro aplicado:

PermitRootLogin no

Justificación:

Evitar acceso directo como root reduce riesgos de compromisos críticos.

---

## 3. Implementación de Autenticación por Clave Pública

Se generó un par de claves RSA 4096 bits desde el cliente y se configuró el archivo:

~/.ssh/authorized_keys

Se establecieron permisos adecuados:

chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chown -R usuario:usuario ~/.ssh

Se validó el acceso exitoso mediante llave antes de modificar métodos de autenticación.

Importancia:

La autenticación por clave pública es más segura que el uso de contraseñas tradicionales.

---

## 4. Deshabilitación de Autenticación por Contraseña

Una vez validado el acceso por llave, se deshabilitó el acceso por contraseña.

Edición del archivo:

sudo nano /etc/ssh/sshd_config

Parámetros establecidos:

PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no

Validación:

sudo sshd -t

Reinicio del servicio:

sudo systemctl restart ssh

Justificación:

Deshabilitar contraseñas mitiga ataques de fuerza bruta automatizados.

---

## 5. Configuración de Firewall (UFW)

Se configuró el firewall permitiendo únicamente el puerto SSH:

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw enable

Verificación:

sudo ufw status

Importancia:

Reducir puertos abiertos disminuye la superficie de exposición del servidor.

Resultado Final

Servidor configurado con:

Acceso SSH únicamente mediante clave pública

Autenticación por contraseña deshabilitada

Acceso root bloqueado

Firewall activo permitiendo únicamente el puerto 22

Servicio validado antes de reinicios

El servidor queda preparado para continuar con políticas de seguridad adicionales y normalización avanzada.