## [cpu-fan-memory.py](https://github.com/nwg-piotr/tint2-executors/blob/master/cpu-fan-memory.py)

**This version is now deprecated. Please use [this one](https://github.com/nwg-piotr/tint2-executors/wiki/CPU-load,-temperature,-fan-speed,-memory-usage) instead.**

This script uses the `python-psutil` module to display the CPU average load, frequency (current/max),
the temperature sensor reading, the fan speed and memory usage (used/total).

Inspired by @tknomanzr 's [cpu.py](https://github.com/tknomanzr/scripts/blob/master/tint2/executors/cpu.py).

![cpu-fan-memory overview](http://nwg.pl/wiki-tint2-executors/cpu-fan-memory-overview.png)

![cpu-fan-memory zoom](http://nwg.pl/wiki-tint2-executors/cpu-fan-memory-zoom.png)

## Command:
`python ~/tint2-executors/cpu-fan-memory.py [-options]`

(remember to replace `python` with `python3` if python2 is default in your system)

## Options: -GPAFS (case insensitive)

- [G]raphical CPU load bar
- [P]ercentage for each core (text)
- [A]verage CPU load (text)
- [F]ahrenheit instead of ℃
- [S]hort - omit max CPU frequency and total memory value

**Avoid combining A with P and G**, as this will slow the script down.

Called with no argument the script will display unshortened line with temperature in ℃
and [G]raphical CPU load indicator, e.g.:

_▁▂___█_ 1.7/3.3GHz 47℃ 2500/m 2.7/15.6GB

The command as:

`python ~/tint2-executors/cpu-fan-memory.py -afs` 

displays [A]verage CPU load, [F]ahrenheit temperature and [S]hortens frequency and memory indication, e.g.:

CPU: 13.4% 2.9Ghz 141.8℉ 2500/m 3.2GB

**Note:** certain sensors may be unavailable on certain machines!

## Sample executor:

Fixed width font strongly recommendable. Remember to replace `python` with `python3` if necessary.

```
#-------------------------------------
# Executor 1
execp = new
execp_command = python ~/PycharmProjects/tint2-executors/cpu-fan-memory.py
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
execp_font = Monospace 11
execp_font_color = #aaaaff 100
execp_padding = 0 0
execp_background_id = 0
execp_centered = 0
execp_icon_w = 0
execp_icon_h = 0
```