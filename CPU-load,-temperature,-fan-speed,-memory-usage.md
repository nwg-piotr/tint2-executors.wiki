## [cpu-fan-mem.py](https://github.com/nwg-piotr/tint2-executors/blob/master/cpu-fan-mem.py)

This script uses the `python-psutil` module to display the CPU average load, frequency (current/max),
the temperature sensor reading, the fan speed and memory usage (used/total). *The previous [cpu-fan-memory.py script](https://github.com/nwg-piotr/tint2-executors/blob/master/cpu-fan-memory.py) has been completely re-written. Please use this version instead*.

Inspired by @tknomanzr 's [cpu.py](https://github.com/tknomanzr/scripts/blob/master/tint2/executors/cpu.py).

Called with no argument, the script will display following data (if appropriate sensors available):

- graphical CPU load bar
- CPU speed current/max
- core temperature
- fan speed
- memory available/total

![cpu-fan-mem](http://nwg.pl/wiki-tint2-executors/cpu-fan-mem.png)

### Command
```
python ~/tint2-executors/cpu-fan-memory.py [-C{components}] [-F] [-T]
```

### Arguments:

Customize display with arguments: -Cgpastfm -F -T

```
-C stands for Components (in any order):
    g - (g)raphical CPU load bar
    p - (p)ercentage for each core (text)
    a - (a)verage CPU load (text)
    s - current CPU (s)peed OR
    S - current/max CPU (S)peed
    t - CPU (t)emperature
    f - (f)an speed
    m - (m)emory in use OR
    M - (M)emory in use/total
-F - use Fahrenheit instead of ℃
-T - print execution time
```