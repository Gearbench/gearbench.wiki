![The Spatial sound group: Gearbench Spatial on, its Head and Room, and the three ways to send a game to it](https://github.com/gearbench/gearbench/raw/v1.3.3/docs/images/headset-spatial.png)

Gearbench Spatial is a 7.1 output of its own, for games. It plays on the
headset you use:

- the Astro A50 Gen 4, through Astro A50 Game
- the Astro A50 X, through A50 X Game
- the Logitech G432 or another headset of its family (see [Other Logitech G headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets))
- the first output of an Astro A50 Gen 5, a PRO X 2 LIGHTSPEED, a G522
  LIGHTSPEED or a G325 LIGHTSPEED

It renders each of the seven speakers for headphones with the SADIE II
database's measured head responses. A 5.1 or 7.1 game's rear and side
sounds then come from behind and beside you. Music and voice chat stay on
the plain outputs.

To play a game on Gearbench Spatial, with its switch on (below):

- Steam: paste the Steam launch option row's
  `PULSE_SINK=gearbench-spatial %command%` into the game's Properties,
  General, Launch Options.
- Lutris: the game's Configure, System options, Environment variables, with
  `PULSE_SINK` as the key and `gearbench-spatial` as the value.
- Heroic: the game's Settings, Advanced, Environment Variables, with the
  same name and value.
- A terminal: `PULSE_SINK=gearbench-spatial <the game's command>`.
- Or pick Gearbench Spatial as your output before the game starts, in
  GNOME's quick settings or the volume menu in KDE Plasma's panel. It stays
  your default output, so pick your usual one again when the game is done.

In the game's own audio settings, choose surround, 7.1 or System Default,
not stereo or headphones. A game with a headphone mode of its own is better
left on the headset's own output with that mode. A Proton game picks its
channel count once, when it opens its audio, so switch Gearbench Spatial on
(below) before the game starts. With Gearbench Spatial off, a game with the
launch option plays on the default output in stereo. If you switch spatial
sound on later, the game moves to Gearbench Spatial still in stereo; a line
under the switch's subtitle says to start the game again.

While a game plays on Gearbench Spatial on the Astro A50 Gen 4, keep the
headset's Dolby button on the star, which is Dolby off. Otherwise the base station processes
the sound a second time. No USB command reads the button, so the Dolby
button row reminds you. A toast also says so when the Headset tab finds
something playing there that its last look did not. The tab looks as it
comes up and every 5 seconds while it shows.

A flatter equalizer preset suits Gearbench Spatial. The head measurements
assume a neutral headphone, and Astro's ASTRO preset adds 7 dB at 4 and
7 kHz, where the front and back cues are.

Gearbench Spatial plays quieter than the same game played straight to the
headset: about 4 to 6 dB for a game in stereo, worked out from its filters,
not measured. Each ear hears every speaker through the head measurements,
and loud sounds added up that way would go past the most the headset can
play, so Gearbench Spatial mixes them at half level. Turn the volume up to
make up for it.

Once you switch it on, Gearbench Spatial runs from each login as a user
service of its own, `gearbench-spatial.service`. The service follows
PipeWire and plays only while a headset's output is there. A headset plugged
in lacks that output while its card is on a profile without it, such as the
A50's Chat alone. With no headset's output there, Gearbench Spatial is gone
from the desktop's sound settings until one comes back.

With more than one headset plugged in, it plays to the one picked in the
Headset for computer sound group (below), as Outputs does. While that one
is unplugged, it plays to the one connected first of the others; with none
picked, to the one connected first. On the G432 it plays through Logitech
G432 Equalizer while the equalizer is on, so the equalizer shapes spatial
sound too. With the
equalizer off it plays straight to the G432 (see [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432)). Another
headset of the G432's family with an equalizer on the computer works the same way
with its own. While Outputs is on, it plays into Gearbench Game instead, on
any headset, and Gearbench Game plays through the equalizer while that is on
(see [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs)). At a pick, and when a plug-in, an unplug, an
equalizer switch or switching Outputs on or off changes where it plays, the
output starts again there. A game playing on it then goes to the default
output for about a second and comes back, still in 7.1.

The Spatial sound group is the last one on each headset's page, and each
page's group shows the same output and the same settings. The group switches
the service with `systemctl --user` and shows what systemd and PipeWire
(`pw-dump`) say of it. The daemon has no part in it, so the service keeps
running with the daemon stopped. Without the window or the daemon,
`gearbench-ctl headset-spatial` does the same from a terminal.

The Headset for computer sound group, above Outputs and Spatial sound on
each headset's page, has one row, Headset: the headset Gearbench Spatial and
Outputs play to. It shows while more than one headset is plugged in, or once
you have picked one. Its choices are The one connected first, the default,
and each headset plugged in, by its name, such as Astro A50 Gen 4 or G432.
While the tab shows, the list follows a headset plugged in or out within 5
seconds. While the headset you picked is unplugged, the row shows The one
connected first, where the sound goes then, and shows your pick again when
it comes back: the pick stays saved. To drop it while it is unplugged, pick
another headset and then The one connected first, or run
`gearbench-ctl headset-spatial --headset first`. Changing the pick restarts
Gearbench Spatial while it runs.
`gearbench-ctl headset-spatial --headset` sets the same pick for any
headset, plugged in or not, by its key, such as `a50` or `g432`.

The Spatial sound group's rows:

- Gearbench Spatial, the switch, is off until you turn it on. On enables the
  service and starts it; off stops it and disables it. On stays on across
  logins and machine restarts. Its subtitle says the state, in the table
  below.
- Head picks whose measured head is used. KU100, the default, is the Neumann
  KU100 (SADIE II subject D1), which listeners preferred most in SADIE II's
  own test. KEMAR (subject D2) is a dummy head with torso and shoulders.
  Changing it restarts Gearbench Spatial while it runs. While Gearbench
  Spatial is not running, as with the switch off or no headset plugged in,
  the head applies at its next start.
- Room is Competitive, the default, with no room: direction alone. Immersive
  adds a short, dry room about 11 dB under the sound, which moves it out of
  your head. The room changes while the output plays, with no restart. If
  you choose it while Gearbench Spatial is not running, as with the switch
  off, no headset plugged in or a start that failed, it applies at its next
  start. If you choose it while Gearbench Spatial is starting, it waits up
  to 2 s for the output. When the change fails or the output is still
  starting after 2 s, a toast says why; a room that was saved applies at the
  next start.
- Steam launch option shows `PULSE_SINK=gearbench-spatial %command%`, with a
  copy button.
- Other launchers says to set the same variable in the game's environment,
  with a copy button for `PULSE_SINK=gearbench-spatial`.
- Default output says to pick Gearbench Spatial before the game starts, and
  your usual output after it quits. The desktop's sound settings list it.
- Dolby button shows while the switch is on and the output plays on the
  A50, or would if it were running (above).
- Headset outputs shows while the desktop still lists a headset's outputs the
  old way, until WirePlumber restarts: the A50's Game and Chat as one output,
  the A50 X with no Game output, or the analog and digital outputs of the G432
  or another headset of its family. It shows for the headset Gearbench Spatial plays
  to, and for an A50 or an A50 X listed that way while no other headset's
  output is there: Gearbench Spatial then has nothing to play to. On the A50
  and the A50 X the row asks for the restart, which shows Game and Chat apart.
  The analog output of the G432's family is there either way, so for
  them the row says the outputs change at the next restart. It also shows
  while Gearbench Spatial plays to an A50 Gen 5, PRO X 2, G522 or G325 that
  lists outputs other than PipeWire's default gives it. Restarting WirePlumber
  does not change those: a rule outside Gearbench sets them, and the row says
  so. `gearbench-ctl headset-spatial` says the same on its `outputs:` line.

The switch's subtitle and its status icon:

| Subtitle | Icon |
| --- | --- |
| `Off` | none |
| `On, linked to` what it plays to, as `Astro A50 Game`, `A50 X Game` or `Logitech G432 Equalizer` | green check mark |
| `In use: ARC Raiders, 8 channels, 3 streams`, a game playing on it | green check mark |
| `Starting` | spinner |
| `Stopping` | spinner |
| `On, waiting for Astro A50 Game or a Logitech G headset's output` | amber warning sign |
| `On, but stopped: switch it off and on again` | amber warning sign |
| `On, but not linked to` the headset or its output, as `Astro A50 Game`, `A50 X Game` or `the G432`, and PipeWire's reason when it gives one | amber warning sign |
| `Off, but a Gearbench Spatial runs that Gearbench did not start` | amber warning sign |
| ``Did not start: `journalctl --user _SYSTEMD_USER_UNIT=gearbench-spatial.service` says why`` | red error sign |
| `On, but no chain runs: the chain was not written for ...`, with the cause | red error sign |
| `On, but PipeWire's pw-dump is not installed` | red error sign |
| `On, but PipeWire could not be read (...)` | red error sign |
| ``Not installed: run `./install.sh` again, or reinstall the Gearbench package`` | red error sign |
| `systemctl --user did not answer: ...` | red error sign |

`On, but no chain runs` says what kept Gearbench Spatial from starting on
the headset, such as a missing file. It tries again when you plug the
headset in again, switch spatial sound off and on, or change the head or the
headset it plays to.

A game that sends only 2 channels adds a line saying to set its audio output
to surround or System Default and start it again. A game whose launch option
names the old `gearbench-a50-spatial` adds one saying to change it. The
switch, Head, Room and the Headset row above Outputs are grayed out while a
change runs, while the service is not installed and while systemctl does
not answer. While systemctl does not answer, the switch and the three launch
rows stay where they were. The launch rows are hidden while the service is
not installed.

A change that fails shows a toast saying why: systemctl's or PipeWire's own
error when it prints one, and Gearbench's words otherwise. An error too long
for a toast shows a short line, with the whole error behind Details. When a
choice cannot be saved to `spatial.json`, the toast names that file and
the cause, as in
`Could not save ~/.config/gearbench/spatial.json: Permission denied`. A
folder on its path that links to a folder that is not there is named, with
where it points.

The launch option names the output, and any program can make an output of
that name. If one does while spatial sound is off, the switch's subtitle
says a Gearbench Spatial runs that Gearbench did not start, and the game
plays into that program's output.

The head, the room and the headset picked are kept in
`~/.config/gearbench/spatial.json`. On and off is the service's enable link,
kept by systemd. Each time the service starts the output, it writes its
PipeWire configuration for the headset it plays to into
`$XDG_RUNTIME_DIR/gearbench-spatial.conf`. It logs a line each time the
output starts on a headset or stops for want of one, to
`journalctl --user _SYSTEMD_USER_UNIT=gearbench-spatial.service`, the
command its `Did not start` subtitle names.
`journalctl --user -u gearbench-spatial` also shows what systemd says of the
service, such as a start refused after five failures, and any line another
program of yours logs under its name.
