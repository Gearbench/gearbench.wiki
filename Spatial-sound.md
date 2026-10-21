![The Spatial sound group](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/headset-spatial.png)

Gearbench Spatial is a 7.1 output of its own, for games. It plays on the
headset you use: the Astro A50, through Astro A50 Game, or the Logitech
G432. It renders each of the seven speakers for headphones with the SADIE II
database's measured head responses. A 5.1 or 7.1 game's rear and side sounds
then come from behind and beside you. Music and voice chat stay on the plain
outputs.

Before Gearbench 1.1.0 it was the A50's alone, named Astro A50 Spatial, with
the launch option `PULSE_SINK=gearbench-a50-spatial %command%`. That name is
gone, and a game whose launch option still names it plays on the default
output in stereo. Change its launch option to
`PULSE_SINK=gearbench-spatial %command%`. While such a game plays, the
switch's subtitle names it.

Gearbench Spatial runs as a user service of its own,
`gearbench-spatial.service`, from each login once you switch it on. The
service follows PipeWire and plays only while a headset's output is there. A
headset plugged in lacks that output while its card is on a profile without
it, such as the A50's Chat alone. With none, the output is gone until one
comes back.

With both headsets plugged in it plays to the one picked in the Headset it
plays to row, and to the other while that one is unplugged. With none picked
it plays to the one connected first. On the G432 it plays through Logitech
G432 Equalizer while the equalizer is on, so the equalizer shapes spatial
sound too. With the equalizer off it plays straight to the G432 (see [The
Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432)). At a pick, and when a plug-in, an unplug or an equalizer
switch changes where it plays, the output starts again there. A game playing
on it goes to the default output for about a second and comes back, still in
7.1.

The Spatial sound group is the last one on the Headset tab, on the A50's
page and on the G432's alike. Both show the same output and the same
settings. It switches the service with `systemctl --user` and shows what
systemd and PipeWire (`pw-dump`) say of it. The daemon has no part in it, so
the service keeps running with the daemon stopped. Without the window or the
daemon, `gearbench-ctl headset-spatial` does the same from a terminal.

The group's rows:

- Gearbench Spatial, the switch, is off until you turn it on. On enables the
  service and starts it; off stops it and disables it. On stays on across
  logins and machine restarts. Its subtitle says the state, in the table
  below.
- Headset it plays to shows while both headsets are plugged in, or once you
  have picked one: The one connected first, the default, Astro A50 or
  Logitech G432. Changing it restarts Gearbench Spatial while it runs.
- Head picks whose measured head is used. KU100, the default, is the Neumann
  KU100 (SADIE II subject D1), which listeners preferred most in SADIE II's
  own test. KEMAR (subject D2) is a dummy head with torso and shoulders.
  Changing it restarts Gearbench Spatial while it runs. While Gearbench
  Spatial is not running, as with the switch off or no headset plugged in,
  the head applies at its next start. Both headsets use the same head.
- Room is Competitive, the default, with no room: direction alone. Immersive
  adds a short, dry room about 11 dB under the sound, which moves it out of
  your head. The room changes while the output plays, with no restart. If
  you choose it while Gearbench Spatial is not running, as with the switch
  off, no headset plugged in or a start that failed, it applies at its next
  start. If you choose it while Gearbench Spatial is starting, it waits up
  to 2 s for the output. When the change fails or the output is still
  starting after 2 s, a toast says the room did not change, with the cause
  behind Details. The room then applies at the next start. Both headsets use
  the same room.
- Steam launch option shows `PULSE_SINK=gearbench-spatial %command%`, with a
  copy button.
- Other launchers shows how to set the same variable in the game's
  environment, with a copy button for `PULSE_SINK=gearbench-spatial`.
- Or pick it in GNOME says to pick Gearbench Spatial before the game starts,
  and your usual output after it quits.
- Dolby on the star shows while the switch is on and the output plays on the
  A50, or would if it were running (below).
- Outputs shows while Gearbench Spatial plays to a headset whose outputs
  GNOME still lists the old way, until WirePlumber restarts. The old way is
  the A50's Game and Chat as one output, or the G432's analog and digital
  outputs.

The switch's subtitle and its status icon:

| Subtitle | Icon |
| --- | --- |
| `Off` | none |
| `On, linked to Astro A50 Game`, or the G432's output, or `Logitech G432 Equalizer` | green check mark |
| `In use: ARC Raiders, 8 channels, 3 streams`, a game playing on it | green check mark |
| `Starting` | amber warning sign |
| `On; waits for Astro A50 Game or a Logitech G432's output` | amber warning sign |
| `On, but stopped: switch it off and on again` | amber warning sign |
| `On, but not linked to Astro A50 Game` or `the G432`, and PipeWire's reason when it gives one | amber warning sign |
| `Off, but a Gearbench Spatial runs that Gearbench did not start` | amber warning sign |
| `Did not start: journalctl --user _SYSTEMD_USER_UNIT=gearbench-spatial.service says why` | red error sign |
| `On, but no chain runs: the chain was not written for ...`, with the cause | red error sign |
| `On, but PipeWire's pw-dump is not installed` | red error sign |
| `On, but PipeWire could not be read: ...` | red error sign |
| `Not installed: run ./install.sh again, or install the Gearbench package` | red error sign |
| `systemctl --user did not answer: ...` | red error sign |

`On, but no chain runs` says what kept Gearbench Spatial from starting on
the headset, such as a missing file. It tries again when you plug the
headset in again, switch spatial sound off and on, or change the head or the
headset it plays to.

A game that sends only 2 channels adds a line saying to set its audio output
to surround or System Default and start it again. A game whose launch option
names the old `gearbench-a50-spatial` adds one saying to change it. The
switch and the three choices are grayed out while a change runs, and when
the service is not installed or systemctl does not answer. While systemctl
does not answer, the switch stays where it was. The three launch rows are
hidden while the service is not installed.

A change that fails shows a toast saying why: systemctl's or PipeWire's own
error when it prints one, and Gearbench's words otherwise. An error too long
for a toast shows a short line, with the whole error behind Details. When a
choice cannot be saved to `spatial.json`, the toast names that file and
gives the system's error, as in
`Could not save ~/.config/gearbench/spatial.json: Permission denied`.

To play a game on Gearbench Spatial:

- Steam: paste the launch option into the game's Properties, General,
  Launch Options.
- Lutris: the game's Configure, System options, Environment variables, with
  `PULSE_SINK` as the key and `gearbench-spatial` as the value.
- Heroic: the game's Settings, Advanced, Environment Variables, with the
  same name and value.
- A terminal: `PULSE_SINK=gearbench-spatial <the game's command>`.
- Or choose Gearbench Spatial as the output in GNOME's quick settings before
  the game starts. GNOME keeps that choice as the default, so pick your usual
  output again when the game is done.

In the game's own audio settings, choose surround, 7.1 or System Default,
not stereo or headphones. A game with a headphone mode of its own is better
left on the headset's own output with that mode. A Proton game picks its
channel count once, when it opens its audio, so switch spatial sound on
before the game starts. With spatial sound off, a game with the launch
option plays on the default output in stereo. If you switch spatial sound on
later, the game moves to Gearbench Spatial still in stereo, and the second
line says to start it again.

The launch option names the output, and any program can make an output of
that name. If one does while spatial sound is off, the switch's subtitle
says a Gearbench Spatial runs that Gearbench did not start, and the game
plays into that program's output.

While a game plays on Gearbench Spatial on the A50, keep the headset's Dolby
button on the star, which is Dolby off. Otherwise the base station processes
the sound a second time. No USB command reads the button, so the Dolby on
the star row reminds you. Its icon turns to an amber warning sign while
something plays on the A50. A toast says so when the Headset tab finds
something playing there that its last look did not. A look that could not
read systemd or PipeWire leaves the icon as it was and shows no toast. The
tab looks as it comes up, as its page changes, and every 5 seconds while it
shows. So a game started while the window is closed or on another tab gets
the toast when you next open the tab, if it still plays.

A flatter EQ preset suits Gearbench Spatial. The head measurements assume a
neutral headphone, and Astro's ASTRO preset adds 7 dB at 4 and 7 kHz, where
the front and back cues are.

The head, the room and the headset picked are kept in
`~/.config/gearbench/spatial.json`. On and off is the service's enable link,
kept by systemd. The service writes its PipeWire configuration to
`$XDG_RUNTIME_DIR/gearbench-spatial.conf` each time it starts the output,
for the headset it plays to. It logs to
`journalctl --user _SYSTEMD_USER_UNIT=gearbench-spatial.service`, the
command its `Did not start` subtitle names, with a line each time the output
starts on a headset or stops for want of one.
`journalctl --user -u gearbench-spatial` also shows what systemd says of the
service, such as a start refused after five failures, and any line another
program of yours logs under its name.
