# D01-bis — Leer los candidatos antes de tocar nada

> **Estado:** pendiente de ejecutar · **Fecha:** 2026-12-01
> **Fase:** D — primer cambio de texto visible
> **Riesgo:** nulo. Solo se leen archivos; no se edita, no se reinicia nada.

## Por qué este paso

`D01` ya nos dijo **dónde** viven los textos: `share/locale/english/` (quests,
`locale_string*.txt`) y `share/conf/` (nombres de ítems y mobs).

Falta saber **qué camino está vivo** en este serverfile. Hay dos posibilidades:

| Camino | Qué se edita | Qué hace falta |
|---|---|---|
| Quests compiladas | un `.quest` y recompilar | Python 2.7 + `make.py` |
| Quests ya compiladas | el `.lua` generado, a mano | solo reiniciar el canal |

Antes de elegir, miramos si existen los `.lua` compilados y si hay Python 2.7.
Con eso decidimos el cambio más pequeño posible.

## Regla

- **No editar nada** en este paso.
- La salida se publica en `salidas/2026-12-01-d01b-candidatos.txt`.
- Si algo no existe, no pasa nada: el `2>/dev/null` lo deja en blanco y seguimos.

## Comando (todo de una vez)

Desde CachyOS, con la VM `m2-server` encendida:

```bash
cd ~/metin2-docs
ssh root@10.10.10.10 'sh -s' <<'REMOTE' 2>&1 | tee salidas/2026-12-01-d01b-candidatos.txt
set -u
Q=/usr/metin2/server/share/locale/english/quest

echo "==== 1. carpeta quest ===="
ls -la "$Q" | head -n 30

echo
echo "==== 2. hay .lua compilados? ===="
ls -la "$Q" | grep -E '\.lua$' | head -n 40

echo
echo "==== 3. ingame_message.quest ===="
sed -n '1,80p' "$Q/ingame_message.quest" 2>/dev/null

echo
echo "==== 4. levelup.quest ===="
sed -n '1,80p' "$Q/levelup.quest" 2>/dev/null

echo
echo "==== 5. locale_list ===="
sed -n '1,40p' "$Q/locale_list" 2>/dev/null

echo
echo "==== 6. CONFIG: quest / locale ===="
grep -inE 'quest|locale|lang' \
  /usr/metin2/server/channel1/first/CONFIG \
  /usr/metin2/server/game99/CONFIG 2>/dev/null | head -n 40

echo
echo "==== 7. python disponible ===="
for p in python2 python2.7 python python3; do
  if command -v "$p" >/dev/null 2>&1; then
    echo "$p -> $("$p" -V 2>&1)"
  fi
done

echo
echo "==== 8. db/conf.txt: solo locale ===="
grep -inE 'locale|lang' /usr/metin2/server/db/conf.txt 2>/dev/null | head -n 20
REMOTE
```

## Publicar la salida

```bash
cd ~/metin2-docs
wc -l salidas/2026-12-01-d01b-candidatos.txt
tools/sanitize.sh salidas/2026-12-01-d01b-candidatos.txt
git diff -- salidas/2026-12-01-d01b-candidatos.txt | tail -n 40
git add salidas/2026-12-01-d01b-candidatos.txt
git commit -m "Salida D01-bis: leer candidatos de texto"
git push
```

## Qué miro yo en esa salida

1. Si hay `.lua` en la carpeta `quest/` → podemos editar texto sin compilar.
2. Si `ingame_message.quest` trae un mensaje de bienvenida → **ese** es el texto
   ideal: se ve al entrar, sin buscar un NPC.
3. Si no, `levelup.quest` (mensaje al subir de nivel) o el saludo de un NPC.
4. Si no hay `.lua` y no hay `python2` → cambiamos de plan y buscamos un texto
   que no necesite compilar.

## Qué NO se hace aquí

- No se toca `mob_proto`, `item_proto` ni la base de datos.
- No se reinicia el servidor.
- No se borra ningún `.bak`, `.edited` ni `.quest.N` que ya exista.
