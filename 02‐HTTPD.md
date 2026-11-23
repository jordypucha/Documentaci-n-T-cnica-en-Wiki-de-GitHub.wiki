# 02-HTTPD: Servidor Web Apache

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor web encargado de alojar la página institucional personalizada accesible mediante el dominio `http://pucha.lab`.
* **Hostname y IP:** `srv-puchajordy` (`192.168.18.179`).
* **Puerto utilizado:** `80/tcp` (HTTP).
* **Paquete instalado:** `httpd-2.4.63-18.el10.x86_64`.
* **Rutas de configuración y respaldo:**
  * Configuración principal: `/etc/httpd/conf/httpd.conf`
  * Directorio raíz web: `/var/www/html/` (`index.html`, `logo.png`)
  * Respaldo: `/root/backups_interciclo/httpd.conf.2026-11-22_1521`

---

## 02 Despliegue y Configuración

### Verificación de paquete y servicio
```bash
rpm -q httpd && sudo systemctl status httpd --no-pager
```
* El servicio `httpd.service` se encuentra habilitado (`enabled`) y escuchando peticiones en el puerto `80`.

### Personalización de `index.html`
Se integró el encabezado institucional en `/var/www/html/index.html`:
```bash
grep -C 3 "Logo Institucional" /var/www/html/index.html
```
```html
<div style="text-align: center; padding: 20px; background-color: #f4f4f4; border-bottom: 2px solid #ccc;">
  <img src="logo.png" alt="Logo Institucional" style="max-height: 100px;">
  <h2>Servidor Web - Jordy Steven Pucha Galarza (jpgalarza)</h2>
  <p>Hostname: srv-PuchaJordy | Dominio: www.pucha.lab</p>
</div>
```


---

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Firewalld:** Servicio `http` agregado a la zona `public` (`firewall-cmd --add-service=http --permanent && firewall-cmd --reload`).
* **SELinux:** Se verificó que todos los recursos web en `/var/www/html/` mantengan el contexto de seguridad `httpd_sys_content_t` en modo `Enforcing`:
```bash
ls -laZ /var/www/html/
```
* `index.html` -> `unconfined_u:object_r:httpd_sys_content_t:s0`
* `logo.png` -> `unconfined_u:object_r:httpd_sys_content_t:s0`

---

## 04 Pruebas de Aceptación y Troubleshooting

### Prueba funcional desde navegador cliente
* Se accedió desde el navegador del equipo anfitrión Windows a la URL `http://pucha.lab`.
* **Resultado:** Carga exitosa del banner con los logos institucionales (UCUENCATEC / TEC AZUAY) y los datos del servidor (`Jordy Steven Pucha Galarza (jpgalarza)` / `srv-PuchaJordy`).

[Inserta aquí captura del navegador mostrando http://pucha.lab]

### Incidente y Solución
* **Incidente:** Al arrancar Apache, el log registró la advertencia `AH00558: httpd: Could not reliably determine the server's fully qualified domain name` y las imágenes subidas desde el directorio del usuario (`jpgalarza`) podían presentar bloqueo de lectura por contexto SELinux.
* **Solución:** Se aplicó `restorecon -Rv /var/www/html/` para asignar el contexto `httpd_sys_content_t` a `logo.png` e `index.html`, garantizando su correcta visualización sin desactivar SELinux.
