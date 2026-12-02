# Redes, puentes y jaulas (libvirt + netns)

> **Estado:** vigente · **Última verificación:** 2026-12-01
> **Ámbito:** CachyOS host, `m2-server` y cliente Wine.
> **Relacionado:** [`02-entorno.md`](02-entorno.md),
> [`05-seguridad.md`](05-seguridad.md),
> [`06-runbook-diario.md`](06-runbook-diario.md),
> [`07-restauracion.md`](07-restauracion.md).

Este documento explica **cómo está montado el aislamiento de red** y **cómo
recrearlo**. No es el runbook diario: es el «cómo funciona y por qué». Para
jugar, usa `06-runbook-diario.md`.

## Mapa rápido

| Pieza | Tipo | Puente | Subred | Quién la usa | Estado |
|---|---|---|---|---|---|
| `red-lab` | red libvirt aislada | `virbr-lab` | `10.10.10.0/24` | `m2-server` | activa |
| `default` | red libvirt con NAT | `virbr0` | la del host | `metin2-vm` (OpenCode) | activa, fuera del laboratorio |
| `metin2lab` | red libvirt **histórica** | `virbr1` | `10.10.0.0/24` | nadie | retirada el 2026-12-01; XML conservado |
| `metin2lab` | **netns** del cliente | veth `veth-m2` en `virbr-lab` | `10.10.10.20/32` | cliente Wine | se crea por sesión |
| `m2xephyr` | **netns** de Xephyr | ninguno | solo `lo` | Xephyr | se crea por sesión |

> **Ojo con el nombre:** hay dos cosas llamadas `metin2lab`. Una es la red
> libvirt antigua (`virbr1`, subred `10.10.0.0/24`). La otra es el netns actual
> del cliente (`10.10.10.20/32`). No son lo mismo y no se sustituyen.

## Cuatro conceptos que se confunden

- **Red libvirt**: definición XML que libvirt guarda y arranca. Puede tener
  `<forward>` (NAT) o no tenerlo (aislada).
- **Puente (`bridge`)**: interfaz del host, por ejemplo `virbr-lab`. Libvirt lo
  crea al arrancar la red. Es lo que conecta las interfaces virtuales.
- **veth**: par de interfaces. Una punta vive en el host y se cuelga del puente;
  la otra entra en el netns.
- **netns**: namespace de red del kernel. Tiene sus propias interfaces, rutas y
  `/etc/netns/<nombre>/`. No es una VM ni una red de libvirt.

## Topología actual

```text
host CachyOS
│
├── virbr0  (red libvirt "default", NAT) ── metin2-vm (OpenCode)
│
├── virbr-lab  (red libvirt "red-lab", sin forward)
│     └── m2-server  10.10.10.10/24   (FreeBSD, em0/e1000)
│
└── netns "metin2lab"  (cliente Wine)
      veth-lab ── virbr-lab
      veth-m2  10.10.10.20/32
      ruta única: 10.10.10.10/32
      sin gateway, sin DNS, sin IPv6

    netns "m2xephyr"  (Xephyr)
      solo lo
      Xephyr :7 escucha en /tmp/.X11-unix/X7
```

El cliente y Xephyr están en **dos jaulas separadas**. El juego vive en
`metin2lab` y solo puede hablar con `10.10.10.10`. Xephyr vive en `m2xephyr`,
sin ninguna interfaz de red. Se comunican por el socket X de `/tmp`, que los
netns no aíslan porque comparten el árbol de montajes.

## Cómo se crea la jaula del juego

La crea `tools/c01/20-netns-up.sh`:

```bash
bash tools/c01/20-netns-up.sh
```

Pasos reales del script:

1. Comprueba que existe `virbr-lab`. Si no, para y pide arrancar `m2-server`.
2. `ip netns add metin2lab`.
3. Crea el par `veth-m2` ↔ `veth-lab`.
4. Cuelga `veth-lab` del puente `virbr-lab`.
5. Desactiva IPv6 dentro del netns.
6. Levanta `lo` y `veth-m2`.
7. Asigna `10.10.10.20/32` y una sola ruta:
   `10.10.10.10/32 dev veth-m2`.
8. Escribe `/etc/netns/metin2lab/resolv.conf` vacío y un `nsswitch.conf` con
   `hosts: files`.
9. Verifica que **no** hay ruta `default`, que no hay Internet y que no
   resuelve nombres. Si algo falla, imprime `PELIGRO` y sale.

El `/32` y la ruta única son deliberados: el cliente no tiene una red entera,
solo una carretera de ida y vuelta al servidor.

## Cómo se crea la jaula de Xephyr

La crea `tools/c01bis/15-xephyr.sh`:

```bash
bash tools/c01bis/15-xephyr.sh
```

- Crea el netns `m2xephyr` si no existe.
- Levanta solo `lo`.
- Escribe `/etc/netns/m2xephyr/resolv.conf` vacío y `nsswitch.conf` con
  `hosts: files`.
- Arranca Xephyr `:7` dentro de ese netns, y además dentro de un mount
  namespace donde `/run/dbus/system_bus_socket` está enmascarado con
  `/dev/null` (`19-sin-bus.sh`).
- Por defecto va en ventana y sin capturar el ratón/teclado del host.

Xephyr necesita pintar en la pantalla real, así que corre como tu usuario; el
netns y el mount namespace los pone `sudo`. El cliente, en cambio, corre como
`metin2`.

## Las redes de libvirt

### `red-lab` — la del servidor

Es la red buena del laboratorio:

- puente `virbr-lab`;
- subred `10.10.10.0/24`;
- sin `<forward>`: no hay NAT ni salida a Internet;
- `m2-server` toma `10.10.10.10` estática.

El puente existe cuando la red está activa. En la práctica, arrancar
`m2-server` (o `virsh net-start red-lab`) lo crea. Por eso el orden del runbook
es servidor → jaula.

### `default` — la del OpenCode

Es la red NAT de libvirt (`virbr0`). La usa `metin2-vm`, la VM Windows donde
corre OpenCode. **No forma parte del laboratorio del juego**: tiene salida a
Internet y no es la red del cliente. Si algún día quieres aislar también esa
VM, es una decisión aparte; no la mezcles con `red-lab`.

### `metin2lab` — la red histórica (retirada)

Es la red aislada de la antigua VM `Metin2-Client`. Estuvo activa y con
autostart hasta el 2026-12-01. Antes de retirarla se comprobó que:

- `virbr1` estaba `DOWN`;
- no tenía puertos (`bridge link` no mostraba nada);
- ningún dominio la usaba: `m2-server` estaba en `red-lab` y `metin2-vm` en
  `default`.

XML original, guardado aquí como historia:

```xml
<network>
  <name>metin2lab</name>
  <uuid>f914b1fc-66a2-4402-a6e6-448af92bd78e</uuid>
  <bridge name='virbr1' stp='on' delay='0'/>
  <mac address='52:54:00:xx:xx:xx'/>
  <ip address='10.10.0.1' netmask='255.255.255.0'/>
</network>
```

No tiene `<forward>` ni `<dhcp>`: era una red aislada con puerta `10.10.0.1`.
La MAC del XML se muestra redactada (rango QEMU `52:54:00`). La VM vieja ya no
existe tras el formateo del 2026-11-23. Se conserva el XML como aprendizaje,
pero la red viva solo confundía.

Retirada ejecutada el 2026-12-01:

```bash
sudo virsh net-autostart --disable metin2lab
sudo virsh net-destroy metin2lab
sudo virsh net-undefine metin2lab
```

El XML queda arriba como historia. El netns `metin2lab` **no** se tocó: es
otra cosa. Si algún día hiciera falta, la red se puede recrear desde ese XML.

## Cómo verificar

| Qué | Comando | Esperado |
|---|---|---|
| Redes libvirt | `virsh net-list --all` | `default` y `red-lab` activas; `metin2lab` ya no aparece |
| Puentes | `ip -br link show type bridge` | `virbr0` y `virbr-lab` arriba; `virbr1` ya no existe |
| Puertos del puente | `sudo bridge link show` | `m2-server` en `virbr-lab` |
| Jaulas | `ip netns list` | `metin2lab` y `m2xephyr` durante la sesión; vacío tras reiniciar |
| Rutas del cliente | `sudo ip netns exec metin2lab ip route` | solo `10.10.10.10 dev veth-m2` |
| Direcciones | `sudo ip netns exec metin2lab ip -brief addr` | `lo` y `veth-m2 10.10.10.20/32` |
| Internet | `sudo ip netns exec metin2lab curl -m 5 https://1.1.1.1` | debe fallar |
| DNS | `sudo ip netns exec metin2lab getent hosts example.com` | debe fallar |
| Aislamiento completo | `bash tools/c01/35-check-isolation.sh` | `OK` en rutas, Internet y DNS |
| Usuario y bus | `bash tools/c01bis/35-check-usuario.sh` | `OK` en home, bus, audio y `m2xephyr` |

## Fallos típicos

- **`20` dice que no existe `virbr-lab`**: la red `red-lab` no está activa o
  `m2-server` está apagado. Arranca el servidor y repite.
- **`ip -br addr show virbr-lab` sale `DOWN`**: normal si `m2-server` está
  apagado. El puente existe, tiene `10.10.10.1/24` y no tiene puertos; al
  arrancar la VM pasa a `UP`.
- **`35-check-isolation` muestra la tabla de conexiones vacía**: no hay cliente
  corriendo, o estás en la pantalla de login. No es un fallo de aislamiento.
- **Aparecen `TIME-WAIT`**: normal. Son conexiones del login que ya cerraron.
- **`35-check-usuario` imprime `PELIGRO` en el bus**: si usas una versión
  anterior a `49a8552`, puede ser el falso positivo del envoltorio `sudo/ip`.
  El cliente real se identifica por `comm`, no por `pgrep -f`.
- **`ip netns list` sale vacío tras reiniciar**: normal. Las jaulas no
  sobreviven al reinicio; se recrean con `20` y `15`.
- **`metin2lab` sale en `ip netns list`**: es el netns del cliente actual. No
  lo confundas con la red libvirt histórica, que ya no existe.
- **`virsh net-list --all` sale vacío**: estás usando `virsh` sin `sudo`
  (`qemu:///session`). Prueba `sudo virsh -c qemu:///system net-list --all`.

## Cómo reconstruirlo desde cero

Después de una reinstalación (ver `07-restauracion.md`):

```bash
# 1. Redes libvirt (si no están definidas, ver 07-restauracion.md)
sudo virsh -c qemu:///system net-start red-lab
sudo virsh -c qemu:///system net-list --all

# 2. Servidor
sudo virsh -c qemu:///system start m2-server

# 3. Jaula del cliente (necesita virbr-lab, que crea red-lab)
bash tools/c01/20-netns-up.sh

# 4. Xephyr
bash tools/c01bis/15-xephyr.sh

# 5. Cliente
bash tools/c01bis/30-run-client.sh

# 6. Comprobaciones
bash tools/c01/35-check-isolation.sh
bash tools/c01bis/35-check-usuario.sh
```

## Historia

- **2026-11-05 → 2026-11-23**: el cliente era una VM Windows 10 en la red
  libvirt `metin2lab` (`virbr1`, `10.10.0.0/24`). Se retiró al migrar a Wine +
  Xephyr. La VM y su red ya no existen; el XML se conserva aquí.
- **2026-11-09 → hoy**: el cliente es Wine + DXVK en el netns `metin2lab`,
  conectado a `virbr-lab`, con una sola ruta al servidor.
- **2026-11-29**: auditoría post-migración. `virbr1` sin puertos, `red-lab`
  sirviendo a `m2-server`, jaulas funcionando y cliente conectado a
  `10.10.10.10:13002`.
- **2026-12-01**: retirada la red libvirt histórica `metin2lab`
  (`net-autostart --disable`, `net-destroy`, `net-undefine`). El XML se
  conserva en este documento; el netns `metin2lab` sigue siendo el cliente.

Conservar esta historia importa: explica por qué hay una red «metin2lab» que
ya no se usa y por qué el netns se llama igual. La documentación no borra el
camino anterior; lo deja visible para no repetir dudas.
