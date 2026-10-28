![The Headset tab on the Astro A50 Gen 4: its status group, Microphone and Equalizer](https://github.com/gearbench/gearbench/raw/v1.2.1/docs/images/headset.png)

The Headset tab has a page for each headset plugged in, and a switcher at
its top picks one while more than one is plugged in. This section covers the
Astro A50 Gen 4's page, and the Mic input and Input level rows every
headset's page has. Each other headset's page and commands have a section of
their own. "The Logitech G432" has its ten relatives under it in "Other
Logitech G headsets". The page in "The Astro A50 X and A50 Gen 5" also shows
the PRO X 2, G522 and G325 LIGHTSPEED (see [The PRO X 2, G522 and G325
LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/The-PRO-X-2,-G522-and-G325-LIGHTSPEED)). "Spatial sound" covers the group every page ends with.

The A50 Gen 4's page and the `gearbench-ctl headset` commands cover the
Astro A50 Gen 4 through its base station, on USB with its switch on PC
(`9886:002c`). With its switch on Console the base station has no control
interface, and Gearbench does not look for the Xbox edition (`002d`).

Gearbench sends the A50 Gen 4's base station only the commands on a fixed
list and refuses any other before it is sent, among them a reset, the
bootloader and the headset's firmware updater. It never updates the base
station's or the headset's firmware. Only Gearbench may talk to the base
station: another program that drives these devices sees Gearbench's replies
and mixes its own in.

A change goes to the base station's memory and is in effect at once; Save
writes it to flash (see [Saving](#saving)). Gearbench checks every value before it
sends it, since the base station clamps nothing. The tab shows what the base
station reads back. Until the daemon has read every setting once, a setting
not read yet says Not read, with its control off. After that, the tab leaves
out a row whose setting the base station would not read.

The tab asks the daemon to read every setting and preset again, as
`gearbench-ctl headset --read` does: the first time the tab shows with the
base station answering, and again after the base station or the daemon was
lost. The daemon also reads them all again when the headset links to its
base station, after a save and after a resume, since the base station may
have lost what its memory held. While a save runs, the read waits for it to
end.

The A50 Gen 4's page, from the top:

- the Astro A50 Gen 4 group with its status, Battery, Firmware, Balance, Game
  output and Chat output
- Microphone
- Equalizer
- Stream mix
- Base station
- Revert to saved
- Spatial sound

The A50's two outputs in GNOME's Sound settings come from `install.sh` and
the package (see [Game and Chat](#game-and-chat)), and the page sets their volume.

## Status and battery

The status group is titled with the model, Astro A50 Gen 4. Its Status row
says Through its base station, with a green check mark, while the headset
is on and linked to its base station. While the headset has no link to its
base station, it says, in amber, Switched off or out of range. While the
headset sits on its base station switched off, it says Switched off, docked.
While the base station does not answer, it says, in amber, that the base
station is not answering, with what to do. The Status row's tooltip gives
the node. The Firmware row gives the versions of the base station and, once
it has been on, the headset, or Not read.

The Battery row gives the headset's charge, with charging after it while it
charges, or Fully charged, amber below 30% and red below 15% while not
charging. At 100% on its base station it says Fully charged, though the base
station no longer reports it charging. While the headset is on, the daemon reads the
battery once a minute, and again when the headset is put on or taken off its
base station.

While the headset is off or the base station does not answer, the row keeps
the last reading and adds the time it was read, with the date for a reading
from an earlier day. The row shows a dash while no base station is
attached or the daemon cannot be asked, and Not read while the
headset has not been on and linked to its base station since the base
station was plugged in or the daemon started.

The Balance row is the live mix that the headset's Game and Voice buttons
set, such as Voice 50% · Game 50%, as on the A50 X's page. The row is a
reading with no slider, and shows while the headset is on. Writing Default
balance moves the live mix to the same place.

Under it, Game output and Chat output are the volume of the base station's
two outputs, from 0 to 100%, the one GNOME's Sound settings show and set for
Astro A50 Game and Astro A50 Chat. A slider follows a drag, and so does the
sound; a change made in GNOME shows in the row at the tab's next read, within
5 seconds. Over-amplification in GNOME can take an output past 100%: the row
says the level, and the slider stays at its end. A row says Not in PipeWire
while its output is not there (see [Game and Chat](#game-and-chat)). `gearbench-ctl
headset-volume a50` prints both and the microphone's, and `gearbench-ctl
headset-volume a50 chat 60` sets one, with no daemon.

`gearbench-ctl headset` prints the same, a line each: `headset:`, which
reads `on` or `switched off or out of range`, and `on, docked` or
`switched off, docked` while the headset sits on its base station;
`firmware:`; `battery:`; and `balance:`. While the base station does not
answer, the command says so and gives the time of the readings below, dated
when they are from an earlier day. Before the first full read, it says the
settings have not all been read yet. `gearbench-ctl status` says whether a
base station is attached.

Every 5 s, whether or not the window is open, the daemon asks the base
station whether the headset is on and, while it is, for the live balance and
the active preset. This lets the tab follow the headset's own buttons while
the window is not the active one.

## Microphone

| Row | Command | Values |
| --- | --- | --- |
| Mic level | `gearbench-ctl headset-set mic-level 70` | 0 to 100% |
| Sidetone: your voice in the earcups | `gearbench-ctl headset-set sidetone 40` | 0 to 100% |
| Noise gate | `gearbench-ctl headset-set noise-gate home` | Streaming, Night, Home, Tournament |
| Mic EQ | `gearbench-ctl headset-set mic-eq bright` | Bright, Airy, Warm |

Streaming is the lightest gate and Tournament the strongest, which gates the
sidetone too; Home is Astro's default. Each noise gate's entry in the list
has a tooltip that says what it is for. A slider is sent once it has stayed
put for 0.3 s, or when the window closes, so a drag is one write.
`gearbench-ctl headset-set` answers with the value read back, and the saved
value while flash holds another.

## Mic input

Each headset's page has Mic input above Input level: the volume of the
headset's microphone, from 0 to 100%, the one GNOME's Sound settings show and
set for it under Input. A slider follows a drag, and so does the
microphone's level; a change made in GNOME shows in the row at the page's
next read, within 5 seconds. Over-amplification in GNOME can take it past
100%: the row says the level, and the slider stays at its end. The row says
Not in PipeWire while the microphone is not there; a table says what to do
(see [Input level](#input-level)). On the A50 Gen 4, Mic level above it is another
level, the base station's own. `gearbench-ctl headset-volume g432 mic` prints
the G432's, and `gearbench-ctl headset-volume g432 mic 80` sets it, with no
daemon; another headset goes by its key, the short name
`headset-spatial --headset` takes, such as `g733`. The key can come with `--headset` too: `gearbench-ctl
headset-volume --headset g432 mic 80`.

## Input level

Each headset's page ends its Microphone group with Input level, a bar that
shows how loud the headset's microphone is as you speak. It moves as the
input level in GNOME's Sound settings does, on the same scale: from silence
at the left to the loudest the microphone sends at the right, following the
loudest moment of each 1/25 of a second. Set the noise gate by watching it:
stay quiet, and the bar falls back, further with a stronger gate.

The bar reads the microphone only while its page shows in the window. It
stops when you switch to another tab or headset, close the window, or the
headset goes away, and a few seconds after you minimize the window, cover
it or lock the screen. To read it, Gearbench runs PipeWire's own recorder,
`pw-record`, on that headset's microphone, never on another. It keeps no
sound: each 1/25 of a second is read into memory, its level taken and the
sound dropped, and none of it is written to a file or sent anywhere. While
the bar reads, the microphone is open as for any program that records, and
GNOME shows its microphone icon in the top bar.

Where it cannot read, the line under its title says why, and the page tries
again every 5 seconds while it shows:

| Line | What to do |
| --- | --- |
| Not in PipeWire | Plug the headset in, and in GNOME's Sound settings pick a Configuration for it that has a microphone. |
| pw-record is not installed | Install PipeWire's tools, the `pipewire-bin` package on Debian and Ubuntu. |
| pw-record did not run: ... | The rest of the line says why. |
| PipeWire could not be read: ... | The rest of the line says why. |
| pw-record stopped | Its tooltip gives what pw-record said, or how it ended. |

## Equalizer

The base station holds three equalizer presets, each a name and five bands,
and plays the active one. The Preset row lists them by number and name and
switches the active one, as `gearbench-ctl headset-set preset 2` does. The
rows under it edit the active preset:

- Name, sent with its apply button: 1 to 49 bytes, with no control
  character. `gearbench-ctl headset-eq --name "Night"` does the same.
- Band 1 to Band 5: each row's slider is the band's gain, -7 to +7 dB, and
  its subtitle gives the frequency and the gain, as 2.5 kHz, +3 dB. Expanded, a band shows
  Frequency, 80 to 15000 Hz. Bands 2 to 4 also show Width, 0.1 to 3.0: the
  band's width as a multiple of its frequency (1/Q), where 2.0 is wide and
  0.5 narrow. Bands 1 and 5 are shelves and have no width. A gain is sent
  after 0.3 s at rest, a frequency or a width after 0.6 s.

`gearbench-ctl headset-eq` changes any slot's preset with `--slot N`
(`--preset N`, its name in Gearbench 1.1.0, too), and the active one
without it. `--gains 0,2,0,-1,3` sets all five gains, and `--band
3:2750:1.5` sets one band's frequency and width (`--band 1:90` for a shelf),
once for each band. A width is rounded to a tenth, as the Width row shows
it. Gearbench checks everything before the first write, so one bad value
writes nothing. The command answers with the preset as read back.

Import from Astro Command Center… loads an `.astroeq` file, the preset file
Astro's app writes on Windows or the Mac. It goes into the preset that was
active when the dialog opened: its name, its five gains and all five bands.
`gearbench-ctl headset-import "A50 MOD KIT.astroeq" --slot 3` does the
same for any slot.

A file that does not parse, or holds a value that is missing, out of range
or not a number (a whole number for a gain or a frequency), is refused
before anything is sent, and the message names it. A `Name` that holds a
control character is refused too. Both refuse anything but a regular file,
such as a named pipe or a device, and a file over 16 KiB. In the name, a
line or paragraph separator, or a character that turns the direction of the
text after it, becomes U+FFFD.

Reset to default, under Save as new preset…, writes the active slot's
default to the base station, its name with its gains and bands: Media in
slot 1, Gaming in 2 and Everyday in 3, the names of the G432's shipped
presets too. Gearbench designed the three from published measurements of
the A50 Gen 4 and a model of the base station's filters. Media adds a
little bass and cuts the low mids, Gaming takes the bass down and lifts the
footstep range, and Everyday is the daily one, nearest neutral. Gearbench
1.1.0 named Media "Rock and Alt" and Gaming "FPS Spatial", with the same
sound, and a slot that holds one of those names keeps it until it is
reset. The row's tooltip names the default. Like any change, a reset is
unsaved until Save, and an edit of the preset still settling is dropped.
`gearbench-ctl headset-eq --reset` does the same, `--slot 2` for slot 2,
and the other options then change the default before it is sent.

Which preset is active is not on the unsaved list, since the base station
gives no saved value to compare it with.

## The preset library

Gearbench keeps up to 16 presets of your own on this computer, apart from
the base station's three. Save as new preset…, under Load preset to headset… in
Equalizer,
keeps the active preset's sound as its rows show it, a slider still settling
included. You type its name, which starts as the active preset's own; while
the name is one a preset cannot take, the entry is red, the dialog says
why in place of its line, and Save waits; a Name row turns red the same
way. With
16 saved it is grayed out: delete one in Load preset to headset… first.
`gearbench-ctl headset-eq --save-as "Night"` does the same after its other
options, and `--save-as` with no name keeps the preset's own name.

Load preset to headset…, under Import from Astro Command Center… in
Equalizer, opens a dialog that
lists the presets in the library by number and name, each with its five
gains. With none in it yet,
the dialog says to use Save as new preset…. Under the list, Load into picks slot
1, 2 or 3, the active one each time the dialog opens. A preset's Load puts
it in that slot: its name, gains and all five bands. The Equalizer group
shows them when that slot is the active one; either way they are unsaved
until Save, as any change is. Load needs the base station attached and
answering, with no save running; the rest of the dialog works without it.

The menu button beside a preset's Load holds:

- Rename…, which asks for the new name.
- Replace with the active preset…, which asks first, then gives it the
  active preset's gains and bands as its rows show them and keeps its name.
  To change how one sounds, load it into the active slot, shape it with the
  Equalizer's sliders, then replace.
- Delete…, which takes it out once you confirm; those after it move up a
  number. A slot it was loaded into keeps it.

Add from Astro Command Center…, at the bottom of the dialog, adds an
`.astroeq` file to the library, read and refused as the Equalizer's
import reads and refuses one.
`gearbench-ctl headset-import "Night.astroeq" --library` does the same.

`gearbench-ctl headset-library` lists the library's presets by number, each with
its five bands, and `headset-library 2` shows the second. With a number,
`--from-slot` takes the active slot's gains and bands, or `--from-slot 3`
slot 3's, `--gains` and `--band` change them as `headset-eq` takes them,
`--name` renames the preset, and `--write 1` then writes it to slot 1.
`--delete`, alone, deletes it. Everything given is checked before anything
is saved or sent. With `--write`, the change is saved to the library first,
and it stays there if the write to the slot then fails, as with no base
station found. The library is the file `a50-eq.json` (see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files));
the daemon never reads it, and `headset-library` asks the daemon only for
`--from-slot` and `--write`.

## Stream mix

Game, Voice, Mic and Aux, 0 to 100%, set the mix the base station sends to
its stream port: `gearbench-ctl headset-set stream-game 80`, and likewise
`stream-chat` for Voice, `stream-mic` and `stream-aux`. These have not run on the
hardware yet.

## Base station

| Row | Command | Values |
| --- | --- | --- |
| Default balance | `gearbench-ctl headset-set default-balance 128` | 0, all Voice, to 255, all Game |
| Alert volume | `gearbench-ctl headset-set alert-volume 50` | 0 to 100% |
| Auto shut-off | `gearbench-ctl headset-set auto-off 30` | 10, 15, 20, 25 or 30 minutes |

The Default balance slider has ticks at 25, 50 and 75%. Released within 10
steps (about 4%) of a tick, by the pointer or a finger on a touchscreen, it
lands on the tick, and only the tick is sent. The keyboard and the scroll
wheel move it without snapping.

The base station cannot report Auto shut-off's flash value, so Revert to
saved cannot put it back. For the same reason, Auto shut-off is on the
unsaved list from the time it is written until a save works, the base
station is unplugged or the daemon restarts. There is no row for the base
station's light brightness: the base station stores it, but setting it did
not change its lights.

## Saving

The base station runs on its memory and starts from its flash after a power
cycle, such as being unplugged. A save to flash takes over 2 s and the
flash's wear limit is unknown, so Gearbench writes flash only when you ask.

While anything differs from flash, a banner at the top of the tab lists it,
with Save. The unsaved list has each setting whose value differs from its
flash value, each preset whose name, gains or a band does, and Auto shut-off
once written. Any other setting reverted to its flash value leaves the list.

`gearbench-ctl headset` prints the same list on its `unsaved:` line. Until
the daemon has read everything once, the line also says the rest is not read
yet.

The banner hides while no base station is found, since an unplugged base
station comes back with its flash values. The banner shows again if the
daemon's read then finds differences.

Save, or `gearbench-ctl headset-save`, writes every setting and preset to
flash. A slider, frequency or width not sent yet goes first. While the save
runs, the banner says so with no button, and the rows are grayed out (Load
preset to headset… still opens, with its Load grayed out). Until it ends,
`gearbench-ctl headset` says it is saving, and any other change is refused.

A save started with Save ends with a toast saying it worked or why not; one
started with `gearbench-ctl headset-save` ends with none. Either way
`gearbench-ctl headset` gives why it failed on its `save:` line. A save that
worked is read back at once. After a failed save the daemon reads everything
again: at once for Save, and for `gearbench-ctl headset-save` once the
headset is on, or at `gearbench-ctl headset --read`.

If the base station is unplugged or the daemon stops during the save, no
toast says how it ended. After the daemon stops, the unsaved list from its
next read says what the save left out, apart from Auto shut-off. After an
unplug, the list is empty whether or not the save got through.

Revert to saved…, under the Base station group, asks first, with Cancel the
default. It then puts every setting and preset that differs back to what
flash holds, and reads everything again. `gearbench-ctl headset-revert` does
the same. The row is grayed out while nothing is unsaved.

Which preset is active stays as it is. A written Auto shut-off stays too,
since it has no saved value to go back to, and a note says so. A value the
base station refuses, or one Gearbench refuses before sending it, is named
in a note unless reading everything again finds it back at its flash value,
and the rest go back. The tab shows a note as a toast. When something still
differs from flash afterward, or a refused value could not be read again,
`gearbench-ctl headset-revert` names it and exits 1.

## Game and Chat

The base station has two audio outputs on USB, Game and Chat, and the
headset's Game and Voice buttons mix the two after USB (the Balance row).
`install.sh` and the package give the base station an ALSA profile set,
`gearbench-astro-a50.conf`, and a WirePlumber rule,
`60-gearbench-astro-a50.conf`, that selects it. With them, GNOME's quick
settings and Sound settings list two outputs, Astro A50 Game and Astro A50
Chat, in place of one `Headphones – Astro A50` entry, and the microphone is
Astro A50 Chat. Games go on Game and voice chat on Chat: set your voice chat
program's output to Astro A50 Chat in its own settings.

With no output chosen before, Game is the default: the rule ranks it above
Chat. The first time, each output starts at 40% and the microphone at
100%; WirePlumber keeps each level from then on, and the tab's Game output
and Chat output rows set it. The profile set keeps
PipeWire's automatic profiles (`auto-profiles = yes`). With them, beside the
profile with both outputs, the card has Game, Chat or the microphone alone,
and Game or Chat with the microphone. The profile with both outputs ranks
highest, and Sound settings can list the others under a Configuration row
for the A50. The node names stay PipeWire's own,
`alsa_output.usb-Astro_Gaming_Astro_A50-00.stereo-game` and `.stereo-chat`,
so a default output or a program's saved choice still points at the same
output.

WirePlumber reads the two files only when it starts, and it starts with your
user manager. Until it restarts, GNOME lists one entry, and while Gearbench
Spatial plays to the A50, the Spatial sound group shows its Outputs row. To
restart it, log out of every session and back in (with lingering on, restart
the machine instead), or run `systemctl --user restart wireplumber`, which
stops all sound for a moment. `install.sh` restarts a running WirePlumber
when one of its audio files is new or changed.

## The headset's own buttons

- Dolby switches the base station's Dolby processing, Pro Logic IIx and
  Dolby Headphone, on the Game channel: the headphone icon is on, the star
  off. The button is its only switch. No USB command turns it on or reads
  it, so the tab has no Dolby switch and Gearbench cannot tell which state
  it is in. Keep it on the star while a game plays on Gearbench Spatial on
  the A50.
- EQ switches the active preset in the base station. The Preset row
  follows within 5 s, or within 10 s while the window is not the active one.
  `gearbench-ctl headset` asks the base station when it runs, so its
  `preset:` line shows the new preset at once.
- Game and Voice move the live balance, which the Balance row shows within
  5 s, or within 10 s while the window is not the active one. Gearbench sets
  only the Default balance.

## Plugged in, unplugged or not answering

The daemon attaches a base station within about 5 s of it being plugged in.
It lets go of one unplugged, after which `gearbench-ctl headset` says no
base station was found, and to plug it in on USB with its switch on PC. A
base station found that does not answer is looked
at again after 5 s, then at doubling waits up to a minute. Unplugging it for
more than about a second ends the wait, and once it is plugged back in it is
looked at within about 5 s. One found that Gearbench cannot set up is looked
at again every 5 s, and `gearbench-ctl headset` and the tab say to unplug it
and plug it back in.

One attached that stops answering is sent nothing but a status request every
30 s until it answers. Meanwhile the tab's Status row says it is not
answering and to unplug it and plug it back in, and `gearbench-ctl
headset` says when its readings were taken. After a resume
the daemon asks the base station again at once.

## Without Gearbench running

The settings belong to the base station, and Gearbench keeps no copy. With
the daemon stopped, the headset keeps what the base station holds in its
memory, and after a power cycle what it holds in flash. Stopping the daemon
sends the base station nothing. The low-battery notices and the tray's
headset line need the daemon.
