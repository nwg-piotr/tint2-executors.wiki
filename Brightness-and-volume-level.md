## [brightness-volume-level.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/brightness-volume-level.sh)

If, for some mysterious reason, you would like to see the brightness and volume level in your Tint2 panel, you may use this script.

![brightness and volume level](http://nwg.pl/wiki-tint2-executors/brightness-volume-level.png)

## Dependencies:

`alsa-utils`, `xorg-xbacklight` or `light-git`

The script will prefer the [light](https://github.com/haikarainen/light) package before `xbacklight`, since `xbacklight` doesn't work with Radeon graphics.

## Command:

`~/tint2-executors/./brightness-volume-level.sh`

## Troubleshooting:

If brightness display doesn't work for you with `xorg-xbacklight`, e.g. on Radeon graphics, you may use the [`light` package](https://github.com/haikarainen/light) (`light-git` (AUR) on Arch Linux). Install the package, hash out one and unhash another line, as described in comments.

## Sample executor:

```
#-------------------------------------
# Executor 2
execp = new
execp_command = ~/tint2-executors/./brightness-volume-level.sh
execp_interval = 1
execp_has_icon = 0
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
execp_lclick_command = 
execp_rclick_command = 
execp_mclick_command = 
execp_uwheel_command = 
execp_dwheel_command = 
execp_font = Monospace 10
execp_font_color = #aaaaff 100
execp_padding = 0 0
execp_background_id = 0
execp_centered = 0
execp_icon_w = 0
execp_icon_h = 0
```