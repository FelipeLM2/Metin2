# Línea de tiempo del laboratorio

> **Estado:** vigente · **Última verificación:** 2026-12-01
> **Qué es:** el mapa de cómo se llegó al laboratorio actual. No sustituye a la
> bitácora (decisiones y fallos) ni a los runbooks (comandos del día a día).
> **Para qué:** que dentro de seis meses se pueda entender por qué hay una VM
> Windows, por qué existe Xephyr y por qué la copia dorada se recreó.

## Resumen en una tabla

| Fecha | Hito | Qué cambió |
|---|---|---|
| 2026-11-05 | Puesta en marcha | FreeBSD 13.5 i386, MariaDB, primer login con `portproxy` |
| 2026-11-06 | Fase A | `db`/`game` compilados, credenciales rotadas, MySQL cerrado |
| 2026-11-07 | Repo y Fase B | Nace este cuaderno; se empieza a leer `EterPack` |
| 2026-11-08 | Pack propio | `m2pack` escribe `root.epk`; el cliente ya no usa `portproxy` |
| 2026-11-09 | C01 / C01-bis | Cliente Wine + DXVK en el host; usuario `metin2`, Xephyr, jaulas |
| 2026-11-10 | Corrección de discos | La cadena qcow2 sale del home del cliente y va a libvirt |
| 2026-11-11 | C01-bis cerrado | 25 FPS a 1080p, copia dorada, runbook diario |
| 2026-11-12 | Bus del sistema | Se enmascara con mount namespace; cámara aparcada |
| 2026-11-16 | Prueba del bus | El enmascarado funciona; aparece un falso `PELIGRO` |
| 2026-11-23 | Backup C02 | 8 qcow2 verificados; guía de reinstalación escrita |
| 2026-11-23 | **Formateo de `sda`** | Empieza la migración real a CachyOS + Hyprland + DMS |
| 2026-11-23 → 29 | Restauración | VMs, cliente, red y datos vuelven desde el SSD cifrado |
| 2026-11-29 | Auditoría post-migración | Red, DNS, bus, audio, sudo y partida a 720p verificados |
| 2026-12-01 | Cierre de la migración | Copia dorada recreada, red histórica retirada, 720p por defecto |

## 2026-11-05 → 11-08 — El laboratorio original

- FreeBSD 13.5-RELEASE **i386** en KVM, `10.10.10.10/24`, sin gateway.
- MariaDB 10.6.21; se descubrió que escuchaba en `0.0.0.0` con la clave de
  fábrica. Se cerró a `127.0.0.1` y se rotaron las credenciales.
- El cliente era una **VM Windows 10 Home x64** con `10.10.10.20/24`, sin GPU:
  DirectX 9 por software (WARP). Funcionaba, pero con lag y un ratón incómodo.
- La IP del servidor no estaba en `metin2.cfg`: estaba en
  `pack/root/serverinfo.py`, dentro de `root.epk` (LZO + XTEA). De ahí nace
  `m2pack`, la herramienta propia para leer y escribir el pack.

## 2026-11-09 → 11-12 — El cliente sale de la VM Windows

- **C01**: el mismo cliente se ejecuta en CachyOS con Wine + DXVK y una jaula
  de red (`netns`). Mejora la fluidez, pero el proceso corre con el usuario
  real y ve el escritorio.
- **C01-bis**: se crea el usuario `metin2` (sin sudo, grupos `render`/`video`)
  y Xephyr `:7` dentro de otra jaula (`m2xephyr`, solo `lo`). El juego pinta en
  Xephyr, no en el escritorio. Se enmascara el bus del sistema con un mount
  namespace.
- La **VM Windows se apaga, no se borra**: se conserva como frontera real
  contra un exploit de kernel. Esta es la razón por la que la documentación
  sigue hablando de ella.
- A 1080p el HUD marca **~25 FPS**; en `:0`, 50/60. Xephyr es un servidor X
  por software y añade copias de fotograma. La cámara con el botón derecho da
  saltos; `HOST_GRAB=1` no lo arregla y el parche de warp queda aparcado.

## 2026-11-23 — Backup y formateo

- El backup C02 termina y se verifica: 8 qcow2 con `qemu-img check`, hashes OK
  y una prueba real de arranque de `m2-server` desde la copia.
- Se escribe `docs/07-reinstall-y-restore.md` como guía para el formateo.
- Se formatea `/dev/sda` e instala CachyOS con **Hyprland primero** y
  **DankMaterialShell después**. Plasma se queda instalado como red de
  seguridad.
- La configuración del escritorio se rehace **desde cero**: el backup contiene
  `dot-config`, pero no se restaura. Es una decisión, no un olvido.
- El repo se **clona desde GitHub**, no se copia del backup.

## Semana del 23 al 29 — Restauración

- Se restauran las VMs (`m2-server`, `metin2-vm`), el usuario `metin2`, el
  laboratorio, `/etc/netns/` y el binario de Xephyr.
- Las VMs viejas `Metin2-Client` y `win10` **no vuelven**: desaparecieron con
  el formateo de `sda`. La historia queda en la documentación.
- La copia dorada no se restaura como snapshot: `rsync` copia archivos, no
  propiedades btrfs. Queda como directorio normal.

## 2026-11-29 — Auditoría post-migración

- Host: CachyOS `7.3.6-3-cachyos`, `virbr-lab` arriba, `m2-server` en
  `red-lab`, dos jaulas (`metin2lab`, `m2xephyr`).
- Servidor: FreeBSD 13.5 i386, `10.10.10.10/24`, puertos `11000`, `13000` y
  `15000` escuchando; MariaDB solo en loopback.
- Cliente: Wine/DXVK conectado a `10.10.10.10:13002`, sin Internet, sin DNS,
  sin home real, sin bus de sesión, sin audio; Xephyr sin rutas.
- Partida validada a **1280x720** con **40/45 FPS** estables.
- El check de bus dio un **falso positivo** por usar `pgrep -f`: identificaba
  el envoltorio `sudo/ip`, no el cliente. Se corrigió en `49a8552`
  (`pgrep -x 'metin2client.ex'`).
- Salidas publicadas en
  `salidas/2026-11-29-post-migracion-host.txt` y
  `salidas/2026-11-29-post-migracion-cliente.txt`, con las MAC de QEMU
  redactadas.

## 2026-12-01 — Cierre de la migración

- `metin2lab` se convierte en subvolumen btrfs y se crea `metin2lab-golden`
  read-only (subvolúmenes 265 y 266). La copia dorada anterior se aparta como
  `metin2lab-golden.dir-2026-12-01`; el laboratorio anterior queda en
  `metin2lab.pre-subvol`. Nada se borra hasta comprobar que todo va.
- Se retira la red libvirt histórica `metin2lab` (`virbr1`,
  `10.10.0.0/24`), la de la vieja VM Windows. Su XML queda en
  [`08-redes-libvirt.md`](08-redes-libvirt.md).
- Xephyr pasa a **1280x720 por defecto**, que es la resolución validada.
- El netns `metin2lab` **no se toca**: es el cliente actual, no la red vieja.

## Qué se conserva a propósito

- La VM Windows como historia y como plan B.
- Los pasos `b01`–`b07` y `c01`–`c01bis` como registro de lo que se probó.
- Los resultados negativos: WARP, 1080p, `HOST_GRAB=1`, el parche de warp.
- El XML de la red `metin2lab` retirada.
- La diferencia entre un backup de archivos y un snapshot btrfs.

## Qué no se conserva

- Binarios, assets, `.sql`, credenciales y logs con datos del laboratorio.
- Las MAC reales de las VMs en las salidas publicadas.
- Los qcow2 y el cliente dentro del repo.

Todo eso vive en el SSD cifrado o en las VMs, nunca en GitHub.
