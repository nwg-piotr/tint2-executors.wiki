## [volume-icon.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/volume-icon.sh)

This script displays an appropriate volume icon, according to the current volume level. Assign scroll up/down command to increase/decrease level. Use `-l` argument to display level as text next to the icon.

![volume icon](http://nwg.pl/wiki-tint2-executors/icon-volume.png)

## Dependencies:

`alsa-utils`

## Command:

```
~/tint2-executors/volume-icon.sh [-l]
```

`-l` argument turns on textual level display.

## Sample executor:

```
#-------------------------------------
# Executor 3
execp = new
execp_command = ~/tint2-executors/volume-icon.sh
execp_interval = 1
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
execp_tooltip = ↓ | mute | ↑
execp_lclick_command = amixer set Master 5%- -q && ~/tint2-executors/notify-vol.sh
execp_rclick_command = amixer set Master 5%+ unmute -q && ~/tint2-executors/notify-vol.sh
execp_mclick_command = amixer set Master toggle -q
execp_uwheel_command = 
execp_dwheel_command = 
execp_font_color = #eeeeee 100
execp_padding = 0 0
execp_background_id = 0
execp_centered = 0
execp_icon_w = 26
execp_icon_h = 26
```