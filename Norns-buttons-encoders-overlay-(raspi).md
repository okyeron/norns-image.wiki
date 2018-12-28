# Norns Button/encoder overlay

If you've setup buttons and encoders on different GPIO pins, you'll need to edit a copy of `norns-buttons-encoders-overlay.dts` and assign the correct pins.  

get the .dts file from   
https://github.com/monome/linux/blob/norns-20171029-1/arch/arm/boot/dts/overlays/norns-buttons-encoders-overlay.dts

make your changes to the gpios  

### compiling .dts file

`norns-buttons-encoders-overlay.dts` needs to be compiled to `norns-buttons-encoders.dtbo`  
Then the `.dtbo` should be copied to `/boot/overlays/`

    dtc -@ -I dts -O dtb -o norns-buttons-encoders.dtbo norns-buttons-encoders-overlay.dts

    sudo dtc -W no-unit_address_vs_reg -@ -I dts -O dtb -o norns-buttons-encoders.dtbo norns-buttons-encoders-overlay.dts

    sudo cp norns-buttons-encoders.dtbo /boot/overlays/norns-buttons-encoders.dtbo