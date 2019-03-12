# Norns Build on Raspberry Pi

## get started

### download raspbian stretch lite 
https://www.raspberrypi.org/downloads/  
see http://downloads.raspberrypi.org/raspbian/images/ if you need a specific version

### write raspbian image to SD card 
[Etcher](https://www.balena.io/etcher) is a great tool for this (on MacOS).

### setup for ssh and wifi
Add `ssh` and `wpa-supplicant.conf` files to **boot** partition of SD card so you can run headless.   
Details here https://caffinc.github.io/2016/12/raspberry-pi-3-headless/

example `wpa-supplicant.conf`
```
country=US (your country)
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
    ssid="Name of your router"
    psk="Your key"
    key_mgmt=WPA-PSK
    priority=10
}
```
Tip: Hidden networks should add `scan_ssid=1` to the network section. You can also setup multiple networks.

Unmount the volume "Boot" and put the SD card in your pi.

### boot the pi and setup users
At the start it will be helpful to have the pi hooked up to an HDMI screen and a USB keyboard.
Get IP address (if you have HDMI/keyboard attached)

    ifconfig  

Or use [Lanscan](https://www.iwaxx.com/lanscan/) or Airport Utility to find your pi's IP address.

Connect via SSH

    ssh pi@192.168.1.XX (default password: raspberry)

### raspi-config to setup user pw, network, etc
(For Localization: `All locations` will take a long time, maybe skip this and just select your own region )

    sudo raspi-config

`Change password: sleep`  
`Network > Hostname (norns)`  
`Interfacing > SSH <YES>`  
`Interfacing > SPI <YES>`  
`Interfacing > I2C <YES>`  
`Advanced > Expand File System`  
`Localization > Change Locales > (en-US-UTF8, US-UTF8)`  

choose `<Finish>` and then reboot with  

    sudo reboot

Login via ssh again

    ssh pi@192.168.1.XX (password: sleep)

### Change default user name 

first change the root password to 'sleep' (or whatever you want) and modify sshd_config so you can ssh in as root

    sudo passwd root  

    sudo nano /etc/ssh/sshd_config 

Find the line starting with: `PermitRootLogin` Uncomment this line (if commented) and edit it so it reads : `PermitRootLogin yes`. Close and save the file. You may wish to come back to this later and set this back to `PermitRootLogin without-password`

Reboot or restart sshd service using: `/etc/init.d/ssh restart` and login again as `root`  

    ssh root@192.168.1.XX (password: sleep)

    usermod -l we -d /home/we -m pi  
    groupmod --new-name we pi  

exit, login as `we`  

    ssh we@192.168.1.XX (password: sleep)

    sudo passwd -l root  

disable need for passwd with sudo  
(sudoers filename will vary - use `tab` key to autocomplete or `ls /etc/sudoers.d/` first to check the filename)  

    sudo nano /etc/sudoers.d/010...  

change `pi` to `we`  

Save and exit

### ftp
At this point it might be good to try/test using an sFTP client to connect to the pi. 

FTP clients to checkout
* [Cyberduck](https://cyberduck.io) is free and cross platform. 
* [Transmit](https://panic.com/transmit/) for MacOS is awesome (but costs $).

## linux, kernel, etc.

### run updates
    sudo apt-get update  

###  get git and other build dependencies
    sudo apt-get -y install vim git bc i2c-tools  
    sudo apt-get -y install libncurses5-dev  

### download dt-blob.bin 
    wget https://monome.nyc3.digitaloceanspaces.com/dt-blob.bin  
    sudo cp dt-blob.bin /boot/  

### Download linux sources

	git clone --depth=1 https://github.com/monome/linux.git

### edit dts overlay files 

**Only if you are using a setup with different GPIO assignments for the buttons, encoders and display (like FATES and other DIY pcbs)**

edit GPIO assignments in .dts files for the buttons/encoders and SSD1322, before compiling the kernel
```
nano ~/linux/arch/arm/boot/dts/overlays/norns-buttons-encoders-overlay.dts
nano ~/linux/arch/arm/boot/dts/overlays/ssd1322-spi-overlay.dts
```

**FATES** - copy the files from *my github* (to be updated) and sftp to the pi ~/ directory
```
sudo mv norns-buttons-encoders-overlay.dts linux/arch/arm/boot/dts/overlays/norns-buttons-encoders-overlay.dts
sudo mv ssd1322-spi-overlay.dts linux/arch/arm/boot/dts/overlays/ssd1322-spi-overlay.dts
```


### prepare to compile 
```
cd linux
KERNEL=kernel7
make bcm2709_defconfig 
```

### OLED display - like SH1106?

[See Here](https://github.com/okyeron/norns-image/wiki/Add-OLED-drivers-to-makefile) if you need to setup an alternate OLED display (the SSD1322 driver is already in the sources)

### configure  

    make menuconfig

update the following in `menuconfig`
```  
Kernel Features —> Timer Frequenecy —> 1000hz
Kernel Features —> Preemption Model (Preemptible Kernel (Low-Latency Desktop))
CPU Power Management —> CPU Frequency scaling —> Default CPUFreq governor (performance)
```
### Make sure oled displays you want are enabled
```
Device Drivers  ---> Staging Drivers ---> Support for small TFT LCD display modules  --->
<M>   SSD1322 driver
```

save and exit from `menuconfig`

### compile linux sources  
**Note: The compile process will take a long time**  

```
make -j4 zImage modules dtbs  
sudo make modules_install  
sudo cp arch/arm/boot/dts/*.dtb /boot/  
sudo cp arch/arm/boot/dts/overlays/*.dtb* /boot/overlays/  
sudo cp arch/arm/boot/dts/overlays/README /boot/overlays/  
sudo cp arch/arm/boot/zImage /boot/$KERNEL.img  

sudo reboot
```

## setup norns image
```
git clone https://github.com/monome/norns-image.git   
cd norns-image  
```

**do not run setup.sh YET**

### norns setup config

    nano setup.sh  

comment out dhcp/interfaces copies so it does not hose your wifi when you install   
> `#sudo cp config/interfaces /etc/network/interfaces  `  

not sure if you need to comment these or leave alone
> `#sudo cp config/dhcpcd.conf /etc/dhcpcd.conf  `  
> `#sudo systemctl disable dhcpcd.service  `  

    nano config/norns-init.service   

comment out these lines for analog gain stage (put # in front, we dont want any i2cset)  
> `#ExecStart=-/usr/sbin/i2cset -y 1 0x28 0x00  `  
> `#ExecStart=-/usr/sbin/i2cset -y 1 0x28 0x40  `  

may also need to comment out Mixer line depending on your soundcard needs

    nano config/norns-jack.service  

change to your soundcard if needed. if you're using a usb soundcard, you may need to change buffer size (-p)   

    nano scripts/init-norns.sh  

comment out i2cset for analog gain stages again  
> `#sudo i2cset -y 1 0x28 0x00  `  
> `#sudo i2cset -y 1 0x28 0x40  `  
	
may need to comment out Mixer line depending on your DAC setup  
	
### now run setup.sh  

    ./setup.sh

Answer yes `<Y>` when prompted

### setup network interfaces

```
sudo nano /etc/network/interfaces
```

```
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet manual

auto wlan0
allow-hotplug wlan0
iface wlan0 inet dhcp
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
iface default inet dhcp

```


## install norns

### install dependencies

Accept all defaults, yes. Rt prio yes
```
sudo apt-get install libevdev-dev liblo-dev libudev-dev libcairo2-dev liblua5.3-dev libavahi-compat-libdnssd-dev libasound2-dev

curl https://keybase.io/artfwo/pgp_keys.asc | sudo apt-key add -  
echo "deb https://package.monome.org/ stretch main" | sudo tee /etc/apt/sources.list.d/norns.list
sudo apt update  
sudo apt install --no-install-recommends jackd2  
sudo apt install libmonome-dev libnanomsg-dev supercollider-language supercollider-server supercollider-supernova supercollider-dev
sudo apt install sc3-plugins ladspalist  
sudo apt install usbmount dnsmasq hostapd  

```
### clone norns source and build
```
cd ~  
mkdir /home/we/update
git clone https://github.com/monome/norns.git   
cd norns  
./waf configure  
./waf  
```

### run sclang one time and exit (ctrl + z)

    sclang

## install supercollider (sc)  
    pushd sc
    ./install.sh
    popd  

more details at: https://github.com/monome/norns/blob/master/readme-setup.md

* add `/usr/local/lib` to library search paths (if libmonome is installed from sources.) the recommended way to do this is by editing `/etc/ld.so.conf`. (use of the `LD_LIBRARY_PATH` variable is deprecated, since it willl override binary-specific settings.)


## install dust

    cd ~  
    git clone https://github.com/monome/dust  

## other setup

### Run wifi scripts to set them up the first time **
```
cd ~/norns  
./wifi.sh scan   
./wifi.sh on   
```

### config usbmount
for usb sync/etc via menu - change usbmount MountFlags in systemd-udevd.service   
```
sudo su 
nano /lib/systemd/system/systemd-udevd.service   
```
change `MountFlags=slave` to `MountFlags=shared`
then

    exit

### edit config.txt

    sudo nano /boot/config.txt

add `dtoverlay=ssd1322-spi` and `dtoverlay=norns-buttons-encoders`

Also be sure spi is turned on for the display

    dtparam=spi=on

### adjustments

Edit `norns-init.service` (To be certain the cpufreq will not be set to ondemand by raspi-config)

    sudo nano /etc/systemd/system/norns-init.service

```
[Unit]
Description=norns-init
After=raspi-config.service
```

## Maiden 

### install maiden  

Get/install the most [recent version](https://github.com/monome/maiden/releases)

download and untar
```
cd ~/
wget https://github.com/monome/maiden/releases/download/v0.10/maiden-v0.10.tgz
tar -xvf maiden-v0.10.tgz
sudo rm maiden-v0.10.tgz
```
execute/test with `./maiden.arm -debug -app app/build/ -data ~/norns/lua/`

exit with `cntr-C`

## get oled to load at startup  (SKIP if using dtoverlay)   

* add a file:
```
sudo nano /etc/modules-load.d/fbtft_device.conf
```
```
spi-bcm2835
fbtft_device
```
* add aother file: 
```
sudo nano /etc/modprobe.d/fbtft_device.conf
```
add whichever of the following you need
```
options fbtft_device custom name=fb_sh1106 debug=1 speed=2000000 gpios=reset:15,dc:14
options fbtft_device custom name=fb_ssd1322 width=128 height=64 speed=16000000 gpios=reset:15,dc:14
```


## (optional) install SAMBA
See  https://oshlab.com/setting-samba-raspberry-pi/

```
    sudo apt-get install samba samba-common-bin  
    sudo nano /etc/samba/smb.conf  
```

```
>  `wins support = yes`  

>  `[norns]`  
>  `path=/home/we`  
>  `browseable=Yes`  
>  `writeable=Yes`  
>  `only guest=no`  
>  `create mask=0777`  
>  `directory mask=0777`  
```

then  
```
    sudo smbpasswd -a pi  
    sudo update-rc.d smbd enable  
    sudo update-rc.d nmbd enable  
    sudo service smbd restart  
```

# Troubleshooting

### WiFi problem? (norns-init.service wont launch)  

run wifi scripts to set them up the first time  

    cd ~/norns  
    ./wifi.sh scan   
    ./wifi.sh on   

reboot