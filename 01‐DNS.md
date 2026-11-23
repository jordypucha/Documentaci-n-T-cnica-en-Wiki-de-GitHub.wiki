# 01-DNS: Servidor de Nombres de Dominio (BIND / named)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor DNS primario (Master) encargado de la resolución directa de nombres para el dominio local `pucha.lab`.
* **Hostname y IP:** `srv-puchajordy` (`192.168.18.179`).
* **Puertos utilizados:** `53/tcp` y `53/udp` (servicio `dns`).
* **Paquete instalado:** `bind-9.18.33-31.el10.x86_64`.
* **Rutas de configuración y respaldo:**
  * Configuración principal: `/etc/named.conf`
  * Archivo de zona directa: `/var/named/pucha.lab.zone`
  * Respaldo: `/root/backups_interciclo/named.conf.2026-11-22_1507`

---

## 02 Despliegue y Configuración

### Instalación y estado del servicio
```bash
rpm -q bind && sudo systemctl status named --no-pager
```
* El servicio `named.service` se encuentra habilitado (`enabled`) y en ejecución (`active (running)`).

### Definición de zona en `/etc/named.conf`
```text
zone "pucha.lab" IN {
    type master;
    file "pucha.lab.zone";
    allow-update { none; };
};
```


### Archivo de zona directa (`/var/named/pucha.lab.zone`)
```dns
\$TTL 86400
@ IN SOA ns1.pucha.lab. admin.pucha.lab. (
    2026112201 ; Serial
    3600       ; Refresh
    1800       ; Retry
    604800     ; Expire
    86400 )    ; Minimum TTL

; Registros NS
@   IN NS   ns1.pucha.lab.

; Registros A
@   IN A    192.168.18.179
ns1 IN A    192.168.18.179
srv IN A    192.168.18.179
www IN A    192.168.18.179
ssh IN A    192.168.18.179
```


---

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Firewalld:** Se habilitó el servicio `dns` en la zona `public` (`firewall-cmd --add-service=dns --permanent && firewall-cmd --reload`) para permitir consultas externas por el puerto 53.
* **SELinux:** Se mantuvo en modo `Enforcing`, asegurando que el archivo `/var/named/pucha.lab.zone` conserve los permisos de lectura para el usuario/grupo `named` (`named_zone_t`).

---

## 04 Pruebas de Aceptación y Troubleshooting

### Validación de sintaxis en servidor
```bash
sudo named-checkconf && sudo named-checkzone pucha.lab /var/named/pucha.lab.zone
```
* **Salida:** `zone pucha.lab/IN: loaded serial 2026112201` / `OK`.

### Pruebas de resolución desde cliente Windows (PowerShell)
```powershell
nslookup www.pucha.lab 192.168.18.179
nslookup ssh.pucha.lab 192.168.18.179
```
* **Resultado:** Ambos registros resuelven correctamente a la dirección IP `192.168.18.179`.

[Inserta aquí captura de nslookup desde Windows y checkzone en Linux]

### Incidente y Solución
* **Incidente:** En los registros de `systemctl status named` aparecían mensajes de `network unreachable resolving './NS/IN'` al intentar consultar servidores raíz externos.
* **Solución:** Se diagnosticó que correspondía a consultas IPv6 hacia los *root hints* mientras la red opera sobre IPv4 (`192.168.18.0/24`). Se comprobó que la resolución autoritativa de la zona local `pucha.lab` funcionaba sin errores ni latencia hacia los clientes.
