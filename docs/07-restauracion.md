# Restauración: reinstalar CachyOS y recuperar el laboratorio

> **Estado:** vigente · **Última verificación:** 2026-12-01
> **Qué es:** referencia permanente, no un plan pendiente. La migración ya se
> ejecutó el **2026-11-23** y se cerró el **2026-12-01**.
> **Registro de aquella ejecución:** [`../pasos/2026-11-23-c02-migracion.md`](../pasos/2026-11-23-c02-migracion.md).
> **Guía original (histórica):** [`07-reinstall-y-restore.md`](07-reinstall-y-restore.md).

Esta guía sirve para volver a levantar el laboratorio después de formatear el
disco del sistema. Está corregida con lo que se aprendió en la migración real:
las diferencias con la guía original están marcadas como **Lección**.

## Regla de oro

El disco del sistema (`sda`) se formatea. El **SSD cifrado del backup**
(`sdc1`) y el **HDD de vídeos** (`sdb3`, NTFS `Datos`) **no se tocan**. Si el
backup externo es la única copia histórica, no se borra hasta que el
laboratorio nuevo funcione y el usuario lo decida.

| Disco | Contenido | Durante la instalación |
|---|---|---|
| `/dev/sda` (SSD 500 G) | CachyOS, VMs, laboratorio | **Se formatea** |
| `/dev/sdb3` (HDD 1 T, `Datos`) | Vídeos personales | **No se toca**; mejor desconectado |
| `/dev/sdc1` (SSD 128 G, `M2BACKUP`) | Contenedor LUKS de 100 G con `metin2-backup.img` | **No se toca**; se conecta después |

## Qué guarda el backup y qué no

Guarda:

- los qcow2 de `m2-server` y `metin2-vm`, con sus XML;
- el usuario `metin2` y su laboratorio (`metin2lab`, `metin2lab-golden`);
- `/etc/netns/` y el binario de Xephyr;
- las redes libvirt (`default`, `red-lab` y la histórica `metin2lab`);
- el repo como copia de texto (pero se clona, no se copia).

**No** guarda ni garantiza:

- que `metin2lab` y `metin2lab-golden` vuelvan a ser **subvolúmenes btrfs**:
  `rsync` copia archivos, no propiedades. Hay que recrearlos con
  `tools/c01bis/80-snapshot.sh`.
- los archivos grandes del manifiesto: `MANIFEST.sha256` solo hashea archivos
  menores de 10 MB. Los qcow2 y el cliente de 19 G se verifican con
  `qemu-img check`, tamaños y prueba de arranque, no byte a byte.
- la configuración del escritorio: `configs/dot-config` existe en el backup,
  pero en la migración se rehízo **desde cero**. No es un paso obligatorio.
- el repo como fuente de verdad: se **clona desde GitHub**, no se copia encima
  del clon.

## 1. Antes de formatear

1. Cierra el juego y las VMs con orden:

   ```bash
   bash ~/metin2-docs/tools/c01/90-netns-down.sh
   ssh root@10.10.10.10 "cd /usr/metin2/server && sh close.sh"
   sudo virsh -c qemu:///system shutdown m2-server
   sudo virsh -c qemu:///system shutdown metin2-vm
   ```

2. Comprueba el backup y guarda la frase LUKS y el header en sitios
   separados, fuera del SSD de 128 G. La frase no se escribe en el repo ni en
   el chat.
3. Desconecta físicamente `sdb` y `sdc`. Si no puedes, revisa dos veces el
   disco que selecciona el instalador: solo `sda`.

## 2. Instalar CachyOS

- Instala en `/dev/sda`.
- Usuario recomendado: `deadivine`, para que las rutas del backup encajen.
  Si usas otro nombre, ajusta rutas y propietarios.
- Instala `openssh`, `rsync`, `qemu`, `libvirt`, `virt-manager`, `zstd` y
  `btrfs-progs`.
- Hyprland **primero**; DankMaterialShell **después** de comprobar que
  Hyprland arranca. Mantén Plasma instalado como plan B.

## 3. Montar el backup

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
sudo mkdir -p /mnt/backupdisk /mnt/backup
sudo mount /dev/sdc1 /mnt/backupdisk
sudo cryptsetup open /mnt/backupdisk/metin2-backup.img m2backup
sudo mount /dev/mapper/m2backup /mnt/backup
D=/mnt/backup/2026-11-23
ls -lh "$D"
cat "$D/MANIFEST.txt"
```

Verifica lo verificable:

```bash
LC_ALL=C sha256sum -c "$D/MANIFEST.sha256" 2>&1 | grep -vF ': OK' || echo "HASHES OK"
sudo qemu-img check -r all "$D/vm/metin2-vm.qcow2" 2>&1 | tail -5
```

**Lección:** `HASHES OK` no cubre los qcow2 ni el cliente grande. Para esos,
comprueba tamaño, `qemu-img check` y, al final, arranque real.

## 4. Servicios y redes

```bash
sudo pacman -Syu
sudo systemctl enable --now libvirtd
```

### 4.1 Redes libvirt

**Lección:** no copies `networks-raw/*` a ciegas: incluye un directorio
`autostart/` que no es un XML. Define solo los XML y no arranques la red
histórica `metin2lab`.

```bash
D=/mnt/backup/2026-11-23
ls "$D/vm/networks-raw/"

sudo virsh net-define "$D/vm/networks-raw/default.xml"     # si no existe ya
sudo virsh net-define "$D/vm/networks-raw/red-lab.xml"
sudo virsh net-start default
sudo virsh net-start red-lab
sudo virsh net-autostart default
sudo virsh net-autostart red-lab
virsh net-list --all
```

Deben quedar `default` y `red-lab`. `virbr-lab` **no es una red**: es el
puente que crea libvirt al activar `red-lab`. La red `metin2lab` es histórica
(la de la vieja VM Windows); su XML se conserva en
[`08-redes-libvirt.md`](08-redes-libvirt.md) y no hace falta arrancarla.

### 4.2 Servidor FreeBSD

```bash
D=/mnt/backup/2026-11-23
sudo mkdir -p /var/lib/libvirt/images/m2-server
sudo rsync -aHAX --numeric-ids "$D/vm/m2-server/" /var/lib/libvirt/images/m2-server/
sudo chmod -R a+rX /var/lib/libvirt/images/m2-server
sudo virsh define "$D/vm/m2-server.xml"
sudo virsh start m2-server
virsh domstate m2-server
ssh root@10.10.10.10 hostname
```

Dentro de la FreeBSD:

```sh
cd /usr/metin2/server && sh start.sh
sockstat -4 -l | grep -E ':11000|:13001|:15000'
```

**Lección:** el XML original usa rutas absolutas. Si restauras en la misma
ruta (`/var/lib/libvirt/images/m2-server/`), no hay que reescribir nada. Si
cambias la ruta, reescribe **todas** las cadenas de backing, no solo la
primera.

### 4.3 OpenCode (`metin2-vm`)

```bash
D=/mnt/backup/2026-11-23
sudo cp -av "$D/vm/metin2-vm.qcow2" /var/lib/libvirt/images/metin2-vm.qcow2
sudo chmod a+r /var/lib/libvirt/images/metin2-vm.qcow2
sudo virsh define "$D/vm/metin2-vm.xml"
sudo virsh start metin2-vm
```

Esta VM usa la red `default` (NAT) porque es el entorno de OpenCode, no el
cliente del juego. No la metas en `red-lab`: rompería el aislamiento del
laboratorio.

## 5. Usuario `metin2` y laboratorio

**Lección:** no hardcodees `uid 1001`. Lee el uid real del backup y ajústalo.

```bash
D=/mnt/backup/2026-11-23
cat "$D/client/usuario-metin2.txt"       # uid, gid, grupos originales

# Si el uid del backup no existe en el sistema nuevo:
sudo useradd --uid <UID-del-backup> -m -s /bin/bash -G render,video metin2

sudo chmod 700 /home/metin2
sudo rsync -aHAX --numeric-ids "$D/client/metin2lab/" /home/metin2/metin2lab/
# Opcional: la golden del backup es un directorio de 19 G. Si la restauras,
# tendrás que apartarla antes de ejecutar 80-snapshot.sh (ver 5.1).
sudo rsync -aHAX --numeric-ids "$D/client/metin2lab-golden/" /home/metin2/metin2lab-golden/
sudo chown -R metin2:metin2 /home/metin2
```

`/etc/netns/` no siempre existe en una instalación nueva:

```bash
sudo mkdir -p /etc/netns
sudo cp -av "$D/client/netns/"* /etc/netns/
```

Xephyr y ayudas locales, una sola vez:

```bash
mkdir -p ~/.local/bin
cp -av "$D/client/Xephyr" ~/.local/bin/Xephyr
cp -av "$D/configs/local-bin/"* ~/.local/bin/
```

### 5.1 Recrear la copia dorada como snapshot

**Lección:** tras `rsync`, `metin2lab` y `metin2lab-golden` son directorios
normales. `80-snapshot.sh` falla si `metin2lab-golden` ya existe. Aparta la
copia restaurada y deja que el script cree el subvolumen y el snapshot:

```bash
sudo mv /home/metin2/metin2lab-golden \
        /home/metin2/metin2lab-golden.dir-$(date +%F)

cd ~/metin2-docs
bash tools/c01bis/80-snapshot.sh 2>&1 | tee salidas/$(date +%F)-btrfs-snapshot.txt
```

Verificación:

```bash
sudo btrfs subvolume list /home | grep metin2
sudo btrfs subvolume show /home/metin2/metin2lab
sudo btrfs subvolume show /home/metin2/metin2lab-golden
sudo btrfs property get /home/metin2/metin2lab-golden ro
```

Debe aparecer `metin2lab`, `metin2lab-golden` y `ro=true`. El script conserva
el laboratorio anterior en `metin2lab.pre-subvol`; no lo borres hasta jugar y
comprobar que la copia dorada restaura bien.

## 6. Repo

**Lección:** el repo se clona desde GitHub; no se copia `configs/repo/` encima
del clon, porque pisaría el estado real y las credenciales de git.

```bash
git clone https://github.com/FelipeLM2/Metin2.git ~/metin2-docs
cd ~/metin2-docs
git status
git log -1 --oneline
```

## 7. Arrancar y verificar

```bash
cd ~/metin2-docs

# Servidor arriba y red red-lab activa
sudo virsh net-list --all
sudo virsh list --all

# Jaulas
bash tools/c01/20-netns-up.sh
bash tools/c01bis/15-xephyr.sh
bash tools/c01bis/30-run-client.sh

# Comprobaciones (en otra terminal, con el cliente abierto)
bash tools/c01/35-check-isolation.sh
bash tools/c01bis/35-check-usuario.sh
```

Checklist mínimo:

- [ ] `ssh root@10.10.10.10 hostname` responde.
- [ ] `sockstat` muestra `11000`, `13001` y `15000`.
- [ ] `m2-server` está en `red-lab`; `metin2-vm` en `default`.
- [ ] `metin2lab` y `metin2lab-golden` son subvolúmenes; la golden es
      `ro=true`.
- [ ] El cliente entra a `10.10.10.10:13002` y se juega a 1280x720.
- [ ] `35-check-isolation` da `OK` en rutas, Internet y DNS.
- [ ] `35-check-usuario` da `OK` en home, bus de sesión, bus del sistema,
      audio y `m2xephyr`.
- [ ] Al cerrar con `90`, `ip netns list` queda vacío.

## Si algo falla

- **No borres `sdc` ni `sdb`.** El backup sigue siendo la copia histórica.
- Si la frase LUKS no abre, usa el header guardado:
  `sudo cryptsetup luksOpen --header /ruta/al/metin2-luks-header.img /mnt/backupdisk/metin2-backup.img m2backup`.
- Si `20` dice que no existe `virbr-lab`, arranca `m2-server` o
  `sudo virsh net-start red-lab`.
- Si `80` dice que existe `metin2lab.pre-subvol`, para y revisa: no
  sobreescribe nada.
- Si Hyprland/DMS falla, entra en Plasma y sigue por terminal; la
  restauración no depende del escritorio.
- Si el cliente no conecta, revisa primero `35-check-isolation` y los puertos
  del servidor; no abras la red para «probar».

## Lo que no se restauró a propósito

- `dot-config`: el escritorio se rehízo desde cero.
- La red libvirt `metin2lab`: histórica, retirada el 2026-12-01.
- Las VMs `Metin2-Client` y `win10`: desaparecieron con el formateo de `sda`.
  Su historia está en [`00-linea-de-tiempo.md`](00-linea-de-tiempo.md) y
  [`02-entorno.md`](02-entorno.md).
- El parche de warp de Xephyr: la cámara sigue aparcada.
