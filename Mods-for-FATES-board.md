## MODS FOR FATES/ WM8731 codec pcb

Edit `norns/matron/src/hardware/screen.c`
at line 138 - change `fb0` to `fb1`

```
void screen_init(void) {
surfacefb = cairo_linuxfb_surface_create("/dev/fb0");
if(surfacefb == NULL) { return; }
crfb = cairo_create(surfacefb);
```

edit `norns/lua/menu.lua`  
remove/comment lines 553,554   
USE LUA COMMENTS OR THINGS WILL BREAK  

```
     --if menu.alt == false then screen.text_right(norns.battery_percent)
     --else screen.text_right(norns.battery_current.."mA") end
```