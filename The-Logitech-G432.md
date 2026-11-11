Gearbench sets the sidetone of the Logitech G432, a wired headset, through
its USB adapter (`046d:0a9c`), and gives it an equalizer. Both were built
from what others report of the headset, and tested on a G432 on 2026-10-17
and again on 2026-10-18. A change made since has not been tested on one yet.
`gearbench-ctl status` names the G432 when its adapter is plugged in.

`install.sh` and the package give the adapter a WirePlumber rule,
`60-gearbench-logitech-g432.conf`, that selects PipeWire's own
`analog-only.conf` profile set for it. Without the rule, PipeWire offers the
adapter's one output twice, as analog and as digital stereo. Only the analog
one moves the adapter's own volume, and a switch between the two stops the
sound and pauses players. With the rule, the adapter has the analog output
alone, and the microphone. The node names stay the ones PipeWire gave them
before, so a saved volume or a program's saved choice still points at the
same output. WirePlumber reads
the rule when it starts, as with the A50's files (see [Game and Chat](https://github.com/gearbench/gearbench/wiki/The-headset#game-and-chat)).

![The Headset tab on the G432, picked on its switcher beside the Astro A50 Gen 4: Microphone with Sidetone and Noise suppression, and Equalizer](https://github.com/gearbench/gearbench/raw/v1.3.1/docs/images/g432.png)

The Headset tab shows the G432's page while its adapter is plugged in. With
a second headset plugged in that the tab shows on another page, a switcher
at the top of the tab picks one. On it, a headset that does not answer has Switched off under its
name and its button grayed out, as on the Keyboard and Mouse tabs. The page,
from the top:

- G432. Its Status row says Through its USB adapter, with the adapter's node in
  its tooltip. Its Firmware row gives the version the adapter reported when
  it was plugged in, such as U1 42.00.B0001, and is hidden where it gave none.
- Microphone, with the slider Sidetone: your voice in the earcups, whose row
  gives the level, such as 40%, or Not read; Put back, which names the
  level it puts back; the Noise suppression switch and Test the microphone
  under it (see [Noise suppression](https://github.com/gearbench/gearbench/wiki/The-headset#noise-suppression)); Mic input (see
  [Mic input](https://github.com/gearbench/gearbench/wiki/The-headset#mic-input)); and Input level (see [Input level](https://github.com/gearbench/gearbench/wiki/The-headset#input-level)).
- Equalizer, with the Logitech G432 Equalizer switch, Preset, Name, a slider
  each for the bass, the ten bands and the treble, Copy from Astro A50 Gen 4, Save
  as new preset, Reset to default and Delete preset. Copy…, Reset… and Delete…
  ask first, since none can be undone.
- Headset for computer sound while it shows, then Outputs and Spatial sound,
  the groups every headset's page ends with (see [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs) and
  [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)).

The Sidetone and equalizer sliders send a change once you stop moving them.

The sidetone is your voice in the earcups: how loud the microphone is in
them, from 0 to 100. `gearbench-ctl g432-sidetone` shows the firmware
version and reads the level from the headset, and
`gearbench-ctl g432-sidetone 20` sets it. If you hear nothing, open the
microphone in a program and listen again: the Input level row on the G432's
page opens it while the page shows. The headset keeps its level through an unplug.
The daemon reads the level each time the adapter is plugged in, and keeps
the first level it read since it started, through an unplug too.
`gearbench-ctl g432-sidetone put-back` (`reset`, its name in Gearbench
1.1.0, too) puts that level back, or 0 when no read found one before the
first write.

Noise suppression, in the Microphone group, makes G432 Microphone (Noise
Filter), a cleaned-up input from the G432's microphone (see [Noise
suppression](https://github.com/gearbench/gearbench/wiki/The-headset#noise-suppression)).

While the daemon drives it, Gearbench asks the adapter which features it has
and reads its firmware version when it is plugged in, and otherwise only
reads and writes the sidetone. When the daemon is not running,
`gearbench-ctl report` asks it more, each a read (see [Reporting a device](https://github.com/gearbench/gearbench/wiki/Reporting-a-device)).
Only Gearbench should talk to the adapter: another program that drives
these devices sees Gearbench's replies and mixes its own in.

The equalizer is a separate output, Logitech G432 Equalizer, not part of the
headset; it plays to the G432 and to no other output. It is off until you
switch it on. Switching it on makes it the default output while the G432's
own output is the default, and in two cases below. Otherwise, pick it in the
desktop's sound settings or in a program's own output setting, unless
Outputs plays to the G432. Then Gearbench Game, Chat and Media already play
through the equalizer, and picking it takes the programs that follow the
default output off Gearbench Game. It has ten bands an octave apart, from 32 Hz to 16 kHz,
and a bass shelf at 100 Hz and a treble shelf at 8 kHz, each
from -12 to +12 dB. A boost raises its band on top of the volume and leaves
the rest of the sound as it was, so near full volume a boosted band can
clip. If a loud passage crackles, lower the volume or the boost.

The equalizer plays one of its presets, each a name and its gains. A change
in the tab goes to the one playing: pick it in Preset and rename it in Name.
Save as new preset's Save… asks for a name, the playing one's to start, as on
the A50 Gen 4's page, then keeps the one playing, as it sounds now, as a new
preset under that name, and plays it. There can be 16 presets in all, and
with 16 the row is grayed out and says so. The G432
has presets of its own, apart from the A50's. Three are shipped, and Reset
to default puts back a shipped preset's own name and gains. A preset saved
as new has no default, and its Reset to default row is grayed out and says
so. Delete preset takes it out once you confirm, and the
preset before it plays in its place, as `gearbench-ctl g432-eq --delete`
does. A shipped one is never deleted.

The shipped three are the Astro A50 Gen 4's three, made for the G432 from published
measurements of it. They aim at the Harman over-ear target, the response
most listeners prefer in Harman's studies. On a G432 the gains as designed
sounded too subtle, so each preset ships at 2.5 times them. Everyday adds
bass and lifts voices, and plays until you pick another. Media adds more
bass and cuts the low mids. Gaming takes the bass down and lifts the region
where footsteps and reloads are heard. The largest boost in any of them is
about +11.6 dB, near 4 kHz in Gaming. Gearbench 1.1.0 named Media
"Rock and Alt" and Gaming "FPS Spatial", with the same gains: presets kept
since then keep those names until you reset them.

While the equalizer is on, the G432's own output is held at 0 dB, the
adapter's volume with no cut, about 83% in GNOME's Sound settings, and
unmuted. So the equalizer's volume and mute set how loud it is. Switching
the equalizer on sets its volume to sound as loud as the G432's own output
did, and mutes it if the G432 was muted. Switching it off sets the G432's
own volume to sound as loud as the equalizer did, and mutes the G432 if the
equalizer was muted. After a switch-on that skips the hold, in the cases below,
a switch-off leaves the G432's volume and mute as they are. The two show
different numbers for the same loudness, since the equalizer's 100% is the
G432's 0 dB. The G432 at 40% is the equalizer at about 48%. With the G432
above 83%, the equalizer starts at 100%, a little quieter than the G432
was, because more would add gain that clips a loud passage.

A switch-on waits up to 2 s, before the hold, for whatever plays straight to
the G432's own output to leave it. If something still plays there then,
such as an app with the G432 picked as its output, or Gearbench could not
read what plays there, the switch-on says so and does not hold the G432, so
that sound is no louder. Pick the equalizer as that app's output, then
switch the equalizer off and on. Something that starts playing straight to
the G432's own output while the equalizer is on plays at that 0 dB, which
can be louder than before. Send it to the equalizer instead. A G432
unplugged and plugged back while the equalizer is on is held at 0 dB again
within a few seconds of its return. With the equalizer off, a replug
changes nothing.

If the hold fails at a switch-on, or setting the G432's own volume fails at a
switch-off, the window or `gearbench-ctl g432-eq` says so, and the equalizer
still switches. If the equalizer's volume cannot
be set at a switch-on, it says so too, and the G432's own output is not
held, so both volumes apply. If the equalizer cannot be made the default at
a switch-on while the G432's own output is the default, it says so, and the
G432 is not held either. What plays there stays at the G432's own volume.
Switch the equalizer off and on to try again.

While the equalizer is on, Gearbench Spatial on the G432 plays through it
(see [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)), and after a switch-off straight to the G432 again.
While Outputs is on, it plays into Gearbench Game, which plays through the
equalizer while that is on, and stays there through either switch, so a
switch-on does not wait for it to move. With Outputs
off, a switch-on waits up to 2 s, before the hold, for Gearbench Spatial to move
to the equalizer. If it has not moved by then, or Gearbench could not read
where it plays, the switch-on says so and does not hold the G432, so
spatial sound is no louder. Switch the equalizer off and on to try again.

Switching the equalizer on while the G432's own output is the default makes
the equalizer the default, and says so. What plays on the G432 and follows
the default output then moves to the equalizer, as loud as before.
Switching it off while it is the default output makes the G432's own output
the default first, and says so. What plays on the equalizer and follows the
default output then moves to the G432 before the equalizer goes.
With another output the default, such as one you picked after the
switch-off, a switch-on leaves your pick as it is.
Only after a switch-off as the default with the G432 unplugged, or on a
profile with no output (Configuration in GNOME's Sound settings, Profile in
KDE Plasma's), does the next switch-on make the equalizer the
default again whatever the default is, and say so. The exception is
Gearbench Game as the default: the switch-on then picks nothing, since Outputs
plays Game through the equalizer when it plays to the G432.

```
gearbench-ctl g432-eq on                      switch it on; the G432 must be plugged in
gearbench-ctl g432-eq --pick 2                play preset 2, Gaming; --select, its 1.1.0 name, too
gearbench-ctl g432-eq --gain 1000:4 --bass 3  change the playing preset's gains, on or off; --band, its 1.2.1 name, too
gearbench-ctl g432-eq --preset 1 --name Mine  rename preset 1; --preset names the preset changed
gearbench-ctl g432-eq --reset                 a shipped preset back to its default name and gains
gearbench-ctl g432-eq --save-as Night         the playing preset kept as a new one, 4, which plays
gearbench-ctl g432-eq --preset 4 --delete     preset 4, saved as new, deleted; alone, the playing one
gearbench-ctl g432-eq --flat                  every gain of the preset back to 0 dB
gearbench-ctl g432-eq off                     switch it off, which removes the output
gearbench-ctl headset-noise on                noise suppression on: G432 Microphone (Noise Filter)
gearbench-ctl headset-noise test              count 3, record 5 s of it, then play them back
```

Copy from Astro A50 Gen 4 loads one of the presets in the A50's base station into
the playing preset, once the daemon has read them (see [The headset](https://github.com/gearbench/gearbench/wiki/The-headset)) and
while the base station is plugged in. Pick it in the row's list, then Copy…, and once you confirm
the playing preset takes its name, and its sound as the A50 makes it,
fitted onto the G432's ten bands with the bass and treble at 0. With none
to list, the row
says why. For the A50's own presets the fit is 0.4 to 0.5 dB from the A50's
curve on average. Those presets were made to correct the A50's own
sound, though, so on the G432 the same preset sounds different.

The presets are kept in `~/.config/gearbench/g432-eq.json`, and a change
while it plays takes effect at once. A `g432-eq.json` that cannot be read,
or that holds a preset Gearbench leaves out, takes no change until you fix
it or move it away. The Equalizer group says why, and
`gearbench-ctl g432-eq` refuses with the same words.

Switching the equalizer on writes its PipeWire configuration to
`$XDG_RUNTIME_DIR/gearbench-g432-eq.conf` and starts it as
`gearbench-g432-eq.service`, which runs until you switch it off, your last
session ends or PipeWire stops. After a login or a PipeWire restart it is off, and the G432
is back at its own volume. Beside it,
`gearbench-g432-eq-watch.service` watches PipeWire for the G432's return and
stops with it. If it cannot start, the switch-on says so, and switching the
equalizer off and on after a replug holds the G432 again. While the G432 is
unplugged, the equalizer stays listed and plays nothing, and it plays again
once the G432 is back.

## Other Logitech G headsets

Ten more headsets are in the G432's family, and Gearbench drives each as it
drives the G432: the G431 and G433 on their USB adapters,
the G633 and G635 on their cables, and the G533, G535, G733, G933, G935
and PRO X Wireless through their receivers. It drives one of them or the
G432 at a time. The G933s and the G633s use
the G935's and the G635's ids and attach as those. Only the G933 has been
tested on one. They were built from G HUB's description of each, Logitech's own
battery curves from G HUB's files, published listings of what some of them
report, and another program's drivers for them. For each one's ids, see
[The models and their ids](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids).

The Headset tab shows the page of whichever of them is plugged in, as it
shows the G432's, titled with its name, and while a headset the tab shows
on another page is plugged in too, such as the Astro A50 Gen 4, the
switcher at the top names each. With two of the family plugged in, the G432
among them or not, Gearbench drives the one it found first. A line names
the other and how to switch, such as
`G933 not driven; unplug the G432's USB adapter to use it`,
on the Headset tab's banner, in the tray's menu and under problems
in `gearbench-ctl status`. Once the one driven is unplugged, Gearbench
drives the other within a few seconds. Switching a wireless one off is not
enough: its receiver stays plugged in. `gearbench-ctl g432-eq` and
`headset-noise` act on the one driven too. The page has the G432's Microphone
group, and on a model with no equalizer of its own the
G432's Equalizer group. Its status group has
three more rows on a headset that reports a battery, such as the G933:
Battery under the status row, Battery notices above the Firmware row (see
[Low battery](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices#low-battery)), and Auto shut-off last:

- Battery, the percentage from the headset's own battery curve with its
  state after a comma when it is not on battery, such as 62% or 62%,
  charging, and Fully charged once it is full. While the headset does not
  answer its battery's read, or its receiver reports it off, as when it is
  switched off with its receiver plugged in, the row keeps the last
  reading with the time it was read. The Status row then turns amber and
  says the headset is asleep or switched off, and to switch it on or bring
  it near its receiver, and the headset's own rows are grayed out. The
  Lighting group's follow switch still turns on and off, as the Mouse
  tab's does, since Gearbench keeps it. While a headset charges past
  the point where its curve no longer tells the charge, the row says
  charging, nearly full, with no percentage. The second G733 (046d:0afe)
  gives no percentage while it charges at all: its charging curve moves
  only 10 mV from 7% to full.
- Auto shut-off, how long the headset waits with no sound before it
  switches itself off: Never, 5, 15, 30 or 60 minutes. The G933 and the
  G733 report it; on a model that does not, the row is grayed out on Not
  read. On a model not yet tested on one, as all of these but the G933 are,
  the row is grayed out and says it waits for a test on this model, because
  picking a time sets it in the headset, which keeps it. A time set elsewhere that is none of the five shows
  as one more entry.

The G933, G935 and G633 have an equalizer of their own, and on them the page
shows it in place of the G432's: an Equalizer group with a Preset row and a
slider for each of the headset's bands, as the headset lists them. A slider's
change plays in the headset once you stop moving it, and lasts until the
headset powers off. A G933 then starts flat, every band at 0 dB, and the
others are taken to do the same. A headset does not say which gains it
plays, so unless a preset is picked, Gearbench sets every band to 0 dB each
time the headset connects, after Gearbench restarts too, and the sliders
show flat then and once it is switched back on, until you move one.
The headset keeps gains of its own too, which a G933 does not play as it
starts, and Gearbench never changes them. A boost raises its band and leaves
the rest of the sound as it was.

The Preset row lists the model's preset library on this computer, each
preset by number and name, then Flat,
every band at 0 dB, and, while the bands match none of these, Custom, which
only names them and cannot be picked. Picking a preset sends its gains to the
headset, and Gearbench sends it again each time the headset connects, so it
comes back after the headset powers off; Flat stops that.
Under Preset, while a preset of the library plays, the three it starts with
included, Name renames it. Under the bands, Save as new preset… asks for a
name and saves the gains the sliders show as a preset of your own, unless
a preset of the library has them already. While a preset of the library
plays, Save as new preset… is grayed out, its tooltip naming that preset,
and Delete preset deletes it. Each model's
library starts with
Media, Gaming and Everyday, made to sound like the A50 X's (see [The Astro
A50 X and A50 Gen 5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5)) from published measurements of the model: the G933's
take its bass and its 3 to 4 kHz down, where it has more than the A50 X, and
the G935's its low mids. The G633's are the G933's, inferred: no measurement
of a G633 is published, and it is the G933's wired twin with the same
driver, so how close they come on a G633 is not known.

On a
headset that reports the first version of its equalizer, as the G935 in
one published listing does, the sliders are grayed out and the group says changes wait for a
test on this model, since that version may keep what it is sent. `gearbench-ctl g432-headset-eq` shows the bands,
the gains the headset plays and the preset picked, `--gains` sets one gain a
band, low to high, and `--flat` sets every band to 0 dB and stops sending a
preset again. `gearbench-ctl g432-headset-presets` lists the library, saves the
gains the headset plays with `--save-as NAME` (refused when a preset has them
already), and with a number renames
(`--name`), deletes (`--delete`) or picks (`--pick`) a preset.

The G431, G433, G533, G535, G635, G733 and PRO X Wireless have no equalizer
of their own, so each gets the G432's, which runs on the computer (see [The
Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432)): a separate output under the model's name, such as Logitech
G733 Equalizer, with the same bands, presets and switch, its presets kept in
a file of its own, `~/.config/gearbench/g733-eq.json` on the G733. Its three
shipped presets are the G432's, made from measurements of the G432, so on
another model they sound different. Each other headset of the G432's family, the G933,
G935 and G633 included, gets noise suppression in the same way (see [Noise
suppression](https://github.com/gearbench/gearbench/wiki/The-headset#noise-suppression)): G733 Microphone (Noise Filter) on the
G733.
Both find the headset by its USB ids. The noise suppression has been heard
on the G933 (2026-10-28); the equalizer on the computer has not been tested
on any of the seven models without one of their own.

`gearbench-ctl g432-eq` acts on the headset of the G432's family the
daemon drives, with two plugged in too, or the one it would drive, or on
the G432 with none. `--headset` picks one by its key, as `headset-spatial` does. On
a G933, G935 or G633, `g432-eq` refuses and names `g432-headset-eq`; on
any other model, `g432-headset-eq` and `g432-headset-presets` refuse and name
`g432-eq`.

The G733, G933, G935, G633 and G635 have lights, and on them the page has a
Lighting group: Follow the keyboard (see below), an Effect, one of those the
headset lists, such as Static, Breathe, Cycle or Off, and a Color, both
for every zone of the headset, and Show its own lighting. An effect or a color goes to the headset as you
pick it, and it shows until the headset powers off or you pick Show its own
lighting, which gives the lighting back to the headset, as Gearbench does
when it stops. Cycle and Off take no color, and the picker is grayed out
under them, as on the Keyboard tab. On a model tested on one, the group says under its title
whether the headset shows its own lighting or the lighting Gearbench sends,
as the Mouse tab's does. Gearbench
corrects each color it shows on the headset's lights, so a dark red or an orange
looks as it does on a keyboard. Save as its own lighting… works while Gearbench shows
the lighting. It asks first, then keeps the effect and color shown in the
headset, at full brightness whatever a G key set; the headset then shows
them without Gearbench, after a power-off too. On a headset
whose lights have a startup effect, the G933's among them, Startup effect
turns it on or off: the lights play it as the headset switches on. Where
Gearbench could not read the setting, the row is grayed out and says Not
read until a later read works; the other lighting rows still work. The
headset keeps both, so on a model not yet tested on one both rows are
grayed out: Startup effect says it waits for a test on this model, and the
group says so of Save as its own lighting. Once the first effect or color
Gearbench sends finds that a headset's lights do not take its control,
every row but Follow the keyboard is grayed out until the headset is
plugged in again, and the group says changes wait for a test on this
model, since the headset may keep an effect it is sent.
`gearbench-ctl g432-lights`
shows the zones and the effects, `gearbench-ctl g432-lights breathe --color
"#00ff00"` sends one, and without `--color` it takes the color Gearbench
last showed on that model since the daemon started, #0080ff before any. `--color`
alone recolors the effect Gearbench last showed since then, static before any,
`--release` gives them back,
`--store` keeps the one shown in the headset, and `--startup on` or `off`
sets the startup effect.

The Lighting group's Follow the keyboard switch, Follow the G915 with a G915
leading, or `gearbench-ctl headset-sync on`, makes the lights follow the
keyboard that leads, as a mouse's lighting does (see [Lighting and following
the keyboard](https://github.com/gearbench/gearbench/wiki/The-mouse#lighting-and-following-the-keyboard)).
Every zone shows the keyboard's color, the background under Per-key, at
the keyboard's brightness and live as you drag, dims with the keyboard's
idle dimming and, with Lights off when locked on, goes off with the screen lock. While a game profile with a
mouse color is loaded, the lights show that color. While the lights follow
the keyboard, Effect, Color, Show its own lighting and Save as its own
lighting… are grayed out, the Color picker shows the color the lights take,
`g432-lights` refuses an effect or `--color`,
`--release` and `--store`, and a G key's lighting step steps the keyboard's
brightness instead (below); Startup effect still works. A headset switched off takes the color when it is back.
When the machine shuts down, the lights go dark with the keyboard and stay
dark. `headset-sync off` gives the lights back what Gearbench showed on them
before, or the headset's own lighting. The setting is `headset_sync_color`
in `config.json`, one for every headset and every profile. A headset of the
G432's family whose lights Gearbench does not drive, such as the G432, is
left as it is, and `headset-sync on` names it, as it does lights none of
whose zones has a static effect, which are sent nothing; a headset of
another family, such as the Astro A50 X, is left as it is and not named.

On a G933, G935, G633 or G635, the page has a G keys group, a row for each of
G1, G2 and G3 on the left earcup, as the Mouse tab has for its buttons. A key
can do nothing, step the lighting's brightness, turn the lighting off or on,
play the next preset of the equalizer's library, turn sidetone off or back on
at its level, hold G-Shift, move the balance of [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs) as a
mouse button can, or press a keystroke or run a macro, picked in the same
dialog as a keyboard's G key. Each binding goes in the profile the Editing row
names, the M profile or the game profile loaded, as the keyboard's do, under
the model's name: G933-G1 to G933-G3 on a G933, G635-G1 to G635-G3 on a G635.
A binding that clears or takes the place of another has Undo on its message,
as on the Keyboard and Mouse tabs.
Unbound, G1 steps the lighting down, as it does under G HUB on a G933: 50%,
25%, 12%, off, then full again; G2 and G3 do nothing. The next
preset does nothing on a G635, whose equalizer runs on the computer. While
the headset shows its own lighting, a key that steps the brightness takes it
and shows the effect Gearbench last showed since the daemon started, or Static in
blue, #0080ff, at 50%, and a key that turns the lighting off or on takes it and turns it off.
The Effect row then says the lights were turned off or dimmed, and to what level.
While the lights follow
the keyboard, a step sets the keyboard's brightness in their place, as
`gearbench-ctl brightness` does, and the lights follow it: G1 steps it down
the same way, and a key that turns the lighting off or on turns the
keyboard's off, or back on at full. `gearbench-ctl
g432-lights` says what a step left showing, such as `breathe, #00ffff, at
50%` or `off`, `gearbench-ctl g432-sidetone` lists what each key does, and
`gearbench-ctl bind G933-G2 sidetone-toggle` binds one.

The keys take a binding on the G-Shift layer too, which they send while MR, a G
key or a mouse button holds the shift (see [G keys and
G-Shift](https://github.com/gearbench/gearbench/wiki/The-keyboard#g-keys-and-g-shift)): `gearbench-ctl bind G933-G2 f15 --g-shift`. A
key with no G-Shift binding does what it does on Base; `gearbench-ctl bind
G933-G2 clear --g-shift` clears its G-Shift binding, and `gearbench-ctl bind G933-G2 none
--g-shift` makes it do nothing while shifted. Bound to `g-shift`, a key holds the
shift itself, for every keyboard, every mouse and a headset's G keys, and lights
each MR LED; bound
to `balance-chat` or `balance-game`, it moves the balance between voice chat
and the game (see [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs)). A
headset switched off or out of reach lets go of what its keys hold, the
shift included. The G keys group has a Layer row as the Mouse tab's Buttons
group does, for the G-Shift bindings; on G-Shift each list starts with Same as
Base and has no G-Shift (hold), as a button's does.

![The Headset tab on the G933, picked on its switcher beside the Astro A50 Gen 4: the equalizer in the headset playing its Gaming preset, Lighting and G keys](https://github.com/gearbench/gearbench/raw/v1.3.1/docs/images/g933.png)

```
gearbench-ctl g432-auto-off 30                              off after 30 minutes of silence
gearbench-ctl g432-lights static --color "#ff0000"          one effect and color on every zone
gearbench-ctl g432-lights --release                         the headset's own lighting back
gearbench-ctl g432-lights --startup off                     no startup effect as it switches on
gearbench-ctl g432-lights --store                           the lighting shown, kept as the headset's own
gearbench-ctl headset-sync on                               the lights follow the keyboard that leads
gearbench-ctl bind G933-G2 eq-next                          the G933's G2 plays the next preset
gearbench-ctl g432-headset-eq                               the bands and the gains it plays
gearbench-ctl g432-headset-eq --gains 3,3,0,0,0,0,0,2,2,2   a gain a band, low to high
gearbench-ctl g432-headset-eq --flat                        every band at 0 dB, now and at each connect
gearbench-ctl g432-headset-presets 1 --pick                 library preset 1, sent again each time it connects
gearbench-ctl g432-eq on                                    the equalizer of the one plugged in
gearbench-ctl g432-eq --headset g733 --pick 2               the G733's, preset 2
gearbench-ctl headset-noise --headset g933 on               the G933's noise suppression on
```

The battery is read when the headset is plugged in, every minute after,
whenever the headset reports a change, and after a resume. A headset that
does not answer as it connects, such as one still switched off, is asked
again with its battery each minute: its Sidetone, Auto shut-off, Equalizer
and Lighting fill in within about a minute of it answering, and a preset
picked is sent to it then. If `gearbench-ctl g432-headset-eq` read its
equalizer first, the preset picked waits until the headset next answers
after showing as asleep, or the computer resumes. Its low-battery
notices and the tray's battery line work as the A50's do (see [Battery and
DPI notices](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices)), except that each notice says to plug in its USB cable to
charge it, and a reading of 50% or more arms them again only at the second in a row.
`gearbench-ctl g432-sidetone` reads and sets the sidetone of any of them, as
for the G432 (see [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432)), and reads the battery of one that
has one.

Until one has been tested on the hardware, its page, `gearbench-ctl g432-sidetone`
and the journal ask for a device report from it (see [Reporting a
device](https://github.com/gearbench/gearbench/wiki/Reporting-a-device)). The report reads what each one lists of its features: the first
thing a model's first test checks. A model whose report lists no sidetone,
as the G431 or another of these could, has no Sidetone row or Put back on
its page, since a page shows only what the headset has, and
`gearbench-ctl g432-sidetone` says it lists none.

On Ubuntu 26.04's kernel, Linux 7.0, the kernel's own driver for Logitech
devices takes the G935 and reads its battery too. Gearbench finds and opens
it as it does the others, and, going by the kernel's source, the two do
not get in each other's way.

`install.sh` and the package give them one WirePlumber rule,
`60-gearbench-hidpp-headsets.conf`, that selects PipeWire's
`analog-only.conf` for each one's card, as the G432's rule does for the G432. Each
then has its analog output alone, and its microphone, under the node names
PipeWire gave them before. That their cards have the G432's two outputs is
assumed, and each model's first test checks it. Gearbench Spatial plays to
each of them on its own output, as on the G432 (see [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)).
