# Activar SELinux en una instalación de Pandora FMS sobre EL10

## Antes de empezar

La instalación de Pandora FMS sobre EL10 deja SELinux desactivado. Este anexo
describe cómo llevarlo a modo restrictivo (`enforcing`) sin que la consola se
quede por el camino: se activa en modo permisivo, se declara lo que Pandora FMS
necesita y solo entonces se empieza a bloquear. En ese orden. Al revés también
se puede, pero entonces el que diagnostica es el teléfono.

Los pasos se han probado en Rocky Linux 10.2, instalado con la ISO de
Pandora FMS 800.6, con consola, servidor y base de datos en la misma máquina.
No cubren Enterprise Linux 8 ni 9.

| Requisito | Detalle |
|---|---|
| Sistema | Rocky Linux o RHEL 10 con Pandora FMS instalado. La prueba se hizo en Rocky Linux 10.2 con la ISO 800.6. |
| Acceso | Usuario `root` y acceso a la consola de la máquina (física o del hipervisor), por si el arranque requiere intervención. |
| Herramientas | `semanage` (`policycoreutils-python-utils`), `checkmodule` (`checkpolicy`), `semodule_package` y `semodule` (`policycoreutils`) y `ausearch` (`audit`). |
| Reinicios | Al menos dos. El primero incluye un reetiquetado de todo el sistema de ficheros, cuya duración depende del número de ficheros. |
| Copia de seguridad | Copia o instantánea de la máquina antes de empezar. |

No se han probado con SELinux en modo restrictivo: Warp Update, las tareas de
Discovery y los paquetes `.disco`, el asistente WMI contra un equipo real, la
subida de plugins, la alta disponibilidad, la base de datos en otra máquina,
SIEM, los agentes remotos ni el envío de correo a un servidor SMTP externo. Si
la instalación usa alguna de estas funciones, déjela unos días en modo
permisivo con la función en marcha y revise las denegaciones antes de pasar a
modo restrictivo.

Compruebe el punto de partida y las herramientas:

```sh
getenforce
cat /proc/cmdline
rpm -q policycoreutils-python-utils checkpolicy policycoreutils audit
```

Si `rpm` indica que falta algún paquete, instálelo con `dnf install`. Si
`/proc/cmdline` contiene `selinux=0`, que es como queda la instalación desde la
ISO, SELinux está apagado en el propio arranque del kernel y editar
`/etc/selinux/config` no basta.

## Activar SELinux en modo permisivo

En modo permisivo SELinux no bloquea nada: solo anota lo que habría bloqueado.
Quite `selinux=0` del arranque, deje el modo permisivo en la configuración,
programe el reetiquetado y reinicie:

```bash
grubby --update-kernel ALL --remove-args selinux
sed -i "s/^SELINUX=.*/SELINUX=permissive/" /etc/selinux/config
fixfiles -F onboot
systemctl reboot
```

El reetiquetado es necesario porque los ficheros creados con SELinux apagado no
tienen la etiqueta que les corresponde. No interrumpa la máquina mientras dura.
Al volver, compruebe el estado:

```sh
sestatus
```

La salida debe mostrar `SELinux status: enabled` y `Current mode: permissive`.

## Booleanos

Un booleano es un interruptor de la política: abre un permiso ya previsto sin
escribir reglas. Pandora FMS necesita estos cinco:

| Booleano | Qué permite al servidor web | Para qué lo usa Pandora FMS |
|---|---|---|
| `httpd_can_network_connect_db` | Conectar con servidores de base de datos por red. | Acceso de la consola a su base de datos. |
| `httpd_can_network_connect` | Abrir conexiones de red salientes a cualquier puerto. | Conexiones HTTPS salientes de la consola, su conexión con QuickShell (puerto 8080) y las herramientas lanzadas desde la web, como `nmap`. |
| `httpd_can_sendmail` | Enviar correo. | Envío de correo desde la consola. |
| `httpd_tmp_exec` | Ejecutar ficheros temporales. | El cliente WMI (`pandorawmic`) y, en las versiones con el paquete `pandora_gotty` 1.0, el proceso de QuickShell: se descomprimen en `/tmp` y se ejecutan desde allí. |
| `httpd_execmem` | Usar memoria con permiso de escritura y ejecución. | Chromium al generar PDF. Sin él, la generación falla. |

Actívelos de forma permanente:

```bash
setsebool -P httpd_can_network_connect_db=on httpd_can_network_connect=on httpd_can_sendmail=on httpd_tmp_exec=on httpd_execmem=on
```

Cada uno amplía lo que puede hacer el servidor web. En particular,
`httpd_execmem` y `httpd_tmp_exec` relajan protecciones contra la ejecución de
código: es el precio de las funciones que dependen de ellos.

## Contextos de fichero

El contexto es la etiqueta que dice qué es cada fichero y, por tanto, quién
puede tocarlo. `semanage fcontext` guarda la regla en la política y
`restorecon` la aplica. `chcon`, en cambio, cambia la etiqueta de un fichero
sin guardar nada: dura hasta el siguiente reetiquetado, que suele llegar cuando
ya nadie recuerda qué se tocó.

| Ruta | Tipo | Motivo |
|---|---|---|
| `/var/www/html/pandora_console` | `httpd_sys_rw_content_t` | La consola escribe dentro de su propio árbol. |
| `/var/spool/pandora/data_in` | `httpd_sys_rw_content_t` | Colecciones y configuración remota que la consola escribe. |
| `.../extras/pandora_netflow_wrapper.sh` | `bin_t` | La consola lo ejecuta para consultar datos NetFlow. |
| `/var/log/pandora` | `httpd_log_t` | Registros de Pandora FMS legibles desde la web. |
| `/usr/share/httpd/.ssh` | `httpd_sys_rw_content_t` | QuickShell guarda ahí las claves de equipos conocidos por SSH. |

Declare las reglas y aplíquelas:

```bash
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/pandora_console(/.*)?'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/spool/pandora/data_in(/.*)?'
semanage fcontext -a -t bin_t '/var/www/html/pandora_console/extras/pandora_netflow_wrapper\.sh'
semanage fcontext -a -t httpd_log_t '/var/log/pandora(/.*)?'
restorecon -R /var/www/html/pandora_console /var/spool/pandora/data_in /var/log/pandora

install -d -o apache -g apache -m 700 /usr/share/httpd/.ssh
semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/httpd/\.ssh(/.*)?'
restorecon -R /usr/share/httpd/.ssh
```

Si `semanage` responde que una regla ya está definida, repita esa orden con
`-m` en lugar de `-a`. Si la consola o el directorio `data_in` están en otras
rutas, cámbielas en todas las órdenes.

## Módulo de política de Pandora FMS

Lo que no cubren los booleanos ni los contextos va en un módulo propio y
pequeño. Se lee entero en un minuto, que es justo lo que debe hacerse antes de
instalar cualquier módulo.

Cree el código fuente del módulo:

```bash
cat > /root/pandora_fms.te <<'EOF'
module pandora_fms 1.0;

require {
    type httpd_t;
    type ptmx_t;
    type devpts_t;
    type logrotate_t;
    type httpd_sys_rw_content_t;
    class chr_file { getattr ioctl open read write };
    class icmp_socket { create getopt setopt read write };
    class file { create getattr ioctl open read rename setattr unlink write };
    class dir { add_name remove_name write };
}

# QuickShell: the web terminal allocates a pseudo-terminal.
allow httpd_t ptmx_t:chr_file { getattr ioctl open read write };
allow httpd_t devpts_t:chr_file { getattr ioctl open read write };

# ping run from the console.
allow httpd_t self:icmp_socket { create getopt setopt read write };

# logrotate rotates the console logs kept inside the web tree.
allow logrotate_t httpd_sys_rw_content_t:file { create getattr ioctl open read rename setattr unlink write };
allow logrotate_t httpd_sys_rw_content_t:dir { add_name remove_name write };
EOF
```

Compílelo e instálelo:

```bash
cd /root
checkmodule -M -m -o pandora_fms.mod pandora_fms.te
semodule_package -o pandora_fms.pp -m pandora_fms.mod
semodule -i pandora_fms.pp
```

| Regla | Si se quita |
|---|---|
| `ptmx_t` y `devpts_t` | El terminal web de QuickShell no puede abrirse. |
| `icmp_socket` | `ping` deja de funcionar cuando se lanza desde la consola. |
| `logrotate_t` | No rotan los registros de la consola. |

Quien no use una de estas funciones puede quitar su regla antes de compilar,
junto con los tipos y clases de `require` que queden sin usar. El módulo se
desinstala con `semodule -r pandora_fms`.

## Pasar a modo restrictivo y comprobar

Con la receta aplicada, deje la máquina en modo permisivo mientras usa las
funciones habituales y revise las denegaciones, como se explica en el apartado
siguiente. Cuando no aparezcan denegaciones nuevas, fije el modo restrictivo y
reinicie:

```bash
sed -i "s/^SELINUX=.*/SELINUX=enforcing/" /etc/selinux/config
systemctl reboot
```

Al volver, compruebe el modo y los servicios:

```sh
getenforce
systemctl --failed
```

`getenforce` debe responder `Enforcing` y no debe haber servicios fallidos
nuevos. Después compruebe, de las siguientes, las funciones que use:

| Función | Comprobación |
|---|---|
| Consola | Iniciar sesión y recorrer los menús habituales. |
| Colecciones y configuración remota | Guardar un cambio y verificar que los ficheros se actualizan en `data_in`. |
| Correo | Enviar un correo de prueba y confirmar que llega. |
| Herramientas de red | Ejecutar `ping`, `nmap` y `traceroute` desde la consola. |
| PDF | Generar un informe en PDF. |
| NetFlow | Abrir una vista con datos de flujos recientes. |
| Traps SNMP | Enviar un trap de prueba y verlo en la consola. |
| QuickShell | Abrir el terminal web. |
| Rotación de registros | Después de la siguiente rotación programada, `ausearch -m AVC -c logrotate -ts today -i` no debe mostrar denegaciones. |

Si algo falla y hay que recuperar el servicio de inmediato, `setenforce 0`
vuelve a modo permisivo hasta el siguiente reinicio. Para que el cambio
persista, escriba `SELINUX=permissive` en `/etc/selinux/config`. No hace falta
volver a desactivarlo.

## Diagnosticar una denegación

Reproduzca el fallo y busque las denegaciones recientes:

```sh
ausearch -m AVC,USER_AVC -ts recent -i
```

Cada entrada indica el proceso (`comm`), el contexto de origen (`scontext`), el
de destino (`tcontext`), la clase del objeto y el permiso denegado. Antes de
escribir una regla, descarte lo más barato: una etiqueta equivocada
(`restorecon -Rnv <ruta>` muestra lo que cambiaría) o un booleano que ya prevé
ese permiso.

Si algo falla y no aparece ninguna denegación, puede estar oculta por una regla
`dontaudit`. Muéstrelas temporalmente:

```sh
semodule -DB
```

Reproduzca el fallo, busque de nuevo las denegaciones y vuelva a ocultarlas:

```sh
semodule -B
```

`audit2allow` genera el código de un módulo a partir de las denegaciones:

```sh
ausearch -m AVC,USER_AVC -ts recent | audit2allow -m mymodule > mymodule.te
```

Es un borrador, no una sentencia. Léalo y conserve solo las reglas que
correspondan a una función que realmente falla: canalizar todo el registro de
auditoría a `audit2allow` e instalar el resultado autoriza, con la misma
diligencia, el uso legítimo y todo lo demás. No borre los registros de
auditoría para «limpiar»: son la única prueba de lo que ha pasado.

Estas denegaciones aparecieron durante las pruebas sin efecto observado en las
funciones comprobadas, y el módulo no las autoriza:

| Proceso | Acceso denegado |
|---|---|
| Chromium (`chromium-browse`, hilos `ThreadPool*`) | `nsfs` (también desde `systemd-detect-virt`), vigilancia de ficheros (`watch`), D-Bus, `sysctl_fs`, `dri`, UDP y escritura en su directorio `fd` de `/proc`. |
| `top` | Consulta a `systemd-logind`. |
| `pgrep` | `getattr` sobre entradas de `/proc`. |
| `ssh` | Lectura de ficheros `selinux_config_t`. |

Una actualización de Pandora FMS puede añadir ficheros o rutas. Después de
actualizar, vuelva a aplicar las etiquetas y revise las denegaciones:

```sh
restorecon -R /var/www/html/pandora_console /var/spool/pandora/data_in /var/log/pandora /usr/share/httpd/.ssh
```
