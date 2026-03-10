# 07 - Control de Permisos y Acceso

---

Objetivo

Implementar una estructura de almacenamiento con control de acceso basado en grupos, permitiendo simular un entorno empresarial donde distintos departamentos acceden únicamente a sus propios recursos.

---

## 1. Creación de Estructura de Directorios

Se creó una jerarquía de directorios para representar áreas organizacionales:

sudo mkdir -p /srv/empresa/admin
sudo mkdir -p /srv/empresa/operaciones
sudo mkdir -p /srv/empresa/auditoria

Verificación:

ls -l /srv

El directorio /srv es utilizado tradicionalmente para almacenar datos asociados a servicios del sistema.

---

## 2. Asignación de Propietarios de Grupo

Cada directorio fue asignado al grupo correspondiente:

sudo chown :admins /srv/empresa/admin
sudo chown :operaciones /srv/empresa/operaciones
sudo chown :auditoria /srv/empresa/auditoria

Verificación:

ls -l /srv/empresa
3. Configuración de Permisos de Acceso

Se establecieron permisos para permitir acceso completo al propietario y al grupo, bloqueando el acceso a otros usuarios:

sudo chmod 770 /srv/empresa/admin
sudo chmod 770 /srv/empresa/operaciones
sudo chmod 770 /srv/empresa/auditoria

Significado de 770:

Propietario: lectura, escritura, ejecución

Grupo: lectura, escritura, ejecución

Otros usuarios: sin acceso

---

## 4. Activación de Herencia de Grupo (setgid)

Para asegurar que los nuevos archivos hereden el grupo del directorio se habilitó el bit setgid:

sudo chmod g+s /srv/empresa/admin
sudo chmod g+s /srv/empresa/operaciones
sudo chmod g+s /srv/empresa/auditoria

Verificación:

ls -ld /srv/empresa/*

El resultado muestra la presencia de la letra s en los permisos del grupo.

---

## 5. Validación de Permisos

Se probó el acceso mediante cambio de usuario:

su - operador

Creación de archivo dentro de su área correspondiente:

touch /srv/empresa/operaciones/prueba.txt

Intentar acceder a directorios de otros departamentos genera:

Permission denied

Esto confirma el correcto funcionamiento del control de acceso.

Resultado Final

Se implementó una estructura de almacenamiento con control de acceso basado en grupos.

El sistema ahora cuenta con:

Directorios organizacionales separados

Permisos restringidos por grupo

Herencia automática de grupo en archivos nuevos

Acceso limitado según rol del usuario

Esto simula un esquema básico de administración de recursos utilizado en servidores empresariales.