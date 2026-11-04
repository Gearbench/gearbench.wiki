Where the desktop has a tray, an icon there holds the batteries and
a menu. Ubuntu's GNOME has a tray, its AppIndicators extension, on by
default. On Fedora and Arch, GNOME gets one from the AppIndicator and
KStatusNotifierItem Support extension once it is installed and turned on.
KDE Plasma's panel has one. Stock GNOME has none: there the icon does not
show, and nothing else changes. `gearbench-ctl status` says which on its
`tray icon` line.

![A drawing of the tray icon's four looks on a dark top bar: Gearbench's own icon with nothing wrong, a low battery, the warning sign for a device that does not answer, and the error sign for any other problem](https://github.com/gearbench/gearbench/raw/v1.3.0/docs/images/tray-icon.png)

The icon is Gearbench's own, a headset around a small screen. It turns into:

- the error sign, the one the window's Status rows show in red, while
  `gearbench-ctl status` lists a problem other than a device that does not
  answer
- the warning sign, the one the Status rows show in amber, while each of
  the problems is a device that does not answer, such as one asleep,
  switched off or out of range
- with nothing wrong, a low battery while a keyboard, a mouse or a headset
  is below 15%, or 5% for one whose notices are set to `10/5`, and not
  plugged in; the Astro A50 Gen 4's headset switched off on its base station
  counts as plugged in

Where the tray shows tooltips, pointing at the icon gives the problems and
the batteries, a line each. Ubuntu's tray shows no tooltips; the menu has
both.

![A drawing of Gearbench's tray menu under its icon: two battery lines, Open Gearbench, five DPI stages and three switches](https://github.com/gearbench/gearbench/raw/v1.3.0/docs/images/tray-menu.png)

A click opens the menu:

- Anything wrong, a line each: what `gearbench-ctl status` lists under
  problems, with the window's sign for it. That is the warning sign for a
  device that does not answer, such as one asleep, switched off or out of
  range, and the error sign for any other. Your home folder is written as
  `~`, and a line longer than 80 characters is shortened;
  `gearbench-ctl status` has the whole of it.
- Each device's battery: `Astro A50 Gen 4: 91%`. For a device that does not
  answer, or the Astro A50 Gen 4 while its headset is off, the last reading
  and the time it was taken: `G502 X PLUS: 60%, read at 14:02`.
- Open Gearbench, which starts the window or brings it to the front.
- The selected mouse's DPI stages, the current one marked, while that mouse
  has stages and is answering. These are the stages in effect: a loaded
  game profile's own in host mode, else onboard profile 1's. Choosing one
  sets it as `gearbench-ctl mouse-dpi` does.
- M profile, while a keyboard with lighting and no M keys, such as the
  G515, is attached: its three M profiles, the active one marked. Choosing
  one switches to it as `gearbench-ctl m-profile` does.
- Game profile, once there is one: No game profile unloads, a profile's
  name loads it and the loaded one is marked. A game or M profile's name
  longer than 80 characters is shortened. Keep loaded is the switch of
  that name, shown while one is loaded (see [Hold-offs and Keep loaded](https://github.com/gearbench/gearbench/wiki/Game-profiles#hold-offs-and-keep-loaded)).
- Lights off when locked, the Keyboard tab's switch, while a keyboard with
  lighting is attached.
- DPI notices, the Mouse tab's switch, while a mouse whose DPI Gearbench
  sets is attached.
- Mouse follows the G915, named for the keyboard that leads, the Mouse tab's
  Follow switch, while a mouse with lighting is attached.
- Headset follows the G915, the Follow switch of a headset's Lighting group,
  while a headset with that group is attached.

Opening the menu reads the selected mouse as the Mouse tab does, so its DPI
and battery are current. The icon and the menu follow changes made anywhere
else within 2 s.

The icon is on by default. `gearbench-ctl tray off`, or unchecking Tray icon
in the window's main menu, takes it away. It needs `python3-gi`.

The icon and its menu answer only the tray itself: the program that keeps
the desktop's list of icons and, outside GNOME, the program that draws
them, such as KDE Plasma's panel; under GNOME, only GNOME Shell. So under
GNOME another program on the session bus cannot ask for the menu or click
it. Outside GNOME, a program that registers on the bus as one that draws the
icons can do both. Any program that is not a Flatpak app can do that, and
so can a Flatpak app given the whole session bus. When a line of the menu
changes, such as a battery level, a switch or the DPI stage, its new text
or state is still announced on the session bus. Any program that is not a
Flatpak app can read it there, and so can a Flatpak app given the whole
session bus. Turning the icon off, as above, takes the icon and its menu
off the session bus.
