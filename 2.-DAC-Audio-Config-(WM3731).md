### install audio libs
```
    sudo apt-get install -y i2c-tools   
    sudo apt-get install libi2c-dev   
    sudo apt-get install libasound-dev  
    sudo apt-get install alsa-utils  
```
### edit /boot/config.txt 

    sudo nano /boot/config.txt 

add the following to config.txt 
```
    dtparam=audio=off 
    dtparam=i2c_arm=on
    dtparam=spi=on
    dtparam=i2s=on
    dtoverlay=i2s-mmap
    dtoverlay=rpi-proto
```

### edit alsa.conf  

    sudo nano /usr/share/alsa/alsa.conf   

comment out  
```
	#pcm.front cards.pcm.front
	#pcm.rear cards.pcm.rear
	#pcm.center_lfe cards.pcm.center_lfe
	#pcm.side cards.pcm.side
	#pcm.surround21 cards.pcm.surround21
	#pcm.surround40 cards.pcm.surround40
	#pcm.surround41 cards.pcm.surround41
	#pcm.surround50 cards.pcm.surround50
	#pcm.surround51 cards.pcm.surround51
	#pcm.surround71 cards.pcm.surround71
	#pcm.iec958 cards.pcm.iec958
	#pcm.hdmi cards.pcm.hdmi
	#pcm.modem cards.pcm.modem
	#pcm.phoneline cards.pcm.phoneline
```

### restart alsa
    sudo /etc/init.d/alsa-utils restart  

### check your device name  

    aplay -l   

### edit asound.conf  

    sudo nano /etc/asound.conf  

add
```
     pcm.!default  {  
       type hw card 0  
     }  

    ctl.!default {  
      type hw card 0  
    }  
```

### set mixer values
```
    amixer controls

    amixer cset numid=13 on #Output Mixer HiFi  
    amixer cset numid=4 on #line in  
    sudo alsactl store  

    amixer cset numid=3 0%  

    aplay -l   
```

### blacklist onboard audio
edit  raspi-blacklist.conf 

    sudo nano /etc/modprobe.d/raspi-blacklist.conf  

Add
```
blacklist snd_bcm2835
```

### check mixer settings

    alsamixer

if you change settings then use 'sudo alsactl store' to save them

### test audio

    speaker-test -t sine -f 440 -c 2 -D sysdefault:sndrpiproto

### restart alsa

    alsactl init

### you can reboot your soundcard directly with

    sudo /etc/init.d/alsa-utils restart
