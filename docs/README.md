# Documentación

> **Estado:** vigente · **Última verificación:** 2026-12-01
> Índice de `docs/`. El repo se lee por capas: `docs/` explica, `pasos/` cuenta
> lo que se ejecutó, `salidas/` guarda lo que devolvió el sistema y
> `bitacora.md` recuerda decisiones y fallos.

## Por dónde empezar

| Quiero… | Leer |
|---|---|
| Entender qué es este laboratorio | [`../README.md`](../README.md) |
| Saber cómo se llegó aquí | [`00-linea-de-tiempo.md`](00-linea-de-tiempo.md) |
| Jugar hoy y cerrar limpio | [`06-runbook-diario.md`](06-runbook-diario.md) |
| Entender la red y las jaulas | [`08-redes-libvirt.md`](08-redes-libvirt.md) |
| Reconstruirlo tras un formateo | [`07-restauracion.md`](07-restauracion.md) |
| Ver qué se decidió y qué falló | [`bitacora.md`](bitacora.md) |
| Entender el modelo de confianza | [`05-seguridad.md`](05-seguridad.md) |

## Mapa de documentos

| Documento | Estado | Contenido |
|---|---|---|
| [`00-linea-de-tiempo.md`](00-linea-de-tiempo.md) | vigente | Historia del lab, del cliente Windows al cliente Wine |
| [`01-arquitectura.md`](01-arquitectura.md) | vigente | Procesos del servidor, puertos y directorios |
| [`02-entorno.md`](02-entorno.md) | vigente | Host, VMs, discos, red y estado histórico |
| [`03-build.md`](03-build.md) | vigente | Compilar `db`/`game` en FreeBSD |
| [`04-eterpack.md`](04-eterpack.md) | vigente | Formato `root.epk` y herramienta `m2pack` |
| [`05-seguridad.md`](05-seguridad.md) | vigente | Escalera de confianza y límites del aislamiento |
| [`06-runbook-diario.md`](06-runbook-diario.md) | vigente | Arrancar, jugar, comprobar y cerrar |
| [`07-restauracion.md`](07-restauracion.md) | vigente | Referencia permanente de reinstalación y restore |
| [`07-reinstall-y-restore.md`](07-reinstall-y-restore.md) | histórico | Stub: guía original del formateo, ya dividida |
| [`08-redes-libvirt.md`](08-redes-libvirt.md) | vigente | Redes, puentes, veth y netns; cómo recrearlos |
| [`bitacora.md`](bitacora.md) | vigente | Registro cronológico de decisiones y fallos |

## Cómo se lee una cabecera

Cada documento empieza con una nota de estado:

```md
> **Estado:** vigente · **Última verificación:** 2026-12-01
> **Estado:** histórico (2026-11-09 → 2026-11-23). Se conserva como aprendizaje.
> **Estado:** aparcado. Se retoma cuando…
```

- **Vigente**: describe el sistema actual y se puede seguir.
- **Histórico**: describe algo que existió y ya no; no se borra porque explica
  el presente.
- **Aparcado**: se probó o se empezó, no se terminó y no se va a retomar ahora.

## Estado del laboratorio (2026-12-01)

- Servidor: FreeBSD 13.5 i386, VM `m2-server`, `10.10.10.10/24`.
- Cliente: Wine 11.21 + DXVK 3.1.1 sobre GTX 1650, usuario `metin2`, netns
  `metin2lab`, Xephyr `:7` en `m2xephyr`, **1280x720** y 40/45 FPS.
- Host: CachyOS, Hyprland + DankMaterialShell; Plasma sigue instalado.
- Red: libvirt `red-lab` (`virbr-lab`, sin NAT) y red `default` para
  `metin2-vm` (OpenCode). La red histórica `metin2lab` se retiró el
  2026-12-01.
- Copia dorada: `metin2lab` y `metin2lab-golden` son subvolúmenes btrfs desde
  el 2026-12-01; `metin2lab-golden` es read-only.

## Otras capas del repo

- [`../pasos/README.md`](../pasos/README.md): qué se ejecutó y en qué orden.
- [`../salidas/README.md`](../salidas/README.md): volcados y auditorías.
- [`../tools/README.md`](../tools/README.md): scripts propios.
- [`../README.md`](../README.md): resumen, stack y reglas del repo.
