## [volume-icon.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/volume-icon.sh)

This script displays an appropriate volume icon, according to the current volume level. Assigning left | middle | right click command to decrease | mute | increase the volume level.

![volume icon](http://nwg.pl/wiki-tint2-executors/volume-icon.png)

## Dependencies:

`alsa-utils`; for notifications (helper `notify-vol.sh` script called by the executor): `libnotify`, `xfce4-notifyd` or another notification server.

## Command:

`~/tint2-executors/volume-icon.sh`

## Sample executor:

```
#-------------------------------------
# Executor 3
execp = new
execp_command = ~/PycharmProjects/tint2-executors/volume-icon.sh
execp_interval = 1
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
execp_tooltip = ↓ | mute | ↑
execp_lclick_command = amixer set Master 10%- -q && ~/tint2-executors/notify-vol.sh
execp_rclick_command = amixer set Master 10%+ unmute -q && ~/tint2-executors/notify-vol.sh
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