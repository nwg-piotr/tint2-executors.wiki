## [brightness-volume-level.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/brightness-volume-level.sh)

If, for some mysterious reason, you would like to see the brightness and volume level in your Tint2 panel, you may use this script. It doesn't perform any action to set levels. I use it with [obhud](https://github.com/nwg-piotr/obhud), which provides brightness and volume keys - and much more.

![brightness and volume level](http://nwg.pl/wiki-tint2-executors/brightness-volume-level.png)

The [brightness-volume-inline.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/brightness-volume-inline.sh) variant displays the line which looks better in a thin panel:

![brightness and volume inline](http://nwg.pl/wiki-tint2-executors/brightness-volume-inline.png)

## Dependencies:

`bc`, `alsa-utils`, `xorg-xbacklight` or `light-git`

If the `light` package found, it'll be preferred before `xbacklight`, since the latter doesn't work with Radeon graphics. On Arch Linux just install the `light-git` (AUR) package. For other distributions check [the project site](https://github.com/haikarainen/light).

## Command:

`~/tint2-executors/./brightness-volume-level.sh`

In-line version:

`~/tint2-executors/./brightness-volume-inline.sh`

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