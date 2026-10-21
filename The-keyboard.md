![The Keyboard tab](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/keyboard.png)

The Keyboard tab, from the top: while two keyboards are plugged in, a
switcher that picks the keyboard (see [One keyboard's lighting, another's](#one-keyboards-lighting-anothers));
the G915 group with Status and Battery; the
M profile group, with Active, Name and Reload from disk (see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files)); the
Game profile group (see [Game profiles](https://github.com/gearbench/gearbench/wiki/Game-profiles)); the Lighting group's Mode row,
with Speed under an animation and Direction under Wave; the drawn keyboard,
with Map G keys; then the color picker with its Saved colors row, Groups,
Background, Brightness, and the switches and times of "Idle, lock and
suspend".

The keyboard on its receiver is set up again at once when it is switched on,
and moves to its cable when that is plugged in.

A G515 TKL keyboard, the wired one or the G515 LIGHTSPEED TKL on its cable,
works too. The wired one has been tested on the hardware (2026-10-17 and
2026-10-18), and the LIGHTSPEED one has not. Gearbench drives one keyboard
at a time. With two plugged in, it connects the model the mouse follows (see
[One keyboard's lighting, another's](#one-keyboards-lighting-anothers)), and until one is chosen or connected,
a G915 or its receiver comes first. A keyboard switched off with its
receiver plugged in counts as unplugged: the other one is connected
meanwhile, when Gearbench starts too. So does a G915 TKL the daemon leaves
on its own profile because it has no virtual keyboard: once it can be set
up, it replaces the other only if it is the one picked. Picking the other at
the top of the Keyboard tab, or with `gearbench-ctl sync-keyboard`, while
both are plugged in, hands the one connected back to its own profile and
connects it at once.
A G915 TKL the daemon would leave on its own profile is the exception: with
no virtual keyboard, or while another account or a text console has the
screen, the one connected stays until that ends. Plugged in later while
another is connected, the one picked replaces it the same way: the daemon
looks for it every 2 seconds. Picked while it is
switched off with its receiver plugged in, it replaces the one connected
once it is switched on, and `gearbench-ctl sync-keyboard` says so: "The G915
is driven once it is switched on." With none picked, one plugged in while
another is connected waits until that one is unplugged.

![The top of the Keyboard tab with two keyboards plugged in: the G915 grayed and switched off, the G515 TKL connected](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/keyboard-switcher.png)

The G515 has no G keys, M keys or MR, so its tab draws its own 87 keys and
Game Mode, with no Map G keys. Groups leaves out G-keys, Keypad, Media and
Logo. Its M profiles are switched from the M profile group and the tray
icon's menu (see [M profiles](#m-profiles)). The wired G515 has no battery, so its group
has no Battery row and the tray menu no battery line for it. A profile can
hold a color for a key the G515 lacks, such as the logo, a media key, the
keypad or a G key. That color stays in the profile and is not sent to the
keyboard.

The G515 LIGHTSPEED TKL works through its receiver too, on a node of its own
that its udev rule grants. Its group has a Battery row with the percentage
the keyboard reports, and it gets the G915's low-battery notices (see [Low
battery](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices#low-battery)). A cable plugged in moves it to its cable. That node also carries
what is typed on the keyboard, so with the rule installed a program you run
can read what you type on the G515. Gearbench drops those reports unread.

A G915 TKL, on its cable or its receiver, works too. It was built from its
firmware, the key layout G HUB draws for it and published listings of its
features. None of it has run on a G915 TKL yet. The G913 TKL has the same
ids and is taken for one. A G915 or a G515 plugged in comes first, unless
the G915 TKL is the model the mouse follows.

The G915 TKL's tab draws its own keys, with its logo, media keys and
brightness button, and Groups leaves out G-keys and Keypad. Its G1 to G12
are its F1 to F12. These type only through the keyboard's own profile, so
while the daemon runs it types them itself, through its virtual keyboard.
Each one binds as the G915's G keys do, with Map G keys, on the MR layer and
in a game profile. It types its own F key until it is bound; unbinding it
brings that back. They bind under their own names, F1 to F12, so a binding
made for the G915's G1 leaves the G915 TKL's F1 typing F1.

While the daemon has no virtual keyboard, because it cannot open
`/dev/uinput`, it leaves the keyboard on its own profile, so F1 to F12 work.
It then drives none of the keyboard's lighting or keys, and
`gearbench-ctl status`, the tray and the Keyboard tab say why. Once the
daemon can open `/dev/uinput`, the keyboard is set up within about 30
seconds. Its M1 to M3, printed under F1 to F3, switch M profiles as on the
G915; how the keyboard sends them has not been checked. When the daemon
stops, at a shutdown or reboot too, it hands the keyboard back to its own
profile, and F1 to F12 type as before. A daemon stopped without that, by a
crash or a kill, leaves F1 to F12 typing nothing until it starts again or
the keyboard is switched off and on. While another account or a text console
has the screen, the daemon hands the keyboard back the same way, so F1 to
F12 type there. It sets the keyboard up again once your session is back.

Nothing is written to the G915 TKL's onboard memory, and over Bluetooth it
is not driven. Linux 7.3 or later, going by the kernel's source, gives the
keyboard a node of its own behind its receiver. That node also carries what
is typed on the keyboard, so with its udev rule installed a program you run
can read what you type on the G915 TKL. Gearbench drops those reports
unread. A color a profile holds for the keypad or a G key stays in the
profile and is not sent to the keyboard.

A G815, on its cable, works too, and the G813, which has the same id, is
taken for one. It was built from published listings and logs of its features
and its quick-start guide. None of it has run on a G815 yet. A G915, a G515
or a G915 TKL plugged in comes first, unless the G815 is the model the mouse
follows. It works as the G915 does: G1 to G5 and their MR layer bound in the
same way, M1 to M3, the same lighting, effects and brightness, and every key
a G915 profile paints. Its tab draws the G915's keys with its own top row,
Game Mode and Brightness where the G915 has LIGHTSPEED and Bluetooth. The
G815 has no battery, so its tab has no Battery row. Its control interface
also carries what is typed on it, so with its udev rule installed a program
you run can read what you type on the G815. Gearbench drops those reports
unread. Nothing is written to its onboard memory. Whether it dims by itself
after its idle time has not been checked.

## M profiles

M1, M2 and M3 on the keyboard switch between three M profiles, and the M
LEDs show which one is active. Each M profile has its own lighting, G-key
bindings, MR layer and mouse button bindings. On the Keyboard tab, the
Active row switches the M profile and the Name row renames the one shown.
`gearbench-ctl profile 2` does what M2 does.

A keyboard with no M keys, the G515, has the same three M profiles. Switch
them from its M profile group or, while the keyboard is attached, from the
tray icon's menu, whose M profile submenu lists them with the active one
marked. The daemon saves the active M profile, and a game profile loaded by
hand, as they change, so logging in restores both. A game profile loads on
top of the M profile; see [Game profiles](https://github.com/gearbench/gearbench/wiki/Game-profiles).

An M profile's name cannot hold a control character (Unicode category Cc,
such as ESC or BEL) or run past 1,000 characters. The rename is refused with
the reason, and a `config.json` holding such a name does not load.

## G keys and the MR layer

G1 to G5 ship unbound. A G915 TKL's G keys are its F1 to F12, each typing
its own F key until it is bound. To bind one, turn on Map G keys over the
drawn keyboard. Each G key then shows its binding under its name,
`Macro: name` for a macro, when the drawn keyboard is big enough to fit it.
In a narrow window the key shows its name alone. Its tooltip always has the
whole binding, and hovering M1 to M3, MR, Game, BT or Host says what that
key does. Click a G key for the Press a key dialog:

- Press what the key should send. Nothing is bound until you choose Set, so
  after a slip you can press again. Escape closes the dialog. A key still
  held as the dialog closes does nothing in the window until you let go of
  it.
- The dialog records the physical key, whatever your layout, Space and Enter
  included.
- Modifiers held while a key goes down are part of its binding, `ctrl+f15`,
  spelled the same for the left or the right modifier. Other keys held down
  together bind together, in the order pressed: hold A, hold B, then press
  C, and the binding is `a+b+c`. A key let go of before the last one goes
  down is left out.
- A modifier tapped alone is the binding by itself and keeps its side:
  `shift`, `rctrl`. Two or more modifiers pressed together and released are
  the binding, each keeping its side, in the order Ctrl, Shift, Alt, Super:
  `ctrl+shift`.
- GNOME Shell keeps the release of a Super tapped alone for its Activities
  overview, so the tap binds nothing. Pick Super alone from the list.
- Choose from a list… lists F13 to F24, the media keys, the modifiers alone,
  then the main keys, the navigation keys and the keypad. GNOME takes F13
  (Settings), F20 (mic mute) and F21 to F23 (touchpad keys), and the list
  says so; F14 to F19 and F24 are free. Each key shows its label over the
  name a binding uses, Print Screen over `sysrq`, and the search finds
  either. The Ctrl, Shift, Alt and Super boxes, each the left-hand key, go
  with the key you pick, except a box for that same key. Shift with Left
  Shift gives `leftshift`, and Shift with Right Shift `shift+rightshift`.
  The list is how the window binds Escape and Super alone;
  `gearbench-ctl bind` binds the kernel's other key names.
- Use a macro… binds the key to a macro. Back returns to Press a key.
- Unbind clears the key's binding.

From the command line: `gearbench-ctl bind G1 volumeup`, or on a G915 TKL
`gearbench-ctl bind F5 volumeup`.

MR is a shift layer while you hold it, with its LED lit. A G key then sends
its MR binding, or its base binding when it has no MR binding. The window
has no editor for the MR layer; bind it with
`gearbench-ctl bind G1 f15 --shift`.

## Binding syntax

A binding is a key name with optional modifiers: `f15`, `volumeup`,
`ctrl+shift+f5`, `rsuper+f15`. A modifier alone is a binding too: `shift`,
`ctrl`, `alt`, `super`, or the right-hand `rshift`, `rctrl`, `ralt` and
`rsuper`. So are several keys, `a+b+c` or `ctrl+a+b`: the keys go down in
the order the binding names them and come up in reverse.

In a binding or a macro, once Print Screen goes down with Alt held, a key
other than Alt, Shift or Print Screen is left up until Alt comes up. The `b`
of `alt+sysrq+b` is one such key: Linux would take it as a magic SysRq
command, and on Ubuntu `b` restarts the computer at once, without saving
your work. The journal names the key left up. Alt with Print Screen alone
still goes through. A G key or mouse button bound to `alt+sysrq+b`, or a
macro's `key_down` step of it, still holds Alt and Print Screen. A macro's
`key` step of it presses none of its keys.

A binding names each key once, so `a+a` is refused. A `+` needs a key on
each side, so `ctrl++` is refused too: the plus key is `shift+equal` on a US
layout, or `kpplus` on the keypad. `macro:NAME` runs a macro, and is refused
when the name holds a control character or runs past 1,000 characters.
`none`, `clear` or `off`, in any case, clears a G key with
`gearbench-ctl bind` and a mouse button with `gearbench-ctl mouse-bind`.

No name binds the Clear key, `key_clear` included, since it is too easily
confused with `clear`. A `config.json` or game profile file that binds it
does not load, and neither does one holding any other binding the command
line refuses. A binding in either file goes in quotes: `"G1": "5"` binds the
5 key, and a file with `"G1": 5` does not load. In a file, a G key with no
binding is `null`, and a G915 TKL's F key with no binding is left out.
`none`, `clear` and `off` unbind on the command line only. A file that gives
one of them to a G key does not load, and neither does one that gives a
mouse button `clear` or `off`. `none` is a mouse button's action, and the
default for G9 on the G502 models.

Key names are the kernel's, from a copy of its key table taken from Linux
7.0. Where `/usr/include/linux/input-event-codes.h` is installed (package
`linux-libc-dev`), it adds the names a newer kernel defines; bindings and
macros do not need it. `gearbench-ctl keys` lists them,
`gearbench-ctl keys volume` the ones that match, and
`gearbench-ctl keys --modifiers` the modifiers. The list spells a name as
the kernel does, `KEY_VOLUMEUP`. A binding takes it in any case, with or
without the `KEY_`, so `volumeup` is the same key. The same bindings and
macros work on the mouse's G4 to G9.

## How the keys behave

- A G key bound to a key holds it as long as you hold the G key, so it can
  walk, crouch or push to talk. One bound to a macro follows the macro's
  Repeat mode (see [Repeat modes and limits](https://github.com/gearbench/gearbench/wiki/Macros#repeat-modes-and-limits)): a Once macro plays to its end
  and a Toggle macro ignores the release. A G key still held when you press
  MR or an M key still releases what it pressed.
- A key held by two things at once stays down until the last of them
  releases it: G1 bound to `shift` while a macro types a capital, for
  example, or two G keys.
- A screen lock, GNOME's screen blank, a suspend, or another account or a
  text console taking the screen releases whatever a G key holds, and the MR
  layer and its LED. A G key or MR still held through it does nothing until
  you release it and press it again.
- The Game key is the keyboard's own Game Mode, which Gearbench does not
  touch. Game Mode turns off the Super and Menu keys: if Super does nothing,
  the Activities overview included, press the Game key again.
- With the daemon stopped, the keyboard runs its onboard profiles. A G915's
  G1 to G5 then type F1 to F5 on M1, 1 to 5 on M2 and 6 to 0 on M3. A G915
  TKL's F1 to F12 type F1 to F12. At a shutdown or reboot the daemon turns
  the lights off and, but for a G915 TKL, leaves the keyboard off its
  onboard profiles, and a killed daemon can leave it off them too. Off
  them, its G keys type nothing.

## Lighting

The Mode row picks what the keyboard shows: Static, one color for the whole
keyboard; Per-key, keys painted one by one; or one of the keyboard's own
animations, Breathe, Cycle, Wave and Ripple. The G915 and the wired G515 TKL
have all four. The G515's Cycle, Wave and Ripple are its own versions of
them, each checked on it on 2026-10-18. The row lists only the animations
the keyboard has. A profile saved with an animation the keyboard lacks shows
its Static or Per-key board there, and the Mode row shows that one.

The lighting holds only while the daemon runs. When it stops, the keyboard
goes back to its own lighting, except at a shutdown or reboot: then the
daemon turns its lights off (see [Idle, lock and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend)).

`gearbench-ctl effect` takes `static`, `breathe`, `cycle`, `wave`, `ripple`
or `disabled`, each one the keyboard has. `gearbench-ctl status` lists them
on its `effects` line, and an effect the keyboard lacks is refused with that
list. `gearbench-ctl effect static` brings back whichever of Static and
Per-key the profile was on. `gearbench-ctl effect disabled` turns the
keyboard black, with a Per-key layout's painted keys still showing, and the
window draws the profile's Static color and background as black. Choosing
Breathe or Ripple then runs the animation in the profile's stored Static
color and moves the picker to it. Static then comes back in that color.

An animation shows a Speed slider, slower to the left. Its subtitle is the
length of one cycle in milliseconds, as `gearbench-ctl effect --speed` takes
it: 1000 to 20000 for breathe, cycle and wave, and 100 to 1000 for ripple.
The defaults are 3000 for breathe, 2100 for cycle and wave, and 1000 for
ripple. An effect set without `--speed` runs at the speed saved for it, or
the default.

Wave also has a Direction row, horizontal until you choose one. Each
keyboard takes six directions: Left to right, Right to left, Top to bottom,
Bottom to top, From the center out and From the edges in
(`--direction horizontal`, `reverse-horizontal`, `vertical`,
`reverse-vertical`, `center-out` and `center-in`). All six have been checked
on the G915 and on a wired G515 TKL.

Breathe and ripple run in the Static color, which the picker sets. Cycle and
wave have no color, and the picker is grayed out. The G915's logo waves with
the keys under wave, and stays steady in the Static color under ripple. Each
profile saves its mode, each animation's speed and wave's direction.

## Painting keys

In Per-key mode the drawn keyboard is editable, and the picker is titled
Brush:

- Left-click a key to paint it, and right-click to clear it back to the
  background. Drag to paint every key you cross, and right-drag to clear
  them. Each key lights on the keyboard as the pointer reaches it, and the
  drag is saved once, when you let go.
- Groups paints a set of keys in one click: WASD, Interface (Tab, M, Esc and
  Enter), Combat (E, F, R, V, Q and G), Numbers, F-keys, G-keys, Modifiers,
  Arrows, Keypad, Media, Logo, and All keys, which is every key with a light
  but the logo.
- Sample gives the brush the color of the next key you click: the key's own
  color, or the background for an unpainted key. That click paints nothing,
  and Sample turns itself off after it. Escape or a second click on Sample
  cancels it. While it waits, no click, drag or key clears a key.
- Sample and Groups show in Per-key mode only, and not while Map G keys is
  on.
- Background sets what an unpainted key shows, apart from the brush. Use
  brush color gives it the brush's color, and Black leaves unpainted keys
  unlit.
- The row over the drawn keyboard says which profile the edits go to.

From the keyboard, the drawn keyboard is one Tab stop. The arrow keys move
between keys, and Space or Enter does what a click does. Shift with the
arrows paints the key you start on and each key you move to, as a drag does,
saved when you release Shift or move the focus off the drawn keyboard. With
Sticky Keys on, Shift and then one arrow paints two keys, saved as you
release the arrow. Delete, Backspace, the Menu key and Shift+F10 clear the
focused key. A screen reader reads the drawn keyboard as a group named
Keyboard. Each key gives its name and its color, or with Map G keys on, what
its tooltip says.

Static and the animations hide the painted keys and the background, and keep
both: switch back to Per-key and the layout comes back, after a restart too.
Static comes back in its own Static color. `gearbench-ctl color` sets the
background in Per-key mode with no animation running and the Static color
otherwise. Under cycle, wave or `disabled` the keyboard does not show it.
`gearbench-ctl config` shows each M profile's mode, how many painted keys it
holds, and its background when that differs from its Static color.

## Brightness

The Brightness row, or `gearbench-ctl brightness`, sets the backlight,
rounded down to a level the firmware keeps: on the G915, 0, 12, 25, 50 or
100 %. The keyboard's own brightness key works too, and the daemon saves the level it
sets. A mouse synced to the keyboard follows the brightness (see [Lighting
and color sync](https://github.com/gearbench/gearbench/wiki/The-mouse#lighting-and-color-sync)). Each keyboard model keeps its own brightness. One that has
none starts at the level of the first model that has one, in the order its
lighting is copied in (below), or at 50 %.

## One keyboard's lighting, another's

Each M profile and each game profile keeps its lighting for each keyboard
model, the same on its cable and its receiver: the G915, the wired G515 TKL,
the G515 LIGHTSPEED TKL, the G915 TKL and the G815 are five models. A
keyboard with no lighting of its own in a profile shows another model's, cut
to what it can show: an effect it lacks shows as Static or Per-key,
whichever the copied lighting was on before that effect, and only the keys
it has are painted. It copies the model the mice follow: the
one picked with the switcher at the top of the Keyboard tab, or with
`gearbench-ctl sync-keyboard`, or with none picked the keyboard connected
first since the daemon started. The switcher shows while two keyboards are
plugged in, with a button for each; a keyboard that is not plugged in, or
the keyboard connected first, is picked with `gearbench-ctl sync-keyboard`.
A keyboard switched off with its receiver plugged in keeps its button,
grayed out with "Switched off" under its name, and can be picked once it is
switched on. While the window shows, Gearbench asks each keyboard it does
not drive whether it answers, every 2 to 3 seconds.
Where the model followed has no
lighting in the profile either, it copies a model with the same keys, else
the first of the G915, the wired G515 TKL, the G515 LIGHTSPEED TKL, the G915
TKL and the G815 that has lighting in the profile. A profile with no
keyboard's lighting in it shows the default lighting: Static in Gearbench's
default color, `#0080ff`. The daemon drives one keyboard at a time, and the
mouse follows the one connected. With two plugged in, the daemon connects the
model the mouse follows, and a new choice hands the one connected back, as
the daemon's stop does, and connects the one chosen at once if it is switched
on, a G915 TKL once the daemon can type its F1 to F12, as it does when the one
chosen is plugged in beside another; with none connected, the mouse shows that
model's lighting and brightness.

Connecting a keyboard saves no copy. The first change you make on it saves
the copy, with your change, for that keyboard alone; the other models'
lighting stays as it was. A change made while no keyboard is connected goes
to the keyboard connected last since the daemon started, so the mouse shows
it then only where that keyboard is the model it follows. Before any has been
connected, a lighting or brightness change is refused, with a message to
connect a keyboard.
