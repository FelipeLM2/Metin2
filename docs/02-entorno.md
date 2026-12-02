# Entorno: máquinas, discos, red y transferencia

> **Estado:** vigente · **Última verificación:** 2026-12-01
> **Histórico:** la VM Windows y la red `metin2lab` se conservan como pasado;
> el cliente actual es Wine + Xephyr. Ver
> [`00-linea-de-tiempo.md`](00-linea-de-tiempo.md).

## Host

| Recurso | Valor |
|---|---|
| CPU | i5-7400 (4 núcleos) |
| RAM | 12 GB |
| GPU | GTX 1650 (DXVK la usa para el cliente Wine; las VMs no) |
| Red física | un solo puerto Ethernet, ocupado por Internet |
| Escritorio | CachyOS, Hyprland + DankMaterialShell; Plasma instalado |

## VMs actuales

| VM | Sistema | vCPU | RAM | Disco | Red |
|---|---|---|---|---|---|
| `m2-server` | FreeBSD 13.5 i386 | 4 | 8 GB al compilar, 4 GB normal | 46 GB (SATA, qcow2) | `red-lab`, `10.10.10.10/24` |
| `metin2-vm` | Windows + OpenCode | 2 | 4 GB | 50 GB (SATA, qcow2) | `default` (NAT) |

`metin2-vm` es el entorno del agente (OpenCode). **No es el cliente del
juego** y por eso puede tener Internet. El cliente del juego ya no es una VM:
es Wine en el host, dentro del netns `metin2lab`.

### VMs históricas (2026-11-05 → 2026-11-23)

| VM | Sistema | Papel | Estado |
|---|---|---|---|
| `Metin2-Client` | Windows 10 Home x64 | Cliente del juego, render WARP | Desapareció al formatear `sda` |
| `win10` | Windows 10 | VM auxiliar/experimentos | Desapareció al formatear `sda` |

No se recrearon. Su historia explica el lag, el ratón y el paso a Wine; se
cuenta en [`00-linea-de-tiempo.md`](00-linea-de-tiempo.md) y en la bitácora.

## Discos

| Disco | Tamaño | Contenido | Regla |
|---|---|---|---|
| `/dev/sda` | SSD 500 G | CachyOS, VMs, laboratorio | Se formateó el 2026-11-23 |
| `/dev/sdb3` | HDD 1 T, NTFS `Datos` | Vídeos personales | **Nunca se toca** |
| `/dev/sdc1` | SSD 128 G, `M2BACKUP` | Contenedor LUKS de 100 G con el backup | Se conserva; desconectado |

El backup externo es la **única copia histórica** del estado anterior al
formateo. No se borra hasta que el usuario lo decida, y no hace falta para
jugar. La frase LUKS es privada y no se escribe en el repo ni en el chat.

Notas de hardware virtual:

- El servidor usa **e1000**, que FreeBSD detecta como `em0`. Con `virtio` la
  imagen original no arranca bien.
- La VM Windows histórica no tenía GPU: DirectX 9 iba por **software (WARP)**.
  Se notaba en fluidez y en el ratón, no en jugabilidad básica.
- 8 GB en FreeBSD solo para compilar; en convivencia con el cliente, 4 GB.
- Los discos de las VMs viven en `/var/lib/libvirt/images/` (la cadena de la
  FreeBSD, en `/var/lib/libvirt/images/m2-server/`), **nunca** dentro de
  `/home/metin2/metin2lab`. Ese home es del usuario que ejecuta el cliente sin
  auditar: si el disco del servidor estuviera ahí, podría renombrarlo o
  sustituirlo. Además, libvirt corre como `libvirt-qemu` y no debe depender de
  los permisos de un home.

## Red del laboratorio (actual)

```
libvirt: red aislada "red-lab"
  bridge virbr-lab  10.10.10.1/24  (sin <forward>, sin NAT)
    └── FreeBSD  10.10.10.10  (estática)

netns "metin2lab"  (cliente Wine)
  veth-lab ── virbr-lab
  veth-m2  10.10.10.20/32
  ruta única: 10.10.10.10/32
  sin gateway, sin DNS, sin IPv6

netns "m2xephyr"  (Xephyr)
  solo lo
  Xephyr :7 escucha en /tmp/.X11-unix/X7
```

Decisiones deliberadas:

- **Sin `<forward>`**: la red no tiene salida a Internet.
- **Sin gateway ni DNS** en el cliente: aunque algo quisiera salir, no tiene
  ruta. Además, `nsswitch.conf` con `hosts: files` evita que `nss-resolve`
  pregunte al `systemd-resolved` del host.
- **Sin carpetas compartidas, sin portapapeles bidireccional, sin USB
  redirection**: el cliente es un `.exe` de terceros y se trata como tal.
- El servidor se administra por **SSH desde el host**, no por la consola de
  virt-manager (la consola no permite copiar/pegar).

### Red histórica `metin2lab`

La red libvirt `metin2lab` (`virbr1`, `10.10.0.0/24`) era la de la vieja VM
Windows. Estuvo activa hasta el **2026-12-01**, sin puertos y sin ningún
dominio usándola. Se retiró; su XML se conserva en
[`08-redes-libvirt.md`](08-redes-libvirt.md).

> **Ojo con el nombre:** la red libvirt histórica y el netns actual se llaman
> igual. No son lo mismo. El netns `metin2lab` sigue siendo el cliente.

## Transferencia de archivos

Hoy el cliente Wine vive en la misma máquina que el host, así que los archivos
se copian con `cp`/`rsync` desde `~/metin2lab/tmp4/Client/Client` o desde el
backup. No hay carpetas compartidas con ninguna VM.

Histórico: cuando el cliente era la VM Windows, todo viajaba por ISO.

| Qué | Cómo (histórico) |
|---|---|
| Cliente completo (1,3 GB) | ISO de datos con `xorriso`, montada como CD |
| Cambios en el pack (~600 KB) | ISO mini con `root.eix` + `root.epk` |

El ISO mini era la clave para iterar: montar, copiar dos archivos, expulsar,
probar. 20 segundos por ciclo en lugar de reconstruir 1,3 GB.

## Snapshots y copia dorada

| Qué | Dónde | Estado |
|---|---|---|
| Snapshots de VM (`servidor-arranca`, `credenciales-ok`, …) | cadena qcow2 antigua | Se perdieron con el formateo de `sda`; el backup los conserva |
| `metin2lab` | subvolumen btrfs 265 | Vigente desde 2026-12-01 |
| `metin2lab-golden` | subvolumen btrfs 266, read-only | Vigente desde 2026-12-01 |
| `metin2lab.pre-subvol` | directorio con el laboratorio anterior | Temporal; no borrar hasta validar |
| `metin2lab-golden.dir-2026-12-01` | directorio restaurado del backup | Temporal; no borrar hasta validar |

Regla: **snapshot antes de cada cambio estructural**, no después de que algo
falle. El progreso del juego **no** está en el cliente: vive en MariaDB dentro
de la FreeBSD.

## Las dos entradas de servidor del cliente

`serverinfo.py` trae **dos** regiones y dos nombres. En el cliente se ven como
dos servidores en la lista:

| Entrada | IP usada | Puerto | Resultado |
|---|---|---|---|
| `Metin2` (la primera) | `SERVER_IP` | `PORT_AUTH` / `PORT_1` | el servidor real |
| `Test` (la segunda) | `SERVER_IP_TEST` | `PORT_AUTH` / `PORT_1` | apunta a loopback |

Hasta B07 eso explicaba el apaño: la primera entrada llevaba
`192.168.0.122` (inalcanzable desde `10.10.10.20`) y la segunda
`127.0.0.1`, así que solo se entraba por **Test** con el redirector:

```powershell
netsh interface portproxy add v4tov4 listenaddress=127.0.0.1 listenport=11000 connectaddress=10.10.10.10 connectport=11000
```

Desde B07 el pack lleva `SERVER_IP = "10.10.10.10"` y el redirector ya no
existe. Por eso ahora **entra la primera** y **Test falla**: su
`SERVER_IP_TEST` sigue en `127.0.0.1`, y sin `portproxy` no hay nada
escuchando ahí. Es el comportamiento esperado, no un fallo.

Si algún día molesta ver una entrada que no funciona, se puede borrar la región
2 de `serverinfo.py` y volver a empaquetar con `m2pack`; no aporta nada al
laboratorio.

## Cliente Wine (actual)

Para quitar el lag de la VM (WARP), el cliente se ejecuta en CachyOS con Wine
+ DXVK y se encierra en un *network namespace*:

```
virbr-lab 10.10.10.1/24
  ├── FreeBSD  10.10.10.10        (servidor)
  └── netns "metin2lab"           (cliente Wine)
        veth-m2  10.10.10.20/32
        ruta única: 10.10.10.10/32
        sin gateway, sin DNS, sin IPv6

netns "m2xephyr"                  (solo lo, sin rutas)
  └── Xephyr :7  ←  cliente por /tmp/.X11-unix/X7
```

- El prefijo Wine vive en `/home/metin2/metin2lab/wine/prefix`, sin la unidad
  `Z:`.
- El cliente corre como el usuario `metin2` (sin sudo; solo grupos
  `render`/`video` para la GPU) y pinta en Xephyr `:7`, no en el escritorio
  real. Xephyr corre como el usuario de la sesión pero dentro de `m2xephyr`,
  un netns vacío: si lo comprometen, no tiene red. El socket X de `/tmp` sí
  cruza netns, por eso el juego puede hablar con `:7`.
- Xephyr arranca por defecto en **ventana 1280x720**, con `-no-host-grab
  -resizeable`: no captura el teclado ni el ratón del host y `Alt+Tab` sigue
  funcionando. `FULLSCREEN=1` es opcional; para cerrarlo sin depender de
  atajos, `tools/c01bis/16-xephyr-stop.sh`. La primera prueba se quedó a
  pantalla completa y sin salida: ese modo no vuelve a ser el de por defecto.
- Wine 11.21 con WoW64 no crea prefijos `win32` puros: el prefijo es **`win64`**
  y el cliente de 32 bits corre dentro. Sus DLLs (`d3d8`, `d3d9`, `dxgi`) van a
  `syswow64`; las de 64 bits, a `system32`. Copiarlas a `system32` hace que el
  cliente caiga a `wined3d` sin avisar (el juego va, pero sin HUD de DXVK).
- El cliente se copia a `C:\Games\Metin2` con el pack parcheado de B04.
- **Sin DNS de verdad**: no basta con vaciar `resolv.conf`; `nss-resolve` puede
  preguntar al `systemd-resolved` del host por D-Bus. La jaula monta un
  `nsswitch.conf` con `hosts: files`.
- `/home` es btrfs: `tools/c01bis/80-snapshot.sh` convierte el laboratorio en
  subvolumen y crea `metin2lab-golden`; `85-reset.sh` lo restaura. El progreso
  del juego vive en MariaDB, no en el cliente.
- El bus del sistema se enmascara con `19-sin-bus.sh` dentro de un mount
  namespace. Si `unshare --mount` falla, `15` y `30` paran en vez de arrancar
  sin él.
- Detalle operativo: `tools/c01/` y
  `pasos/2026-11-09-c01-wine-torre.md`; el cierre está en
  `pasos/2026-11-09-c01b-cierre-dxvk-dns.md`; el usuario dedicado y Xephyr, en
  `pasos/2026-11-09-c01bis-usuario-dedicado.md`.

## Estado histórico del cliente

- **2026-11-05 → 2026-11-09**: cliente en VM Windows 10, `10.10.10.20/24`,
  WARP, lag a 1080p, ratón incómodo. Se bajó a 1280x720 y mejoró.
- **2026-11-09 → 2026-11-12**: C01, C01-bis y bus del sistema. El cliente pasa
  a Wine + DXVK + Xephyr, con usuario dedicado y jaulas.
- **2026-11-23**: el formateo de `sda` borra la VM Windows y la red
  `metin2lab`. No se recrean.
- **2026-12-01**: copia dorada btrfs recreada; 720p por defecto.

La cámara del juego sigue **aparcada**: `HOST_GRAB=1` se probó y no la
arregló. Ver [`06-runbook-diario.md`](06-runbook-diario.md).
