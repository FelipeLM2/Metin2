# Reinstalación y restauración (documento histórico)

> **Estado:** histórico (2026-11-23). Este documento se escribió **antes** de
> formatear `sda` y se dividió el **2026-12-01**.
> **Se conserva** porque fue la guía real de la migración y porque el repo no
> borra el camino recorrido.

Ahora hay dos documentos:

| Para qué | Dónde |
|---|---|
| Referencia permanente, corregida con lo aprendido | [`07-restauracion.md`](07-restauracion.md) |
| Registro de lo que realmente pasó en la migración | [`../pasos/2026-11-23-c02-migracion.md`](../pasos/2026-11-23-c02-migracion.md) |
| Historia y contexto | [`00-linea-de-tiempo.md`](00-linea-de-tiempo.md) |

La guía original tenía errores que ya están corregidos en la referencia:
`rsync` no recrea un subvolumen btrfs, `networks-raw/*` incluye `autostart/`,
faltaba `mkdir -p /etc/netns`, el uid estaba hardcodeado, el repo no se copia
sobre el clon y `15-xephyr.sh` no arrancaba a 720p por defecto.

El texto completo original sigue en el historial de git de este archivo
(commit anterior al 2026-12-01). No se reproduce aquí para no duplicar
instrucciones que ya no son válidas.
