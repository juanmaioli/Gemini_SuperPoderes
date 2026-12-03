---
name: evaluaciondefallos
description: Investiga la causa raíz de fallos catastróficos, cuelgues o reinicios inesperados del sistema y evalúa los daños en discos, sistemas de archivos, logs y servicios ( también responde a evaluaciondefalloa ).
---

# 🚨 Habilidad: Evaluación de Fallos (`evaluaciondefallos`)

Cuando el usuario invoque **`evaluaciondefallos`** (o **`evaluaciondefalloa`**) o pida diagnosticar un fallo catastrófico, cuelgue o reinicio brusco del sistema, ejecutá de forma autónoma este protocolo forense en español de Argentina (`es_AR`) y respondé de forma ultra concisa (`menostexto`).

## 1. 🔍 Investigación de Causa Raíz (Arranques y Kernel)
1. **Historial de reinicios y caídas:**
   - Ejecutá `last -x -n 15` y `sudo -n journalctl --list-boots` para identificar cuándo ocurrió el `crash` y qué arranque (`-1`, `-2`, etc.) colapsó.
2. **Registros del kernel en el arranque fallido:**
   - Inspeccioná los últimos minutos del boot que sufrió el corte (`sudo -n journalctl -b <BOOT_ID> -p 0..4 --no-pager | tail -n 100`).
   - Revisá [`/var/log/kern.log`](file:///var/log/kern.log) y [`/var/log/syslog`](file:///var/log/syslog) buscando *Kernel Panic*, *Oops*, *OOM Killer*, *Interrupt/Log Storm* (ej. volcados repetitivos de drivers como `C2H content`), o desconexiones de hardware USB/PCIe (`lsusb`, `lspci`).
   - Revisá [`/var/log/dpkg.log`](file:///var/log/dpkg.log) por actualizaciones recientes de paquetes o módulos DKMS.

## 2. 📊 Evaluación de Daños
Verificá sistemáticamente los 5 pilares de integridad del sistema:

1. **Salud Física de Discos (SMART):**
   - Ejecutá `sudo -n smartctl -H <disco>` individualmente para cada unidad física (`nvme0n1`, `sda`, `sdb`, etc.).
2. **Integridad de Sistemas de Archivos (`ext4` / `vfat`):**
   - Revisá el estado de cada partición con `sudo -n tune2fs -l <particion> | grep -E "Filesystem state|Errors|Last checked"`.
   - Verificá en el boot posterior al fallo si `systemd-fsck` o el kernel limpiaron inodos huérfanos (`orphan cleanup` / `Clearing orphaned inode`).
   - Inspeccioná `/lost+found`, `/home/lost+found` y puntos de montaje adicionales para descartar archivos fragmentados o perdidos.
3. **Daño Colateral en Espacio de Logs (`/var/log` y `journald`):**
   - Comprobá si una tormenta de logs infló anormalmente `/var/log/kern.log` o `/var/log/syslog` (`ls -lhS /var/log | head -n 15`) y el uso de `sudo -n journalctl --disk-usage`.
4. **Servicios del Sistema (`systemd`):**
   - Ejecutá `systemctl --failed --no-pager` para detectar demonios caídos tras el reinicio.
5. **Contenedores Docker:**
   - Verificá que todos los contenedores y bases de datos estén operativos y saludables (`docker ps -a --format "table {{.Names}}\t{{.Status}}"`).

## 3. 🛠️ Formato de Entrega y Mitigación
Presentá el diagnóstico respetando estrictamente el formato:
1. **Título H1 con emoji** y enlace al archivo de log principal debajo.
2. **Sección 1 (¿Qué pasó?):** Hora exacta, disparador de hardware/software y módulo o proceso responsable.
3. **Sección 2 (Evaluación de Daños):** Tabla Markdown con el estado (`✅ Intacto`, `⚠️ Menor`, `🚨 Daño colateral`) de Discos SMART, Sistemas de Archivos, Espacio en `/var/log`, Servicios y Docker.
4. **Sección 3 (Acciones Recomendadas):** Comandos listos para ejecutar (sin prefijo `$`) para limpiar logs gigantes (`truncate -s 0`, `journalctl --vacuum-size=500M`), bloquear módulos defectuosos (`/etc/modprobe.d/blacklist-*.conf`) o levantar servicios caídos, ofreciendo aplicarlos de inmediato.
