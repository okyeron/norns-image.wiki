# Do you want to add drivers for these displays?

do this before you run `make menuconfig`

### SSD1332

Check to see if this is already enabled

     sudo nano ~/linux/drivers/staging/fbtft/Makefile

```	
	# this one is already in the monome/linux distrib
	
	# add SSD1332 driver file to /linux/drivers/staging/fbtft/
	# edit sftp:/norns.local/home/we/linux/drivers/staging/fbtft/Makefile
	# add
	obj-$(CONFIG_FB_TFT_SSD1322)      += fb_ssd1322.o

	# edit /linux/drivers/staging/fbtft/Kconfig
	# add
	config FB_TFT_SSD1322
			tristate "FB driver for the SSD1322 OLED Controller"
			depends on FB_TFT
			help
			  Framebuffer support for SSD1322
```

### SH1106
```	
	# this one is missing 
	# add SH1106 driver file to /linux/drivers/staging/fbtft/ via ftp, or whatever
	# edit sftp:/norns.local/home/we/linux/drivers/staging/fbtft/Makefile
	# add
	obj-$(CONFIG_FB_TFT_SH1106)      += fb_sh1106.o

	# edit /linux/drivers/staging/fbtft/Kconfig
	# add
	config FB_TFT_SH1106
			tristate "FB driver for the SH1106 OLED Controller"
			depends on FB_TFT
			help
			  Framebuffer support for SH1106
```