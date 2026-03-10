# 06 - Configuración de Mensajes Institucionales

---

Objetivo

Configurar mensajes informativos y de advertencia dentro del sistema para informar a los usuarios sobre el uso restringido del servidor y establecer avisos administrativos.

Estos mensajes son utilizados comúnmente en entornos corporativos para advertencias legales y operativas.

---

## 1. Configuración de Mensaje Posterior al Login (MOTD)

Se editó el archivo:

/etc/motd

Mediante:

sudo nano /etc/motd

Se configuró el siguiente mensaje institucional:
***************************************************************************

ACCESO RESTRINGIDO

Este sistema es propiedad de la organización.
El acceso está limitado a usuarios autorizados.

Toda actividad realizada en este sistema puede ser
monitoreada, registrada y auditada.

***************************************************************************
Este mensaje aparece después de iniciar sesión.

---

### 2. Desactivación del MOTD Dinámico

Ubuntu genera información automática del sistema mediante scripts ubicados en:

/etc/update-motd.d/

Para evitar mostrar información sensible del sistema, se desactivó la ejecución de dichos scripts:

sudo chmod -x /etc/update-motd.d/*

Esto permite mostrar únicamente el mensaje administrativo definido en /etc/motd.

---

## 3. Configuración de Banner de Advertencia SSH

Se creó un archivo de advertencia previo al inicio de sesión SSH:

sudo nano /etc/issue.net

Contenido del banner:

***************************************************************************

ACCESO RESTRINGIDO

Este sistema es propiedad de la organización.
El acceso está limitado a usuarios autorizados.

Toda actividad realizada en este sistema puede ser
monitoreada, registrada y auditada.

***************************************************************************

---

## 4. Activación del Banner en SSH

Se editó el archivo de configuración del servicio SSH:

sudo nano /etc/ssh/sshd_config

Se habilitó el parámetro:

Banner /etc/issue.net

Posteriormente se validó la configuración:

sudo sshd -t

Y se reinició el servicio:

sudo systemctl restart ssh
Resultado Final

El servidor presenta los siguientes mensajes institucionales:

Banner de advertencia antes del login SSH

Mensaje administrativo después del login

Información del sistema oculta para usuarios

Esto mejora la seguridad y establece advertencias claras de uso del sistema.