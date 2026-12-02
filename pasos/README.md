# Pasos

Registro de lo que se ejecutó, en orden y con fecha. A diferencia de un manual
teórico, aquí se ve el camino real: comandos, resultados y correcciones. Los
pasos **no se borran** al terminarse; se marcan como históricos y se enlazan
desde `docs/`.

## Convención

```
YYYY-MM-DD-<hito>-tema.md
```

- `<hito>` = fase o bloque de trabajo: `b01`…`b07` (Fase B), `c01`, `c01b`,
  `c01bis`, `c02`…
- `bNN` fue la convención de la Fase B. No es obligatoria para pasos nuevos;
  lo importante es que el nombre diga **qué hito** y **qué tema**.
- Cada documento: objetivo, comandos listos para copiar, resultado esperado,
  qué hacer si falla y, al final, qué se aprendió.

## Índice

### Fase B — pack y cliente (histórico, 2026-11-07 → 11-08)

| Paso | Tema |
|---|---|
| `2026-11-07-b01-recon-eterpack.md` | Reconocimiento del formato `EterPack` |
| `2026-11-07-b02-fuente-eterpack.md` | Lectura de la fuente |
| `2026-11-07-b03-m2pack-lectura.md` | Primera lectura con `m2pack` |
| `2026-11-07-b03bis-m2pack-lectura.md` | Corrección de la lectura |
| `2026-11-07-b04-pack-ip.md` | `serverinfo.py` y la IP en el pack |
| `2026-11-08-b05-verificacion-cliente.md` | Verificación en el cliente |
| `2026-11-08-b06-prueba-servidor.md` | Prueba del servidor |
| `2026-11-08-b07-copiar-pack.md` | Copia del pack y fin del `portproxy` |

### Fase C — cliente Wine (histórico, 2026-11-09)

| Paso | Tema |
|---|---|
| `2026-11-09-c01-wine-torre.md` | Cliente Wine + DXVK en el host |
| `2026-11-09-c01b-cierre-dxvk-dns.md` | Cierre de DXVK y DNS |
| `2026-11-09-c01bis-usuario-dedicado.md` | Usuario `metin2`, Xephyr y copia dorada |

### C02 — migración ejecutada (histórico, 2026-11-23 → 12-01)

| Paso | Tema |
|---|---|
| `2026-11-23-c02-migracion.md` | Formateo, restauración, fallos y cierre |

### Fase D — tocar el servidor (2026-12-01 →)

| Paso | Tema |
|---|---|
| `2026-12-01-d01-texto-visible.md` | D01: explorar dónde viven los textos |
| `2026-12-01-d01b-leer-candidatos.md` | D01-bis: quests, `locale.lua` y Python |
| `2026-12-01-d01c-quests.md` | D01-ter: quests candidatas y `CONFIG` del canal |
| `2026-12-01-d02-edita-tu-primer-texto.md` | D02: editar a mano el primer texto visible |

## Ciclo

```bash
cd ~/metin2-docs        # clon en CachyOS
git pull
```

1. Abrir el `.md` del paso y copiar sus bloques.
2. Ejecutar en el sitio indicado (host, FreeBSD o jaula).
3. Guardar la salida en `salidas/` (el documento ya trae el comando).
4. `tools/sanitize.sh`, `git add`, `commit`, `push`.
5. Avisar al agente: lee la salida del repo y escribe el paso siguiente.

## Reglas

- Un paso = una intención. Si algo se desvía, se anota en el mismo documento.
- Los resultados negativos se conservan: explican por qué no se repite algo.
- No se pegan credenciales, MAC reales ni rutas privadas en los pasos.
- La documentación permanente vive en `docs/`; el paso cuenta **cómo se hizo**.
