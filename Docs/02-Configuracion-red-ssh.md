# 02 - Configuración y Validación de Red

## Objetivo

Configurar correctamente la conectividad de red del servidor virtual para permitir administración remota vía SSH desde el host.

---

## 1. Análisis Inicial

Al ejecutar:

ip a

Se identificaron dos interfaces principales:

1. lo (loopback)
2. enp0s3 (interfaz de red virtual)

### Loopback (lo)

Dirección:
127.0.0.1

Esta interfaz solo permite comunicación interna dentro del mismo sistema y no es válida para conexiones remotas.

---

## 2. Problema Detectado: Connection Refused

Inicialmente la máquina virtual estaba configurada en modo:

NAT

Resultado:

- El servicio SSH estaba activo
- El puerto 22 estaba escuchando
- Pero no era accesible desde el host

Diagnóstico:

El modo NAT en VirtualBox no permite conexiones entrantes directas sin configuración de port forwarding.

---

## 3. Solución Aplicada

Se modificó la configuración del adaptador de red a:

Adaptador Puente

Justificación:

El modo puente permite que la máquina virtual obtenga una IP del mismo router que el host, ubicándose en la misma red local.

---

## 4. Verificación de IP Asignada

Después del cambio se ejecutó:

ip a

Se obtuvo una dirección del tipo:

192.168.x.x/24

Se confirmó que el host tenía IP en el mismo rango mediante:

ipconfig (en Windows)

Esto validó que ambas máquinas se encontraban en la misma red local.

---

## 5. Validación de Puerto Escuchando

Se verificó que el servicio SSH estuviera escuchando correctamente:

sudo ss -tulnp | grep 22

Resultado esperado:

LISTEN 0 128 0.0.0.0:22

Interpretación:

0.0.0.0 indica que el servicio escucha en todas las interfaces IPv4 disponibles.

---

## 6. Prueba de Conectividad Exitosa

Desde el host se ejecutó:

ssh usuario@IP_DEL_SERVIDOR

Resultado:

Conexión remota establecida correctamente.

---

## Conclusiones Técnicas

- NAT no es adecuado para administración directa sin reglas adicionales.
- Adaptador puente simplifica el acceso remoto en entornos de laboratorio.
- La validación del puerto escuchando es fundamental para descartar problemas de red.