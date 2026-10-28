"The keyboard" covers the G915 and the Keyboard tab's controls; each other
keyboard model's section is here. With more than one keyboard plugged in,
"More than one keyboard" says which is set up first and leads.

## The G515 TKL and G515 LIGHTSPEED TKL

Both G515 TKL keyboards work: the wired one, and the G515 LIGHTSPEED TKL on
its cable. The wired one has been tested on the hardware (2026-10-17 and
2026-10-18); the LIGHTSPEED one has not.

The G515 has no G keys, M keys or MR, so its tab draws its own 87 keys and
Game Mode. Groups leaves out G keys, Keypad, Media and Logo. You switch its
M profiles from the M profile group and the tray icon's menu (see [M
profiles](https://github.com/gearbench/gearbench/wiki/The-keyboard#m-profiles)). The wired G515 has no battery, so its group has no Battery row
and the tray menu no battery line for it. A profile can hold a color for a
key the G515 lacks, such as the logo, a media key, the keypad or a G key.
That color stays in the profile and is not sent to the keyboard.

The G515's F1 to F12 do not bind yet: binding them takes a setting written
to the keyboard, which has not been tested on the hardware. For now its tab
has no Bind G keys, its Custom assignments row says the bindings wait for a
test and the F keys type their own keys. `gearbench-ctl bind G515-F1 volumeup`
saves a binding meanwhile and says so.

Once that test passes, they bind as a G915 TKL's do, under names of their
own, G515-F1 to G515-F12, so a binding made for a G915 TKL's F1 stays on
that keyboard. Gearbench sets each bound F key to report to it and runs the
binding; every other F key types its own key. The keyboard keeps what
Gearbench set until it loses power. Gearbench sets every F key back when it
stops, and while another account or a text console has the screen.

A shortcut on the keyboard, such as FN+F1, turns its custom assignments off
and on. While they are off, bound F keys type their own keys. Once its F
keys bind, the tab's Custom assignments row says On or Off, with the
shortcut that turns them the other way. Each turn brings a notice, "G515
TKL: custom assignments off" or "on", with the shortcut that turns them back
under it. Once its F keys bind, the notice also says what the bound ones do
until then (see [Custom assignments](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices#custom-assignments) under "Battery and DPI notices"). The
tab's Game Mode row says whether Game Mode is on. The keyboard tells
Gearbench only when its Game Mode button is pressed. So the row says Game
Mode is not known until you press the button after Gearbench last set the
keyboard up, as when the daemon starts or the keyboard is switched on or
moves to its cable. `gearbench-ctl status` says both.

The G515 LIGHTSPEED TKL works through its receiver too, on a node of its own
that its udev rule grants. Its group has a Battery row with the percentage
the keyboard reports, and it gets the G915's low-battery notices (see [Low
battery](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices#low-battery)). A cable plugged in moves it to its cable. With its udev rule
installed, any program you run can read what you type on it through that
node; Gearbench drops those reports unread (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)).

## The G915 TKL

A G915 TKL, on its cable or its receiver, works too. It was built from its
firmware, the key layout G HUB draws for it and published listings of its
features. None of it has been tested on a G915 TKL yet. The G913 TKL has the
same ids and is taken for one.

The G915 TKL's tab draws its own keys, with its logo, media keys and
brightness button, and Groups leaves out G keys and Keypad. Its G1 to G12
are its F1 to F12. These type only through the keyboard's onboard profile,
so while the daemon runs, the daemon types them itself through its virtual
keyboard. Each one binds as the G915's G keys do, with Bind G keys, on the
MR layer and in a game profile. It types its own F key until it is bound;
unbinding it brings that back. They bind under their own names, F1 to F12,
so a binding made for the G915's G1 leaves the G915 TKL's F1 typing F1.

While the daemon cannot open `/dev/uinput`, it has no virtual keyboard and
leaves the keyboard on its onboard profile, so F1 to F12 work. It then
drives none of the keyboard's lighting or keys, and `gearbench-ctl status`,
the tray and the Keyboard tab say why. Once the daemon can open
`/dev/uinput`, the keyboard is set up within about 30 seconds. Its M1 to M3,
printed under F1 to F3, switch M profiles as on the G915; how the keyboard
sends them has not been checked. When the daemon stops, at a shutdown or
reboot too, it hands the keyboard back to its own profile, and F1 to F12
type as before. A crash or a kill stops the daemon without that, and F1 to
F12 then type nothing until it starts again or the keyboard is switched off
and on. While another account or a text console has the screen, the daemon
hands the keyboard back the same way, so F1 to F12 type there. It sets the
keyboard up again once your session is back.

Gearbench writes nothing to the G915 TKL's onboard memory and does not drive
it over Bluetooth. Linux 7.3 or later, going by the kernel's source, gives
the keyboard a node of its own behind its receiver. With its udev rule
installed, any program you run can read what you type on the G915 TKL
through that node; Gearbench drops those reports unread (see [The udev
rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)). A color a profile holds for the keypad or a G key stays in the
profile and is not sent to the keyboard.

## The G815

A G815 on its cable works too; the G813 has the same id and is taken for
one. It was built from published listings and logs of its features and its
quick-start guide. None of it has been tested on a G815 yet. It works as the
G915 does, with the same lighting, effects and brightness: G1 to G5 and
their MR layer bound the same way, M1 to M3 and every key a G915 profile
paints. Its tab draws the G915's keys with its own top row, Game Mode and
Brightness where the G915 has LIGHTSPEED and Bluetooth. The G815 has no
battery, so its tab has no Battery row. With its udev rule installed, any
program you run can read what you type on the G815 through its control
interface; Gearbench drops those reports unread (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)).
Nothing is written to its onboard memory. Whether it dims by itself after
its idle time has not been checked.

## The PRO X TKL LIGHTSPEED

A PRO X TKL LIGHTSPEED, on its cable or its receiver, works too. It was
built from a published listing of its features, the key layout G HUB draws
for it and its setup guide. None of it has been tested on a PRO X TKL yet.
Its F1 to F12 work as the G915 TKL's do. While the daemon runs, it types
them itself, and each types its own F key until it is bound. The keyboard
stays on its onboard profile while the daemon has no virtual keyboard or
another account has the screen. They bind under their own names, PROXTKL-F1
to PROXTKL-F12, so a binding made for a G915 TKL's F1 stays on that
keyboard. It has no M keys or MR: its M profiles are switched from the M
profile group and the tray icon's menu, and an MR layer binding is never
reached on it.

The PRO X TKL's tab draws its own keys, with its brightness button and its
media keys, which light. Groups leaves out G keys, Keypad and Logo. Through
its receiver it works on a node of its own, with a Battery row and the
G915's low-battery notices. With its udev rule installed, any program you
run can read what you type on the PRO X TKL through that node; Gearbench
drops those reports unread (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)). It does not tell
Gearbench when FN is held, so its keys do not light for FN as a G515's do.
Gearbench writes nothing to its onboard memory and does not drive it over
Bluetooth.

## The G915 X, G316 X and G512 X models

The G515's newer relatives work too: the G915 X, the G915 X LIGHTSPEED and
the G915 X LIGHTSPEED TKL; the G316 X and G316 X 98; and the G512 X 75 and
G512 X 98. Each works on its cable, and the two G915 X LIGHTSPEED models
through their receiver as well. They were built from published listings of
their features, the key layouts G HUB draws for them and, for the G316 X and
G512 X, their firmware. The G915 X LIGHTSPEED has since been tested, on its
cable and through its receiver; none of the others has. Gearbench drives
them as it drives the G515: per-key lighting, the effects each reports,
brightness, the FN keys lit while FN is held (see [The FN keys](https://github.com/gearbench/gearbench/wiki/The-keyboard#the-fn-keys)) and Game
Mode's state. Each tab draws its own keys: on the G915 X, G1 to G5 down its
left and G6 to G9 above its F row; on the G915 X LIGHTSPEED TKL, its media
keys; on the G316 X and G512 X, their 98% and 75% boards. Their light bars,
their dials and the G316 X's display are not drawn, and a light bar takes no
color of its own from the tab. A color a profile holds for a key a board lacks
stays in the profile and is not sent.

Their keys bind as the G515's F keys do, through the keyboard's custom
assignments, under names of their own. These are G915X-G1 to G915X-G9 on the
G915 X and G915 X LIGHTSPEED; for F1 to F12, G915XTKL-F1 to G915XTKL-F12,
G316X-F1 to G316X-F12 on both G316 X models, G512X75-F1 to G512X75-F12 and
G512X98-F1 to G512X98-F12. The setting that makes a key report to Gearbench
has been tested on the G915 X LIGHTSPEED alone, and its G1 to G9 take their
bindings. Gearbench sets all nine to report to it, bound or not, so while it
runs, a G key left unbound does nothing. Without Gearbench, G1 to G9 send
F13 to F21. GNOME takes F13 for Settings (G1), F20 for mic mute (G8) and F21
for the touchpad (G9). To have G1 open Settings again, bind it to F13.
Gearbench sets the G keys back when it stops, and while another account or a
text console has the screen. A crash or a kill stops Gearbench without that
and leaves the G keys doing nothing until it starts again or the keyboard
loses power, its cable out and the keyboard switched off. When FN+F1 turns
the keyboard's custom assignments off, G1 to G9 send F13 to F21 too, bound
or not, until FN+F1 turns them back on. A notice says so: "G915 X
LIGHTSPEED: custom assignments off", with "Its G keys send F13 to F21 until
FN+F1 turns them on" under it. FN+F1 again brings "custom assignments on",
with "Its G keys run their bindings until FN+F1 turns them off". On the
others, the tab has no Bind G keys, and the Custom assignments row says the
bindings wait for a test. `gearbench-ctl bind` saves a binding and says so;
meanwhile the keys do what they do without Gearbench.

While Gearbench runs, it puts each of these keyboards and each G515 in the
keyboard's own host mode, as G HUB does. It puts the keyboard back in its
onboard mode when it stops, except at a shutdown or reboot, which leaves it
in host mode with its lights off. The keyboard starts in its onboard mode
each time it is switched on, and a keyboard with no battery each time it is
plugged in. A G915 X LIGHTSPEED stays in host mode when its cable goes in or
out, but shows its own lighting for a moment, until Gearbench paints it
again.

A LIGHTSPEED model's group has a Battery row with the charge the keyboard
reports. Through its receiver it works on a node of its own, as the G515
LIGHTSPEED TKL does, with the G915's low-battery notices. With its udev rule
installed, any program you run can read what you type on it through that
node; Gearbench drops those reports unread (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)). Gearbench
does not drive it over Bluetooth. The G512 X's analog keys are not set yet.
A G915 X LIGHTSPEED stores each brightness level Gearbench sets, and the
others may (see [Brightness](https://github.com/gearbench/gearbench/wiki/The-keyboard#brightness)). Nothing else is written to their onboard
memory.

## The G213 Prodigy

A G213 Prodigy on its cable works too, with less than the others. It lights
in five areas of keys, not key by key, and has no G keys, M keys or
brightness that Gearbench can set. It was built from a published listing of
its features and G HUB's description and key layout of it. None of it has
run on a G213 yet. Gearbench shows one color on the whole keyboard, a color
on each of its five areas or one of its animations: Breathe, Cycle and Wave.
Wave runs left to right, right to left, from the center out or from the
edges in. Its tab's Effect row lists Static, Per-area and those. It has no
Brightness row: its own brightness key sets the brightness, and a mouse that
follows it shows each color whole.

In Per-area the tab draws the G213, and a click on a key paints the whole
area the key is in. The five areas are:

- the left of the board, from the logo, Esc and F1 to F3 down to C and the
  left Alt
- the middle, F4 to F8 down to M and the Space bar
- the rest of the main block, from F9 to F12 down to the right Ctrl
- Print Screen to Page Down with the arrows, Game Mode and the brightness
  key
- the keypad with the media keys

A drag colors each area it crosses when you let go, and a right-click clears
an area back to the background. A profile painted on another keyboard shows
by area on the G213. Each area takes the color most of its painted keys
have, or the background where none of them is painted, so a few keys
painted in one color light their whole area.

Its M profiles are switched from the M profile group and the tray icon's
menu. It does not tell Gearbench when it has been idle, so it does not dim
when you stop typing, and its page has no Never dim, Dim after or Lights off
after rows. With Lights off when locked on, it still goes dark while the
screen is locked. Its F1 to F12 cannot be bound. With its udev rule
installed, any program you run can read what you type on the G213 through
its control interface; Gearbench drops those reports unread (see [The udev
rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)). It has not been checked yet whether Gearbench's colors stay out of
the G213's memory, so that it shows its own lighting again once Gearbench
stops or it is unplugged.
