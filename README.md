# Laboratorio Metin2 40250 — servidor local

Servidor de Metin2 **40250 (Mainline / TMP4)** montado en local para aprender:
leer código, compilar, entender los formatos de datos del cliente y modificar
cosas sin exponer nada a Internet.

Este repositorio es el **cuaderno del proyecto**: documentación, decisiones,
scripts propios y bitácora. **No contiene** el cliente, el serverfile ni
binarios (ver *Reglas del repo*).

## Estado actual (2026-12-01)

| Pieza | Detalle |
|---|---|
| Host | CachyOS, Hyprland + DankMaterialShell (Plasma sigue instalado) |
| Servidor | FreeBSD 13.5-RELEASE **i386**, VM `m2-server`, `10.10.10.10/24` |
| Base de datos | MariaDB 10.6.21, solo en `127.0.0.1:3306` |
| Cliente | Wine 11.21 + DXVK 3.1.1, usuario `metin2`, GTX 1650 |
| Pantalla | Xephyr `:7` dentro del netns `m2xephyr`, **1280x720** |
| Rendimiento | **40/45 FPS** estables en la sesión validada |
| Red | libvirt `red-lab` (`virbr-lab`), sin NAT; jaula `metin2lab` |
| Copia dorada | `metin2lab` y `metin2lab-golden` en btrfs; golden read-only |

El cliente ya no vive en una VM Windows. Esa etapa existió y se conserva en la
historia y en [`docs/00-linea-de-tiempo.md`](docs/00-linea-de-tiempo.md).

## Stack

| Pieza | Detalle |
|---|---|
| Servidor | FreeBSD 13.5 i386, VM KVM (i440FX, BIOS, disco SATA) |
| Compilador | `clang++-devel` 20.0.0git (i386) + `gmake` |
| Cliente actual | Wine 11.21 + DXVK 3.1.1 sobre NVIDIA GTX 1650 |
| Aislamiento | `netns` + veth + Xephyr + mount namespace para el bus |
| Host | CachyOS, Hyprland, DankMaterialShell |

## Red

```
[CachyOS host]  KVM + netns
  ├── VM FreeBSD        10.10.10.10/24   auth / db / game
  ├── netns metin2lab   10.10.10.20/32   cliente Wine
  │     ruta única: 10.10.10.10/32
  │     sin gateway, sin DNS, sin IPv6
  └── netns m2xephyr    solo lo           Xephyr :7
        el juego llega a :7 por /tmp/.X11-unix/X7
```

`virbr-lab` es el puente de la red libvirt `red-lab`; no hay `<forward>`, así
que el laboratorio no tiene salida a Internet. La VM `metin2-vm` (OpenCode) usa
la red `default` con NAT y **no forma parte** del laboratorio del juego.

Detalle completo, incluida la red histórica `metin2lab`:
[`docs/08-redes-libvirt.md`](docs/08-redes-libvirt.md).

## Arranque

```sh
# Servidor (dentro de la FreeBSD)
cd /usr/metin2/server
sh start.sh      # opción 1 = un canal
sh close.sh      # parar
```

Comprobar que el servicio existe:

```sh
sockstat -4 -l | grep -E ':11000|:13001|:15000'
```

Deben aparecer `11000` (auth), `13001` (canal) y `15000` (db, en loopback).
Arquitectura en [`docs/01-arquitectura.md`](docs/01-arquitectura.md).

## Día a día

Runbook corto (servidor → jaula → Xephyr → cliente → cierre):
[`docs/06-runbook-diario.md`](docs/06-runbook-diario.md).

## Compilar

```sh
cd /usr/metin2/src/server/db/src   && gmake -j3
cd /usr/metin2/src/server/game/src && gmake -j3
```

El Makefile instala el binario solo (`mv` a `share/bin`). Detalle, tiempos y
marcha atrás en [`docs/03-build.md`](docs/03-build.md).

## Estado

| Fase | Contenido | Estado |
|---|---|---|
| A | Servidor propio: compilar `db`/`game`, credenciales, MySQL cerrado | ✅ |
| B | `m2pack`: leer/escribir `root.epk` y quitar el `portproxy` | ✅ |
| C | Cliente jugable en CachyOS: Wine + DXVK + Xephyr + jaulas | ✅ |
| C2 | Jugar sin Xephyr y decidir qué aislamiento se acepta | ⏳ |
| D | Tocar código: nombres de ítems, quests, `game` | ⏳ |

Bitácora: [`docs/bitacora.md`](docs/bitacora.md).

## Historia en una frase

El cliente empezó en una **VM Windows 10** con render por software (WARP), pasó
a **Wine + DXVK** en el host y terminó en **Xephyr + usuario `metin2`** para
quitarle red y escritorio. La VM Windows se apagó, no se borró: sigue siendo la
frontera más barata contra un exploit de kernel. Todo el camino está en
[`docs/00-linea-de-tiempo.md`](docs/00-linea-de-tiempo.md).

## Flujo de trabajo

El repo es el puente entre las VMs y el agente, que no comparten portapapeles
ni carpetas.

| Carpeta | Quién escribe | Para qué |
|---|---|---|
| `docs/` | agente | documentación estable, historia y conceptos |
| `pasos/` | agente | lo que se ejecutó, en orden y con fecha |
| `salidas/` | usuario | volcados de comandos que el agente lee |
| `tools/` | agente | scripts propios, sin binarios de terceros |

Ciclo:

1. El agente escribe un paso en `pasos/YYYY-MM-DD-<hito>-tema.md`.
2. En CachyOS: `cd ~/metin2-docs && git pull`.
3. Se copian los bloques del documento y se ejecutan en el sitio indicado.
4. La salida se guarda en `salidas/` (el propio paso trae el comando).
5. `tools/sanitize.sh`, `git add`, `commit`, `push`.
6. El agente lee la salida del repo y escribe el paso siguiente.

## Reglas del repo

- Solo texto propio: documentación, scripts y notas.
- **Nunca**: cliente/serverfile, `.epk`/`.eix`, binarios, `.sql`, logs,
  `CONFIG`/`conf.txt`/`my.cnf` (contienen credenciales).
- El `.gitignore` ya los excluye. No usar `git add -f` con esos archivos.
- Las salidas con MAC, IP o rutas del laboratorio se sanean antes de publicar.
- No se borra la historia: lo que ya no se usa se marca como **histórico**.

## Documentación

- Índice: [`docs/README.md`](docs/README.md)
- Línea de tiempo: [`docs/00-linea-de-tiempo.md`](docs/00-linea-de-tiempo.md)
- Redes y jaulas: [`docs/08-redes-libvirt.md`](docs/08-redes-libvirt.md)
- Restauración: [`docs/07-restauracion.md`](docs/07-restauracion.md)
- Reglas de `pasos/`: [`pasos/README.md`](pasos/README.md)
- Reglas de `salidas/`: [`salidas/README.md`](salidas/README.md)
