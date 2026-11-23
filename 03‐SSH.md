# 03-SSH: Acceso Remoto Seguro (OpenSSH)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Administración remota segura del servidor mediante protocolo SSH sobre un puerto no estándar para mitigar ataques automatizados.
* **Hostname y IP:** `srv-puchajordy` (`192.168.18.179`).
* **Puerto personalizado:** `2222/tcp`.
* **Servicio:** `sshd.service` (OpenSSH server daemon).
* **Rutas de configuración y respaldo:**
  * Archivo de configuración: `/etc/ssh/sshd_config`
  * Respaldos: `/root/backups_interciclo/sshd_config.2026-11-22_1606` y `sshd_config.2026-11-22_1627`

---

## 02 Despliegue y Configuración

### Cambio de puerto en `/etc/ssh/sshd_config`
Se modificó la directiva `Port` para operar en el puerto `2222` y se reinició el demonio `sshd`:
```bash
sudo grep "^Port" /etc/ssh/sshd_config
```
* **Salida:** `Port 2222`.

### Verificación de socket en escucha
```bash
sudo ss -tlpn | grep sshd && sudo systemctl status sshd --no-pager
```
* **Salida:** `LISTEN 0 128 0.0.0.0:2222` y `[::]:2222` bajo `sshd.service` (`active (running)`).

---

## 03 Aseguramiento Seguridad SELinux/Firewall
Para permitir que `sshd` escuche en el puerto `2222` sin deshabilitar SELinux (`Enforcing`), se registró el puerto en las políticas de SELinux y en el firewall:
1. **SELinux (`semanage`):**
   ```bash
   sudo semanage port -a -t ssh_port_t -p tcp 2222
   sudo semanage port -l | grep ssh_port_t
   ```
   * **Salida:** `ssh_port_t tcp 2222, 22`.
2. **Firewalld:**
   * Se habilitó el puerto `2222/tcp` en la zona `public` (`firewall-cmd --add-port=2222/tcp --permanent && firewall-cmd --reload`).

---

## 04 Pruebas de Aceptación y Troubleshooting

### Prueba de conexión remota por dominio y puerto personalizado
Desde Windows PowerShell se inició sesión utilizando el registro DNS `ssh.pucha.lab` y el puerto `2222`:
```powershell
ssh -p 2222 jpgalarza@ssh.pucha.lab
```
* **Resultado:** Autenticación exitosa mediante contraseña para `jpgalarza` desde `192.168.18.31`, obteniendo el prompt `[jpgalarza@srv-puchajordy ~]$`.

[Inserta aquí captura de la conexión SSH desde PowerShell y el estado del servicio]

### Incidente y Solución
* **Incidente:** Al cambiar el puerto a `2222` en `/etc/ssh/sshd_config` y reiniciar `sshd`, el servicio fallaba al iniciar (`Permission denied` al hacer bind al puerto 2222) debido al bloqueo preventivo de SELinux en modo `Enforcing`.
* **Solución:** Se instaló/utilizó la herramienta `semanage` para etiquetar el puerto `2222/tcp` bajo el tipo `ssh_port_t`, permitiendo que el servicio arrancara correctamente manteniendo la seguridad del sistema intacta.
