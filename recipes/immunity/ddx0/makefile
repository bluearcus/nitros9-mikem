# Dragon 64 + i-MMU-nity, Level 2, root /DD on DriveWire disk 0.
# The DragonDOS floppy supplies the kernel track and OS9Boot; then SysGo's
# /DD root uses rbdw against DriveWire disk 0.  The local floppy remains /D0.
MEDIA = dragon
RECIPE = immunity_ddx0
TRACKS ?= 80
PwrLnFrq ?= 50
DRIVEWIRE ?= becker
DRIVEWIRE_DD ?= 1
STARTUP = $(CURDIR)/../dragon/startup
include ../immunity.mak
