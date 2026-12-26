# Dragon 64 + i-MMU-nity, /DD on DriveWire disk 0, with boot_dw in the
# kernel track. The floppy provides only the DragonDOS stage-0 loader and
# kernel track; boot_dw fetches OS9Boot and SysGo's root /DD over DriveWire.
MEDIA = dragon
RECIPE = immunity_dwOs9b_bp
TRACKS ?= 80
PwrLnFrq ?= 50
DRIVEWIRE ?= becker
DRIVEWIRE_DD ?= 1
ifeq ($(DRIVEWIRE),bitbanger)
BOOTER = boot_dw
else
BOOTER = boot_dw_becker
endif
STARTUP = $(CURDIR)/../dragon/startup
include ../immunity.mak
