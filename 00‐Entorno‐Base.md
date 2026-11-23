# 00-Entorno-Base: Identificación, Red y Respaldos

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Nodo base virtualizado sobre Oracle VirtualBox que actúa como servidor multipropósito (DNS, Web y SSH) con políticas de seguridad activas.
* **Sistema Operativo:** CentOS Stream 10 (Coughlan) - Kernel `6.12.0-284.el10.x86_64` (x86-64).
* **Hostname asignado:** `srv-puchajordy`
* **Usuario administrador:** `jpgalarza`
* **Direccionamiento IP:** `192.168.18.179/24` (Interfaz `enp0s3`)
* **Puertos/Servicios habilitados:** `cockpit`, `dhcpv6-client`, `dns` (53), `ftp` (21), `http` (80), `2222/tcp` (SSH).
* **Rutas de respaldo:** `/root/backups_interciclo/`

---

## 02 Despliegue y Configuración

### Verificación de identidad y red
```bash
whoami && hostnamectl && ip -4 a show enp0s3
```
* **Salida obtenida:** Usuario `jpgalarza`, hostname `srv-puchajordy` e IP `192.168.18.179/24` asignada en `enp0s3`.

### Gestión de respaldos previos
Antes de modificar archivos críticos de configuración, se creó el directorio `/root/backups_interciclo/` y se almacenaron copias con marca de tiempo:
```bash
sudo ls -lh /root/backups_interciclo/
```
**Archivos respaldados:**
* `httpd.conf.2026-11-22_1521` (12K)
* `named.conf.2026-11-22_1507` (1.7K)
* `sshd_config.2026-11-22_1606` (3.6K)
* `sshd_config.2026-11-22_1627` (3.6K)

---

## 03 Aseguramiento Seguridad SELinux/Firewall

El sistema mantiene activos los controles de seguridad obligatorios sin deshabilitarlos:
```bash
getenforce && sudo firewall-cmd --list-all
```
* **SELinux:** `Enforcing`.
* **Firewalld:** Zona `public` activa en la interfaz `enp0s3`.
* **Servicios permitidos:** `cockpit dhcpv6-client dns ftp http`.
* **Puertos personalizados:** `2222/tcp`.

---

## 04 Pruebas de Aceptación y Troubleshooting

### Prueba de conectividad externa (Salida a Internet)
Se ejecutó una prueba ICMP de 10 paquetes hacia los servidores DNS de Google (`8.8.8.8`):
```bash
ping -c 10 8.8.8.8
```
* **Resultado:** `10 packets transmitted, 10 received, 0% packet loss`, tiempo promedio `39.734 ms`.

[Inserta aquí captura de consola de identificación, ping y respaldos]

### Incidente y Solución
* **Incidente:** Al ejecutar `hostnamectl` con un usuario sin privilegios (`jpgalarza`), el sistema arrojó el mensaje `Failed to query product UUID, ignoring: Access denied`.
* **Solución:** Se verificó que es un comportamiento esperado por restricciones de lectura de hardware virtualizado para usuarios estándar; la información del sistema operativo y el hostname estático (`srv-puchajordy`) se consultaron correctamente sin afectar la operación.
