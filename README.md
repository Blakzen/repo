# Repositorio de paquetes de Blakzen OS

Lo que se sirve en `https://dl.blakzen.com`: el repositorio `[blakzen]` de pacman, con los paquetes propios de Blakzen OS firmados.

```
repo/x86_64/blakzen.db           base del repositorio (y su .sig)
repo/x86_64/*.pkg.tar.zst        paquetes (y sus .sig)
blakzen.asc                      clave pública de firma
```

Clave: `Blakzen OS <signing@blakzen.com>`, huella `A88A29C3F72B3BAABC7FE62602567C3FCEA3D2AD`.

## Usarlo

Los sistemas instalados lo tienen ya: el paquete `blakzen-keyring` trae la clave y el servidor, y `bzn-repositorio` añade `[blakzen]` a `/etc/pacman.conf` con `SigLevel = Required`.

## Publicar

No se edita a mano. Desde el [repositorio del sistema](https://github.com/Blakzen/blakzen):

```bash
./build.sh                 # paquetes e ISO
tools/publicar.sh          # firma todo en publicar/
```

Luego se copia `publicar/repo/` y `publicar/blakzen.asc` aquí (sin enlaces simbólicos: `cp -L`) y se hace commit. El servidor lo publica tal cual: `Staticfile` hace que Railpack lo sirva como sitio estático desde la raíz, e `index.html` es la portada de dl.blakzen.com. La ISO no va aquí: va en las [releases](https://github.com/Blakzen/blakzen/releases).

## Licencia

Cada paquete lleva la suya; los propios de Blakzen son GPL-3.0.

## Arch en la fecha probada

`Caddyfile` redirige `https://dl.blakzen.com/arch/…` a la copia de Arch Linux de la fecha que Blakzen ha probado (`archive.archlinux.org/repos/AAAA/MM/DD/…`), y `/arch/fecha` dice cuál es. De ahí sacan los sistemas instalados el índice de core, extra y multilib; los paquetes, primero de los espejos normales. La fecha solo se cambia con `tools/aprobar-arch.sh` del repositorio del sistema.
