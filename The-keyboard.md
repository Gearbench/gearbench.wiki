![The Keyboard tab: a G915 painted key by key](https://github.com/gearbench/gearbench/raw/v1.2.1/docs/images/keyboard.png)

This section and the ones under it cover the G915 and the Keyboard tab's
controls for every model. Each other model's section under "Keyboard models"
says what it does and lacks. For several keyboards at once, see [More than
one keyboard](#more-than-one-keyboard).

The Keyboard tab, from the top:

- while two keyboards are plugged in, a switcher that picks the keyboard the
  tab shows (see [More than one keyboard](#more-than-one-keyboard))
- the G915 group with Status and Battery
- the M profile group, with Active, Name and Reload from disk (see [Settings
  files](https://github.com/gearbench/gearbench/wiki/Settings-files))
- the Game profile group (see [Game profiles](https://github.com/gearbench/gearbench/wiki/Game-profiles))
- the Lighting group: Leader while two keyboards are plugged in, and the
  follow switch on the tab of the one that does not lead; then the Effect
  row, with Speed under Breathe, Cycle, Wave and Ripple, and Direction under
  Wave
- the Keys group, with Editing, the drawn keyboard and Bind G keys
- the color picker with its Saved colors row, Second color under Pulsar
  point, Groups, Background, Brightness, and the idle and lock switches and
  times (see [Idle, lock and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend))

The keyboard on its receiver is set up again at once when it is switched on,
and moves to its cable when that is plugged in.

## M profiles

M1, M2 and M3 on the keyboard switch between three M profiles, and the M
LEDs show which one is active. Each M profile has its own lighting, G-key
bindings, MR layer and mouse button bindings. On the Keyboard tab, the
Active row switches the M profile and the Name row renames the one shown.
`gearbench-ctl m-profile 2` does what M2 does (`profile 2`, its name in
Gearbench 1.1.0, too).

A keyboard with no M keys, such as the G515, the PRO X TKL, the G213 or the
G915 X LIGHTSPEED, has the same three M profiles. Switch them from its M
profile group or, while the keyboard is attached, from the tray icon's menu,
whose M profile submenu lists them with the active one marked. The daemon
saves the active M profile, and a game profile loaded by hand, as they
change, so logging in restores both. A game profile loads on top of the M
profile; see [Game profiles](https://github.com/gearbench/gearbench/wiki/Game-profiles).

An M profile's name cannot hold a control character (Unicode category Cc,
such as ESC or BEL) or run past 1,000 characters. The rename is refused with
the reason, and a `config.json` holding such a name cannot be read.

## G keys and the MR layer

G1 to G5 ship unbound. To bind a G key, turn on Bind G keys over the drawn
keyboard. Each G key then shows its binding under its name, `Macro: name`
for a macro, when the drawn keyboard is big enough. In a narrow window the
key shows its name alone. Its tooltip always has the whole binding.
Hovering M1 to M3, MR, Game, BT or Host says what that key does.

On other keyboards:

- A G915 TKL's or PRO X TKL's G keys are its F1 to F12, each typing its
  own F key until it is bound.
- A G515's F1 to F12 bind the same way once their hardware test passes (see
  [The G515 TKL and G515 LIGHTSPEED TKL](https://github.com/gearbench/gearbench/wiki/Keyboard-models#the-g515-tkl-and-g515-lightspeed-tkl)), with no MR layer.
- A G915 X LIGHTSPEED's G1 to G9 bind now, as G915X-G1 to G915X-G9, with no
  MR layer. While Gearbench runs, one left unbound does nothing.
- The keys of the G515's other newer relatives, the G915 X, G915 X
  LIGHTSPEED TKL, G316 X, G316 X 98, G512 X 75 and G512 X 98, wait for their
  own hardware test.

Click a G key for the Press a key dialog:

- Press what the key should send. Nothing is bound until you choose Set, so
  after a slip you can press again. Escape closes the dialog. A key still
  held as the dialog opens or closes does nothing until you let go of it.
- The dialog records the physical key, whatever your layout, Space and Enter
  included.
- Modifiers held while a key goes down are part of its binding, as
  `ctrl+f15`, spelled the same for the left or the right modifier. Other keys
  held down together bind together, in the order pressed: hold A, hold B,
  then press C, and the binding is `a+b+c`. A key let go of before the last
  one goes down is left out.
- A modifier tapped alone is the binding by itself and keeps its side:
  `shift`, `rctrl`. Two or more modifiers pressed together and released are
  the binding, each keeping its side, in the order Ctrl, Shift, Alt, Super:
  `ctrl+shift`.
- GNOME Shell keeps the release of a Super tapped alone for its Activities
  overview, so the tap binds nothing: use Choose a key… for Super alone.
- Choose a key… lists F13 to F24, the media keys, the modifiers alone,
  then the main keys, the navigation keys and the keypad. GNOME takes F13
  (Settings), F20 (mic mute) and F21 to F23 (touchpad keys), and the list
  says so; F14 to F19 and F24 are free. Each key shows its label over the
  name a binding uses, such as Print Screen over `sysrq`; the search finds
  either. The Ctrl, Shift, Alt and Super boxes, each the left-hand key, go
  with the key you pick, except a box for that same key. Shift with Left
  Shift gives `leftshift`, and Shift with Right Shift `shift+rightshift`.
  The list is how the window binds Escape and Super alone;
  `gearbench-ctl bind` binds the kernel's other key names.
- Choose a macro… binds the key to a macro. Back returns to Press a key.
- Unbind clears the key's binding. Undo, on the message that says so, binds
  it again, as it does after a binding that took another's place.

From the command line: `gearbench-ctl bind G1 volumeup`, on a G915 TKL
`gearbench-ctl bind F5 volumeup`, on a G515 `gearbench-ctl bind G515-F5
volumeup`, on a PRO X TKL `gearbench-ctl bind PROXTKL-F5 volumeup`, or on a
G915 X LIGHTSPEED `gearbench-ctl bind G915X-G5 volumeup`.

MR is a shift layer while you hold it, with its LED lit. A G key then sends
its MR binding, or its base binding when it has no MR binding. The window
has no editor for the MR layer; bind it with
`gearbench-ctl bind G1 f15 --mr` (`--shift`, its name in Gearbench 1.1.0,
does the same).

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
cannot be read, and neither can one holding any other binding the command
line refuses. A binding in either file goes in quotes: `"G1": "5"` binds the
5 key, and a file with `"G1": 5` cannot be read. In a file, G1 to G5 with no
binding are `null`, and any other key with no binding is left out, such as a
G515's `G515-F1` or a G915 X's `G915X-G1`.
`none`, `clear` and `off` unbind on the command line only. A file that gives
one of them to a keyboard's G or F key cannot be read, and neither can one
that gives a mouse button or a headset's G key `clear` or `off`. `none` is an
action of a mouse button and of a headset's G key, and the default for G9 on
the G502 models.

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
  Repeat (see [Repeat modes and limits](https://github.com/gearbench/gearbench/wiki/Macros#repeat-modes-and-limits)): a Once macro plays to its end
  and a Toggle macro ignores the release. A G key still held when you press
  MR or an M key still releases what it pressed.
- A key held by two things at once stays down until the last of them
  releases it: G1 bound to `shift` while a macro types a capital, for
  example, or two G keys.
- A screen lock, GNOME's screen blank, a suspend, or another account or a
  text console taking the screen releases whatever a G key holds, and the MR
  layer and its LED. A G key or MR still held through it does nothing until
  you release it and press it again.
- The Game Mode button is the keyboard's own Game Mode, which Gearbench
  does not touch. Game Mode turns off the Super and Menu keys: if Super does
  nothing, the Activities overview included, press the Game Mode button
  again.
- With the daemon stopped, the keyboard runs its onboard profiles. A G915's
  G1 to G5 then type F1 to F5 on M1, 1 to 5 on M2 and 6 to 0 on M3. A G915
  TKL's or PRO X TKL's F1 to F12 type F1 to F12. At a shutdown or reboot the
  daemon turns the lights off. It also leaves the keyboard off its onboard
  profiles then, unless it is a G915 TKL or PRO X TKL, and a killed daemon
  can leave it off them too. Off its onboard profiles, a G915's or G815's G
  keys type nothing. After a
  shutdown, the keys of a G515 and its newer relatives do their own jobs
  again.

## Lighting

The Effect row picks what the keyboard shows: Static, one color for the whole
keyboard; Per-key, keys painted one by one; or one of the keyboard's own
animations, Breathe, Cycle, Wave, Ripple and Pulsar point, and on the G512 X
Remind me of, Neon and Outer space. The G915 has the first four, and the
wired G515 TKL the first five. The G515's Cycle, Wave and
Ripple are its own versions of them, each checked on it on 2026-10-18.
Pulsar point is the keyboard's own animation in two colors over the whole
board. The two G515s and the G515's newer relatives have it where the
keyboard lists it, as the wired G515 TKL and the G915 X LIGHTSPEED do; it
has run on a G915 X LIGHTSPEED. Remind me of, Neon and Outer space are
three more of the keyboard's own animations over the whole board, each in
one color, on the G512 X 75 and G512 X 98 alone, where the keyboard has
Pulsar point; none of the three has run on a keyboard yet. The row lists
only the animations the keyboard has. A profile saved with an animation the keyboard
lacks shows its Static or Per-key board there, and the Effect row shows that
one. Last comes Off, where the keyboard lists it: the whole board goes dark,
painted keys too, and the profile goes to Static, so Per-key brings the
keys back. The color picker is grayed out under Off.

The lighting holds only while the daemon runs. When it stops, the keyboard
goes back to its own lighting, except at a shutdown or reboot: then the
daemon turns its lights off (see [Idle, lock and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend)).

`gearbench-ctl effect` takes `static`, `breathe`, `cycle`, `wave`, `ripple`,
`pulsar-point`, `remind-me-of`, `neon`, `outer-space` or `disabled`, each one
the keyboard has. `gearbench-ctl status` lists the ones the keyboard that
leads has on its `effects` line, and an effect a keyboard lacks is refused,
naming the effects that keyboard has. `gearbench-ctl effect static` brings
back whichever of Static and Per-key the profile was on.
`gearbench-ctl effect disabled` turns the keyboard black, with a Per-key
layout's painted keys, or a Per-area layout's areas, still showing, and the
window draws the profile's Static color and background as black: the Effect
row says Off on a Static profile and Per-key on a Per-key one. Choosing
an animation with a color, Breathe or Ripple among them, then runs it in the
profile's stored Static color and moves the picker to it. Static then comes
back in that color.

Breathe, Cycle, Wave and Ripple show a Speed slider, slower to the left. Its
subtitle is the length of one cycle in milliseconds, as `gearbench-ctl
effect --speed` takes it: 100 to 1000 for ripple, and 1000 to 20000 for the
other three. The defaults are 2100 for cycle and wave, 1000 for ripple, and
3000 for breathe. An effect set without `--speed` runs at the speed saved
for it, or the default. Pulsar point and the G512 X's three have no speed:
the keyboard runs them at its own pace, so they show no Speed slider, and
`--speed` with one of them is refused.

Wave also has a Direction row, horizontal until you choose one. Each
keyboard but the G213 Prodigy takes six directions: Left to right, Right to
left, Top to bottom, Bottom to top, From the center out and From the edges
in (`--direction horizontal`, `reverse-horizontal`, `vertical`,
`reverse-vertical`, `center-out` and `center-in`). The G213 takes all but
Top to bottom and Bottom to top. All six have been checked on the G915 and
on a wired G515 TKL.

Breathe, ripple and the G512 X's three run in the Static color, which the
picker sets. Cycle and wave have no color, and the picker is grayed out. The G915's logo waves with
the keys under wave, and stays steady in the Static color under ripple. On
the G915 X LIGHTSPEED the logo joins both, waving with the keys under wave
and rippling with them under ripple.
Pulsar point runs in two colors: the picker, titled First color, sets the
Static color, and a second picker, the Second color row, sets the other,
magenta until you choose one
(`gearbench-ctl effect pulsar-point --second-color '#00b8fc'`). It opens
as the First color does, with the same square, Hex row and saved colors,
and sends its color when you let go. When the
keyboard dims, Pulsar point runs at half its brightness in the same two
colors, and the G512 X's three at half theirs in the same color. Each profile
saves its mode, the speed of each animation that has one, wave's direction
and Pulsar point's second color.

The drawn keyboard shows the animation the keyboard runs, close to it but
not frame for frame, at the speed the Speed row sets where it shows. Breathe
fades in and out in its color, Cycle runs the whole board through every
color, and Wave rolls
the colors across the board in its direction. Ripple spreads a ring of its
color across the board from each key you click on the drawn keyboard or type
while the window has focus. Pulsar point keeps W, A, S and D in its first
color, and every other key shows its second, brightening and dimming in a
wave from left to right, never dark, as a G915 X LIGHTSPEED runs it. Remind
me of, Neon and Outer space show their color twinkling over the board: how
those three look on a keyboard has not been checked yet, so their drawing
is a guess. The logo
does what the keyboard's does, and on the G213 Prodigy each of its five
areas shows one color. The drawing runs only while the window is on screen
with the Keyboard tab shown. With animations turned off in the desktop's
settings, it shows one still frame in the effect's colors. A screen reader hears
which effect the drawn keyboard shows, in which colors, and its speed where
it has one; its keys give their names.

## Painting keys

Under Per-key the drawn keyboard is editable, and the picker is titled
Brush:

- Left-click a key to paint it, and right-click to clear it back to the
  background. Drag to paint every key you cross, and right-drag to clear
  them. Each key lights on the keyboard as the pointer reaches it, and the
  drag is saved once, when you let go.
- Groups paints a set of keys in one click: WASD, Interface (Tab, M, Esc and
  Enter), Combat (E, F, R, V, Q and G), Numbers, F keys, G keys, Modifiers,
  Arrows, Keypad, Media, Logo, and All keys, which is every key with a light
  but the logo.
- Sample gives the brush the color of the next key you click: the key's own
  color, or the background for an unpainted key. That click paints nothing,
  and Sample turns itself off after it. Escape or a second click on Sample
  cancels it. While it waits, no click, drag or key clears a key.
- Sample and Groups show under Per-key only, and not while Bind G keys is
  on.
- Background sets what an unpainted key shows, apart from the brush. Use
  brush color gives it the brush's color, and Black leaves unpainted keys
  unlit.
- The Editing row over the drawn keyboard says which profile the edits go to.

From the keyboard, the drawn keyboard is one Tab stop. The arrow keys move
between keys, and Space or Enter does what a click does. Shift with the
arrows paints the key you start on and each key you move to, as a drag does,
saved when you release Shift or move the focus off the drawn keyboard. With
Sticky Keys on, Shift and then one arrow paints two keys. They are taken to
be saved as you release the arrow, which has not been tested; if they are
not, the next arrow without Shift saves them. Delete, Backspace, the Menu
key and Shift+F10 clear the focused key. A screen reader reads the drawn keyboard as a group named
Keyboard. Each key gives its name and its color, or with Bind G keys on, what
its tooltip says.

Static and the animations hide the painted keys and the background, and keep
both: switch back to Per-key and the layout comes back, after a restart too.
Static comes back in its own Static color. `gearbench-ctl color` sets the
background under Per-key with no animation running and the Static color
otherwise. Under cycle, wave or `disabled` the keyboard does not show it.
`gearbench-ctl config` shows each M profile's mode, how many painted keys it
holds, and its background when that differs from its Static color.

## Brightness

The Brightness row, or `gearbench-ctl brightness`, sets the backlight,
rounded down to a level the firmware keeps: on the G915, 0, 12, 25, 50 or
100%. The keyboard's own brightness key works too, and the daemon saves the
level it sets. On a G515 that is FN+F8, which steps through 100, 50, 25, 13
and 0%.

A G515 TKL and a G915 X LIGHTSPEED keep their brightness when switched off,
and the G515 LIGHTSPEED TKL is taken to do the same. So Gearbench sends one
of them a level only when the level changes. The 13% that a G515's FN+F8 or
a G915 X LIGHTSPEED's Brightness button sets stays 13%; the Brightness row
shows it as 12%.

When one of them connects, Gearbench reads the level the keyboard holds and
keeps it in place of the one it saved. So a level set with the keyboard's
own key while Gearbench was not running shows in the Brightness row. A level
you set in Gearbench while the keyboard was away or switched off is sent to
it instead. A keyboard that follows another takes that keyboard's level.
Once it stops following, it goes back to its own level, even if it was
switched off in between: Gearbench does not mistake the level it gave the
keyboard for one set with the keyboard's key. Gearbench forgets that level
when it restarts. So a keyboard that connects after a restart, not
following, can keep the level of the keyboard it followed as its own.
Gearbench also reads and keeps the level of each of the G515's other newer
relatives, the G915 X, the G915 X LIGHTSPEED TKL and the G316 X and G512 X
models, when it connects. Whether they keep their brightness when switched
off is not known.

A mouse that follows the keyboard takes its brightness too (see [Lighting
and following the keyboard](https://github.com/gearbench/gearbench/wiki/The-mouse#lighting-and-following-the-keyboard)). Each keyboard model keeps its own brightness.
One that has none starts at the level of the first model that has one, in
the order its lighting is copied in (see [More than one keyboard](#more-than-one-keyboard)), or at 50%.

## The FN keys

On a G515 TKL, while you hold FN, its media and brightness keys turn white:
F8 to F12, PrtSc, ScrLk and Pause, and FN itself. Every
other key keeps its color, and letting go of FN puts the board back. Under
an animation, holding FN pauses it: the board shows the profile's Static
color under the white keys, and the animation starts again from the
beginning when you let go. FN wakes a dimmed board, as any key does, and a
board whose lights are off stays dark. The keys do what they always do:
the keyboard plays, stops and skips tracks, changes the volume and steps the
brightness itself. This has been tested on a wired G515 TKL. The G515
LIGHTSPEED TKL is taken to work the same, and none of it has been tested on one.

The G515's newer relatives light their FN keys the same way, each its own:
F2 to F4, its onboard profiles, on the three G915 X models; F7 to F12 on
the G316 X; and on the G512 X, the keys whose caps print a second function,
the backtick and 1 to 3, F3 to F12 and, on the 75, Print Screen, Page Up
and Page Down. It has been tested on a G915 X LIGHTSPEED, and on none of the
others yet.

A G915 X LIGHTSPEED tells Gearbench that FN is held only while its custom
assignments are on, and each of these keyboards, the G515s included, is
taken to do the same: while they are off, its FN keys do not light. When
FN+F1 turns them off, the FN keys go back to the profile's colors at once.

To see FN, Gearbench has each of these keyboards send it Ctrl, Shift, Alt,
Super and FN as you press them. For what that lets other programs read, see
[The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules).

The G915 TKL handles its FN key inside the keyboard and tells the computer
nothing while it is held, so its keys do not light. The PRO X TKL LIGHTSPEED
does not tell Gearbench when FN is held, so its keys do not light either.
The G915, the G815 and the G213 Prodigy have no FN key.

## More than one keyboard

Gearbench drives every keyboard plugged in at once, one of each model. One
of them leads: the other shows its lighting at its brightness unless set to
keep its own, and a mouse can follow it. The M keys of either keyboard switch
the M profile of both; MR shifts the G keys of its own keyboard alone. The
keyboards dim together (see [Idle, lock and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend)). When the daemon starts
with more than one keyboard plugged in and switched on, it sets them up in
this order: the G915, the wired G515 TKL, the G515 LIGHTSPEED TKL, the G915
TKL, the G815, the PRO X TKL LIGHTSPEED, the G515's newer relatives and the
G213 Prodigy. The first leads unless another keyboard plugged in is picked
to lead.

A keyboard switched off with its receiver plugged in is set up once it is
switched on. Gearbench listens for it and asks it again 10 seconds after,
then 20, 40 and 80 seconds, then every 2 minutes, so a keyboard that stays
off does not slow the other one's keys. The Leader row grays out a keyboard
switched off, with Switched off under its name. `gearbench-ctl sync-keyboard`
still picks it, and it leads once it is switched on. The daemon leaves a
G915 TKL on its onboard profile while it has no virtual keyboard or while
another account or a text console has the screen. It sets the keyboard up
once that ends and drives the other keyboard meanwhile. If you pick such a
keyboard in the Leader row then, it leads once it is set up, and the tab
says so. While a picked keyboard is plugged in, the Leader row shows it even
before it leads; picking the other one there picks that one in its place.

While two keyboards are plugged in, the switcher at the top of the Keyboard
tab has a button for each. It picks the keyboard the tab shows and changes:
its status, its lighting and its board. The rest of the tab, the M profile,
game profiles and the idle settings, is both keyboards'. A pick in the
window changes nothing `gearbench-ctl` does: a command with no `--keyboard`
acts on the leader, except `probe`, which reads the first keyboard that
answers. A keyboard switched off with its receiver plugged in keeps its
button, grayed out with "Switched off" under its name; it can be picked once
it is switched on.

![The top of the Keyboard tab with two keyboards plugged in: the G915 grayed and switched off, the G515 TKL connected](https://github.com/gearbench/gearbench/raw/v1.2.1/docs/images/keyboard-switcher.png)

Each M profile and each game profile keeps its lighting for each keyboard
model, the same on its cable and its receiver. The fourteen models are the
G915, the wired G515 TKL, the G515 LIGHTSPEED TKL, the G915 TKL, the G815,
the PRO X TKL LIGHTSPEED, the G515's seven newer relatives (the G915 X, G316
X and G512 X models) and the G213 Prodigy. A keyboard with no lighting of its
own in a profile shows another model's, cut to what it can show. An effect it
lacks shows as Static or Per-key, whichever the copied lighting was on
before that effect, and only the keys it has are painted. It copies the
leader, the keyboard the mice follow, which is the first of these that
applies:

1. the one picked in the Leader row or with `gearbench-ctl sync-keyboard`,
   while it is connected
2. of those connected, the one connected first since the daemon started
3. with none connected, the one picked, or, with none picked, the one
   connected first

A keyboard that is not plugged in, or the keyboard connected first, is
picked with `gearbench-ctl sync-keyboard`. Where the leader has no lighting
in the profile either, the keyboard copies a model with the same keys as its
own, else the first of the fourteen models above with lighting in the
profile. A profile with no keyboard's lighting in it shows the default
lighting: Static in Gearbench's default color, `#0080ff`.

With two keyboards connected, the one that does not lead follows the leader
while its follow switch is on (below). It shows the leader's lighting in
place of its own, cut the same way to what it can show, at the leader's
brightness. A change to the leader's lighting or brightness then shows on
both, and the brightness key of either keyboard sets both. Its own lighting
stays in the profile. With none connected, the mouse shows the leader's
lighting and brightness.

Each keyboard model has a follow switch, on until you turn it off. On the
tab of a keyboard that does not lead, it is Follow the G915 (named for the
leader) in the Lighting group. From a terminal,
`gearbench-ctl keyboard-follow off --keyboard c358` turns it off for the G515
TKL, by its id; its name, `"G515 TKL"`, names it too. While the switch is
on, that keyboard's Effect, color, Background and Brightness rows are grayed
out, as a following mouse's color rows are, and its board takes no paint.
Bind G keys still works. With the switch off, that keyboard shows its own lighting
at its own brightness while another leads. The leader's changes leave it
alone unless it shows a copy of the leader's (below). `gearbench-ctl color`,
`effect`, `brightness` and `preview` act on the keyboard that leads; with
`--keyboard` they act on the one named. A change for a keyboard that follows
is saved for it, and the reply says so. It shows once the keyboard stops
following, or at once where the leader shows a copy of its lighting.

Connecting a keyboard saves no copy. The first change you make on it saves
the copy, with your change, for that keyboard alone; the other models'
lighting stays as it was. Until then it shows each change to the lighting it
copies at once; while it leads, so does a mouse that follows it. A change
made while no keyboard is connected goes to the leader. Before the daemon
has found a keyboard, switched on or not, it refuses a lighting or
brightness change with a message to connect a keyboard.
