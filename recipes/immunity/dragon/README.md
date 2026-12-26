# Dragon 64 DriveWire variants

These recipes build 80-track, double-sided Dragon 64 + i-MMU-nity images for
DriveWire development. `bp` means the Becker port; `bb` means the
parallel-port bitbanger pins.

| Image / recipe | Boot transport | OS9Boot source | Root `/DD` | Local floppy |
|---|---|---|---|---|
| `dragon` `std`: `l2_immunity_dragon_std.dsk` | none | local floppy | local `DD` | `/DD` |
| `dragon` `bp`: `l2_immunity_dragon_bp.dsk` | Becker | local floppy (`boot_d64`) | local `DD` | `/DD`; DriveWire is `/X0` |
| `dragon` `bb`: `l2_immunity_dragon_bb.dsk` | bitbanger | local floppy (`boot_d64`) | local `DD` | `/DD`; DriveWire is `/X0` |
| `ddx0` `bp`: `l2_immunity_ddx0.dsk` | Becker | local floppy (`boot_d64`) | DriveWire disk 0 | `/D0`–`/D2` |
| `ddx0` `bb`: `l2_immunity_ddx0_bb.dsk` | bitbanger | local floppy (`boot_d64`) | DriveWire disk 0 | `/D0`–`/D2` |
| `dwOs9b` `bp`: `l2_immunity_dwOs9b_bp.dsk` | Becker | DriveWire disk 0 | DriveWire disk 0 | `/D0`–`/D2` |
| `dwOs9b` `bb`: `l2_immunity_dwOs9b_bb.dsk` | bitbanger | DriveWire disk 0 | DriveWire disk 0 | `/D0`–`/D2` |

## What the stages do

- **`dragon`** is the original floppy-root DriveWire setup: boot from the
  DragonDOS floppy, then use `/X0` as a second disk over DriveWire.
- **`ddx0`** moves the root `/DD` descriptor onto DriveWire disk 0. OS9Boot is
  still loaded from the local floppy, so this is useful for testing a live
  DriveWire root while keeping the boot path independent of the server's
  OS9Boot.
- **`dwOs9b`** replaces the kernel-track `boot_d64` boot module with
  `boot_dw_becker` or `boot_dw`. The boot module fetches LSN0 and OS9Boot from
  DriveWire disk 0, and `/DD` is that same DriveWire filesystem. The local
  floppy (or SDC bootstrap) supplies only the DragonDOS stage-0 loader and
  kernel track.

`dwOs9b` is the best variant for DriveWire-driven development: OS9Boot, user
programs and files can all be updated on the DriveWire disk image without
rebuilding the local boot media. On real hardware with the bitbanger, the
local floppy/SDC startup can remain a minimal kernel-track bootstrap while the
system lives on DriveWire.

## Build

From the NitrOS-9 root:

```sh
# Original floppy-root DriveWire variants
make -C recipes/immunity/dragon TRACKS=80 DRIVEWIRE=0 \
  RECIPE=immunity_dragon_std
make -C recipes/immunity/dragon TRACKS=80 DRIVEWIRE=becker \
  RECIPE=immunity_dragon_bp
make -C recipes/immunity/dragon TRACKS=80 DRIVEWIRE=bitbanger \
  RECIPE=immunity_dragon_bb

# /DD root on DriveWire disk 0, OS9Boot from floppy
make -C recipes/immunity/ddx0
make -C recipes/immunity/ddx0 DRIVEWIRE=bitbanger \
  RECIPE=immunity_ddx0_bb

# Boot module and OS9Boot plus /DD all from DriveWire disk 0
make -C recipes/immunity/dwOs9b
make -C recipes/immunity/dwOs9b DRIVEWIRE=bitbanger \
  RECIPE=immunity_dwOs9b_bb
```

## Running with MiniDW

Start MiniDW before booting `ddx0` or `dwOs9b`, because DriveWire is needed for
`/DD` (and for OS9Boot in `dwOs9b`):

```sh
cp l2_immunity_dwOs9b_bp.dsk /tmp/drivewire0.dsk
python3 ../MiniDW/dw-mini-server.py --disk 0=/tmp/drivewire0.dsk -v
```

For XRoar, boot the Becker image with the DragonDOS cartridge's Becker port
enabled:

```sh
xroar -machine dragon64 -machine-opt immunity -cart dragondos \
  -cart-becker -becker-ip 127.0.0.1 -becker-port 65504 \
  -load-fd0 /tmp/drivewire0.dsk
```

The `bp` images test directly over XRoar TCP. The `bb` images use the Dragon
PIA1 parallel-port bitbanger pins with an external inverting adaptor and need
a real serial/TCP bridge; XRoar has no serial backend for that path.
