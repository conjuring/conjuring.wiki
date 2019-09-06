# NUC-specific

[The NUC8 series are not (yet) officially supported](https://ubuntu.com/download/iot/intel-nuc); but these steps worked (specs: Quad Core i7-8559U 2.7~4.5GHz, 32GB 2400MHz RAM, 500GB Samsung 970 EVO Plus M.2).

It's likely that (apart from needing a different BIOS update file) that these steps would be the same for other NUC models.

- Install the [NUC8i7BEH BIOS update](https://downloadcenter.intel.com/download/28951/BIOS-Update-BECFL357-86A-?product=126140)
- Press `F2` during boot to configure the BIOS to enable USB booting
    + Enable UEFI, legacy, and USB boot; disable secure boot
- Use a different computer to create a bootable USB Ubuntu drive
    + Search https://tutorials.ubuntu.com for "bootable"
    + It seems easiest to use the latest Ubuntu desktop LTS version (not server, core, or other distributions of Linux)... yes, ~3GB of bloat
- Insert the USB drive into the NUC and press `F10` on boot to select the drive
- Install Ubuntu (non-default options listed below)
    + UK keyboard layout
    + Minimal install (without extra apps) but with proprietary/non-free drivers
    + Custom partitions
        * 500MB: EFI System
        * 32GB: swap (good idea to pick a size equal to the amount of RAM or 32GB; whichever is smaller)
        * the rest: ext4, mounted on `/`
    + Location London

# Install Conjuring

Should work on any Linux platform. Untested on Mac and Win.

1. Install [Docker CE](https://docs.docker.com/install/)
2. Run (in a terminal) `sudo apt-get install docker-compose net-tools`
3. Download and `cd` into the `conjuring` repository
4. Customise if you want, then `docker-compose up --build -d`

## Optional

### WiFi Hotspot
- [Create a WiFi hotspot](https://askubuntu.com/questions/318973/how-do-i-create-a-wifi-hotspot-sharing-wireless-internet-connection-single-adap)
    + `Settings` > `Wi-Fi` > `(settings icon)` > `Turn On Wi-Fi Hotspot...`
    + Rename to `Hotspot` and edit the password
        * Run (in a terminal) `nm-connection-editor`
    + Give network details to people to connect to
    + Find the NUC's IP address using `ifconfig | grep -A2 ^w` (could also `| sed -nr 's/.*inet (\S+).*/\1/p'`)
    + Once connected, tell people to type the above address followed by `:8989` into their browsers (e.g. `10.42.0.1:8989`)

The NUC itself and all clients need to be on the same network. This means that the NUC doesn't have to act as a Wi-Fi hotspot if there's a pre-existing Wi-Fi network which everyone can connect to.

### Enable auto-start on boot
- Run `crontab -e` and add `@reboot cd /path/to/conjuring && ./autoboot.sh`
- Run `sudo visudo` and add the line `%sudo ALL=(ALL) NOPASSWD:ALL`
- `sudo apt-get install git openssh-server make`
- `Settings` > `Details` > `Users` > `Automatic Login`

Note that the `autoboot.sh` script will bring up `Hotspot` if available. To use a different (e.g. external) network name, modify the relevant line (`nmcli connection up Hotspot`) in `autoboot.sh`.

# Example Steps

Obtaining the Conjuring repo for a given presentation/workshop (in this case ECTQG 2019):

```bash
git clone https://github.com/darribas/conjuring.git conjuring.dani
cd conjuring.dani/
git checkout ectqg19
```

Obtaining the actual notebooks for this presentation/workshop:

```bash
cd custom/home_default/
git init .
git remote add -t \* -f origin https://github.com/rsbivand/ectqg19-workshop.git
git checkout master 

docker-compose up -d --build
```

#### Rebuilding to Capture Changes

1. Delete all user dirs in custom/home
   `sudo rm -rf ./custom/home/*`
2. Repull from git into custom/home_default
   `cd ./custom/home_default/ && git pull`
3. When doing a refresh, we need to destroy the *final* container and image that were built in the previous run. So `conjuring.core` and `conjuring.base`normally don't need to be rebuilt (if you need do this then you'll need to run the commands below without `.latest`):
   1. To kill the container:
      `docker ps -aqf "name=conjuring" --format="{{.Image}} {{.Names}} {{.ID}}" | grep "conjuring.latest" | cut -d' ' -f3 | xargs docker rm -f`
   2. To destroy the image:
      `docker images --format="{{.Repository}} {{.Tag}} {{.ID}}" | grep "conjuring.latest" | cut -d' ' -f3 | xargs docker rmi`

The more brutal way of doing this is:

1. Remove all running containers: `docker rm -f $(docker ps -aq)`

2. Remove all existing images: 
   
   ```bash
   docker image ls
   docker image rm -f <image id>
   ```
   
3. `sudo rm -rf ./custom/home/*`