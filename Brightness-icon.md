## [brightness-icon.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/brightness-icon.sh)

This script displays an appropriate brightness icon, according to the current brightness level. Assign scroll up/down command to increase/decrease level. Use -l argument to display level as text next to the icon.

![brightness icon](http://nwg.pl/wiki-tint2-executors/brightness-icon1.png)

## Dependencies:

`xorg-xbacklight` or `light-git` (AUR). Check the [project site](https://github.com/haikarainen/light) for info on other Linux distributions. For notifications (helper `notify-bri.sh` script called by the executor): `libnotify`, `xfce4-notifyd` or another notification server.

## Command:

```
~/tint2-executors/icon-brightness.sh [-l]
```

`-l` argument turns on textual level display.

## Sample executor:

For `light` package replace:
- `xbacklight -5` with `light -U 5`
- `xbacklight +5` with `light -A 5`

```
#-------------------------------------
# Executor 2
execp = new
execp_command = ~/tint2-executors/brightness-icon.sh
execp_interval = 1
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
execp_tooltip = ↓ | ↑
execp_lclick_command = xbacklight -5 &&  ~/tint2-executors/notify-bri.sh
execp_rclick_command = xbacklight +5 &&  ~/tint2-executors/notify-bri.sh
execp_mclick_command = 
execp_uwheel_command = 
execp_dwheel_command = 
execp_font_color = #000000 100
execp_padding = 0 0
execp_background_id = 0
execp_centered = 0
execp_icon_w = 26
execp_icon_h = 26
```