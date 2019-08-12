# NUC-specific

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

# Install Conjuring

Should work on any Linux platform. Untested on Mac and Win.

1. Install [Docker CE](https://docs.docker.com/install/)
2. `sudo apt-get install docker-compose net-tools`
3. Download and `cd` into the `conjuring` repository
4. customise if you want, then `docker-compose up --build -d`

## Optional

### WiFi Hotspot
- [Create a WiFi hotspot](https://askubuntu.com/questions/318973/how-do-i-create-a-wifi-hotspot-sharing-wireless-internet-connection-single-adap)
  + `Settings` > `Wi-Fi` > `(settings icon)` > `Turn On Wi-Fi Hotspot...`
  + Rename to `Hotspot` and edit password: run (from terminal) `nm-connection-editor`
  + Give network details to people to connect to
  + Find the NUC's IP address using `ifconfig | grep -A2 ^w` (could also `| sed -nr 's/.*inet (\S+).*/\1/p'`)
  + Once connected, tell people to type the above address followed by `:8989` into their browsers (e.g. `10.42.0.1:8989`)

The NUC itself and all clients need to be on the same network. This means that the NUC doesn't have to act as a WiFi hotspot if there's a pre-existing WiFi network which everyone can connect to.

### Enable auto-start on boot
- Run `crontab -e` and add `@reboot cd /path/to/conjuring && ./autoboot.sh`
- Run `sudo visudo` and add the line `%sudo ALL=(ALL) NOPASSWD:ALL`
- `sudo apt-get install git openssh-server make`
- `Settings` > `Details` > `Users` > `Automatic Login`
