Outputs gives your headset three outputs of its own: Gearbench Game for
games, Gearbench Chat for voice chat, and Gearbench Media for music and
videos. Each program plays on the one you pick. The headset is the one
picked in the Headset for computer sound group (see [Spatial
sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)), the one Gearbench Spatial plays to. Outputs is off until you switch it on, with the Game, Chat and
Media switch in the Outputs group, above Spatial sound on each headset's
page, or from a terminal:

```
gearbench-ctl headset-outputs on
```

Switching it on makes Gearbench Game the default output, so every program
that follows the default plays there. The window's toast says so, and the
command prints it on a `note:` line. Pick Gearbench
Chat as the output in your voice program's own settings.

While Outputs is on, the group's Apps row opens a list of the programs
playing, each by its name, a game under Proton by the game's. Discord's calls
and its Mic Test show as Discord (voice), apart from Discord's other sounds.
Pick Game, Chat, Media or Default output beside a program to move
it. From a terminal, list the programs, each with its key,
and move one:

```
gearbench-ctl headset-outputs
gearbench-ctl headset-outputs app "Output/Audio:application.name:Firefox" media
```

The output is `game`, `chat`, `media`, or `default` for the default output.
WirePlumber keeps the choice, so the program plays there again at its next
start. Programs that share a key share one choice, and the list says so;
every music player that marks its sound as music moves together. A program
whose output is set in its own settings, or in a launch option such as
`PULSE_SINK=gearbench-spatial`, moves only from there: its row says "Set in
its settings or launch option" and is grayed out. A program playing on an
output other than the three, where another program or a new default output
put it, shows "On" and that output under its name and as its pick, and
Default output moves it to the default output.

Where the three play:

- On the Astro A50 Gen 4 and the Astro A50 X, Gearbench Chat plays on the
  headset's Chat output, and Game and Media on its Game output. The headset's
  own buttons or dial set the balance between them. On the A50 X, music on
  Media reaches Stream Out, as music on Game already does.
- On every other headset, all three play on the headset's output, through its
  equalizer while that is on.
- Gearbench Spatial plays into Gearbench Game while Outputs is on. Switching
  Outputs on or off starts Spatial again on its new output, so a music player
  on Gearbench Spatial pauses once.

The group's Balance slider has 13 stops, from Chat at its left to Game at its
right. Its line gives Gearbench Chat's and Gearbench Game's levels as GNOME's
Sound settings give a volume, such as Chat 100% · Game 83% one stop toward
chat. `gearbench-ctl headset-outputs balance chat` moves the same
balance one stop toward voice chat, `balance game` toward the game, and
`balance` with a number takes the stop nearest it, from 0, all chat, to 255,
all game. In the middle, Gearbench Game and Gearbench Chat both play at full.
Each stop toward chat turns Gearbench Game down, the first by 4.7 dB, until
the end silences it, and leaves Chat at full; toward the game it goes the
other way round. Gearbench Media always plays at full. Outputs keeps the
balance and starts on it again after a restart or a login. On an A50 Gen 4,
A50 X or A50 Gen 5 the headset sets its own balance: Game and Chat play at
full, the group shows no Balance row, and the command refuses the word with
an error.

OBS's Audio Output Capture of Gearbench Game or Gearbench Chat records what
is played into that output before the balance turns it down: at a balance of
0, with the game silent in the headset, a capture of Gearbench Game still
holds it at its full level (measured 2026-10-28).

A key or a button can move the balance mid-game. Bind a G key, a headset's G
key or a mouse button to `balance-chat` or `balance-game`, on either layer, as
with `gearbench-ctl bind G1 balance-chat` or `gearbench-ctl mouse-bind G5
balance-game`. Each press moves the balance one stop toward voice chat or
toward the game, and the Balance row follows within 5 seconds. While Outputs
is off a press does nothing, and the journal of `gearbench.service` says so
once. Nor does a press while another account or a text console has the
screen.

When the headset they play on goes away, unplugged or switched off, the
three wait 2 seconds, then play on the output that was the default before you
switched Outputs on, or else on the computer's own, until the headset returns.
A line under the switch says where they play then, as `gearbench-ctl
headset-outputs` does, such as Playing on Speakers until the G432 returns.
If they have played on no headset since Outputs started, they skip the
2-second wait, and the Headset tab still shows the group. The
default output stays Gearbench Game, so the volume keys still move
Gearbench Game's volume.

Switching it off, in the group or with `gearbench-ctl headset-outputs off`,
gives you back the default output you had, unless you picked another since,
then stops Outputs. If that is a
headset unplugged at the time, another output plays until it returns, and
from then on the headset is the default output again. Music playing on
Gearbench Chat or Media, or on Gearbench Game for a program moved or set
there, pauses, and stays paused until you play it again. Each program
keeps the output you moved it to for the next time Outputs is on.

GNOME's Sound settings, when they are open as the output picked there is
unplugged, pick another output themselves, such as Gearbench Spatial, and
that one stays the default output when the headset is back, with Outputs
on or off (measured on GNOME Settings 50.3, 2026-11-11). Pick the headset
again in Sound settings, or close them before you unplug it.

WirePlumber keeps that choice, in
`~/.local/state/wireplumber/stream-properties` (under `$XDG_STATE_HOME`
where that is set), and Gearbench shows it only in the program's Apps row,
while Outputs is on and the program plays. To clear it, pick Default output
beside the program then, or, with Outputs on or off, run `gearbench-ctl
headset-outputs` while the program plays and `gearbench-ctl headset-outputs
app KEY default` with the key it lists.

Outputs runs as a service of its own, `gearbench-outputs.service`. An upgrade
of the package leaves it running on the version it started with, so nothing
you play stops; the new version takes over when it next starts, as at your
next login or when you switch Outputs off and on. A restart of the service,
with `systemctl --user restart gearbench-outputs.service` or its own after a
failure, takes the three outputs away for a moment: WirePlumber pauses the
media players on them, Firefox and Chrome among them, and they stay paused
until you play them again (measured 2026-10-28). Once the three are back,
each program you had moved to Game, Chat or Media goes back there, the
output WirePlumber keeps for it. Outputs does this at each of its starts,
switching it on included, and moves no program by itself at any other
time.

EasyEffects can move every program's output to its own. A program another
program moved stays where it put it, unless WirePlumber still keeps Game,
Chat or Media for it, as after a patchbay links it elsewhere: the next start
of Outputs moves it back there.
