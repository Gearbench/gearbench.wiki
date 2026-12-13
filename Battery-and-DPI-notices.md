Gearbench's desktop notices need `python3-gi`. Switching Gearbench off in
GNOME Settings, Notifications turns all of them off, and the DPI notices also
have a switch of their own. A tray menu choice the daemon refused comes back
as a notice titled with the choice, such as "1600 DPI: refused", with the
reason.

## Low battery

The daemon reads the keyboard on its receiver once a minute, and a notice
says when the battery is below 30%, and again below 15%. Two readings in a
row have to be below. With two keyboards connected, each is read and warns
of its own battery, its name in the notice, and the tray menu has a battery
line for each. The G915's percentage comes from its battery's
voltage, which rises when the lights go off, so a rise does not bring the
notice back.
Plugging the cable in takes the notice down and arms both again, and so does
a reading of 50% or more, for a charge the daemon did not see, such as the
keyboard charged while switched off. Where the percentage comes from the
voltage, that takes two readings in a row of 50% or more, since the voltage
moves with what the device is doing. To see a notice without waiting, stop
the service (`systemctl --user stop gearbench`) and run
`GEARBENCH_ASSUME_BATTERY=29 gearbench-ctl daemon`: every reading for the
notices is then 29%, the leader's alone where two are connected, and
the notice comes a minute after the start, unless the keyboard's setting
(below) is `10/5` or `off`. The window, the tray and
`gearbench-ctl status` still show the keyboard's own reading. Ctrl+C stops that daemon, and `systemctl --user start gearbench`
starts the service again.

A mouse with a battery gets the same two notices, its name in each, from
its own battery reports and otherwise from a read once a minute while it
answers; each says how much is left and to charge it or replace its
battery. Charging or a reading of 50% or more takes the notice down and
arms both again. The G502 LIGHTSPEED, the PRO WIRELESS and the G903
LIGHTSPEED HERO take their percentage from their voltage, so their reading
of 50% or more has to come twice in a row. `GEARBENCH_ASSUME_BATTERY` does
not reach a mouse.

A headset with a battery gets the same two notices, its name in each, from
its battery readings, each saying how much is left and how to charge it: on
its base station for an Astro A50, with its USB cable for the others.
Charging or a reading of 50% or more takes the notice down and arms both
again, and so does putting an A50 Gen 4 on its base station, even switched
off (see [Status and battery](https://github.com/gearbench/gearbench/wiki/The-headset#status-and-battery)). A wireless headset of
the G432's family, such as the G933, takes its percentage from its voltage,
so its reading of 50% or more has to come twice in a row.
`GEARBENCH_ASSUME_BATTERY` does not reach a headset.

Each device's notices have a setting of their own. `30/15`, the default,
gives the two notices above. `10/5` gives them below 10% and 5%, and the
tray icon shows the device's low battery below 5%. `off` posts none, while
the tray icon still shows a low battery below 15%. `30/15-urgent` is `30/15`
with the second notice urgent: GNOME shows it over a full-screen game and
leaves it up, expanded, until you close it. Where the kernel gives the
desktop the device's battery, as it does for a G502 X PLUS on its receiver,
GNOME and KDE Plasma warn of it too, and the second notice is not urgent;
on any other desktop it is. A new setting takes the
notice showing down at the device's next reading, and arms both notices
again. Each device's tab has the setting in its Battery notices row (see
[The device tabs](https://github.com/gearbench/gearbench/wiki/The-window#the-device-tabs)). `gearbench-ctl battery-notices` lists
the setting of each device attached that has a battery and of each other
one given a setting, with "GNOME also warns" or "KDE Plasma also warns"
after a device the desktop warns of.
`gearbench-ctl battery-notices 10/5 --mouse G305` sets one: `--keyboard`
and `--mouse` take a model by name or product id, attached or not, and
`--headset` a headset's key, such as `a50` or `g933`. `30/15-urgent` is
refused for an attached device the desktop warns of. The settings are kept in
`config.json`'s `battery_notices` (see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files)).

## DPI changes

![A drawing of a DPI notice from Gearbench: G502 X PLUS: 3200 DPI](https://github.com/gearbench/gearbench/raw/v1.3.3/docs/images/dpi-notice.png)

A notice gives the mouse and its new DPI when a button bound to `dpi-up`,
`dpi-down` or `dpi-cycle` steps the DPI (G8 and G7 on the G502 X PLUS unless
rebound), or when a mouse's own DPI button, such as the G305's, moves it to
another stage of onboard profile 1. A step within 1.5 s of the last changes the notice in place. A
later one closes it and posts a new one. Gearbench takes the notice down 5 s
after the last step. A DPI set from the window, the tray or
`gearbench-ctl mouse-dpi` posts nothing, and neither does the DPI shift
button or the DPI put back when a mouse is switched on.
DPI notices are on by default: `gearbench-ctl dpi-notices off`, or the DPI
notices switch in the Mouse tab's Tuning group, turns them off.

## Custom assignments

When a keyboard's shortcut, such as FN+F1, turns its custom assignments off
or on, a notice names the keyboard and says which: "G915 X LIGHTSPEED:
custom assignments off". The line under it says what the keys Gearbench set
to report to it do until the shortcut turns them back. For that keyboard it
reads "Its G keys send F13 to F21 until FN+F1 turns them on". Where turning
them changes no key, as on a model whose keys do not bind yet or one with no
key that binds, the line names the shortcut alone. A
second press within 1.5 s changes the notice in place, and Gearbench takes
it down 5 s after the last, as with a DPI notice. Starting Gearbench or
connecting a keyboard posts none. The notice has no switch of its own.
