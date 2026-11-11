![The window on its Keyboard tab: its four tabs, the main menu's button at the top right, and a G915 painted key by key](https://github.com/gearbench/gearbench/raw/v1.3.1/docs/images/hero.png)

Open the window with `gearbench-ctl gui`, from Gearbench among your
applications, or with Open Gearbench in the tray icon's menu. It has four
tabs, Keyboard, Mouse, Headset and Macros, and always opens on the Keyboard
tab.

The window shows the daemon's live state, so a change made with an M key or
with `gearbench-ctl` shows in it too. An M key, a program, the tray icon's
menu or `gearbench-ctl` can switch the profile before the window shows the
switch. The daemon refuses a change made in the window in that gap, since it
would land on a profile the window is not showing. A toast says where the
keyboard is now; when that is too long for a toast, it says That did not
work, with the sentence behind Details. The window moves to that profile.
While a game profile stays loaded, changes go to it. So after a switch of M
profile the daemon refuses only a rename and Save to M profile, the two
changes that go to the M profile.

While the window is on screen, focused or not, it reads the daemon's state
every 3 s, and the mouse's and the headset's every 5 s. It does not read
them while it is minimized, covered, on another workspace or behind the lock
screen. It asks the mouse itself only while the Mouse tab shows in the
active window, and the A50 Gen 4's base station only while the Headset tab
does. Otherwise it shows what the daemon last read. The daemon also reads
that base station every 5 s on its own (see [Status and battery](https://github.com/gearbench/gearbench/wiki/The-headset#status-and-battery)).

The main menu, at the top right, has six entries:

- Game profiles opens the Game profiles dialog (see [Game profiles](https://github.com/gearbench/gearbench/wiki/Game-profiles)).
- Import from G HUB… brings over G HUB's profiles, bindings and macros (see
  [Moving from G HUB](https://github.com/gearbench/gearbench/wiki/Moving-from-G-HUB)).
- Import pack… opens the profiles and macros pack, as the button of that
  name in the Game profiles dialog does (see [The profiles and macros pack](https://github.com/gearbench/gearbench/wiki/Game-profiles#the-profiles-and-macros-pack)).
- Reload from disk… reads the settings files again, as the Keyboard tab's
  row of that name does (see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files)).
- Tray icon turns the tray icon on and off (see [The tray icon](https://github.com/gearbench/gearbench/wiki/The-tray-icon)). The entry
  shows once the daemon has answered, since the switch is the daemon's
  setting. Turned on where the icon cannot show, a message says why, as
  `gearbench-ctl status` does.
- About Gearbench has a Troubleshooting page. Its Debugging Information row
  opens what a bug report needs, with Copy Text and Save As: the version,
  the daemon's `status` reply and its problems, whether you may open each
  device's hidraw node and `/dev/uinput`, what systemd and PipeWire say of
  spatial sound, and the last 30 journal lines of the daemon and of systemd about it, with your home
  folder written as `~`.

## The device tabs

A device tab shows only the controls the attached device has: a G305 gets
no lighting rows, no button rows and no Shift stage row.

Until the window has seen a device, its tab shows Looking for the keyboard…
(or the mouse, or the headset), then Keyboard not available (or Mouse, or
Headset) with the reason. The reasons include no device found, a device or
receiver that does not answer, a device found that could not be set up and
no permission to open its node, the file under `/dev` that Gearbench opens to
talk to it. No permission means its udev rule is missing or not applied, or
another account or a text console has the screen.
With no headset plugged in, the Headset tab's reason is No headset found;
plug one in, an Astro A50 Gen 4's switch on PC. Whatever the Headset tab
says there, the Outputs and Spatial sound groups show under it, since
Outputs and Gearbench Spatial run without a headset and without the daemon
(see [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs)). Headset for computer sound shows above them while
more than one headset is plugged in or once you have picked one.
While the daemon does not answer, the tab says Waiting for the daemon….
With the window on screen, a mouse can take up to about 40 s to appear after
you switch it on. Once the window has seen a device, the tab keeps its rows
after the device goes, until the window closes. On the Headset tab, a
headset's page goes with the headset, but for the Astro A50 Gen 4's, which
shows while no headset is plugged in.

Once a device is seen, the tab's first group is named after it; before
that it has the tab's name. On every tab and headset page, the first group's
Status row has a green check mark while the device is there. It has a red
error sign and says why once the device is gone or while the daemon does not
answer; no message pops up for it. When a device the daemon has reached
stops answering, the row has an amber warning sign and says what to do:
press a key on the keyboard, move the mouse or switch it on. A keyboard on
its cable, which it leaves when switched off, says Not answering instead,
with the `journalctl` command that says why. A device the
daemon has not reached, such as one switched off when its receiver was
plugged in or when the daemon started, shows the daemon's reason instead.
The keyboard's Status row then has an amber warning sign, and the mouse's a
red error sign, even with its receiver plugged in. The row says On its cable
or Through its receiver, with the `/dev/hidraw` node in its tooltip and, for
a screen reader, in its description after the route. A headset's says On its cable, or Through its base station, its receiver or
its USB adapter. Before the first answer, a headset page's row says Looking
for the headset…, with a spinner where the sign goes.

A keyboard or mouse with a cable and a wireless receiver can be on either.
Gearbench finds out which, and the window shows only what the attached
device can do. With both plugged in, Gearbench drives the device on its
cable. Plug the cable in and the device moves to it as soon as the system
has set the cable up; pull it and the device goes back to its receiver once
it links there. Its settings and lighting go with it.

Some models were built without one on hand, and some of those, such as the
G815, the PRO WIRELESS or the G522 LIGHTSPEED, have not been tested on one
yet. For those, the first group also has a Not yet tested on this model
row. What Gearbench writes to such a model, and what it refuses until a
test, is in [The models and their ids](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids). On a
mouse, each write to its onboard memory is refused, with nothing written. A
device report from yours shows what works and what to fix. The row's Device
report button opens the form in your browser, and `gearbench-ctl report`,
run in a terminal, prints what to paste into it (see
[Reporting a device](https://github.com/gearbench/gearbench/wiki/Reporting-a-device)).

![A PRO X SUPERLIGHT's group on the Mouse tab, with the row Not yet tested on this model and its Device report button](https://github.com/gearbench/gearbench/raw/v1.3.1/docs/images/untested-row.png)

The Battery row gives the percentage, with the state after a comma when the
device is not on battery, in the tray menu's words: "64%", "64%, charging",
or "Fully charged". Its icon is amber below 30% and red below 15% while not
plugged in, or below 10% and 5% for a device whose notices are set to At
10% and 5%. The row says Not read while the device answers but has given
no reading, and
shows a dash with no device there. A keyboard on its cable that gives no
reading shows a power plug and On its cable. The G305 reports only a coarse
level, shown as "about 90%". The G915 and the G915 TKL report only their
voltage; the percentage comes from Logitech's own curves for the G915, one
on battery and one charging. The charging curve ends at 91%, so above 4.10 V
while charging, the G915 and the G915 TKL read "charging, nearly full", with
no number. `gearbench-ctl status` prints the voltage beside each reading
that has one, a mouse's or a headset's too, and `gearbench-ctl mouse`
beside the mouse's. A G515 LIGHTSPEED TKL through its receiver, or a PRO X
TKL or a G915 X LIGHTSPEED model on either route, reports its own
percentage and tells Gearbench each time it changes. The Battery row and
the tray then show the new level within a few seconds.

The G502 X PLUS's battery is the last level it reported by itself, or the
level read before its first report. The G305's is the level last read from
it. A keyboard or mouse that does not answer shows its last reading with the
time it was taken, such as 64%, read at 14:02, and the date when that was
not today. The tray, `gearbench-ctl status` and `mouse` show it the same
way. A keyboard or mouse that has gone, or one the daemon cannot be asked
about, shows no reading.

A device with a battery has a Battery notices row, after the Not yet tested
row where there is one: At 30% and 15%, At 10% and 5%, Off, or At 30% and
15%, urgent (see [Low battery](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices#low-battery)). Where the desktop warns of
the device's battery too, the row leaves the urgent choice out and says
"KDE Plasma also warns, so no urgent choice". Where urgent is the setting
already, the row keeps it and says "KDE Plasma also warns, so 15% is not
urgent". On GNOME, both lines name GNOME. The tooltip then gives the
reason: an urgent notice would come on top of the desktop's own. The row
shows while the device is attached.

The Firmware row of a keyboard or mouse gives the version of the firmware
it runs, such as U1 69.00.B0009, and `gearbench-ctl status` prints it on a
`firmware:` line. Gearbench reads it as the device attaches, and not again
until it attaches again. Some devices have no Firmware row and work all the
same: one with no version to give, and, until it attaches again, one that
refused the question or gave an answer cut short, or a mouse that did not
answer it. The journal says why for each but one with no version to give.
The row goes
once the device has gone, and while the daemon does not answer.

While the keyboard is away or not answering, a banner says Changes are saved
and will show when the G915 is back, with your keyboard's model in place of
G915. The Mouse tab shows the same banner while the mouse does not answer.
Its rows for what the mouse holds, such as DPI and the lighting, are grayed
out; Host mode and the button rows, which Gearbench keeps, stay live.

The first group of the Headset tab's A50 page is titled with the model,
Astro A50 Gen 4. Its Status row shows a green check mark with Through its
base station, and an amber warning sign with "Switched off or out of range;
switch it on, or bring it near its base station", "Switched off, docked", or
"The Astro A50 Gen 4's base station is not answering; unplug it and plug it
back in". It shows a red error sign with the reason once the base
station is gone or while the daemon does not answer. The rows that change the
base station's settings are grayed out while it does not answer or while it
saves. See [Status and battery](https://github.com/gearbench/gearbench/wiki/The-headset#status-and-battery) under "The headset".

## Banners and messages

A banner under the header stays up while one of these lasts:

- The daemon is not running. The banner says the G keys type their onboard
  bindings while the daemon is down, or may type nothing if it was killed.
  It has Start daemon, which runs `systemctl --user start gearbench`. While that
  runs, the banner says Starting the Gearbench daemon… with no button. After
  a failed start, the banner gives what systemctl said, or says that
  systemctl took over 30 s or that the daemon exited at once or was
  not ready within 5 s.
- The daemon runs but did not answer in time, busy with a mouse profile
  write, for example, or sent a reply that could not be read. The banner has
  no button, since starting the daemon again would do nothing.
- The control socket cannot be used, as when another user owns it. The
  banner gives the error.
- No virtual keyboard or mouse: the daemon could not open `/dev/uinput`.
  Its udev rule is missing (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)), or the rule is installed
  but has not reached the node yet (see [No virtual keyboard](https://github.com/gearbench/gearbench/wiki/Troubleshooting#no-virtual-keyboard) under
  "Troubleshooting"). A G915 TKL or PRO X TKL then keeps its onboard profile,
  and the Keyboard tab says so.
- Another program that drives these devices is running: the banner names
  each one found, with its process id and what to do. Once it is gone,
  `systemctl --user restart gearbench` sets each device up again.
- `config.json` or the loaded game profile's file could not be read, or one
  of them or a macro's file was edited on disk. The banner has Reload….
- A macro is running or counting down to its start. The banner has Stop.
- The Gearbench focus extension is installed but not running, so game
  profiles cannot follow every window. The banner says what game profiles
  follow without it: only X11 windows or, with no X server, the running
  programs. It also says why the extension is not running:
  - off, with Turn on, which asks GNOME Shell to enable it; a Turn on that
    GNOME Shell refuses stays on the banner with its reason
  - not loaded until you log out and back in
  - in your home folder, where GNOME's settings allow no extensions
  - failed, with GNOME Shell's error
  - not made for this GNOME
  - GNOME's extensions turned off, which the Extensions app turns on

The Mouse tab has a banner of its own, with a line for each problem the
daemon lists for a mouse:

- an onboard profile other than 1 running
- host mode that did not take or left the mouse's programmable buttons dead
- G4 to G9 unreadable from the mouse's event node
- keys arriving on the G502 X PLUS's event node in host mode (see [The
  mouse](https://github.com/gearbench/gearbench/wiki/The-mouse))
- a mouse whose node Gearbench has no permission to open, or one found that
  could not be set up, unless the tab already gives it as the reason it
  shows no mouse

The Headset tab has one too, over every headset's page, with a line for each
problem the daemon lists for a headset: one whose node Gearbench has no
permission to open, one that could not be set up, one that does not answer,
one switched off or out of range, and a second headset of the G432's family
that is not driven. Where the tab
gives one of them as the reason it shows no headset, the banner leaves that
one out.

A refused change comes back as a toast. A refusal too long for a toast shows
its first clause, or That did not work, with the whole of it behind Details.
A change the daemon refuses because `config.json`, the loaded game profile's
file or a macro's file was edited on disk, or because one of the first two
could not be read, goes on the banner with Reload… instead. The Game
profiles dialog covers that banner, so while the dialog is open the refusal
also comes back over it as a toast. While the window itself cannot read
`config.json` or the loaded game profile's file, it sends no binding,
keyboard color or keyboard effect change, Save as… or Save to M profile.
While it cannot read `config.json`, it sends no new Name for the M profile
either. Each time, it says why in a toast, and the row over the drawn
keyboard starts with "Not sent" and names the file. A device
failure is said in plain words, with the raw error behind Details, under the
words. A note too long for a toast, such as the one a mouse write gives in
host mode, shows its first sentence or clause or a short summary, with the
whole note behind Details. A dropdown entry that needs explaining has a tooltip.

## Closing the window

Closing the window waits for a change still on its way, such as a headset
setting, a mouse write, a color, a macro save, a Spatial sound action or a
switch of the G432's equalizer. A number still being typed in a row, such as
a DPI, an idle time or a band's frequency, is sent as the window closes.
Closing again closes at once. A dialog opened while it waits keeps the
window open; close the window again. A change refused then keeps the window
open, shows the reason and puts the row back. The next close asks again
about unsaved macro changes, even those you chose to discard. A change the
daemon never got, because it is not running or its socket could not be used,
keeps the window open too, under the banner that says so. So does a change
the window makes on this computer itself that fails then, with the reason
shown: a Spatial sound action, a change in the Outputs group, a volume set
on Game output, Chat output or Mic input, a switch of the computer's Noise
suppression, or a change to the G432's equalizer or a preset library. So
does a switch of Outputs, Noise suppression or the G432's equalizer with a
step that failed, such as the default output not given back or the headset's
own volume not put back, or a move on the Apps row not seen to land, with the
note that says so. A G432
equalizer change that is saved but not set on the equalizer does not keep
the window open, since the change stands. Macro changes made while it
waits are asked about before the window closes, unless a macro save or
delete is still on its way.

## The color picker

The Keyboard and Mouse tabs and a headset's Lighting group use the same
color picker, in the Color row. Under Per-key that row is titled Brush; under
Pulsar point it is First color, with a Second color row below it. Click the row to
open it: a square for saturation and value over a strip for hue, then the
Hex row and the Saved colors row. As you drag, the color shows live on the
mouse, and on a keyboard lit key by key under Static; on the G213 and a
headset it shows when you let go. A keyboard
color is saved when you let go, the
Brush only with the keys it paints.

From the keyboard, once the row is open, Tab to the square or the strip. In
the square, Left and Right move the saturation and Up and Down the value; in
the strip, the arrow keys move the hue. Each press moves 1%, or 10% with
Alt. The strip also takes Page Up and Page Down for 10%, and Home and End
for its two ends. A run of presses is one change, made when you pause, Tab
away or close the window. A screen reader reads the square and the strip as
sliders, with their values in words, and the row's swatch by its hex code.

The Hex row takes six hex digits, `#0080ff` or `0080ff`; three digits,
`#fff`, are refused.

+ in the Saved colors row keeps the current color, and a click on a saved
color applies it. Every picker shows the same list, so a color saved on the
Keyboard tab is there on the Mouse tab too. The row holds 24 colors; + on
a full row drops the oldest and names it. To remove one, right-click it, or
focus it and press Delete, Backspace, the Menu key or Shift+F10; the window
asks first. A `config.json` edited by hand to list more than 24 cannot be
read.
