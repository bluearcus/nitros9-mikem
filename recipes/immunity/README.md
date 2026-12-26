# CoCo 2 + i-MMU-nity Build Recipes

NitrOS-9 Level 2 for a Color Computer 1/2 fitted with an i-MMU-nity MMU board.
The console is the 32x16 VDG screen (`covdg.io`). There is no GIME, so the CoCo 3
window system (CoWin, GrfDrv) is not available.

## Build Directories

- [`floppy/`](floppy/) builds `l2_immunity_floppy.dsk` (`TRACKS=40` default, or 80)
- [`sdc/`](sdc/) builds `l2_immunity_sdc.dsk` for the CoCo SDC (the floppy
  driver is included as well)

```sh
export NITROS9DIR=/path/to/nitros9
make -C recipes/immunity/floppy
make -C recipes/immunity/sdc
```

Boot from Disk BASIC with `DOS`.

## Dragon 64

See [dragon/README.md](dragon/README.md) for a summary of the Dragon 64
floppy, bitbanger and Becker DriveWire image variants.

`dragon/` builds the Level 2 Dragon 64 + i-MMU-nity image, booting from a
DragonDOS floppy. `TRACKS=40` is the default; `TRACKS=80` builds an 80-track
double-sided disk, formatted with two-sector clusters so the 180-byte
allocation bitmap fits in LSN 1 and leaves the DragonDOS boot area intact.

`DRIVEWIRE` is `becker` by default for this recipe:

```sh
make -C recipes/immunity/dragon TRACKS=80
```

That adds the Becker-port DriveWire interface: `rbdw.dr` and the
`dwio_becker.sb` subroutine module (built for the DragonDOS cartridge's
`$FF49` Becker port, overridable with `BECKBASE`), the `/X0` and `/X1`
DriveWire RBF descriptors (`x0.dd`, `x1.dd`; the local floppy stays `/DD`),
the `scdwv.dr` virtual serial driver with `/N` and `/N1` descriptors, and
the `dw`, `inetd`, `telnet` and `httpd` commands.

`DRIVEWIRE=bitbanger` substitutes the stock `dwio.sb` PIA1 bitbanger module
for `dwio_becker.sb`; everything else in the DriveWire stack is unchanged.
On a Dragon this uses the parallel-port pins with an external inverting
adaptor, as on a CoCo. Use `DRIVEWIRE=0` to build a floppy-only image.

```sh
# Becker-port DriveWire (same transport as the default DRIVEWIRE=becker)
make -C recipes/immunity/dragon TRACKS=80 \
  RECIPE=immunity_dragon_bp

# PIA1 parallel-port bitbanger DriveWire
make -C recipes/immunity/dragon TRACKS=80 DRIVEWIRE=bitbanger \
  RECIPE=immunity_dragon_bb

# Standard floppy-only image (no DriveWire)
make -C recipes/immunity/dragon TRACKS=80 DRIVEWIRE=0 \
  RECIPE=immunity_dragon_std
```

In XRoar the DragonDOS cartridge's Becker port is enabled with `-cart-becker`
(and `-becker-ip`/`-becker-port`, defaulting to `127.0.0.1:65504`).

`ddx0/` builds the live DriveWire system-disk variant,
`l2_immunity_ddx0.dsk`: the root `/DD` descriptor is a renamed DriveWire
descriptor on disk 0 (`dwdesc.asm -DDD=1 -DDNum=0`), while the local
DragonDOS floppy stays available as `/D0`. The floppy still supplies the
kernel track and OS9Boot at boot; SysGo and the rest of the root filesystem
then come from DriveWire disk 0. Start MiniDW with the same image served as
disk 0, and boot XRoar with `-cart-becker`.

```sh
make -C recipes/immunity/ddx0
python3 ../MiniDW/dw-mini-server.py --disk 0=l2_immunity_ddx0.dsk -v
```

Add `DRIVEWIRE=bitbanger RECIPE=immunity_ddx0_bb` to build the bitbanger
variant `l2_immunity_ddx0_bb.dsk`.

`dwOs9b/` uses `boot_dw_becker` or `boot_dw` as the kernel-track boot
module instead of `boot_d64`, so OS9Boot itself is fetched over DriveWire.
The floppy supplies only the DragonDOS stage-0 loader and kernel track.

```sh
# Becker-port variant (default recipe output)
make -C recipes/immunity/dwOs9b

# Bitbanger variant
make -C recipes/immunity/dwOs9b DRIVEWIRE=bitbanger \
  RECIPE=immunity_dwOs9b_bb
```

Start MiniDW with the image served as disk 0 before typing `BOOT` in XRoar;
the image files are `l2_immunity_dwOs9b_bp.dsk` and
`l2_immunity_dwOs9b_bb.dsk`.

## Options

Put options on the make command line or in a `recipe.mak`:

- `VDG_T1=1` selects a 6847T1 VDG with true lower case (some CoCo 2B models).
  The default suits the plain MC6847 in most CoCo 1/2s: lower case is shown as
  inverse capitals. Software can't tell the two VDGs apart.
- `UPPERCASE=1` makes CoVDG show lower case letters as normal capitals, and
  `` { } | ~ ` `` as plain `[ ] ! - '` instead of inverse characters. This is
  display only; typed input is unchanged.
- `VDG_WINDOWS=n` (0-7, default 7) adds `/V1` to `/Vn`, extra 32x16 screens.
  CLEAR and SHIFT-CLEAR switch between the screens that have a path open.
  Start a shell on one with `shell i=/v1&`.
- `HIRES=42` or `HIRES=51` makes the console 42x24 (Co42) or 51x24 (CoHR)
  text drawn on PMODE 4 graphics screens, instead of CoVDG's 32x16. Both
  modules come from `level2/immunity/modules/cohr.asm` and keep the module
  name `CoVDG`, so `mdir` lists them as CoVDG. Each screen takes one
  of the 5 VDG pool blocks, so `VDG_WINDOWS` is 0-4 (default 4). The text is
  green on black (`HIRES_BUFF=1`: buff on black; `HIRES_INVERSE=1`: black
  text on green or buff), with true lower case,
  `$1F $20`/`$21` (reverse on and off) and `$1F $22`/`$23` (underline on and
  off). There are no VDG graphics display codes ($0F-$1D), and both are
  slower than CoVDG.
  - On an NTSC TV or composite monitor, thin vertical strokes come out in
    artifact colours. Use 42 columns there: every character gets the same
    colours. 51 columns is for a monochrome monitor, a PAL machine or a
    CoCoDV, where it is sharp.
  - `HIRES_CODV=1` is for a machine with a CoCoDV: the first screen sets it
    to monochrome (no artifact colours) and green on dark green.
- `PwrLnFrq=50` gives a 50Hz (PAL) clock.
- `AFLAGS_EXTRA`, `BOOTMODS_EXTRA` and `CMDS_EXTRA` work as in the CoCo 3
  recipes. `RECIPE=name` changes the image name.

Run `make clean` when you change an option: make doesn't rebuild modules when
only a flag changes. The same applies after editing a file that a module
includes with `use`, such as the kernel's `f*.asm` files. `make clean` also
deletes the `.dsk` images in the recipe directory.

## Emulation

XRoar's `-machine-opt immunity` emulates the i-MMU-nity MMU. In `floppy/`,
`make run` boots the image with the XRoar given by `XROAR`, which defaults to
`$(NITROS9DIR)/../xroar/run-memjr.sh`. Add `-vdg-type 6847` to XRoar for a plain
MC6847 (its CoCo 2B machine has a 6847T1).

XRoar has no CoCo SDC emulation, so test the `sdc` image on real hardware. On
floppy, allow a minute or so after boot for the startup commands to load.

## Status

Boots and runs on a real CoCo 2 with a 1MB i-MMU-nity, from the CoCo SDC:

- Shell, the clock (PIA VSYNC interrupt), and memory sizing (512K/1M/2M)
- The VDG text console `/term`, plus up to seven extra screens `/V1`-`/V7`
- VDG graphics (PMODE screens from the motherboard RAM pool)
- `reboot` returns to Disk BASIC, and so does the RESET button (it turns the
  MMU off); type `DOS` to boot again

Besides the CoCo 3 standard commands, `CMDS` has `mmap`, `pmap` and `reboot`.

Known limitations:

- There is no runtime switch between the plain MC6847 and 6847T1 character
  sets; choose one at build time with `VDG_T1`.
- On floppy, the clock loses ticks while the drive is busy. This comes from the
  stock rb1773 driver.

See `level2/immunity/modules/README.md` for the hardware differences from the
CoCo 3 and the memory layout this port uses.
