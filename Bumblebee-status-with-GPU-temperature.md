## [bbswitch-status-temp.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/bbswitch-status-temp.sh)

A variant of the [bbswitch-status.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/bbswitch-status.sh) script, which uses the `nvidia-smi` package to display the NVIDIA icon with the temperature indication.

![bbswitch-status](http://nwg.pl/wiki-tint2-executors/bumblebee-status-temp.png)

In-game example: [**Full image here**](http://nwg.pl/wiki-tint2-executors/witcher.png)

[![bbswitch-status](http://nwg.pl/wiki-tint2-executors/witcher.png)](http://nwg.pl/wiki-tint2-executors/witcher.png)

## Dependencies:

`nvidia-smi`

## Command:

`~/tint2-executors/bbswitch-status-temp.sh`

## Sample executor:

```
#-------------------------------------
# Executor 4
execp = new
execp_command = ~/tint2-executors/bbswitch-status-temp.sh
execp_interval = 2
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 0
execp_tooltip = 
execp_lclick_command = 
execp_rclick_command = 
execp_mclick_command = 
execp_uwheel_command = 
execp_dwheel_command = 
execp_font_color = #ffffff 100
execp_padding = 0 0
execp_background_id = 0
execp_centered = 1
execp_icon_w = 30
execp_icon_h = 30
```