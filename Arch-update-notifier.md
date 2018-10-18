## [arch-update.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/arch-update.sh)

If you didn't decide to install `pamac`, you may miss an icon to show that updates are available. I really enjoyed
the [Arch Linux Updates Indicator GNOME extension](https://github.com/RaphaelRochet/arch-update) and took a look at its code. In contrary to the original, I decided to check both Arch repos and AUR at the same time.

![Arch update notifier](http://nwg.pl/wiki-tint2-executors/arch-update.png)

## Dependencies:

`xfce4-terminal` or another terminal, `trizen` or another AUR helper, `libnotify` and a [notification server](https://wiki.archlinux.org/index.php/Desktop_notifications#Notification_servers) to see the updates list as a notification (optionally).

## Command: ~/tint2-executors/./arch-update.sh

## Customization:

In the [arch-update.sh](https://github.com/nwg-piotr/tint2-executors/blob/master/arch-update.sh) script line:
```
upd=$(/bin/sh -c "/usr/bin/checkupdates && /usr/bin/trizen -Qqu -a")
```
replace `trizen -Qqu -a` with your favourite AUR helper and an appropriate command.