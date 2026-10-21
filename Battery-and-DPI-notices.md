Gearbench's desktop notices need `python3-gi`. Switching Gearbench off in
GNOME Settings, Notifications turns all of them off, and the DPI notices also
have a switch of their own. A tray menu choice the daemon refused comes back
as a notice, with the reason.

## Low battery

The daemon reads the keyboard on its receiver once a minute, and a notice
says when the battery is below 30 %, and again below 15 %. Two readings in a
row have to be below. The G915's percentage comes from its battery's
voltage, which rises when the lights go off, so a rise does not bring the
notice back.
Plugging the cable in takes the notice down and arms both again, and so does
a reading of 50 % or more, for a charge the daemon did not see, such as the
keyboard charged while switched off. To see a notice without waiting, stop
the service (`systemctl --user stop gearbench`) and run
`GEARBENCH_ASSUME_BATTERY=29 gearbench-ctl daemon`: every reading for the
notices is then 29 %, and the notice comes a minute after the start. The
window, the tray and `gearbench-ctl status` still show the keyboard's own
reading. Ctrl+C stops that daemon, and `systemctl --user start gearbench`
starts the service again.

The headset gets the same two notices, from its battery readings (see [Status
and battery](https://github.com/gearbench/gearbench/wiki/The-headset#status-and-battery)), each saying how much is left and to put the headset on its
base station. Charging, putting the headset on its base station even while it is
switched off, or a reading of 50 % or more takes the notice down and arms
both again. `GEARBENCH_ASSUME_BATTERY` does not reach the headset.

## DPI changes

![A drawing of a DPI notice from Gearbench: G502 X PLUS: 3200 DPI](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/dpi-notice.png)

When a button bound to `dpi-up`, `dpi-down` or `dpi-cycle` steps the DPI
(G8 and G7 on the G502 X PLUS unless rebound), or a mouse's own DPI button,
such as the G305's, moves it to another stage, a notice gives the mouse and
its new DPI. A step within 1.5 s of the last changes the notice in place. A
later one closes it and posts a new one: a notice that changes just as its
banner slides away stops GNOME from showing any app's banners until you log
out. Gearbench takes the notice down 5 s after the last step. A
DPI set from the window, the tray or `gearbench-ctl mouse-dpi` posts
nothing, and neither does the paddle's shift or the DPI put back when a
mouse is switched on. DPI notices are on by default: `gearbench-ctl
dpi-notices off`, or the DPI notices switch under the DPI row, turns them
off.
