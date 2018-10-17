## [bbswitch-status.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/bbswitch-status.sh)

Have you ever needed to know if your hybrid (Optimus) laptop is currently running Intel or Nvidia graphics? In GNOME [there was an extension for that](https://extensions.gnome.org/extension/1100/bumblebee-status). Out of boredom I took a look at its code, which resulted in this short script. It simply reads the `/proc/acpi/bbswitch` file and accordingly displays (or not) the Nvidia icon. Of course you need Bumblebee installed.

![bbswitch-status](http://nwg.pl/wiki-tint2-executors/bumblebee-status.png)

## Command:

`~/tint2-executors/bbswitch-status.sh`

## Sample executor:

```
#-------------------------------------
# Executor 4
execp = new
execp_command = ~/tint2-executors/bbswitch-status.sh
execp_interval = 0
execp_has_icon = 1
execp_cache_icon = 0
execp_continuous = 0
execp_markup = 1
execp_lclick_command = 
execp_rclick_command = 
execp_mclick_command = 
execp_uwheel_command = 
execp_dwheel_command = 
execp_font_color = #000000 100
execp_padding = 0 0
execp_background_id = -1
execp_centered = 0
execp_icon_w = 0
execp_icon_h = 0
```