# D02 — Tu primer texto editado a mano

> **Estado:** verificado (2026-12-15) · **Fecha:** 2026-12-01, corregido 2026-12-15
> **Fase:** D — primer cambio de texto visible
> **Riesgo:** bajo. Un solo archivo, con copia `.bak` y vuelta atrás clara.
> **Modo:** lo editas **tú**. Este documento enseña; no trae el archivo hecho.

> **Corrección importante (2026-12-15):** en este serverfile las quests **no se
> ejecutan desde el `.quest` fuente**. El servidor carga los objetos
> precompilados de `quest/object/`. Por eso editar y reiniciar no basta: hay que
> compilar la quest. La guía original se dejó como estaba hasta comprobarlo en
> real; abajo queda el ciclo correcto.

## Qué vas a conseguir

Al entrar al juego, el chat del sistema mostrará **una frase escrita por ti**.
Esa frase la manda el servidor desde una quest, así que si sale en pantalla es
que has editado el servidor de verdad.

## Por qué `hair.quest`

De las quests que leímos en D01-ter, esta es la que tiene el disparador más
simple: un bloque `when login` que se ejecuta **siempre que un personaje entra
al mundo**, sin exigir nivel, NPC ni estado de misión.

| Quest | Disparador | ¿Sirve para probar? |
|---|---|---|
| `goldbar.quest` | hablar con el cambista | exige nivel 30 |
| `buy_fishrod.quest` | hablar con el pescador | exige nivel 7-17 |
| `find_squareguard.quest` | estado interno de la misión | depende de la cadena |
| `blacksmith.quest` | opción de chat del cliente | depende del cliente |
| **`hair.quest`** | **`when login`** | **sí, cualquier nivel** |

El texto va a `notice("...")`, que es una función de quest: manda un mensaje de
sistema al jugador. **Sí hay que compilar**: la fuente `.quest` se compila a
`quest/object/` y el servidor carga esos objetos.

## Antes de empezar

- Servidor encendido y accesible: `ssh root@10.10.10.10 hostname`.
- Cliente cerrado o en la pantalla de selección (lo reiniciarás al final).
- **Regla de esta práctica:** ASCII puro. Sin tildes, sin `ñ`, sin comillas
  dentro del texto, sin `%` ni `\`. El juego usa una codificación antigua y se
  ve raro con acentos.

### Cómo se lee este documento

Cada bloque dice **qué hace** antes de que lo copies. Si algo no coincide con
lo que ves en pantalla, **para** y avisa: no improvises sobre un archivo que no
entiendes.

---

## 1. Entrar y situarse

```sh
ssh root@10.10.10.10
cd /usr/metin2/server/share/locale/english/quest
pwd
ls -l hair.quest
```

Qué hace cada cosa:

- `cd` cambia de carpeta. `pwd` te dice dónde estás (debe terminar en `quest`).
- `ls -l hair.quest` enseña **permisos, dueño, tamaño, fecha y nombre**.
  Apunta mentalmente la fecha: es tu «antes».

## 2. Leer antes de tocar

```sh
grep -n "when login begin" hair.quest
grep -n "Announce Mention" hair.quest
```

`grep -n` busca un texto y te dice **en qué línea** está. Aquí buscamos dos
anclas:

- `when login begin` → el bloque que se ejecuta al entrar.
- `-- Announce Mention` → el comentario que hay justo dentro. Es único, y por
  eso lo usamos para colocar nuestra línea encima.

Ahora mira esa zona con tus propios ojos (cambia `360` por el número que te
haya dado `grep`, menos 10):

```sh
sed -n '360,375p' hair.quest
```

`sed -n 'A,Bp'` imprime **solo** las líneas A a B. No modifica nada.

Deberías ver algo así:

```lua
        when login begin
            -- Announce Mention
            if pc.getqf("limit_time") > get_time() then
```

> Los comentarios en coreano del archivo se ven como símbolos raros. Es normal:
> el archivo está en otra codificación. **No los toques ni los borres.**

## 3. La red de seguridad

```sh
cp -p hair.quest hair.quest.bak-d01
ls -l hair.quest*
```

- `cp -p` copia conservando fecha y dueño.
- `.bak-d01` dice **quién** creó la copia y **en qué práctica**. Si ya existe
  ese nombre, no lo pises: usa `.bak-d01b`.

Sin esta copia no se sigue. Es la vuelta atrás.

## 4. Abrir el editor `ee`

```sh
ee hair.quest
```

`ee` es el editor fácil de FreeBSD. Se maneja así:

| Tecla | Qué hace |
|---|---|
| flechas / AvPág / RePág | moverte |
| escribir | insertar texto normal (no hay «modo inserción») |
| `Esc` | abre el menú de arriba |
| en el menú, elegir **Leave editor** | salir |
| si pregunta por guardar, elegir **Yes** | escribir en disco |

No memorices letras: el menú se lee en pantalla y se elige con la letra que
tiene al lado.

> Si `ee` no existe (raro en FreeBSD), usa `vi hair.quest`: pulsa `i` para
> escribir, `Esc` para salir del modo inserción y `:wq` + Enter para guardar y
> salir.

## 5. Escribir tu línea

1. Baja hasta la línea `-- Announce Mention`.
2. Pon el cursor al **principio** de esa línea y pulsa `Enter` para abrir un
   hueco encima.
3. Sube a la línea vacía y escribe, con la misma sangría que el comentario:

```lua
            notice("AQUI VA TU TEXTO")
```

4. Cambia `AQUI VA TU TEXTO` por lo que quieras, **sin acentos** y **sin
   comillas dentro**. Ejemplos de forma correcta:

```lua
            notice("Hola desde mi servidor. Esta linea la escribi yo.")
            notice("Bienvenido al laboratorio de Metin2")
```

5. Guarda y sal (`Esc` → *Leave editor* → guardar).

Comprueba que quedó bien **antes** de reiniciar:

```sh
grep -n "notice(" hair.quest
```

Debe aparecer tu línea, con las dos comillas y los dos paréntesis.

## 6. Verificar que solo cambiaste eso

```sh
diff hair.quest.bak-d01 hair.quest
```

- Las líneas que empiezan por `>` son lo que has **añadido**.
- Lo esperado: **una sola línea añadida** y nada más.

Si `diff` enseña cambios que no querías (`<` líneas borradas, varias `>`):

```sh
cp -p hair.quest.bak-d01 hair.quest
```

y vuelves a empezar. No hay prisa.

## 6b. Compilar la quest (paso real)

Aqu? es donde la gu?a original fallaba. El servidor **no lee** `hair.quest`;
lee los objetos de `quest/object/`. Si no compilas, reiniciar no sirve de nada.

En este serverfile root usa `tcsh`. `2>/dev/null` **no funciona** en `tcsh`
(da `Ambiguous output redirect`); el equivalente es `>& /dev/null`. Para la
compilaci?n, lo m?s c?modo es entrar a `sh` un momento.

Haz copia de los objetos compilados (solo la primera vez):

```sh
cp -a object object.bak-d02
ls -ld object object.bak-d02
```

Compila **solo** `hair.quest` (no uses `make.py`: hace 
m -rf object y
recompila todo):

```sh
sh
cd /usr/metin2/server/share/locale/english/quest
python2.7 -c "import pre_qc,os,sys; line='hair.quest\n'; r=pre_qc.run(line); fn=('pre_qc/'+line) if r else line; print 'pre_qc=',r,'file=',fn.strip(); sys.exit(os.system('./qc '+fn))"
exit
```

Si sale error, **no reinicies**. Pega el error y revísalo.

Confirma que el objeto de login se regeneró (la fecha debe ser de ahora):

```sh
ls -lt object/notarget/login/hair.start | head
```

Ese archivo es el que corresponde al when login de hair.quest.
## 7. Reiniciar el servidor

Los objetos de quest se cargan **al arrancar** los procesos del juego. Como ya
compilaste, ahora sí: reinicia para que `game` lea el objeto nuevo.

```sh
cd /usr/metin2/server
sh close.sh
sh start.sh
```

`start.sh` pregunta cuántos canales: **1**.

**Quédate mirando esa terminal** mientras arranca. Si hay un error de sintaxis
en la quest, suele salir ahí mismo.

Desde otra terminal de CachyOS, comprueba que los puertos volvieron:

```bash
ssh root@10.10.10.10 "sockstat -4 -l | grep -E ':11000|:13001|:15000'"
```

Deben salir `11000`, `13001` y `15000`. Si no salen, el arranque falló: mira la
terminal del servidor y no sigas.

## 8. Revisar los `syserr`

```sh
tail -n 30 /usr/metin2/server/channel1/first/syserr
tail -n 30 /usr/metin2/server/game99/syserr
```

Si tu línea está mal escrita, aquí suele aparecer el aviso. Si no sale nada de
`hair` ni de `syntax`, buena señal.

## 9. Probar en el juego

Reloguea el cliente. Al entrar, en el chat del sistema (la zona donde salen los
mensajes del servidor) debe aparecer tu frase.

- Si ves el texto → **lo has hecho**: has editado un archivo del servidor, has
  reiniciado y has visto el efecto en el juego.
- Si no lo ves → revisa la tabla de abajo antes de tocar nada.

## 10. Si no aparece

| Comprobación | Cómo |
|---|---|
| ¿Reiniciaste el servidor? | `sockstat` con hora reciente; `ps aux \| grep game` |
| ¿Relogueaste después? | salir al login y volver a entrar; `when login` solo corre al entrar |
| ¿La línea está en el archivo? | `grep -n "notice(" hair.quest` |
| ¿Comillas o paréntesis sin cerrar? | mira `syserr`; vuelve a `diff` |
| ¿Acentos? | quítalos y prueba otra vez |
| ¿Se perdió el mensaje entre pantallas? | cambia `notice(...)` por `say_title("...")` + `say("...")` y reinicia: el diálogo es imposible de perder |

## 11. Vuelta atrás (siempre disponible)

Vuelve la fuente y recompila (porque el servidor lee `object/`, no la fuente):

```sh
cd /usr/metin2/server/share/locale/english/quest
cp -p hair.quest.bak-d01 hair.quest
sh
python2.7 -c "import pre_qc,os,sys; line='hair.quest\n'; r=pre_qc.run(line); fn=('pre_qc/'+line) if r else line; print 'pre_qc=',r,'file=',fn.strip(); sys.exit(os.system('./qc '+fn))"
exit
cd /usr/metin2/server
sh close.sh
sh start.sh
```

Si prefieres volver tambi?n los objetos enteros: 
m -rf object && mv object.bak-d02 object.

## 12. Guardar la evidencia (opcional)

Si quieres que quede en el repo:

```sh
cd /usr/metin2/server/share/locale/english/quest
diff -u hair.quest.bak-d01 hair.quest > /tmp/d02-diff.txt
cat /tmp/d02-diff.txt
```

Ese `diff` solo contiene **tu línea**: no hay secretos. Puedes pegarlo en
`salidas/2026-12-01-d02-primer-texto.txt` desde CachyOS:

```bash
cd ~/metin2-docs
cp /tmp/d02-diff.txt salidas/2026-12-01-d02-primer-texto.txt
git add salidas/2026-12-01-d02-primer-texto.txt
git commit -m "Salida D02: primer texto editado en el servidor"
git push
```

## Lo que has aprendido

1. Las quests viven en `/usr/metin2/server/share/locale/english/quest/`.
2. `grep -n` encuentra; `sed -n` muestra; `diff` compara.
3. `cp -p` antes de editar es la costumbre que evita sustos.
4. `ee` basta para editar en FreeBSD (`setenv TERM xterm-256color` si vienes de Ghostty).
5. La fuente `.quest` se compila con `pre_qc` + `./qc` y el servidor carga `quest/object/`.
6. El cambio real es: editar -> compilar -> reiniciar -> reloguear.
7. `when login` + `notice()` es el "hola mundo" del servidor.
8. `tcsh` no es `bash`: usa `setenv`, y los errores se redirigen con `>& /dev/null`.

## Reglas que no se rompen

- No se borra el `.bak` hasta que el cambio esté probado y apuntado.
- No se editan dos cosas a la vez.
- Los archivos del servidor **no van al repo**: al repo va el `diff` y la
  explicación, nunca el `.quest` completo.
