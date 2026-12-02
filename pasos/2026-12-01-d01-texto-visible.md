# D01 — Primer texto visible (exploración segura)

> **Estado:** pendiente de ejecutar · **Fecha:** 2026-12-01
> **Fase:** D — tocar código/datos del servidor
> **Riesgo:** bajo si solo se explora; medio cuando se edite un archivo.

## Objetivo

Encontrar un texto que venga del servidor, elegir **uno solo** que sea fácil de
ver en el juego, cambiarlo y comprobarlo. No se adivina: primero se mira.

## Regla

- **No editar nada** hasta tener la salida de exploración y elegir el texto.
- **Snapshot antes de tocar**. Si algo sale raro, se vuelve atrás.
- Un cambio, una prueba, una nota.

## 0. Snapshot de seguridad

Hazlo con el servidor parado. Lo más limpio es apagar los procesos del juego y
apagar la VM antes del snapshot.

```bash
# Desde CachyOS
ssh root@10.10.10.10 "cd /usr/metin2/server && sh close.sh"
sudo virsh -c qemu:///system shutdown m2-server
```

Espera a que apague:

```bash
sudo virsh -c qemu:///system domstate m2-server
# debe decir: shut off
```

Cuando esté apagada, crea el snapshot:

```bash
sudo virsh -c qemu:///system snapshot-create-as m2-server pre-d01-texto \
  "Antes de D01: primer cambio de texto visible"
sudo virsh -c qemu:///system snapshot-list m2-server
```

Si el comando falla, **no fuerces** otros flags. Pega la salida completa y lo
ajustamos. No borres discos ni snapshots.

Después arranca otra vez:

```bash
sudo virsh -c qemu:///system start m2-server
ssh root@10.10.10.10
```

Dentro de la FreeBSD:

```sh
cd /usr/metin2/server
sh start.sh   # opción 1
sockstat -4 -l | grep -E ':11000|:13001|:15000'
exit
```

Comprueba desde CachyOS:

```bash
ssh root@10.10.10.10 "sockstat -4 -l | grep -E ':11000|:13001|:15000'"
```

## 1. Explorar dónde viven los textos

Ejecuta esto desde CachyOS. Guarda la salida completa; no edites nada en la
FreeBSD todavía.

```bash
cd ~/metin2-docs
ssh root@10.10.10.10 'sh -s' <<'REMOTE' 2>&1 | tee salidas/2026-12-01-d01-explorar.txt
set -eu
echo "==== arbol share ===="
find /usr/metin2/server/share -maxdepth 2 -type d | sort | head -n 80
echo
echo "==== locale ===="
find /usr/metin2/server/share/locale -maxdepth 3 -type f | sort | head -n 160
echo
echo "==== conf ===="
ls -la /usr/metin2/server/share/conf | head -n 120
echo
echo "==== candidatos texto ===="
grep -RIl "Bienvenido\|Welcome\|Metin2\|Cargando\|Loading\|Error" /usr/metin2/server/share/locale 2>/dev/null | head -n 60
echo
echo "==== tamano ===="
du -sh /usr/metin2/server/share/locale /usr/metin2/server/share/conf 2>/dev/null
REMOTE
```

## 2. Publicar la salida

```bash
cd ~/metin2-docs
wc -l salidas/2026-12-01-d01-explorar.txt
tools/sanitize.sh salidas/2026-12-01-d01-explorar.txt
git diff -- salidas/2026-12-01-d01-explorar.txt | tail -n 40
git add salidas/2026-12-01-d01-explorar.txt
git commit -m "Salida D01: explorar textos del servidor"
git push
```

## Resultado esperado

- Existe el snapshot `pre-d01-texto`.
- La salida muestra dónde están `locale/` y `conf/`.
- Aparecen candidatos reales antes de editar.

## Si falla

| Síntoma | Qué hacer |
|---|---|
| `snapshot-create-as` falla | Pega la salida completa; no borres discos ni fuerces flags. |
| `share/locale` no existe | Busca con `find /usr/metin2/server -maxdepth 3 -type d | sort \| head -n 120`. |
| `grep` tarda mucho | Limita con `head` o busca por extensión concreta. |
| La salida tiene datos sensibles | `sanitize.sh` y revisa el diff antes de push. |

## Qué hará el agente

Con la salida elegiré un cambio pequeño y visible, te diré el archivo exacto,
cómo hacer copia `.bak-d01`, qué reiniciar y cómo volver atrás. No se edita
nada antes de eso.
