Where the desktop has a tray, an icon in the top bar holds the batteries and
a menu. Ubuntu's GNOME has a tray, its AppIndicators extension, on by
default. Stock GNOME has none: there the icon does not show, and nothing
else changes. `gearbench-ctl status` says which on its `tray` line. The icon
and its menu answer only the tray itself, the program that keeps the
desktop's list of icons, and under GNOME only GNOME Shell, so another
program on the session bus cannot ask for the menu or click it. When a line
of the menu changes, such as a battery level, a switch or the DPI stage, its
new text or state is still announced on the session bus, where any program
that is not a Flatpak app can read it, and so can a Flatpak app given the
whole session bus. A tray whose icons are drawn by a different program from
the one keeping that list is refused too, and shows no working icon.

![A drawing of the tray icon's three looks on a dark top bar: Gearbench's own icon with nothing wrong, a low battery, and a warning sign for a problem](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/tray-icon.png)

The icon is Gearbench's own, a headset around a small screen. It turns into
a warning sign while anything is wrong, meaning anything `gearbench-ctl
status` lists under problems, and, with nothing wrong, into a low battery
while a keyboard, a mouse or the headset is below 15 % and not charging.
Where the tray shows tooltips, pointing at the icon gives the batteries and
the problems, a line each. Ubuntu's tray shows no tooltips, and the menu has
both.

![A drawing of Gearbench's tray menu under its icon: two battery lines, Open Gearbench, five DPI stages and three switches](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/tray-menu.png)

A click opens the menu:

- Anything wrong, a line each with a warning sign: what `gearbench-ctl
  status` lists under problems. A line longer than 80 characters is shortened;
  `gearbench-ctl status` has the whole of it.
- Each device's battery, the headset's while it is on: `Astro A50: 91%`.
- Open Gearbench, which starts the window or brings it to the front.
- The selected mouse's DPI stages, the current one marked, while that mouse
  has stages and is answering. These are the stages in force: a loaded
  game profile's own in host mode, else onboard profile 1's. Choosing one
  sets it as `gearbench-ctl mouse-dpi` does.
- M profile, while a keyboard with lighting and no M keys, the G515, is
  attached: its three M profiles, the active one marked. Choosing one
  switches to it as `gearbench-ctl profile` does.
- Game profile, once there is one: None unloads, a profile's name loads it,
  the loaded one is marked, and Keep loaded is the switch of that name (see
  [Hold-offs and Keep loaded](https://github.com/gearbench/gearbench/wiki/Game-profiles#hold-offs-and-keep-loaded)).
- Lights off when locked and DPI notices, the switches of those names.
- Sync mouse with keyboard, the Mouse tab's Sync with keyboard switch, while
  a mouse with lighting is attached.

Opening the menu reads the selected mouse as the Mouse tab does, so its DPI
and battery are current. The icon and the menu follow changes made anywhere
else within 2 s.

The icon is on by default. `gearbench-ctl tray off`, or unchecking Tray icon
in the window's main menu, takes it away. It needs `python3-gi`.
