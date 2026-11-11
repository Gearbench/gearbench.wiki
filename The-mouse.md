![The Mouse tab: a G502 X PLUS's DPI, report rate and DPI stages](https://github.com/gearbench/gearbench/raw/v1.3.1/docs/images/mouse.png)

The Mouse tab covers every mouse attached. From the top:

- with two mice or more, a switcher with a button for each
- the mouse's group, with Status, Battery, Battery notices, Firmware and Host mode
- Tuning, with DPI, Report rate and DPI notices
- DPI stages
- Lighting
- Buttons
- Onboard profile 1

With more than one mouse attached, the switcher or `gearbench-ctl
mouse-select` chooses which one the tab shows and the mouse commands act
on. A mouse that does not answer, switched off or asleep behind its
receiver, has Switched off under its name and its button grayed out, as on
the Keyboard tab's switcher. It comes back when the mouse answers. The tab
keeps the last readings of a mouse that stopped answering. `gearbench-ctl
mouse` lists the mice on its `mice:` line, with the selected one starred
and one that does not answer marked `not answering`. Every attached mouse
keeps working whichever one is shown, and a DPI button acts on the mouse it
is on. If the chosen mouse goes away, the tab shows it again when it is
back, and Gearbench keeps the choice for its next start.

![The top of the Mouse tab with two mice attached: its switcher on the G502 X PLUS, beside the G502 HERO](https://github.com/gearbench/gearbench/raw/v1.3.1/docs/images/mouse-switcher.png)

To reach one mouse whatever the tab shows, as a script should, name it. Each
command for one mouse takes `--mouse` with a model name or product id, as in
`gearbench-ctl mouse-dpi 1600 --mouse c08b`. `4099` and `c095` both name a
G502 X PLUS, on its receiver or its cable. When a command for one mouse
writes to it, its first line names that mouse after `mouse:`, as in
`G502 X PLUS (4099)`. `mouse-bind` and `mouse-factory-bindings` send the
mouse nothing. They save its model's bindings and name the model, with no
id, on a later line.

Pair nothing else to a mouse's receiver. Going by the kernel's
`hid-logitech-dj.c`, a keyboard paired there could have its keystrokes
arrive on the mouse's nodes, which Gearbench's udev rules let you and your
programs open. These are the G502 X PLUS's hidraw and event nodes, and the
hidraw node of the G305, G502 X LIGHTSPEED, PRO X SUPERLIGHT, G502 X PLUS
MILLENNIUM FALCON, PRO X SUPERLIGHT 2, PRO X SUPERLIGHT 2 DEX, PRO X
SUPERLIGHT 2c or PRO X2 SUPERSTRIKE. This has not been checked on hardware.
In host mode no onboard profile sends a key, so a key on the G502 X PLUS's
event node comes from a keyboard. Gearbench then warns in the journal once
each time the mouse attaches. `gearbench-ctl status`, the tray (at the top
of its menu and in its tooltip) and the Mouse tab's banner show the warning
until the mouse detaches.

## The buttons, G4 to G9

The G502 X PLUS has six buttons Logitech names G4 to G9. Left, right, the
wheel click and the wheel tilts cannot be remapped.

| Button | Where | In profile 1 | Factory binding |
| --- | --- | --- | --- |
| G4 | side, rear | back | `back` |
| G5 | side, front | forward | `forward` |
| G6 | paddle | DPI shift | `dpi-shift` |
| G7 | DPI down | DPI down | `dpi-down` |
| G8 | DPI up | DPI up | `dpi-up` |
| G9 | behind the wheel | profile cycle | `none` |

With host mode on, the default (see [Host mode](#host-mode)), G4 to G9 reach the daemon
while it runs, on the receiver or the cable, with nothing written to the
mouse's onboard memory. With `gearbench-ctl mouse-host off`, or where host
mode did not take, the factory profile makes G4 and G5 back and forward. G6
to G9 then do their factory jobs on the mouse and send the daemon no button.
Run `gearbench-ctl mouse-enable-buttons` once, or Enable… under the Mouse
tab's Onboard profile 1, and G4 to G9 send mouse buttons 11 to 16 at once,
which the daemon reads. After another program that drives these devices,
the mouse can be on onboard profile 2, where the buttons are the factory
ones again; see [The onboard
profile and its backups](#the-onboard-profile-and-its-backups). Outside host
mode, if `gearbench-ctl mouse` says the buttons are partly enabled and names
`gearbench-ctl mouse-enable-buttons`, run it again.

Onboard profile 1 decides what G4 to G9 do whenever the mouse runs it in
onboard mode: at the login screen, with the daemon stopped, on another
computer with no program that drives these devices, and while the daemon
runs without host mode. Besides a restore of a backup (see
[Restoring a backup](#restoring-a-backup)), two writes set it, and each
replaces the other:

- The fallback, `gearbench-ctl mouse-fallback-buttons` or Write fallback… on
  the Mouse tab, is for a mouse in host mode. It gives G4 to G8 their
  factory jobs back, which match their factory bindings. It makes G9 do
  nothing: from the factory G9 cycles the onboard profiles, and on profile 2
  nothing written to profile 1 is in effect. In host mode, all six buttons still
  reach the daemon whatever profile 1 holds, so their bindings still apply,
  but not on a mouse left in host mode with its buttons dead (see [Host
  mode](#host-mode)).
- The enable write, `gearbench-ctl mouse-enable-buttons` or Enable… outside
  host mode, is for a mouse that runs in onboard mode while the daemon runs,
  with `mouse-host off` or where host mode did not take. The bindings of G4
  to G9 apply while the daemon runs, and without it the six do nothing. On
  a mouse whose buttons Gearbench reads in host mode alone, the enable write
  is refused and not offered, since its buttons would then do nothing
  outside host mode.

A mouse with the fallback that runs in onboard mode does what the fallback
says, and its bindings do not apply. On the G502 X PLUS it has not been
checked whether Gearbench then follows G7 and G8 stepping the stages, as it
follows the G305's DPI button (see [DPI and stages](#dpi-and-stages)).

Other mice have buttons and names of their own. The Buttons group and
`gearbench-ctl mouse` list the buttons of the mouse shown, under its names.
On the G502 HERO, G6 is the sniper button, and the PRO X SUPERLIGHT, each
PRO X SUPERLIGHT 2 model and the PRO X2 SUPERSTRIKE have G4 and G5 alone. Each mouse model keeps its own bindings: a key bound to the
G502 X PLUS's G4 stays on the G502 X PLUS, and another mouse's G4 keeps its
own. One name can be a button with another job on another mouse, as the PRO
WIRELESS's G6 is its DPI button. A mouse with no bindings of its own starts
from its own defaults: each button's factory job, or nothing where that job
is one Gearbench does not have, such as switching onboard profiles. Where
Gearbench does not drive a mouse's buttons, each row is grayed out and says
what profile 1 has that button do, and the group says why.
`gearbench-ctl mouse` lists the same under `in profile 1:`.

Each button has a dropdown on the Mouse tab: Nothing, Back, Forward, DPI
shift, DPI up, DPI down, DPI cycle, G-Shift (hold), Balance toward game,
Balance toward chat, then Keystroke…, which opens the Press a key dialog
(see [G keys and G-Shift](https://github.com/gearbench/gearbench/wiki/The-keyboard#g-keys-and-g-shift)), and Macro…, which opens that
dialog on its macro list. The two balance entries move the balance of
[Outputs](https://github.com/gearbench/gearbench/wiki/Outputs), and a row bound to one says Needs Outputs while
Outputs is not running. A row bound to a key or a macro has Change… to pick
another. Nothing clears the button, and Undo, on the message that names
Nothing, binds it again, as it does after a binding that took another's
place; the dialog has no Unbind here.

From the command line: `gearbench-ctl mouse-bind G9 ctrl+f15`. With
`--mouse`, it binds a button of that model, connected or not. Without it, it
binds a button of the first of these mice, which while a mouse is connected is
the one every mouse command acts on:

1. the selected one (see `gearbench-ctl mouse-select`), while it is
   connected
2. while that one is away, the one connected first
3. with no mouse connected, the one selected last, kept across a restart
4. else the first connected since the daemon started

With none of these, the command is refused, since the daemon cannot tell
which model the binding is for. A button the mouse lacks is refused with its
buttons named. The bindings belong to the M profile or the loaded game profile,
beside the G keys, and the Buttons group's Editing row says which.

- `back` and `forward` go out as the mouse's back and forward from a virtual
  mouse, pressed and released with the button. The actions match in any
  case, so `Back` is the mouse's back; `key_back` binds the Back key.
- `dpi-shift` goes to the shift stage while the button is held and puts the
  DPI back at the release. While the button is held, a DPI chosen with DPI
  up, DPI down, DPI cycle, the DPI row, the tray or
  `gearbench-ctl mouse-dpi` stays, and the release puts nothing back. The
  same goes when, in host mode, a game profile with stages of its own for
  the mouse loads or unloads under the held button. If the mouse's link
  drops, a read of its event node fails outside host mode, the daemon
  stops while the button is held, or the mouse does not answer the release,
  the DPI from before the shift is put back as soon as it can be. That is
  when the mouse links again or answers, when you next press and release
  the button, or at the stop. A
  mouse that may have been switched off and on in the meantime gets the DPI
  remembered for it instead, and keeps the DPI it is on when none is
  remembered.
- `dpi-up` and `dpi-down` step through the stage list from the nearest
  stage, with a desktop notice (see [Battery and DPI notices](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices)). `dpi-cycle`
  steps up as `dpi-up` does, and from the last stage goes back to the first,
  as the PRO WIRELESS's DPI button does from the factory. Its notice is the
  same. A stage that comes out at the DPI the mouse is already on, as two
  stages of a game profile edited by hand can, is skipped.
- `g-shift` holds G-Shift while the button is held, as with
  `gearbench-ctl mouse-bind G6 g-shift` for the G502 X PLUS's thumb paddle.
  Every keyboard's G keys, every mouse's buttons and a headset's G keys then
  send their G-Shift bindings, and the MR LED of each keyboard that has one is
  lit until you let go. A button that holds the shift sends no G-Shift binding of its own. If
  the mouse goes away while the button is held, the shift ends with it.
- `balance-chat` and `balance-game` move the balance between voice chat and
  the game one stop at each press (see [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs)).
- A key binding or `macro:NAME` works as on a G key. The key binding is held
  as long as the button is, and the macro runs by its repeat mode (see
  [Repeat modes and limits](https://github.com/gearbench/gearbench/wiki/Macros#repeat-modes-and-limits)). A lock, GNOME's screen blank, a suspend or a switch to
  another session releases a held key, `back` or `forward`. While another
  session has the screen, none of them types.

Each mouse model's buttons have a G-Shift layer too, which they send while
MR, a G key or a button holds the shift. `gearbench-ctl mouse-bind G4 f13
--g-shift` binds G4 there; `gearbench-ctl mouse-bind G4 clear --g-shift`
takes it away, and G4 then sends its base binding while shifted, as does
every button with nothing on the layer. `gearbench-ctl mouse-bind G4 none
--g-shift` makes G4 do nothing while shifted. `gearbench-ctl mouse` lists a
button's G-Shift binding, where it has one, beside its own. On the Mouse tab, pick G-Shift on
the Layer row at the top of the Buttons group: each row shows the button's
G-Shift binding, and a pick binds it there. A button with no G-Shift binding
shows Same as Base, the first entry on that layer, and does the same as on
Base while shifted, as its tooltip says; picking Same as Base clears a button's
G-Shift binding, and Nothing makes it do nothing while shifted. The list on
that layer has no G-Shift (hold): a button holds G-Shift from its base layer
alone.

Use factory bindings…, after a confirmation, or `gearbench-ctl
mouse-factory-bindings` (`mouse-defaults`, its name in Gearbench 1.1.0,
too) puts the shown or selected mouse's buttons, or with `--mouse` the
named model's, back to their factory bindings. On the
G502 X PLUS, those are the factory bindings in the table above. The dialog
names each one. Another mouse model's bindings stay as they are, and the
G-Shift layer stays as it is.

## DPI and stages

Click + or - on the DPI row, press the arrow keys in it, or type a DPI and
press Enter or Tab, or click anywhere in the window outside the row; or run
`gearbench-ctl mouse-dpi 1600`. The row writes to the mouse about half a
second after you stop, so a run of clicks is one write. A DPI still being
typed when you close the window is written as it closes. A click moves the
DPI one step of the sensor, and Page Up or Page Down ten. The DPI snaps to
the sensor's step. The G502 X PLUS takes 100 to 25600, and the G305 200 to
12000, both in steps of 50. A DPI typed outside that range, or a word, puts
back the DPI the row showed. `mouse-dpi` sets the nearest end of the range
instead, and its `DPI:` line says what was set. The G305's DPI button
steps through its stages by itself and tells Gearbench the stage it moved
to. That stage's DPI then shows as the mouse's, is remembered, and gets the
notice a DPI button's step gets.

The daemon remembers the last DPI you chose for each mouse model, from the
window, the tray, `mouse-dpi` or a DPI button, whichever way the mouse is
connected. It puts that DPI back when the mouse is switched on or attaches.
Two mice of one model share it. Without this, a mouse powers on at the stage
it was last on, or in host mode at the default stage. A DPI shift is not
remembered. Under a loaded game profile's own stages, the DPI you choose
is remembered for that profile instead (see [Stages and rate per game
profile](#stages-and-rate-per-game-profile)).

The stage list is what the DPI buttons step through: one to five distinct
values, in onboard profile 1, written lowest first. It has a default stage and
a shift stage, the one the DPI goes to while the DPI shift button is held. In
host mode a loaded game profile can have its own.

On the Mouse tab each stage has a row, titled with its number and whether it
is the default or the shift stage: `Stage 3 · default`. Where Gearbench
knows the model's colors, the row has a dot in the color of the mouse's DPI
light on that stage. A G502 HERO, G502 LIGHTSPEED, PRO WIRELESS, G903 LIGHTSPEED
HERO or G203 LIGHTSYNC gets no dots. The dot's tooltip names the color, and a screen reader
reads the same words.

Type a stage into its row and confirm it with the apply button. The rows are
one list, sent whole and written lowest first, so a stage you add lands in
its place, and the default and shift stage stay on their DPI. A stage outside
the sensor's range is refused with the range named, and nothing is written. A
value inside it snaps to the sensor's step. A row's trash button removes its
stage once you confirm, and is grayed out while only one stage is saved; a
stage's row emptied and applied is refused. Add a stage shows an empty row for a new one, sent when you apply it. Before you
apply it, that row's trash button takes it away without asking.

The Default stage and Shift stage rows pick which stage is which. The mouse
starts on the default stage when it switches to profile 1, and a new default
leaves it on the stage it is on. The rows and
`gearbench-ctl mouse-dpi-stages 800,1600,3200 --default 1600 --shift 800`
write the list at once. A G305's tab has no Shift stage row, since none of
its buttons can be bound to DPI shift. `--shift` still sets its shift stage.
If you change the value of the default or shift stage, it stays the default
or shift stage at its new value, and a toast names that value.

On the command line, `--default` and `--shift` take DPI values, snapped as
the stages are and refused outside the range. A value the list does not hold
is refused. One under 100, the lowest any supported sensor takes, is refused
as a stage's number before anything is sent.

After a stage edit, a remembered DPI becomes what the mouse reads then. Edit
the stage it is on without moving it past another stage, and it is at the
new value at once and after the next power-on. In host mode, a stage you
add or change elsewhere leaves the mouse on its DPI while the list still
holds it, and when the stage it is on changes value or is removed it goes to
the stage at the same place in the list. Where the new list ends before that
place, the mouse stays on its DPI. In onboard mode Gearbench sends the mouse no
DPI, and the mouse keeps its place in the list, so an edit that changes the
order puts it on the stage now at that place. With the DPI shift button
held, the remembered DPI becomes the DPI from before the button was pressed,
kept while the list holds it and else at its place in the new list. Letting
go of the DPI shift button puts the mouse there. While a loaded game profile
has set the mouse's DPI, the remembered DPI is kept the same way, and
forgotten where the new list ends before its place. With no DPI remembered,
nothing is stored and the mouse stays on its own stage.

Use factory stages…, after a confirmation, or
`gearbench-ctl mouse-dpi-stages --factory` writes the factory stages,
default and shift, in place of the list. They are read from the mouse's ROM
copy of profile 1. On the G502 X PLUS they are 800, 1200, 1600, 2400 and
3200, default 1600, shift 800.

## Host mode

In host mode no onboard profile runs: the mouse's programmable buttons reach
the daemon as the mouse's button reports, and the daemon sends the DPI
stages and the report rate live (below). Host mode is on by default. Turn it
on or off with `gearbench-ctl mouse-host on|off`, the Host mode switch on the Mouse tab, or
`mouse_host_mode` in `config.json`. The switch shows for a mouse it
concerns, and says whether host mode took and why not. For a mouse asleep or
switched off that has not taken host mode yet, the switch says host mode is
tried once the mouse answers. With the switch off, it also says when the
mouse has not yet left host mode. Outside host mode it says
when the mouse runs a profile other than profile 1.

The switch concerns the G502 X PLUS, on its receiver or its cable. Moving
the mouse from one to the other while the daemon runs puts it in host mode
again on the new one. On the G305 the switch changes nothing. With host mode
off, or where it did not take, the daemon reads G4 to G9 from the mouse's
event node, which only the `gearbench` group may read (see [The udev
rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)). Until the daemon has that group, `gearbench-ctl status` and the
Mouse tab's banner say what is missing. So does the Programmable buttons
row, once the buttons are enabled.

The switch also concerns each mouse under [Mouse models](https://github.com/gearbench/gearbench/wiki/Mouse-models),
whose buttons in host mode are not yet tested on the hardware. Of these, the
PRO X SUPERLIGHT 2, its DEX, its 2c and the PRO X2 SUPERSTRIKE take their DPI
and their rate from Gearbench in host mode alone.

Each mouse under Mouse models works as below, with these differences.
Gearbench does not read their event nodes, so with the switch off their
buttons do what the onboard profile they run gives them, and the Buttons
group shows what profile 1 gives them. On each
but the G502 HERO, `gearbench-ctl mouse-rate` and the Report rate row set
the rate live, with nothing written to the mouse's onboard memory. Gearbench
keeps the rate for the model in `config.json` and sends it again each time
it sets the mouse up in host mode: after a power-on or a replug, when host
mode is turned on, and at its next start. The mouse's onboard profile keeps
its own rate. When the daemon stops, each but
the G502 HERO goes back to the onboard profile it runs, since Gearbench does
not switch their profiles yet. The G502 HERO's rate and profile go as the
G502 X PLUS's do (see [The G502 HERO](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-hero)).

While the daemon runs with host mode on, a G502 X PLUS is in host mode, and
G4 to G9 reach the daemon with no write to its onboard memory. The DPI
stages and the report rate are onboard profile 1's, or a loaded game
profile's own. `gearbench-ctl mouse` starts its `mode:` line with `host`.
The wheel tilts scroll sideways as in onboard mode, one notch at the tilt
and one every 100 ms while it is held. The daemon makes these, and a tilt cannot be bound. A DPI set to
one of the stages, by a DPI button, the DPI shift button, the DPI row, the tray or
`mouse-dpi`, flashes the stage's color and leaves the mouse dark, as in
onboard mode. The lighting comes back 5 s later.

A mouse that refuses host mode runs profile 1 as with the switch off. It
stays on the profile it was on if it is a model not yet tested, if profile 1
fails its checksum (CRC), or if the switch to profile 1 does not take.
`gearbench-ctl status` and a banner on the Mouse tab say host
mode did not take, with the reason. If the mouse then also fails to switch
back to onboard mode, it is left in host mode with its programmable buttons
dead. `gearbench-ctl status` and the banner say so. In both cases Gearbench
tries again when the mouse is next switched on or attaches, and at
`gearbench-ctl mouse-host on`.

When the daemon stops, the mouse goes back to onboard mode at the DPI it had
outside a game profile's own stages. It is then on profile 1, or, where
profile 1 fails its CRC, on the profile it runs. G4 to G9 then do what
profile 1 says (see [The buttons, G4 to G9](#the-buttons-g4-to-g9)). A mouse asleep at the stop is
asked a second time, once the first request has woken it.

If the mouse is switched off or out of range when the daemon stops, or the
daemon is killed, the mouse stays in host mode until its next power cycle or
the next start. Until then, clicks and motion work, and its programmable
buttons and any wheel tilts are dead. A mouse switched off or out of range
at `gearbench-ctl mouse-host off` stays in host mode until it is back. It
goes to onboard mode then, unless host mode is on again by then.

## Report rate

The Report rate row, or `gearbench-ctl mouse-rate`, sets 1000, 500, 250 or
125 Hz. The rate is stored in onboard profile 1 and in effect at once,
unless the mouse runs another onboard profile. In host mode it is also sent
live. Against a mouse left in host mode by something else, it falls back to
a live write, which takes no backup. The reply says which happened. With a
game profile loaded, in host mode, it is that profile's own rate instead. On
a mouse whose onboard profile Gearbench does not write yet, in host mode,
the rate is sent live alone and kept for the model (see [Host
mode](#host-mode)). Outside host mode it is refused. A mouse without
onboard profiles has the rate set live, and the row says so. The
PRO X SUPERLIGHT 2 models and the PRO X2 SUPERSTRIKE list rates up to
2000 Hz, or 8000 Hz on later firmware: the row lists 125 to 1000 Hz. While
the mouse runs a higher rate, the row shows the rate profile 1 stores, or a
dash where profile 1 stores none of these. `gearbench-ctl mouse` shows the
rate the mouse runs.

## Stages and rate per game profile

In host mode the daemon runs the DPI stages and the report rate, and a game
profile can have its own for each mouse model. While the profile is loaded,
the profile's own stages and rate are in effect in place of profile 1's. They
are sent live, and nothing is written to the mouse's onboard memory.

- With a game profile loaded and host mode on,
  `gearbench-ctl mouse-dpi-stages` and `gearbench-ctl mouse-rate`, and the
  stage and rate rows on the Mouse tab, save to the game profile and leave
  profile 1 as it is. The reply says so. A profile with no stages of its own
  starts from profile 1's. Left out, `--default` and `--shift` keep the
  DPIs they had (profile 1's, on a profile with no stages of its own), or
  their places in the list when those DPIs are gone. With host mode off, and on the G305, the commands and
  rows go on as with no game profile loaded.
- The rows show the profile's own while it is loaded, and the Game profile
  row at the top of the DPI stages group says whose they are.
- `mouse-dpi-stages --remove-own` and `mouse-rate --remove-own` drop the
  profile's own, and profile 1's are used again (`--reset`, their name in
  Gearbench 1.1.0, does the same). On a mouse whose onboard profile
  Gearbench does not write yet, the rate kept for the model is used, where
  one is kept. Remove its own…, on the Game profile row, drops both, once
  you confirm; Cancel is the default.
- When a profile with its own stages loads, by hand or for its program, the
  DPI goes back to the one last chosen under it since the daemon started. So
  switching away from a game and back keeps the DPI you picked in it. At the
  profile's first load after a start, or once that DPI is not one of its
  stages, the DPI goes to its default stage. When the profile unloads, or
  one without its own stages takes its place, the DPI goes back to where it
  was before the profile loaded. None of these flashes the stage's color.
- The DPI buttons, the DPI shift button and the tray menu use the profile's own
  stages. A DPI chosen under them, with a button, the tray or `mouse-dpi`,
  is put back after a power cycle while the profile stays loaded. The DPI
  remembered for the desktop is left as it was.
- An edit to the loaded profile's stages, or `gearbench-ctl reload` after a
  hand edit to its file, leaves the mouse on its DPI while the new list still
  holds it. When the stage it is on changes value or is removed, it goes to
  the stage at the same place in the list, and where the new list ends
  before that place, its DPI stays as it is. With the DPI shift button held,
  letting go puts the mouse on the DPI it had before the button was pressed,
  followed through the edit the same way, as on profile 1. If the mouse
  refused the profile's stages when it loaded and has not taken them since,
  the edit moves it as a load does. A stage a hand edit puts between the
  sensor's steps, or outside its range, is taken at the nearest DPI the
  mouse takes, as `mouse-dpi` does, unless two stages would land on the same
  one.
- A profile's own stages and rate apply on every mouse in host mode, those
  not yet tested included. On a mouse not yet tested, the stage and rate rows
  stay on while they edit a game profile.
- A profile's own stages and rate do not apply on the G305, on another mouse
  with no host mode (its lookup of the button reports was refused or found
  none, or it has no onboard profiles), or with `mouse-host off`. Such a
  mouse runs an onboard profile, if it has any. The G305, the G502 X PLUS and the G502 HERO run profile 1, and the two commands
  and the rows write it; the reply says so. A mouse not yet tested keeps the
  profile it runs: the commands are refused, with nothing written to its
  onboard profile, and the rows are grayed out (see [Mouse models](https://github.com/gearbench/gearbench/wiki/Mouse-models)).
  `--remove-own` is refused. For a profile with stages or a rate of its own,
  the `game profile:` line of `gearbench-ctl mouse` says they are not in
  effect, and the Game profile row that they are used in host mode. On a
  mouse that refused host mode and went back to onboard mode (see [Host
  mode](#host-mode)), they apply once host mode takes: until then the commands and rows
  still save to the game profile, and the reply says so.
- A mouse switched off when the profile loads gets the profile's stages and
  rate when it is back. The reply to a change made while it is off says the
  change takes effect once the mouse answers. A change the mouse refuses is
  still saved: the reply says it was refused, and the mouse gets it at its
  next setup or the profile's next load.

## Lighting and following the keyboard

`gearbench-ctl mouse-color` and `mouse-effect`, and the picker and Effect
row in the Mouse tab's Lighting group, set the mouse's own color and effect,
live as you drag. `mouse-effect` without `--color` keeps the mouse's color,
or uses blue, `#0080ff`, where it has none. The Effect row shows the effect last set, which the daemon
does not read from the mouse. It shows Static for a color of its own, or
when none has been set since the daemon started. Under Off, and under an
effect with no color of its own such as Cycle, the picker is grayed out
and says why, as on the Keyboard tab. The mouse's color is not stored: `gearbench-ctl mouse` reports what was last written since the daemon
started.

`gearbench-ctl mouse-sync on`, or the Mouse tab's Follow the keyboard switch
(Follow the G915 while a G915 leads), makes every mouse with lights follow the
keyboard that leads. Such a mouse shows the background under Per-key,
the Static color under Static and, without the animation, under the
animations, and black under `disabled`. Live previews go to the mouse too. While a game
profile with a mouse color is loaded, the mouse shows that color instead,
and a change to the keyboard's color leaves the mouse as it is. A mouse
with no
lighting Gearbench drives, such as the G305, is left as it is, and
`mouse-sync on` names it. The mouse has no brightness control, so the daemon
scales its color by the keyboard's brightness. At 50%, the default, the
mouse shows half of each color, and at 100% the color itself. A G213
Prodigy has no brightness Gearbench can set, so while it is the leader the
mouse shows each color whole. With Lights off when locked on, as it is by
default, the mouse goes off with the screen lock. It dims
with the keyboard's idle dimming once nothing on the desktop, the mouse
included, has been touched for the keyboard's Dim after time (see [Idle, lock
and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend)).

While a mouse follows the keyboard, `mouse-color` and `mouse-effect` are
refused and the tab's picker and Effect row are grayed out. The Background row on the Keyboard tab
says when the background is black, which leaves a mouse that follows the
keyboard dark. Where the
mouse shows another color, the row leaves it out: while a game profile with a
mouse color is loaded, and on the page of a keyboard that shows its own
lighting while another leads.
`mouse-sync off` gives each mouse back its own color or effect. A mouse with
none keeps the color it followed, at the keyboard's brightness, as its own:
the keyboard's, or a loaded game profile's mouse color. It goes back to that
color at every later switch off while the daemon runs.
A mouse that does not follow the keyboard and has no color or effect of its
own would stay dark after a DPI flash. So once the flash is over, it takes the keyboard's color
at the keyboard's brightness. A G502 HERO, G502 LIGHTSPEED, PRO WIRELESS,
G903 LIGHTSPEED HERO or G203 LIGHTSYNC with none takes no color in either
case and shows its own lighting (see [The G502 HERO](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-hero)).

The setting is `mouse_sync_color` in `config.json`, one for all mice and all
profiles. A mouse that is off or asleep gets the color when it is back. A
failed write to the mouse never affects the keyboard. With two keyboards
plugged in, the mouse follows the leader, which the Leader row in the
Keyboard tab's Lighting group picks; `gearbench-ctl sync-keyboard` picks it
too, or the one connected first (see [More than one keyboard](https://github.com/gearbench/gearbench/wiki/The-keyboard#more-than-one-keyboard)).
A headset's lights can follow the keyboard as well, with a switch of their
own (see [Other Logitech G headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets)).

## The onboard profile and its backups

A mouse runs an onboard profile from its own memory: one of five on the G502
X PLUS, and the only one on the G305. Gearbench writes only profile 1, and
only on these two and the G502 HERO (see [The G502 HERO](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-hero)). On a model not
yet tested, each write to it is refused with nothing written (see [Mouse
models](https://github.com/gearbench/gearbench/wiki/Mouse-models)). Profile 1 holds the report rate, the DPI stages with the default
and shift stage, and the button entries. Every write backs up the profile
sectors first. Restore profile backup… writes the newest backup back (see
[Restoring a backup](#restoring-a-backup) below). RECOVERY in `man gearbench-ctl` covers a write
or a restore that failed.

`mouse-enable-buttons`, `mouse-fallback-buttons`, `mouse-rate`,
`mouse-dpi-stages` and `mouse-restore` write profile 1. In the window,
Enable… or Write fallback…, the rate and stage rows, Use factory stages… and
Restore profile backup… write it. On a mouse with host mode, with a game
profile loaded and `mouse-host on`, the rate and stage commands and rows and
Use factory stages… write the game profile instead, whether or not host mode
took.

The Onboard profile 1 group on the Mouse tab shows what profile 1 holds: its
stages and rate in one line, whatever a game profile's rows above show; the
buttons, with their write on the G502 X PLUS and, in host mode, on the G502
HERO; and the backup. When a write failed and profile 1 could not be read
back, or profile 1 fails its CRC, the Stages and rate row says so before the
stages. Until that is settled, on a mouse whose onboard profile Gearbench
writes, the Programmable buttons row and the `programmable buttons:` line of
`gearbench-ctl mouse` say the buttons are not known and suggest neither
write.

Every write:

- first backs up the directory sector and every profile sector to
  `~/.config/gearbench/backup/<model>-sector-<XXXX>-<UTC timestamp>.bin`,
  with `g502x`, `g305` or `g502hero` as the model, and never overwrites a
  backup. An image read that fails its CRC is saved with `.bad-read` in
  place of `.bin`. A restore never picks one, nor a backup set aside as
  `.unchanged` (below).
- refuses an edit when the sector as read now fails its CRC. A restore
  writes over such a sector.
- reads the sector back after writing and compares it byte for byte.
- takes effect at once, with no power cycle, and the reply says so. Outside
  host mode, on a mouse that runs another onboard profile (below), the write
  is not in effect until the mouse runs profile 1, and the reply says that
  instead. In host mode, where no profile runs, the daemon takes the stages
  and rate from profile 1 at once, except any a loaded game profile has of
  its own. The mouse runs profile 1 when the daemon stops. The reply says
  what holds while the daemon runs and what changes once it stops. In host
  mode the reply also says if the mouse stopped answering after the write
  or the live send of the report rate failed. If the mouse did not answer, the
  daemon sends the rate once it does. Otherwise the daemon sets the mouse
  up again a moment later, and that setup sends the rate again.

The window locks the Report rate row, the DPI stages rows and Onboard
profile 1's buttons and backup while a write is on its way and until the
mouse is read back after it, with a
spinner beside the heading of the group whose row started it: Tuning for
the Report rate, DPI
stages for the stages, Onboard profile 1 for its own rows. A screen reader
hears where the write goes, onboard profile 1 or the game profile. A toast
says when the write is in effect; in host mode, while the mouse runs another
profile, or when a game profile's own stages or rate are saved, that is
behind the toast's Details button. A write takes about a second when the
mouse answers.

The daemon keeps the mouse on profile 1. Another program that drives these
devices can leave the G502 X PLUS on profile 2, where G4 and G5 are back and
forward again and nothing written to profile 1 shows. At attach and after
each power-on, the daemon switches it back, which writes nothing to the
mouse's memory, and puts the remembered DPI back. The journal notes the
switch, and warns with the reason if it does not take. The daemon never
switches to a profile 1 that fails its CRC, since what the mouse would run
from it is not known. The journal and `gearbench-ctl status` say so, and say
to write the newest good backup over it with Restore profile backup… before
switching the mouse off. Outside host mode, where that other profile then
runs, `gearbench-ctl status` says the mouse runs another profile and the
Mouse tab shows a banner. Before a write, the Enable… and
Restore profile backup… dialogs say that the write is not in effect while
that profile runs. `gearbench-ctl mouse` names the profile on its `running:`
line. In host mode no profile runs, and the daemon tries the switch again
when host mode ends.

The enable write and the fallback live in the mouse's own memory, and no
Gearbench setting records them. The mouse keeps either on another computer
and through a reinstall of Gearbench. A different G502 X PLUS keeps what its
own memory holds until it gets its own write. `mouse-rate` and
`mouse-dpi-stages` change their own bytes and carry the button entries
across.

`gearbench-ctl mouse` reports the button state on its `programmable buttons:`
line: enabled, fallback, partly enabled or not enabled, and the write to
run. The Mouse tab reports it on the Programmable buttons row under Onboard
profile 1. Both show profile 1 as the daemon last read it, at attach or at
the last write. Once the buttons are enabled, the row's button reads
Re-apply…, which writes the same entries again.

In host mode, `gearbench-ctl mouse` starts the line by saying G4 to G9 come
in the mouse's button reports. The row says first that G4 to G9 reach
Gearbench directly. The row then has Write fallback… in place of Enable…, in
the accent color until profile 1 holds the fallback. Its dialog says what
the write does and that every profile sector is backed up first. While the
mouse does not answer and host mode is not set up on it yet, the line and
the row read as outside host mode.

On a mouse whose onboard profile Gearbench does not write yet, such as the
G502 X LIGHTSPEED, the `programmable buttons:` line names no write. It gives
each of the mouse's buttons and its job in profile 1, and the report's last
line, `writes:`, says why. Outside
host mode the `bindings:` line says the bindings work in host mode only, and
the `in profile 1:` lines under it give each button's job. The Programmable
buttons row gives the same buttons and jobs, and its write button is grayed
out and not in the accent color. In host mode the row
says first that the buttons reach Gearbench directly. Once Gearbench stops,
this mouse runs the profile it ran before, since Gearbench does not switch
it to profile 1. While profile 1 fails its CRC, as a blank one does, the
line and the row still give the jobs.

If a mouse refused the switch back to onboard mode, or answered and did not
take it, it stays in host mode with its programmable buttons doing nothing.
That lasts until it is switched off and on, or `gearbench-ctl mouse-host on`
arms it again. `gearbench-ctl mouse` then says `host, stuck there` on its
`mode:` line. Its `programmable buttons:` line and the Mouse tab's
Programmable buttons row read as they do outside host mode. A mouse asleep
or switched off at the time is not stuck: its `mode:` line says
`host until the mouse answers`, and once it answers, Gearbench makes the
switch. With host mode on, Gearbench tries host mode again first and makes
the switch only if that fails too.

### Restoring a backup

`gearbench-ctl mouse-restore`, or Restore profile backup…, writes this
model's newest backup of profile 1 back. It backs up the current state
first, so two restores in a row toggle between the two. Over a profile 1
that fails its CRC, the second restore writes the same backup again, as it
may over a profile 1 not known since a failed write. The window's Restore
dialog says so before the first. The newest backup is the model's, whichever
mouse of that model wrote it: with two G502 X PLUS, it can be the other
one's. If a restore fails and leaves a profile 1 with a good CRC as it was,
it renames the backup it just made, adding `.unchanged` to its name. So
trying again writes the backup you meant; nothing is deleted. A write that
leaves profile 1 as it was, such as Re-apply…, renames its backup the same
way, so a restore still undoes the last write that changed profile 1.
RECOVERY in `man gearbench-ctl` has what to do after a write or a restore
that failed, how to restore an older backup and what is left with no good
backup.

## Asleep or switched off

A mouse switched off behind its receiver stays attached.
`gearbench-ctl mouse` says `not answering`, and the Mouse tab's Status row
has an amber warning sign, with the rows that write to the mouse grayed out.
Until the mouse moves, clicks or reports, the daemon sends it nothing on its
own but a probe: 30 s after it went quiet, then at doubling intervals up to
two minutes. It sends none while the mouse's receiver says the link is down.
A command that writes to it, such as `gearbench-ctl mouse-dpi`, still tries
it. A color or effect for a G502 LIGHTSPEED, a PRO WIRELESS or a mouse still
showing its own lighting waits until the mouse answers.
`gearbench-ctl mouse` and the Mouse tab send it nothing: they show what
was last read from it. `gearbench-ctl mouse`, and the window's 5 s read on
any tab while the window is on screen, bring the next probe of the mouse
they show within 30 s unless its receiver says the link is down. The G502 X PLUS's receiver says
when the mouse is switched on, and the daemon sets the mouse up again at
once, lighting and DPI included.

Each setup that does not come from turning host mode on or off also puts
back the wheel's high resolution, as an earlier setup found it, in case
another program turned it off. In low resolution the G502 X PLUS's wheel
scrolls about an eighth as far per notch. The journal says when a setup puts
high resolution back. If the wheel stays slow, switch the mouse off and on
behind its receiver: the kernel turns high resolution on as the mouse
connects.

A mouse off when the daemon starts is set up as soon as its receiver says it
is switched on, or it moves, clicks or reports. Failing that, it is looked
for again after 10 s, then less often, up to every two minutes. With no
other mouse attached, `gearbench-ctl mouse`, or the window's 5 s read on any
tab while the window is on screen, brings the next try within 30 s. A mouse
that could not be set up is tried again as soon as its receiver or cable is
plugged back in.
