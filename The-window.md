![The window on its Keyboard tab, with its four tabs and the main menu's button](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/hero.png)

The four tabs at the top, the main menu at the top right.

Open the window with `gearbench-ctl gui`, from Gearbench in the app grid, or
with Open Gearbench in the tray icon's menu. It has four tabs, Keyboard,
Mouse, Headset and Macros, and always opens on the Keyboard tab.

The window shows the daemon's live state, so a change made with an M key or
with `gearbench-ctl` shows in it too. An M key, a program, the tray icon's
menu or `gearbench-ctl` can switch the profile before the window shows the
switch. The daemon refuses a change made in the window in that gap, since it
would land on a profile the window is not showing. A toast, or a dialog when
the message is too long for one, says where the keyboard is now, and the
window moves to that profile. While a game profile stays loaded, changes go
to it. So after a switch of M profile the daemon refuses only a rename and
Set as M default, the two changes that go to the M profile.

While the window is on screen, focused or not, it reads the daemon's state
every 3 s, and the mouse's and the headset's every 5 s. It does not read
them while it is minimized, covered, on another workspace or behind the lock
screen. It asks the mouse itself only while the Mouse tab shows in the
active window, and the base station only while the Headset tab does.
Otherwise it shows what the daemon last read. The daemon also reads the base
station every 5 s on its own (see [Status and battery](https://github.com/gearbench/gearbench/wiki/The-headset#status-and-battery)).

The main menu, at the top right, has four entries:

- Game profiles… opens the Game profiles dialog (see [Game profiles](https://github.com/gearbench/gearbench/wiki/Game-profiles)),
  whose Import pack… opens the profiles and macros pack.
- Import from G HUB… brings over G HUB's profiles, bindings and macros (see
  [Moving from G HUB](https://github.com/gearbench/gearbench/wiki/Moving-from-G-HUB)).
- Tray icon turns the tray icon on and off (see [The tray icon](https://github.com/gearbench/gearbench/wiki/The-tray-icon)). The entry
  shows once the daemon has answered, since the switch is the daemon's
  setting.
- About Gearbench has a Troubleshooting page. Its Debugging Information row
  opens what a bug report needs, with Copy Text and Save As: the version,
  the daemon's `status` reply and its problems, whether you may open each
  device's hidraw node and `/dev/uinput`, what systemd and PipeWire say of
  spatial sound, and the daemon's last 30 journal lines.

## The device tabs

A device tab shows only the controls the attached device has: a G305 gets
no lighting rows, no button rows and no Shift stage row.

Until the window has seen a device, its tab shows Looking for the keyboard…
(or the mouse, or the headset), then Keyboard not available (or Mouse, or
Headset) with the reason. The reasons include no device found, a device or
receiver that does not answer, and no permission to open its node. No
permission means its udev rule is missing or not applied, or another account
or a text console has the seat. While the daemon does not answer, the tab
says Waiting for the daemon. With the window on screen, a mouse can take up
to about 40 s to appear after you switch it on. Once the window has seen a
device, the tab keeps its rows after the device goes, until the window
closes.

Once a device is seen, the tab's first group is named after it. On the
Keyboard and Mouse tabs, its Status row has a green check mark while the
device is there. It has a red error sign once the device is gone or while
the daemon does not answer. Once a device the daemon has reached stops
answering, the row has an amber warning sign and says what to do: press a
key on the keyboard, move the mouse, or switch it on. A device the daemon
has not reached, such as one switched off when its receiver was plugged in
or the daemon started, shows the daemon's reason instead. The keyboard's
Status row then has an amber warning sign, and the mouse's a red error sign,
even with its receiver plugged in. The row says On its cable or Through its
LIGHTSPEED receiver, with the `/dev/hidraw` node in its tooltip.

Gearbench was built for some keyboards and mice without one on hand, such as
the G815 or the PRO WIRELESS. For those, the first group also has a Not yet
checked on this model row. A device report from yours shows what works and
what to fix: its Device report button opens the form in your browser, and
`gearbench-ctl report`, run in a terminal, prints what to paste into it (see
[Reporting a device](https://github.com/gearbench/gearbench/wiki/The-command-line#reporting-a-device)).

The Battery row gives a percentage and a state, amber at 30 % and red at 15
% while not charging. The G305 reports only a coarse level, shown as "about
90%". The G915 and the G915 TKL report only their voltage. The percentage
comes from Logitech's own curves for the G915, one on battery and one
charging. A G515 LIGHTSPEED TKL through its receiver reports its percentage
itself. The charging curve ends at 91 %, so above 4.10 V while charging the
G915 and the G915 TKL read "charging, nearly full", with no number.
`gearbench-ctl status` prints the voltage beside it.

The G502 X PLUS's battery is the last level it reported by itself, or the
level read before its first report. The G305's is the level last read from
it. A mouse that does not answer shows its last reading with the time it was
taken, and the date too when that was not today. The rows that write to it
are grayed out until it answers. A mouse that has gone, or one the daemon
cannot be asked about, shows no reading.

While the keyboard is away or not answering, a banner says Changes are saved
and will show when the G915 is back, with your keyboard's model in place of
G915.

The first group of the Headset tab's A50 page belongs to the base station.
The group shows a green check mark with Headset on, and an amber warning
sign with Headset off or out of range or with Not answering. It shows a red
error sign with the reason once the base station is gone or while the daemon
does not answer. The rows that change the base station's settings are grayed
out while it does not answer or while it saves. See [Status and battery](https://github.com/gearbench/gearbench/wiki/The-headset#status-and-battery)
under "The headset".

## Banners and messages

A banner under the header stays up while one of these lasts:

- The daemon is not running. The banner says the G keys type their onboard
  bindings while the daemon is down, or may type nothing if it was killed.
  It has Start it, which runs `systemctl --user start gearbench`. After a
  failed start, the banner gives what systemctl said, or says systemctl did
  not finish in 30 s, or the daemon exited at once or did not listen within
  5 s.
- The daemon runs and did not answer in time, busy with a mouse profile
  write, for example, or sent a reply that could not be read. The banner has
  no button, since starting the daemon again would do nothing.
- The control socket cannot be used, as when another user owns it. The
  banner gives the error.
- No virtual keyboard or mouse: the daemon could not open `/dev/uinput`.
  Its udev rule is missing (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)), or the rule is installed
  and has not reached the node yet (see [First-time setup](https://github.com/gearbench/gearbench/wiki/First-time-setup)). A G915 TKL
  then keeps its own profile, and the Keyboard tab says so.
- Another program that drives these devices is running: the banner names
  each one found, with its process id and what to do. Once it is gone,
  `systemctl --user restart gearbench` sets each device up again.
- `config.json` or the loaded game profile's file could not be read, or one
  of them or a macro's file was edited on disk. The banner has Reload….
- A macro is running or counting down to its start. The banner has Stop.
- Gearbench's GNOME Shell extension is installed but not running, so game
  profiles cannot follow every window. The banner says what game profiles
  follow without it: only X11 windows or, with no X server, the running
  programs. It also says why the extension is not running: off, with Turn
  on, which asks GNOME Shell to enable it; not loaded until you log out and
  back in; failed, with GNOME Shell's error; not made for this GNOME; or
  GNOME's extensions switched off, which the Extensions app turns on. A Turn
  on that GNOME Shell refuses stays on the banner with its reason.

The Mouse tab has a banner of its own, with a line for each problem the
daemon lists for a mouse:

- an onboard profile other than 1 running
- host mode that did not take or left the mouse's programmable buttons dead
- G4 to G9 unreadable from the mouse's event node
- keys arriving on the G502 X PLUS's event node in host mode (see [The
  mouse](https://github.com/gearbench/gearbench/wiki/The-mouse))
- while the tab shows a mouse, another mouse whose node Gearbench has no
  permission to open

A refused change comes back as a toast when it fits on one line, and as a
dialog when it does not. A change refused because `config.json`, the loaded
game profile's file or a macro's file was edited on disk, or one of the
first two could not be read, goes on the banner with Reload… instead. While
the Game profiles dialog is open, which covers that banner, it also comes
back over the dialog as a toast or a dialog. A device failure is said in
plain words, with the raw error behind Details on a toast and shown under
the words in a dialog. A note too long for a toast, such as the one a mouse
write gives in host mode, shows its first sentence or a short summary, with
the whole note behind Details. A dropdown entry that needs explaining has a
tooltip.

Closing the window waits for a change still on its way, such as a headset
setting, a mouse write, a color, a macro save, a Spatial sound action or a
switch of the G432's equalizer. Closing again closes at once. A change
refused then keeps the window open, with the reason shown and the row put
back. The next close asks again about unsaved macro changes, even those you
chose to discard. A change the daemon never got, because it is not running
or its socket could not be used, keeps the window open too, under the banner
that says so. A Spatial sound action, or a change to the G432's equalizer,
its Noise suppression or the A50's saved presets, that fails then does not
keep the window open. Macro changes made while it waits are asked about
before the window closes, unless a macro save or delete is still on its way.

## The color picker

The Keyboard and Mouse tabs use the same color picker, in the Color row
(Brush in Per-key mode). Click the row to open it: a square for saturation
and value over a strip for hue, then the Hex row, and on the Keyboard tab
the Saved colors row. As you drag, the color shows live on the mouse, and on
the keyboard in Static mode. A keyboard color is saved when you let go, the
Brush only with the keys it paints.

From the keyboard, once the row is open, Tab to the square or the strip. In
the square, Left and Right move the saturation and Up and Down the value; in
the strip, the arrow keys move the hue. Each press moves 1 %, or 10 % with
Alt. The strip also takes Page Up and Page Down for 10 %, and Home and End
for its two ends. A run of presses is one change, made when you pause, Tab
away or close the window. A screen reader reads the square and the strip as
sliders, with their values in words.

The Hex row takes six hex digits, `#0080ff` or `0080ff`; three digits,
`#fff`, are refused.

On the Keyboard tab, + in the Saved colors row keeps the current color, and
a click on a saved color applies it. The row holds 24 colors and drops the
oldest. A `config.json` edited by hand to list more does not load. To remove
one, right-click it, or focus it and press Delete, Backspace, the Menu key
or Shift+F10; the window asks first.
