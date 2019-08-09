[Not (yet) officially supported](https://ubuntu.com/download/iot/intel-nuc); but these steps worked.

It's likely that (apart from needing a different BIOS update file) the steps would be the same for other NUC models.

- Install [NUC8i7BEH BIOS update](https://downloadcenter.intel.com/download/28951/BIOS-Update-BECFL357-86A-?product=126140)
- `F2` on NUC start-up to configure BIOS to enable USB boot (enable UEFI, legacy, and USB boot; disable secure boot)
- Create bootable USB Ubuntu stick (search https://tutorials.ubuntu.com for "bootable")
  + it seems easiest to use the latest Ubuntu desktop LTS version (not server, core, or other distributions of Linux). Yes, ~3GB of bloat.
- Insert USB stick into NUC and press `F10` on start-up to select stick
- Install Ubuntu (non-default options listed below)
  + UK keyboard layout
  + Minimal install (without extra apps) but with proprietary/non-free drivers
  + Custom partitions
    * 500MB: EFI System
    * 32GB: swap
    * the rest: ext4, mounted on `/`
  + Location London
- Install [Docker CE](https://docs.docker.com/install/)
- `sudo apt-get install docker-compose`
  + or use https://github.com/docker/compose/releases
- Download and `cd` into the `conjuring` repository
- customise if you want, then `docker-compose up --build -d`