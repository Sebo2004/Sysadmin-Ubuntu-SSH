# 10 - Gestión y Rotación de Logs con Logrotate

---

Objetivo

Implementar un mecanismo de gestión y rotación automática de logs utilizando la herramienta logrotate.

La rotación de logs es una práctica fundamental en la administración de servidores Linux, ya que evita el crecimiento descontrolado de archivos de registro que podrían consumir el espacio disponible en disco y afectar la estabilidad del sistema.

---

## 1. Verificación de la Herramienta

Primero se verificó la existencia de la herramienta logrotate en el sistema.

which logrotate

Resultado esperado:

/usr/sbin/logrotate

En sistemas Ubuntu Server, logrotate generalmente viene instalado por defecto.

---

## 2. Revisión de Configuraciones Existentes

El sistema mantiene reglas de rotación para múltiples servicios dentro del directorio:

ls /etc/logrotate.d/

Ejemplo de salida:

apt
rsyslog
ufw
apache2

Cada archivo representa una política de rotación aplicada a logs de diferentes servicios del sistema.

---

## 3. Creación de Regla Personalizada

Para el laboratorio se creó una política de rotación para el archivo de log generado durante las pruebas de automatización con cron.

Se creó un nuevo archivo de configuración:

sudo nano /etc/logrotate.d/cron-test

Configuración aplicada:

/var/log/cron-test.log {
    su root root
    daily
    rotate 7
    compress
    missingok
    notifempty
}

---

## 4. Descripción de Parámetros
Parámetro	Función
daily	rota el log una vez al día
rotate 7	conserva hasta 7 versiones antiguas
compress	comprime los logs antiguos para ahorrar espacio
missingok	evita errores si el archivo no existe
notifempty	evita rotar archivos vacíos
su root root	ejecuta la rotación con permisos de root

La directiva su es necesaria cuando el archivo se encuentra en directorios con restricciones de seguridad como /var/log.

---

## 5. Prueba Manual de Rotación

Para validar el funcionamiento se forzó manualmente la ejecución de logrotate:

sudo logrotate -f /etc/logrotate.d/cron-test

Este comando obliga a ejecutar la rotación inmediatamente sin esperar al ciclo diario programado por el sistema.

---

## 6. Validación de Resultados

Se verificaron los archivos generados después de la rotación:

ls /var/log/cron-test*

Resultado esperado:

cron-test.log
cron-test.log.1.gz

El proceso de rotación funciona de la siguiente manera:

El archivo actual se renombra a .1

Se crea un nuevo archivo vacío para continuar registrando eventos

Las versiones más antiguas se comprimen automáticamente

Ejemplo de rotaciones posteriores:

cron-test.log
cron-test.log.1
cron-test.log.2.gz
cron-test.log.3.gz

Cuando se alcanza el límite configurado (rotate 7), los logs más antiguos son eliminados.

---

## 7. Consideraciones Operativas

Durante las pruebas se observó que logrotate no genera nuevas rotaciones si el archivo actual está vacío.

Este comportamiento se debe a la directiva:

notifempty

La cual evita la rotación innecesaria de archivos que no contienen información.

Para forzar nuevas rotaciones durante pruebas es necesario generar contenido dentro del archivo de log.

Ejemplo:

echo "test log $(date)" | sudo tee -a /var/log/cron-test.log
Resultado

Se implementó un sistema funcional de gestión y rotación automática de logs utilizando logrotate.

Esto permite:

Controlar el crecimiento de archivos de log

Mantener historial de registros

Optimizar el uso del almacenamiento

Facilitar tareas de auditoría y troubleshooting

La gestión adecuada de logs es una práctica estándar en la administración de sistemas Linux en entornos productivos.

Observación del Sistema

Durante el análisis del directorio /var/log se identificaron archivos de registro importantes del sistema:

Archivo	Descripción
auth.log	registros de autenticación y accesos SSH
syslog	eventos generales del sistema
kern.log	mensajes del kernel
boot.log	eventos durante el arranque
dpkg.log	instalación y actualización de paquetes
ufw.log	actividad del firewall

Estos archivos constituyen fuentes clave para tareas de monitoreo, auditoría y diagnóstico de problemas en sistemas Linux.