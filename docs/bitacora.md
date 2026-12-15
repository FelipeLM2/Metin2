# Bitácora

Registro cronológico. Lo importante no es el detalle técnico (eso está en los
demás documentos), sino **qué se decidió, qué falló y por qué**.

---

## 2026-11-05 — Puesta en marcha

- Auditoría de la VM FreeBSD: 13.5-RELEASE i386, host `metin2.code`,
  MariaDB 10.6.21, sin `crontab` ni claves SSH ajenas, 7 GB usados de 46.
- IP estática `10.10.10.10/24` verificada en `rc.conf`, sin `defaultrouter`.
- Servidor arrancado por primera vez con `start.sh` (opción 1):
  auth en `11000`, game en `13000`/`13001`/`13099`, db en `15000`.
- Cliente Windows instalado limpio (Home x64, SATA, sin red durante el OOBE)
  y luego conectado a la red aislada con IP `10.10.10.20`.
- **Hallazgo**: la IP del servidor no está en `metin2.cfg` (eso es solo
  vídeo): está en `pack/root/serverinfo.py`, dentro de `root.epk`, que está
  comprimido (LZO) y cifrado (XTEA). Nada legible con `grep`.
- Primer acceso al juego con un `netsh interface portproxy` de `127.0.0.1` a
  `10.10.10.10`. Eso confirmó que el pack apunta a loopback.
- Lag alto y ratón extraño: render por software a 1920×1002, y el dispositivo
  "tablet" de virt-manager. Se bajó a 1280×720, sombras a 0 y se quitó el
  tablet. Mejoró.
- Snapshots: `servidor-arranca` y del cliente.

## 2026-11-06 — Fase A: servidor propio

- Backup: `mysqldump` de las 5 bases + copia de `game`/`db` y sus SHA256.
- Compilado `db` (~2 min) y `game` (~30 min) con `-j3`, 8 GB de RAM.
  Ambos terminan en `All done` y el Makefile los mueve a `share/bin`.
- **El build es reproducible**: los SHA256 son idénticos a los binarios de
  fábrica. Los ejecutables distribuidos son el build de las fuentes incluidas.
- Credenciales rotadas: root de FreeBSD, root de MariaDB, `admin` del juego
  (hash `PASSWORD()`, 41 caracteres).
- **Hallazgo de seguridad**: `bind-address = *` (MariaDB en 0.0.0.0:3306) y
  `root@%` conservando la contraseña de fábrica. Se comprobó conectando desde
  `10.10.10.10` con la clave vieja: respondía.
  - Corregido: `bind-address = 127.0.0.1`, `root@%` y cuentas anónimas
    eliminadas. Tras el cambio, la conexión remota ya no llega al puerto.
- Login verificado tras cada cambio. Snapshot `credenciales-ok`.

## 2026-11-07 — Repositorio y Fase B

- Creado el repositorio como cuaderno del proyecto: solo documentación,
  scripts propios y notas. Sin assets, binarios, `.sql` ni configuraciones con
  credenciales.
- **Fase B arranca** con una regla: leer primero el código de
  `ClientVS22/source/EterPack` (formato, claves XTEA, CRC) y escribir la
  herramienta propia después. Nada de unpackers de foro.
- Estrategia prevista: el índice cifrado mide 17.292 B = 12 + 90×192, el mismo
  tamaño que un índice plano `EPKD`; se puede reescribir en claro y añadir
  `serverinfo.py` al `.epk` como tipo 0 (sin LZO ni XTEA), sin tocar los otros
  89 archivos.
- Pendiente: reconocimiento de la fuente en CachyOS.

## 2026-11-08 — Fase B: pack propio y cliente sin portproxy

- `m2pack` ya lee y **escribe** el pack real: el `set` comprime con LZO (tipo 1,
  como el original) y reescribe el índice en claro.
- **Hallazgo**: los dos `long` de tamaño del índice van al revés de lo que
  declara `ClientVS22`. En el pack real, offset 172 = blob y 176 = hueco
  (múltiplo de 256). `m2pack` ya no asume el orden: el menor es el blob real.
  Eso era lo que hacía fallar `verify` en el `item_proto` y en `serverinfo.py`.
- `SERVER_IP` parcheado de `192.168.0.122` a `10.10.10.10` sobre una copia.
  `serverinfo.py` pasa de 1694 a 1689 B; el blob queda en 701 B dentro de su
  hueco de 768, así que no se mueve nada más del `.epk`.
- La copia pasa `verify` **antes y después**, y el `diff` es de una sola línea.
- El cliente arrancó y se entró al juego con el pack nuevo y el `portproxy`
  quitado, según el usuario. La transcripción del cliente se perdió por un
  fallo de `Start-Transcript` + `Read-Host`, así que la constancia queda
  pendiente en **B05**.
- B05 intentó la constancia con `*> $log`, pero el archivo tampoco llegó al
  disco FAT de retorno. **Lección**: la salida del cliente no es un canal
  fiable (ni portapapeles ni disco compartido), y no hace falta que lo sea. La
  prueba se mueve al **servidor**: `tcpdump` en `em0` mientras el cliente
  entra, más `netsh portproxy reset` justo antes del login. Si el login
  funciona con el redirector vacío, el pack nuevo es el que se usa.
- B06 lo confirmó al revés: `tcpdump` no vio **ni un paquete** y el `root.eix`
  del cliente seguía en **2968 B**. El bloque de B04 se había abortado antes de
  copiar (con `$ErrorActionPreference = "Stop"` y sin mirar si la ISO estaba
  montada), y el login de entonces fue por el `portproxy`. **Lección**: las
  copias al cliente se hacen con Explorer y se comprueban a ojo (17.292 B);
  los scripts mudos esconden el fallo.
- **B07 cierra la Fase B.** Copia manual por Explorer (17.292 B), `portproxy`
  vacío y login correcto. La captura en `em0` muestra la sesión establecida
  `10.10.10.20 ↔ 10.10.10.10:13002` durante 14 s (80 paquetes, 0 perdidos).
- **La lista de servidores fue la prueba inesperada**: antes entraba solo
  *Test* (`SERVER_IP_TEST = 127.0.0.1` + `portproxy`) y la primera entrada
  (`192.168.0.122`) no; ahora entra la primera (`10.10.10.10`) y *Test* no. Los
  papeles se invirtieron exactamente como debían.
- La entrada *Test* se queda como está: es el recordatorio de que el segundo
  servidor apunta a loopback. Documentado en `docs/02-entorno.md`.

## 2026-11-09 — C01: cliente Wine + DXVK enjaulado

- **Problema**: el lag del cliente no viene del servidor ni del pack, sino de
  que la VM Windows no tiene GPU y el cliente dibuja con **WARP** (DirectX por
  software). Cualquier cosa con aceleración real lo arregla.
- **Decisión**: probar el cliente **nativo en CachyOS** con Wine + DXVK (la
  GTX 1650 sí soporta Vulkan; el HD 4000 del portátil no). Sin comprar nada.
- **Aislamiento elegido**: mismo usuario Linux + `ip netns` (no `firejail`,
  que es SUID root y acumula CVEs de escalada). `ip netns` es kernel +
  `iproute2`, no un binario privilegiado de terceros.
- **Diseño de red**: `veth` colgada de `virbr-lab`, `10.10.10.20/32` y una
  única ruta a `10.10.10.10/32`. Sin `default`, sin DNS (`resolv.conf` vacío)
  e IPv6 desactivado. No es un firewall: dentro de la jaula **no existe** la
  interfaz hacia Internet.
- **Archivos**: se quita la unidad `Z:` (Wine mapea `/` por defecto) y el
  cliente se copia dentro del prefijo, en `C:\Games\Metin2`. No hay carpeta
  compartida, ni CD-ROM, ni portapapeles: el cliente vive en la misma máquina
  que el host, así que se copia con `cp`.
- **Internet**: solo durante la preparación (descargar DXVK). El juego se
  ejecuta siempre dentro de la jaula, sin salida. Aprobado explícitamente.
- **VM Windows**: se apaga durante la prueba (libera `10.10.10.20` y RAM); no
  se borra, queda de respaldo. El cliente original de la VM no se toca.
- **Riesgo residual aceptado**: al correr con el mismo usuario, un exploit
  nativo podría leer archivos con rutas de Linux, y X11 permite inyectar teclas
  o leer el portapapeles. Si C01 funciona, C01-bis añade un usuario `metin2`
  con su propio `/home`. La red sí queda cerrada desde el primer intento.
- Se documenta en `docs/05-seguridad.md` y se escriben los scripts en
  `tools/c01/`.

## 2026-11-09 — C01 ejecutado: casi nativo, con dos cabos sueltos

- **El cliente arranca y se juega.** Ventana, login y partida sin problemas;
  el lag de la VM desaparece («casi nativo») y el ratón va bien. La captura de
  FreeBSD ve la sesión desde `10.10.10.20` (auth `11000`, canal `13000`) y nada
  más. La jaula de red aguanta: sin ruta por defecto y `curl` a Internet falla.
- **Pero el HUD de DXVK nunca apareció.** `nvidia-smi` ve
  `metin2client.exe` con 56 MiB en la GTX 1650, pero eso solo prueba que la
  GPU trabaja, no qué renderer se usa.
- **Causa**: Wine 11.21 con WoW64 ya no crea prefijos `win32`; el prefijo es
  `win64`. `15-dxvk.sh` copió las DLL **de 32 bits** a `system32`, cuando en un
  prefijo `win64` van a `syswow64`. El cliente de 32 bits no las encontró y
  Wine usó su `wined3d` sobre OpenGL. De ahí el buen rendimiento sin HUD.
- **Segundo hallazgo**: `35` dijo `PELIGRO` en DNS. No era salida a Internet
  (sin ruta no hay conectividad): `getent` resolvía nombres por `nss-resolve`
  contra el `systemd-resolved` del host, vía D-Bus. Vaciar `resolv.conf` no
  desactiva los módulos de `nsswitch.conf`.
- **Decisión**: no se rehace nada desde cero. C01b reinstala DXVK en
  `syswow64`/`system32` desde la caché (sin Internet), monta un
  `nsswitch.conf` con `hosts: files` dentro de la jaula y vuelve a lanzar el
  cliente. El HUD y el log de DXVK serán la prueba; `nvidia-smi` no basta.
- El usuario prefirió no tocar nada durante la partida y reportar después. La
  salida y sus notas quedan en `salidas/2026-11-09-c01-*`.

## 2026-11-09 — C01b: DXVK real, DNS cerrado; C01 queda cerrado

- `15-dxvk.sh` reinstaló DXVK desde la caché (sin Internet): `d3d8`, `d3d9` y
  `dxgi` a `syswow64` (32 bits) y `system32` (64 bits). `16` confirmó
  `#arch=win64`, `syswow64` y DLLs de varios MB.
- **El HUD apareció** con `NVIDIA GeForce GTX 1650`; el log
  `metin2client_d3d9.log` dice `DXVK: v3.1.1` y
  `Found device: NVIDIA GeForce GTX 1650 (NVIDIA 615.78.8)`. El juego usa
  **D3D8** sobre DXVK (avisos `D3D8Device::SetRenderState`).
- Los imports del `.exe` salen vacíos porque el cliente carga `d3d8.dll` de
  forma dinámica. La prueba del renderer es el HUD y el log, no `objdump`.
- `20` montó `hosts: files` y dijo `OK: sin DNS`. `35` mostró las conexiones
  del cliente (`13000` y `13002`) desde `10.10.10.20`, con `OK` en Internet y
  DNS. `nvidia-smi` vio 236 MiB en la GTX 1650.
- El usuario nota **más fluidez** que en C01 y la ventana se maximiza. Tuvo que
  crear la jaula desde cero (`20`); no hizo falta `90`.
- **Decisión**: C01 queda cerrado. C01-bis mueve el cliente a un usuario Linux
  `metin2` con Xephyr (display anidado), sin audio ni bus de sesión. El bus del
  sistema seguirá visible como riesgo residual; C02 decidirá si se cierra con
  `bubblewrap` o si se vuelve a una VM.

## 2026-11-09 — C01-bis escrito: Xephyr sin red y copia dorada

- **Xephyr no es un sandbox**, pero sí cambia capacidades: el juego no ve las
  ventanas del escritorio ni su portapapeles X. Es un proceso normal (no una
  VM): a 1080p usa ~8 MB de framebuffer y algo de CPU por copia; la GPU la usa
  DXVK directamente.
- **Riesgo cerrado**: Xephyr corre como el usuario real (necesita pintar en
  `:0`) pero dentro del netns `m2xephyr`, que solo tiene `lo` y DNS cerrado.
  Si lo comprometen, no tiene LAN ni Internet. El juego sigue en `metin2lab` y
  llega a `:7` por el socket Unix de `/tmp`, que cruza netns.
- **Residual asumido**: un fallo de Xephyr sigue ejecutándose como el usuario
  real (puede leer archivos y usar la cookie de `:0`, no red); el bus del
  sistema y `/tmp` siguen visibles. Xephyr no comparte el portapapeles con `:0`
  por defecto; el puente habría que añadirlo aparte. Contra un exploit de
  kernel solo hay VM o hardware aparte.
- **Pantalla completa 1080p**: `-screen 1920x1080 -fullscreen` (revisado el
  2026-11-10: pasa a ventana por defecto). Xephyr no fija
  los 144 Hz: la cadena DXVK → Xephyr → KWin → monitor decide; se mide con el
  HUD (`DXVK_HUD=fps`). Si algún día vuelve a 1440p, `GEOM=2560x1440`.
- **Snapshots**: `/home` es btrfs. `80-snapshot.sh` convierte
  `/home/metin2/metin2lab` en subvolumen y crea `metin2lab-golden` read-only;
  `85-reset.sh` restaura apartando el actual. El progreso del juego no está
  ahí: vive en MariaDB dentro de la FreeBSD.
- **Modo diario**: `15` reutiliza `m2xephyr` y `20` reutiliza `metin2lab`.
  (Revisado el 2026-11-11: el cierre normal es `90`, que cierra Xephyr, el
  `wineserver` y borra las dos jaulas; `16` solo cierra Xephyr.)
- **VM Windows**: se archiva (disco + XML + notas), no se borra. Sigue siendo
  la única frontera barata contra un exploit de kernel.
- **Compilar el cliente**: más adelante, precedido de triage estático. «90% de
  confianza» es alcanzable con build reproducible, hashes y lectura dirigida;
  el 100% no existe.

## 2026-11-10 — Incidencia: discos de VM movidos al home del cliente

- `10-usuario.sh` movió `~/metin2lab` entero, incluida `vm/` con la cadena
  qcow2 de la FreeBSD. El dominio `m2-server` siguió apuntando a
  `/home/deadivine/metin2lab/vm/...` y dejó de arrancar; además `/home/metin2`
  quedó en `0700` y libvirt (usuario `libvirt-qemu`) no podía atravesarlo.
- Arreglo: la cadena (base `metin2-server.qcow2` y seis overlays hasta
  `Credenciales-ok`, más la memoria de `pre-recompilacion`) se copió a
  `/var/lib/libvirt/images/m2-server`, se rebasó a nombres relativos con
  `qemu-img rebase -u`, se actualizaron el XML del dominio y los metadatos de
  snapshots, y `/home/deadivine` volvió a `0700`. La VM arranca y responde por
  SSH.
- Lección: los discos de VM **no** van dentro de `metin2lab`. `10-usuario.sh`
  ahora aborta si encuentra `*.qcow2` o `vm/` en el laboratorio, y comprueba
  que ninguna VM de libvirt use archivos del home antes de cerrarlo.
- Xephyr: el `-fullscreen` sin salida segura queda retirado. Por defecto,
  ventana con `-no-host-grab -resizeable`; `FULLSCREEN=1` opcional y
  `16-xephyr-stop.sh` como salida.

## 2026-11-11 — C01-bis completado y runbook diario

- `10-usuario.sh` dejó `metin2` (uid 1001, grupos `render`/`video`, sin sudo),
  `/home/metin2` en `0700`, el home real en `0700` y el laboratorio con el
  cliente. Las salidas `02`–`08` confirman: sin Internet, sin DNS, el cliente
  solo conecta a `10.10.10.10`, `metin2` no lee el home real, no usa el bus de
  sesión ni el audio, y Xephyr corre dentro de `m2xephyr` (solo `lo`). El bus
  del sistema sigue como `AVISO` residual.
- GPU y render: `metin2client.exe` en la GTX 1650 con ~210 MiB; DXVK v3.1.1 por
  D3D8. La copia dorada quedó hecha: `metin2lab` es el subvolumen 322 y
  `metin2lab-golden` el 323 read-only.
- **FPS**: el HUD marca ~25 dentro de Xephyr, frente a 50/60 del mismo cliente
  en `:0` (C01b). El log muestra 1920×918 en ventana, 3 imágenes y
  `VK_PRESENT_MODE_IMMEDIATE_KHR`, con `MESA-EGL: DRI3 error` en Xephyr; en
  `:0` había 5 imágenes. Xephyr es un servidor X por software: añade copias de
  fotograma completas (juego → Xephyr → Xwayland → KWin). Las líneas `FrameSkip` también
  salían en C01b, así que no explican la caída por sí solas. La GPU no está
  saturada (37 % en `nvidia-smi`).
- **Ratón**: en juego la cámara daba saltos. Con `-no-host-grab`, cuando el
  juego captura el puntero, el cursor del host puede salir de la ventana;
  Xephyr deja de recibir movimiento y al volver salta. Se añadió
  `HOST_GRAB=1` (opt-in) para capturar el ratón mientras se juega; `Ctrl+Shift`
  lo suelta y `16-xephyr-stop.sh` sigue siendo la salida.
- **Bugs encontrados en el cierre**: `90-netns-down.sh` comprobaba
  `[ -d "$PREFIX" ]` como `deadivine`, que no puede atravesar `/home/metin2`
  (`0700`): siempre decía «no existe» y no cerraba el `wineserver`. Ahora el
  test se hace como `metin2` y, si quedan procesos en la jaula, los lista y los
  cierra antes de borrarla. `30-run-client.sh` expandía
  `"$GAME/dxvk-logs"/*_d3d*.log` en tu shell (mismo problema) y concluía «no
  hay log de DXVK» aunque DXVK sí estaba: ahora busca con `find` bajo `sudo` y
  copia el log a `~/metin2lab/logs/`.
- **Decisión**: C01-bis cerrado. El procedimiento diario queda en
  `docs/06-runbook-diario.md` (servidor → jaula → Xephyr → cliente → `90`).
  Pendiente para C02: decidir si se cierra el bus del sistema con
  `bubblewrap`, si se reduce la resolución de Xephyr por los FPS y si se
  investiga la captura del ratón como modo por defecto.

## 2026-11-12 — C02: bus del sistema enmascarado (y cámara aparcada)

- **Cámara: aparcada.** `14-xephyr-warp.sh` y su parche (`14-xephyr-warp.patch`,
  commit `d8c8526`) se aplicaron, pero el arrastre con el botón derecho siguió
  igual y **no está confirmado que el parche llegara a compilarse** (no se pidió
  la salida del build). No se revierte ni se borra nada; se retoma cuando se
  quiera, empezando por leer esa salida. Es un detalle menor frente al resto.
- **Decisión**: cerrar el bus del sistema **sin paquetes nuevos**. Se descarta
  `bubblewrap` (binario externo y SUID en algunos montajes) porque ya se usa
  `sudo` para el netns: basta un mount namespace.
- **Implementación**: `19-sin-bus.sh` (nuevo) hace
  `mount --bind /dev/null /run/dbus/system_bus_socket` y luego
  `exec sudo -u metin2`. `15-xephyr.sh` y `30-run-client.sh` lo invocan dentro
  de `sudo ip netns exec … unshare --mount --propagation private`. El montaje
  solo existe en ese namespace; al morir el proceso, desaparece. No hay cambios
  persistentes ni servicios nuevos. Además se borra `DBUS_SYSTEM_BUS_ADDRESS`
  del entorno para que nadie apunte el cliente a otra dirección.
- **Red de seguridad**: si `unshare --mount` no funciona, `15` y `30` **paran**
  en vez de arrancar con el bus visible. `SIN_BUS=1` es la única forma de
  dejarlo visible, y avisa en el log; `SIN_NETNS=1` implica lo mismo.
- **Chequeo**: `35-check-usuario.sh` ya no mira el host. Busca el proceso del
  cliente (o Xephyr) y entra con `nsenter -t PID -m` para comprobar el socket
  **dentro** de su namespace. Si no puede entrar, lo dice con `INFO` y cae al
  chequeo del host; no lo marca como `PELIGRO` por un fallo de `nsenter`.
- **Pendiente de validar en CachyOS**: que el montaje funcione
  (`OK: bus del sistema enmascarado` en el log) y que Wine siga arrancando sin
  D-Bus. Si algo se rompe, se revierte con `SIN_BUS=1` y se investiga.
- Sigue fuera de alcance: `/tmp` compartido, la cookie de `:0` en manos de
  Xephyr y un exploit de kernel. Contra lo último solo hay VM o hardware
  aparte.

## 2026-11-16 — Primera prueba del bus: PELIGRO falso del chequeo

- **El enmascarado funciona.** `dia-cliente-bus.txt` (16/11 18:38) muestra
  `bus del sistema: enmascarado (mount ns)` y
  `OK: bus del sistema enmascarado para metin2 (mount ns)`. El cliente arrancó
  normal (DXVK v3.1.1, GTX 1650) y terminó con código 0: Wine no necesita el bus.
- **`35` dio un `PELIGRO` falso.** Usaba `nsenter -t PID -m -- test -S ...`.
  `-m` cambia el namespace de montajes, pero **no** la raíz del proceso: las
  rutas se siguen resolviendo con el árbol del host, así que veía el socket
  *del host*, no el del cliente. Lección: para mirar dentro de un mount ns hay
  que entrar también con `-r` (raíz del destino). Con `-m` solo, el resultado
  es siempre el del host.
- **Fallo real encontrado de paso:** el Xephyr que estaba corriendo (PID 4595)
  lo había arrancado la versión anterior de `15` — su salida no tenía la línea
  `binario:` ni la del bus. Ese Xephyr **sí** veía el bus, y `35` no lo miraba
  porque solo comprobaba el cliente. Se cierra el hueco: `35` comprueba
  **cliente y Xephyr** por separado, y `15` verifica su propio namespace al
  arrancar (imprime `OK: Xephyr (PID) no ve el bus`).
- También se añadió `-r` al `ls -l` de diagnóstico: si algún día sale
  `PELIGRO`, imprime el tipo de archivo que ve ese proceso (socket = mal,
  `character special file` = enmascarado).
- **Pendiente:** repetir la sesión desde cero (`90` → `20` → `15` → `30` → `35`)
  para confirmar las dos líneas `OK` del bus con Xephyr nuevo.

## 2026-11-23 — Backup C02 terminado y verificado; guía de reinstalación

- Fase A y B completas. El `rsync` de `metin2-vm.qcow2` llegó al 100 %
  (42.956.488.704 bytes, idénticos en origen y copia); el `sudo` expiró justo
  después, en el `chown`, así que se terminó a mano sin recopiar nada.
- Verificación: 8 qcow2 (7 de `m2-server` + `metin2-vm`) con
  `No errors were found on the image.`, `HASHES OK`, 88 G usados y 11 G libres
  en el contenedor de 98 G. `sdc` quedó con **una sola partición** ext4
  `M2BACKUP` montada en `/mnt/backupdisk`.
- **Prueba real de arranque**: se copió la cadena de `m2-server` del backup a
  `/var/lib/libvirt/images/m2-server-test/`, se generó un XML con otro nombre,
  sin UUID y con todas las rutas `source file` reescritas, y `virsh create`
  arrancó la VM. La consola serie sale en blanco (FreeBSD no la usa), pero
  `virsh screenshot` mostró el `login:` de FreeBSD. Backup funciona de verdad.
- El `XML` original trae **todas** las rutas de la cadena de backing en
  absoluto: hay que reemplazar `s#/var/lib/libvirt/images/m2-server/#...#g` en
  todas, no solo en la primera. `libvirt-qemu` no puede leer los qcow2 del
  backup directamente (permisos/rutas), de ahí la copia temporal.
- `virt-copy-out` sigue sin estar instalado: no hay `server-data.tar.zst` ni
  copia pequeña de OpenCode, pero la DB (`/var/db/mysql`) y el historial están
  dentro de los qcow2, que es lo importante.
- **Decisión**: no hace falta SSH a la FreeBSD para la prueba; con el arranque
  y el screenshot basta. Camera del warp sigue aparcada, sin cambios.
- Escrito `docs/07-reinstall-y-restore.md`: 6 pasos (frase + header en sitios
  separados, preparación, instalación de CachyOS, Hyprland → DMS, montaje del
  backup y restauración ordenada) para seguir durante el formateo de `sda`.

## 2026-11-23 — Formateo de `sda` y migración (C02)

- Se formateó el SSD del sistema y se instaló CachyOS. **Hyprland primero,
  DankMaterialShell después**; Plasma se mantiene instalado como plan B.
- La configuración del escritorio se rehízo desde cero. El backup contiene
  `configs/dot-config`, pero no se restauró: es una decisión, no un olvido.
- El repo se **clonó desde GitHub**, no se copió `configs/repo/` encima del
  clon.
- Las VMs `Metin2-Client` y `win10` desaparecieron con el formateo. `m2-server`
  y `metin2-vm` se restauraron desde el backup.
- La restauración de datos se alargó durante la semana por falta de tiempo; no
  se dio por cerrada hasta la auditoría del 29.

## 2026-11-29 — Auditoría post-migración

- Host: CachyOS `7.3.6-3-cachyos`, `virbr-lab` arriba, `m2-server` en
  `red-lab`, jaulas `metin2lab` y `m2xephyr` activas.
- Servidor: FreeBSD 13.5 i386, `10.10.10.10/24`, puertos `11000`, `13000` y
  `15000`; MariaDB solo en loopback.
- Cliente: conectado a `10.10.10.10:13002`, sin Internet, sin DNS, sin home
  real, sin bus de sesión, sin audio; Xephyr sin rutas.
- Partida validada a **1280x720** con **40/45 FPS** estables. Cerrar la
  terminal del cliente no tumba la VM FreeBSD; el cliente se relanza bien.
- **Falso positivo en el check de bus**: `pgrep -f` encontraba el envoltorio
  `sudo/ip` (PID 92080), no el cliente real (92155), e imprimía `PELIGRO`.
  Corregido en `49a8552` con `pgrep -x 'metin2client.ex'`. La salida original
  se publica como lección en
  `salidas/2026-11-29-post-migracion-cliente.txt`.
- Publicadas las auditorías saneadas:
  `salidas/2026-11-29-post-migracion-host.txt` y
  `salidas/2026-11-29-post-migracion-cliente.txt`, con las MAC de QEMU
  redactadas.

## 2026-12-01 — Copia dorada recreada y red histórica retirada

- `btrfs subvolume list /home | grep metin2` no devolvía nada y
  `metin2lab-golden` era un directorio normal: `rsync` no recrea un snapshot.
  Se apartó la golden restaurada como
  `metin2lab-golden.dir-2026-12-01` y se ejecutó `80-snapshot.sh`.
- Resultado: `metin2lab` es el subvolumen 265 y `metin2lab-golden` el 266,
  read-only. El laboratorio anterior queda en `metin2lab.pre-subvol`. No se
  borra nada hasta comprobar que la copia dorada restaura bien.
- Retirada la red libvirt histórica `metin2lab` (`virbr1`, `10.10.0.0/24`),
  la de la vieja VM Windows:
  `net-autostart --disable`, `net-destroy`, `net-undefine`. El XML se conserva
  en `docs/08-redes-libvirt.md`; el netns `metin2lab` no se toca.
- `15-xephyr.sh` pasa a **1280x720 por defecto** (40/45 FPS medidos). Para
  1080p sigue estando `GEOM=1920x1080`.
- **Lección de `virsh`**: sin `sudo`, `virsh net-list --all` conecta con
  `qemu:///session` y sale vacío aunque las redes del sistema estén activas.
  Usar `sudo virsh -c qemu:///system ...`.
- Documentación reorganizada: índice `docs/README.md`, línea de tiempo,
  `docs/07-restauracion.md` (referencia) y
  `pasos/2026-11-23-c02-migracion.md` (registro as-built). El `07` original
  queda como stub histórico.
- **Verificación de cierre (20:15)**: las tres copias pesan 19 G, el
  `metin2client.exe` existe en `metin2lab` y en la golden, y
  `btrfs property get ... ro` devuelve `ro=true`. `default` y `red-lab` están
  activas; `m2-server` está apagado y `virbr-lab` queda `DOWN` con
  `10.10.10.1/24` (normal sin VM conectada). La red histórica ya no aparece.
  Salida en `salidas/2026-12-01-verificacion-golden-red.txt`.

## 2026-12-01 — Fase D: primer texto visible (D01)

- Cerrado C02 y decidido el siguiente bloque: **Fase D**, tocar datos del
  servidor. Se empieza por un texto visible y reversible, no por código.
- **D01** (explorar): `share/locale/english/` guarda las quests (~200 `.quest`
  fuente) y `share/conf/` los nombres; `locale_string*.txt` e `item_names*.txt`
  también están, pero el cliente pinta sus propios textos. La exploración no
  edita nada.
- **D01-bis** (leer candidatos): no hay `.lua` compilado por quest; solo
  `locale.lua`, `questlib.lua`, `questing.lua`. Hay `python2.7` (2.7.18). Los
  textos tipo `levelup` o `ingame_message` se resuelven por `gameforge.*` en
  `locale.lua`, así que la quest solo elige la clave.
- **D01-ter** (elegir): `goldbar.quest` exige nivel 30, `buy_fishrod` nivel
  7-17, `blacksmith` depende de la opción de chat del cliente. `hair.quest`
  tiene `when login` sin condiciones: es el disparador más simple para la
  primera prueba.
- **Decisión de método**: D02 no entrega el archivo hecho. El usuario quiere
  aprender a entrar, editar, verificar y volver atrás; el documento enseña
  `grep -n`, `sed -n`, `cp -p`, `ee`, `diff` y el reinicio, y la línea la
  escribe él. Sin acentos: el juego usa una codificación antigua.
- **Lección de `CONFIG`**: el `CONFIG` del canal lleva la contraseña de
  MariaDB en claro (`PLAYER_SQL`, `COMMON_SQL`, `LOG_SQL`). No se publica nunca
  entero; ver la entrada siguiente.

## 2026-12-01 — Una salida publicó credenciales SQL (corregido)

- `salidas/2026-12-01-d01c-quests.txt` incluyó el `CONFIG` del canal y con él
  las tres líneas `*_SQL` con usuario y contraseña de MariaDB. `sanitize.sh` no
  cubría ese formato: solo redactó `ADMINPAGE_PASSWORD`.
- **Corrección**: se redactaron las tres líneas y se reescribió el commit
  `f04e619` (force-push) para que la credencial no quede en el historial
  público. El clon de CachyOS se alinea con `git reset --hard origin/main`.
- `tools/sanitize.sh` añade la regla `^(PLAYER|COMMON|LOG)_SQL:` y avisa si
  queda alguna credencial tras sanear.
- **Pendiente (no urgente)**: el laboratorio usa la contraseña por defecto de
  MariaDB, en un servidor que solo escucha en loopback y vive en un puente
  aislado. Cambiarla obliga a tocar `db/conf.txt` y los cuatro `CONFIG` del
  juego; se hará como paso propio, no de pasada.
- **Regla nueva**: de un `CONFIG` se publican solo las líneas necesarias, y
  siempre pasando `sanitize.sh` + `git diff` antes del commit.


## 2026-12-15 - D02 verificado: la fuente no basta, hay que compilar

- El usuario edito `hair.quest` correctamente (2 lineas `notice(...)` dentro de
  `when login`) y reinicio, pero no se vio el mensaje. No era error de edicion.
- **Causa real**: este serverfile ejecuta quests precompiladas en
  `quest/object/`, no el `.quest` fuente. `object/` tenia objetos de 2022 y los
  directorios por vnum de `hair` existian ahi; `procstat` no mostro ningun
  `game` abriendo `hair.quest`.
- `make.py` confirma el flujo: borra `object/`, corre `pre_qc` y compila con
  `./qc` cada quest de `locale_list`. Para una prueba se compilo solo
  `hair.quest` (sin `make.py`, para no recompilar todo).
- Compilacion verificada: `object/notarget/login/hair.start` quedo con fecha
  Dec 15 18:08. Tras reiniciar y reloguear, el mensaje se vio en juego.
- El usuario decidio **dejar el mensaje**: es su primer cambio real y no
  estorba. Quedan como red de seguridad `hair.quest.bak-d01` (fuente) y
  `object.bak-d02` (objetos).
- Lecciones practicas: en `tcsh` usar `setenv TERM xterm-256color` (no
  `export`) y `>& /dev/null` (no `2>/dev/null`). `ee` funciona en FreeBSD;
  `vi`/`ee` fallan si `TERM` es `xterm-ghostty` y no esta en termcap.
- Guia `pasos/2026-12-01-d02-edita-tu-primer-texto.md` corregida para reflejar
  el ciclo real: editar -> compilar (`pre_qc` + `qc`) -> reiniciar -> reloguear.