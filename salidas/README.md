# Salidas

Volcados crudos de comandos que el agente necesita leer. Aquí **sí** escribe el
usuario; el agente solo lee.

## Convención

```
YYYY-MM-DD-<hito>-tema.txt
```

- `<hito>` = fase o bloque: `b01`…`b07`, `c01`, `c01b`, `c01bis`, `c02`…
- `bNN` fue la convención de la Fase B; los volcados nuevos usan el hito real.
- Mismo nombre que el paso que las generó
  (`pasos/2026-11-07-b01-recon-eterpack.md` →
  `salidas/2026-11-07-b01-recon-eterpack.txt`).

## Cierre de la migración

- `2026-12-01-btrfs-snapshot.txt`: conversión de `metin2lab` en subvolumen y
  creación de `metin2lab-golden` read-only (subvolúmenes 265/266).
- `2026-12-01-verificacion-golden-red.txt`: las tres copias pesan 19 G, el
  cliente existe en `metin2lab` y en la golden, `ro=true`, y las redes
  `default`/`red-lab` están activas con `m2-server` apagado.

## Auditorías post-migración

- `2026-11-29-post-migracion-host.txt`: host CachyOS + FreeBSD, con el
  servidor y ambas VMs en marcha. MACs de QEMU redactadas.
- `2026-11-29-post-migracion-cliente.txt`: aislamiento del cliente Wine y
  del usuario `metin2`. Incluye el **falso positivo** del bus del sistema
  (PID 92080) que se corrigió en `49a8552`; se conserva como lección.

## Reglas

1. **Nada de credenciales.** Aunque sean las de fábrica. El repo es público.
2. Pasar siempre `tools/sanitize.sh` antes del commit y revisar el `git diff`.
3. Salida **completa**, no resumida a mano: los errores y los avisos son la
   mitad de la información.
4. Si el volcado pasa de ~2000 líneas, subirlo igual: el agente filtra.

## Lo que NO va aquí

- `CONFIG`, `conf.txt`, `my.cnf` (tienen contraseñas).
- Dumps `.sql`, logs de MariaDB, `syserr` con datos de cuentas.
- Binarios, `.epk`/`.eix`, capturas de pantalla del cliente.

El `.gitignore` de la raíz ya bloquea esos formatos; no forzar con `git add -f`.

## Excepción: extractos de estudio

Un volcado de código fuente ajeno para que el agente lo lea (por ejemplo
`b02-fuente-eterpack.txt`) sí puede vivir aquí **temporalmente**, marcado como
estudio en su cabecera y borrado cuando deje de ser necesario. No se
redistribuye como parte del proyecto.
