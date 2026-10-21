Gearbench sets the sidetone of the Logitech G432, a wired headset, through
its USB adapter (`046d:0a9c`), and gives it an equalizer. Both were built
from what others report of the headset, and tried on a G432 on 2026-10-17
and again on 2026-10-18. A change made since has not been tried on one yet.
`gearbench-ctl status` names the G432 when its adapter is plugged in.

`install.sh` and the package give the adapter a WirePlumber rule,
`60-gearbench-logitech-g432.conf`, that selects PipeWire's own
`analog-only.conf` profile set for it. Without the rule, PipeWire offers the
adapter's one output twice, as analog and as digital stereo. Only the analog
one moves the adapter's own volume, and a switch between the two stops the
sound and pauses players. With the rule, the adapter has the analog output
alone, and the microphone. The node names stay the ones PipeWire gave them
before, such as
`alsa_output.usb-Logitech_G432_Gaming_Headset_<serial>-00.analog-stereo`,
where `<serial>` is what the adapter reports. So a saved volume or a
program's saved choice still points at the same output. WirePlumber reads
the rule when it starts, as with the A50's files (see [Game and Chat](https://github.com/gearbench/gearbench/wiki/The-headset#game-and-chat)).

![The Headset tab on the Logitech G432, picked on its switcher beside the Astro A50: Sidetone, Microphone with Noise suppression, and Equalizer](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/g432.png)

The Headset tab shows the G432's page while its adapter is plugged in, and
the A50's otherwise. With both plugged in, a switcher at the top of the tab
picks one. The page, from the top:

- Logitech G432. Its status row says Connected, with the adapter's node in
  its tooltip. Its Firmware row gives the version the adapter reported when
  it was plugged in, such as U1 42.00.B0001, or Not read.
- Sidetone, with its slider, Sidetone: your voice in the earcups, whose row
  gives the level, such as 40%, or Not read, and Put back, which names the
  level it puts back.
- Microphone, with the Noise suppression switch.
- Equalizer, with the Logitech G432 Equalizer switch, Preset, Name, a slider
  each for the bass, the ten bands and the treble, Copy from Astro A50, Save
  as new, Reset to default and Delete preset.
- Spatial sound, the same group as on the A50's page (see [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)).

A slider sends its change once you stop moving it.

The sidetone is your voice in the earcups: how loud the microphone is in
them, from 0 to 100. `gearbench-ctl g432-sidetone` shows the firmware
version and reads the level from the headset, and
`gearbench-ctl g432-sidetone 20` sets it. The daemon reads the level each
time the adapter is plugged in. It keeps the first level it read since it
started, through an unplug too. `gearbench-ctl g432-sidetone reset` puts
that level back, or 0 when the daemon wrote a level before any read found
one. If you hear nothing, open the microphone in a program, such as the
input level meter in GNOME's Sound settings, and listen again. The headset
keeps its level through an unplug.

Noise suppression, in the Microphone group, makes Logitech G432 Microphone,
a cleaned-up input from the G432's microphone. Pick it as the input in a
game or chat app, or in GNOME's Sound settings. It is meant for steady
background noise, such as a fan or a hum. In a test without a headset,
steady white noise came through about 18 dB lower (measured 2026-10-18). The
G432's own microphone stays as it is, so a program that records that one
hears it unchanged. It is off until you switch it on, and Gearbench never
makes it the default input.

Noise suppression is PipeWire's own echo-cancel module with its webrtc
plugin, so nothing is installed for it. Its automatic gain stays off, so
your voice keeps the level you set. Its echo canceler also runs, on the
sound of the default output. `gearbench-ctl g432-noise on` and `off` do the
same, and `gearbench-ctl g432-noise` says whether it runs and what it
cleans. Switching it on writes its PipeWire configuration to
`$XDG_RUNTIME_DIR/gearbench-g432-mic.conf` and starts it as
`gearbench-g432-mic.service`, which runs until you switch it off or log out.
It refuses while the G432 is not plugged in, or while its sound profile has
no microphone. It has been heard on a G432, not yet in a call.

While the daemon drives it, Gearbench sends the adapter only the sidetone's
lookup, its read and its write, and the three questions that read its
firmware version when it is plugged in. When the daemon is not running,
`gearbench-ctl report` asks it more, each a read (see [Reporting a device](https://github.com/gearbench/gearbench/wiki/The-command-line#reporting-a-device)).
Only Gearbench should talk to the adapter: another program on its node sees
Gearbench's replies and mixes its own in.

The equalizer is not in the headset: it is a separate output, Logitech G432
Equalizer, that plays to the G432 and to no other output. It is off until
you switch it on. Switching it on makes it the default output while the
G432's own output is the default, and after it went off as the default with
the G432 unplugged (below). Otherwise, pick it in GNOME's Sound settings, or
in a program's own output setting. It has ten bands an octave apart, from 32
Hz to 16 kHz, and a bass shelf at 100 Hz and a treble shelf at 8 kHz, each
from -12 to +12 dB. A boost raises its band on top of the volume and leaves
the rest of the sound as it was, so near full volume a boosted band can
clip. If a loud passage crackles, lower the volume or the boost.

The equalizer plays one of its presets, each a name and its gains. A change
in the tab goes to the one playing: pick it in Preset and rename it in Name.
Save as new keeps the one playing, as it sounds now, as a new preset under
the name typed there, and plays it. There can be 16 presets in all. The G432
has presets of its own, apart from the A50's. Three are shipped, and Reset
to default puts back a shipped preset's own name and gains. A preset saved
as new has no default. Delete preset takes it out once you confirm, and the
preset before it plays in its place, as `gearbench-ctl g432-eq --delete`
does. A shipped one is never deleted.

The shipped three are the A50's three, made for the G432 from published
measurements of it. They aim at the Harman over-ear target, the response
most listeners prefer in Harman's studies. On a G432 the gains as designed
sounded too subtle, so each preset ships at 2.5 times them. Everyday adds
bass and lifts voices, and plays until you pick another. Rock and Alt adds
more bass and cuts the low mids. FPS Spatial takes the bass down and lifts
the region where footsteps and reloads are heard. The largest boost in any
of them is about +11.6 dB, near 4 kHz in FPS Spatial.

While the equalizer is on, the G432's own output is held at 0 dB, the
adapter's volume with no cut, about 83 % in GNOME's Sound settings. So the
equalizer's volume sets how loud it is. Switching the equalizer on sets its
volume to sound as loud as the G432's own output did. Switching it off sets
the G432's own volume to sound as loud as the equalizer did. The two show
different numbers for the same loudness, since the equalizer's 100 % is the
G432's 0 dB. The G432 at 40 % is the equalizer at about 48 %. With the G432
above 83 %, the equalizer starts at 100 %, a little quieter than the G432
was, because more would add gain that clips a loud passage.

While the equalizer is on, something that plays straight to the G432's own
output plays at that 0 dB, which can be louder than before. Send it to the
equalizer instead. A G432 unplugged and plugged back while the equalizer is
on is held at 0 dB again within a few seconds of its return. With the
equalizer off, a replug changes nothing.

If the hold or the put-back fails, the window or `gearbench-ctl g432-eq`
says so, and the equalizer still switches. If the equalizer's volume cannot
be set at a switch-on, it says so too, and the G432's own output is not
held, so both volumes apply. If the equalizer cannot be made the default at
a switch-on while the G432's own output is the default, it says so, and the
G432 is not held either. What plays there stays at the G432's own volume.
Switch the equalizer off and on to try again.

While the equalizer is on, Gearbench Spatial on the G432 plays through it
(see [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)), and after a switch-off straight to the G432 again. A
switch-on waits up to 2 s, before the hold, for Gearbench Spatial to move to
the equalizer. If it has not moved by then, the switch-on says so and does
not hold the G432, so spatial sound is no louder. Switch the equalizer off
and on to try again.

Switching the equalizer on while the G432's own output is the default makes
the equalizer the default, and says so. What plays on the G432 then moves to
the equalizer, as loud as before. Switching it off while it is the default
output makes the G432's own output the default first, and says so. What
plays on the equalizer then moves to the G432 before the equalizer goes.
Switching it on again while the G432's own output is still the default makes
the equalizer the default again. With another output the default, such as
one you picked after the switch-off, a switch-on leaves your pick as it is.
Only after a switch-off as the default with the G432 unplugged does the next
switch-on make the equalizer the default again whatever the default is, and
say so.

```
gearbench-ctl g432-eq on                      switch it on; the G432 must be plugged in
gearbench-ctl g432-eq --select 2              play preset 2, FPS Spatial
gearbench-ctl g432-eq --band 1000:4 --bass 3  change the playing preset's gains, on or off
gearbench-ctl g432-eq --preset 1 --name Mine  rename preset 1; --preset picks the preset changed
gearbench-ctl g432-eq --reset                 a shipped preset back to its default name and gains
gearbench-ctl g432-eq --save-as Night         the playing preset kept as a new one, 4, which plays
gearbench-ctl g432-eq --preset 4 --delete     preset 4, saved as new, deleted; alone, the playing one
gearbench-ctl g432-eq --flat                  every gain of the preset back to 0 dB
gearbench-ctl g432-eq off                     switch it off, which removes the output
gearbench-ctl g432-noise on                   noise suppression on: Logitech G432 Microphone
```

Copy from Astro A50 loads one of the presets in the A50's base station into
the playing preset, once the daemon has read them (see [Saving](https://github.com/gearbench/gearbench/wiki/The-headset#saving)) and while
it is plugged in. Pick it in the row's list, then Copy, and the playing
preset takes its name, and its sound as the A50 makes it, fitted onto the
G432's ten bands with the bass and treble at 0. With none to list, the row
says why. For the A50's own presets the fit is 0.5 to 0.8 dB from the A50's
curve on average. Those presets were made to correct the A50's own
sound, though, so on the G432 the same preset sounds different.

The presets are kept in `~/.config/gearbench/g432-eq.json`, and a change
while it plays takes effect at once. A `g432-eq.json` that cannot be read,
or that holds a preset Gearbench leaves out, takes no change until you fix
it or move it away. The Equalizer group says why, and
`gearbench-ctl g432-eq` refuses with the same words. Before
the presets, `g432-eq.json` held the gains alone. Those gains become preset
1, named Custom, which plays, unless every gain was 0 dB. The old file is
kept as `~/.config/gearbench/backup/g432-eq.v1.json` before the first save
over it.

Switching the equalizer on writes its PipeWire configuration to
`$XDG_RUNTIME_DIR/gearbench-g432-eq.conf` and starts it as
`gearbench-g432-eq.service`, which runs until you switch it off or log out.
After a login it is off, and the G432 is back at its own volume. Beside it,
`gearbench-g432-eq-watch.service` watches PipeWire for the G432's return and
stops with it. If it cannot start, the switch-on says so, and switching the
equalizer off and on after a replug holds the G432 again. While the G432 is
unplugged, the equalizer stays listed and plays nothing, and it plays again
once the G432 is back.
