# 09 - Automatización de Tareas con Cron
Objetivo

Implementar automatización de tareas administrativas mediante el uso del servicio cron, permitiendo ejecutar procesos programados sin intervención manual.

La automatización es una práctica fundamental en la administración de sistemas Linux, utilizada comúnmente para:

Backups automáticos

Limpieza de archivos

Ejecución de scripts de mantenimiento

Monitoreo programado

Rotación de logs

---

## 1. Verificación del Servicio Cron

Primero se verificó el estado del servicio encargado de ejecutar tareas programadas:

systemctl status cron

Resultado esperado:

active (running)

Esto confirma que el servicio de programación de tareas se encuentra operativo.

---

## 2. Edición de Tareas Programadas

Las tareas programadas para el usuario administrador se gestionan mediante:

sudo crontab -e

Este comando abre el archivo de configuración de cron asociado al usuario root, permitiendo definir tareas programadas.

La estructura de cron se define mediante cinco campos de tiempo:

m h dom mon dow command

Donde:

Campo	Significado
m	minuto
h	hora
dom	día del mes
mon	mes
dow	día de la semana

---

## 3. Creación de Archivo de Prueba

Para validar el funcionamiento de cron se creó un archivo de log donde se registrarán las ejecuciones programadas:

sudo nano /var/log/cron-test.log

Este archivo permitirá observar los resultados generados por las tareas programadas.

---

## 4. Configuración de Tarea Automatizada de Prueba

Se configuró una tarea que ejecuta un comando cada minuto para validar el correcto funcionamiento del sistema de automatización.

Configuración agregada en crontab:

* * * * * echo "Cron funcionando $(date)" >> /var/log/cron-test.log

Descripción:

Ejecuta el comando cada minuto.

Registra la fecha y hora de ejecución.

Guarda el resultado en el archivo /var/log/cron-test.log.

---

## 5. Verificación de Ejecución

Después de esperar aproximadamente un minuto, se verificó el contenido del archivo de log:

cat /var/log/cron-test.log

Resultado esperado:

Cron funcionando Sun Mar 9 22:41:01 -05 2026
Cron funcionando Sun Mar 9 22:42:01 -05 2026
Cron funcionando Sun Mar 9 22:43:01 -05 2026

Esto confirma que el sistema de automatización está ejecutando correctamente las tareas programadas.

---

## 6. Buenas Prácticas

En entornos productivos es recomendable registrar la salida de los comandos para facilitar el análisis de errores y auditoría.

Ejemplo con registro de salida:

0 2 * * * rsync -a /srv/empresa /srv/backups >> /var/log/backup.log 2>&1

Esto permite almacenar tanto la salida estándar como los errores en un archivo de log.

Resultado

Se implementó un mecanismo funcional de automatización de tareas mediante cron, permitiendo programar la ejecución periódica de comandos administrativos.

Esta capacidad es fundamental en la administración de servidores Linux, facilitando la ejecución automática de procesos de mantenimiento y gestión del sistema.