FATES - Norns on Raspberry Pi - How to do update?

Unpack norns update tarball and make changes to sources

### NORNS-IMAGE

`nano setup.sh `
```
	# comment out dhcp/interfaces copies so it does not hose your wifi when you install
    sudo cp config/interfaces /etc/network/interfaces

	# do I need to do these?
	#sudo systemctl disable dhcpcd.service
	#sudo cp config/dhcpcd.conf /etc/dhcpcd.conf
```

`nano config/norns-init.service `
```
	# comment out these lines for analog gain stage (put # in front, we dont want any i2cset)
	#ExecStart=-/usr/sbin/i2cset -y 1 0x28 0x00
	#ExecStart=-/usr/sbin/i2cset -y 1 0x28 0x40
	# may need to comment out Mixer line
```
`nano config/norns-jack.service` 
```
	# change to your soundcard, if your using a usb soundcard, you'll probably need to change buffer size (-p) 
```	

`nano scripts/init-norns.sh` 
```
	# comment out i2cset for analog gain stages again
	#sudo i2cset -y 1 0x28 0x00
	#sudo i2cset -y 1 0x28 0x40	
	# may need to comment out Mixer line depending on your DAC setup
```


### NORNS

`sudo nano ~/norns/lua/menu.lua`  

```
 # remove/comment lines 553,554 
 # USE LUA COMMENTS OR THINGS WILL BREAK
 --if menu.alt == false then screen.text_right(norns.battery_percent)
 --else screen.text_right(norns.battery_current.."mA") end
```


`sudo nano ~/norns/matron/src/hardware/screen.c`

edit at line 138 - change fb0 to fb1
```
void screen_init(void) {
surfacefb = cairo_linuxfb_surface_create("/dev/fb0");
if(surfacefb == NULL) { return; }
crfb = cairo_create(surfacefb);
```

## DIY grid change
```
// Change .node_pattern for  monome devices in matron/src/device/device_monitor.c, then rebuild norns

        .node_pattern = "/dev/ttyACM*"
// or
        .node_pattern = "/dev/tty*"
```


## update cmdline.txt ??
note - `dwc_otg.speed=1` sets USB to version 1.1 - not needed in latest updates

my version
```
dwc_otg.lpm_enable=0 dwc_otg.speed=1 console=serial0,115200 console=tty1 root=PARTUUID=0dfdf7fb-02 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait fbcon=map:00
```

version in update
```
root=/dev/mmcblk0p2 rootfstype=ext4 rootwait console=ttyAMA0,115200 consoleblank=0 fbcon=map:1 fsck.repair=yes quiet dwc_otg.speed=1
```

### perhaps just comment out cmdline.txt update from update.sh

    #sudo cp kernel/cmdline.txt /boot/

### sFTP updated files to device

sftp to `~/update`

```
cd 180828  // or the appropriate update folder name
sudo ./update.sh
```

### WILL NEED TO RECOMPILE NORNS
```
cd ~/norns
./waf configure
./waf
```
