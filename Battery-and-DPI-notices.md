Gearbench's desktop notices need `python3-gi`. Switching Gearbench off in
GNOME Settings, Notifications turns all of them off, and the DPI notices also
have a switch of their own. A tray menu choice the daemon refused comes back
as a notice, with the reason, and so does a keyboard's shortcut turning its
custom assignments off or on.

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
keyboard charged while switched off. To see a notice without waiting, stop
the service (`systemctl --user stop gearbench`) and run
`GEARBENCH_ASSUME_BATTERY=29 gearbench-ctl daemon`: every reading for the
notices is then 29%, the leading keyboard's alone where two are connected, and
the notice comes a minute after the start. The window, the tray and
`gearbench-ctl status` still show the keyboard's own reading. Ctrl+C stops that daemon, and `systemctl --user start gearbench`
starts the service again.

A mouse with a battery gets the same two notices, its name in each, from
its own battery reports and otherwise from a read once a minute while it
answers; each says how much is left and to charge it or replace its
battery. Charging or a reading of 50% or more takes the notice down and
arms both again. `GEARBENCH_ASSUME_BATTERY` does not reach a mouse.

A headset with a battery gets the same two notices, its name in each, from
its battery readings, each saying how much is left and how to charge it: on
its base station for an Astro A50, with its USB cable for the others.
Charging or a reading of 50% or more takes the notice down and arms both
again, and so does putting an A50 Gen 4 on its base station, even switched
off (see [Status and battery](https://github.com/gearbench/gearbench/wiki/The-headset#status-and-battery)). `GEARBENCH_ASSUME_BATTERY` does not reach a
headset.

## DPI changes

![A drawing of a DPI notice from Gearbench: G502 X PLUS: 3200 DPI](https://github.com/gearbench/gearbench/raw/v1.2.1/docs/images/dpi-notice.png)

When a button bound to `dpi-up`, `dpi-down` or `dpi-cycle` steps the DPI
(G8 and G7 on the G502 X PLUS unless rebound), or a mouse's own DPI button,
such as the G305's, moves it to another stage, a notice gives the mouse and
its new DPI. A step within 1.5 s of the last changes the notice in place. A
later one closes it and posts a new one. Gearbench takes the notice down 5 s
after the last step. A DPI set from the window, the tray or
`gearbench-ctl mouse-dpi` posts nothing, and neither does the paddle's shift
or the DPI put back when a mouse is switched on.
DPI notices are on by default: `gearbench-ctl dpi-notices off`, or the DPI
notices switch in the Mouse tab's Tuning group, turns them off.

## Custom assignments

When a keyboard's shortcut, such as FN+F1, turns its custom assignments off
or on, a notice names the keyboard and says which: "G915 X LIGHTSPEED:
custom assignments off". The line under it says what the keys Gearbench set
to report to it do until the shortcut turns them back. For that keyboard it
reads "Its G keys send F13 to F21 until FN+F1 turns them on". Where turning
them changes no key, as on a model whose keys do not bind yet, the line
names the shortcut alone. A
second press within 1.5 s changes the notice in place, and Gearbench takes
it down 5 s after the last, as with a DPI notice. Starting Gearbench or
connecting a keyboard posts none. The notice has no switch of its own.
