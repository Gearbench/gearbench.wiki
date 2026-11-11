![The Headset tab on the Astro A50 Gen 4: its status group, Microphone and Equalizer](https://github.com/gearbench/gearbench/raw/v1.3.1/docs/images/headset.png)

The Headset tab has a page for each of three families of headset, the A50
Gen 4's, the G432's and the A50 X's, and Gearbench drives one headset of each
family at a time. A switcher at the tab's top picks a page while more than
one shows. This section covers the
Astro A50 Gen 4's page, the Mic input and Input level rows every
headset's page has, and noise suppression. Each other headset's page and commands have a section of
their own. [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432) has the ten others of its
family under it in [Other Logitech G headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets). The page in
[The Astro A50 X and A50 Gen 5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5) also shows
the PRO X 2, G522 and G325 LIGHTSPEED (see [The PRO X 2, G522 and G325
LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/The-PRO-X-2,-G522-and-G325-LIGHTSPEED)). [Spatial
sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound) and [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs) cover the groups every page
ends with: Headset for computer sound,
which shows while more than one headset is plugged in or once you have
picked one, then Outputs and Spatial sound, which the tab also shows while
no headset is plugged in.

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
base station and after a save. It reads them again after a resume too,
since a base station that lost power in the suspend has its memory back at
what flash holds. While a save runs, the tab's read and the daemon's own wait
for it to end; `gearbench-ctl headset --read` reads nothing then and shows
what the daemon last read.

The A50 Gen 4's page, from the top:

- the Astro A50 Gen 4 group with its status, Battery, Battery notices,
  Firmware, Balance, Game output and Chat output
- Microphone
- Equalizer
- Stream mix
- Base station
- Revert to saved
- Headset for computer sound, while more than one headset is plugged in or
  once you have picked one
- Outputs
- Spatial sound

The A50's two outputs, Astro A50 Game and Astro A50 Chat, come from
`install.sh` and the package (see [Game and Chat](#game-and-chat)), and the
page sets their volume.

## Status and battery

The status group is titled with the model, Astro A50 Gen 4. Its Status row
says Through its base station, with a green check mark, while the headset
is on and linked to its base station. While the headset has no link to its
base station, the row has an amber warning sign and says Switched off or out
of range; switch it on, or bring it near its base station. While the headset
sits switched off on its base station, it says Switched off, docked instead.
While the base station does not answer, it has the same sign and says that
the base station is not answering, with what to do. The Status row's
tooltip and its description give the node. The Firmware row gives the base
station's version and, once the headset has been on, the headset's; it is
hidden until the base station gives one.

The Battery row gives the headset's charge, with charging after it while it
charges, or Fully charged at 100% on its base station. While the headset is
not charging, the row's icon is amber below 30% and red below 15%, or below
10% and 5% with Battery notices set to At 10% and 5%. Under it, Battery
notices sets the headset's low-battery notices, as on every device tab.
While the headset is on, the daemon reads the battery once a minute, and
again when the headset is put on or taken off its base station.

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

`gearbench-ctl headset` opens with the status group's readings, except the
two outputs, a line each: `device:`; `headset:`, which reads `on` or
`switched off or out of range`, and `on, docked` or `switched off, docked`
while the headset sits on its base station; `battery:` while there is a
reading; `firmware:` where the base station gave a version; and `balance:`
while there is a reading. While the base station does not
answer, the command says so and gives the time its settings were last read
in full, dated when that is an earlier day. Before the first full read, it says the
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
| Noise suppression | `gearbench-ctl headset-noise --headset a50 on` | Off, On |

Streaming is the lightest gate and Tournament the strongest, which gates the
sidetone too; Home is Astro's default. Each noise gate's entry in the list
has a tooltip that says what it is for. A slider is sent once it has stayed
put for 0.3 s, or when the window closes, so a drag is one write.
`gearbench-ctl headset-set` answers with the value read back, and the saved
value while flash holds another. Noise suppression runs on the computer,
not in the base station, so Save leaves it out (see [Noise
suppression](#noise-suppression)).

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
| Not in PipeWire | Plug the headset in, and pick a profile for it that has a microphone (its Configuration in GNOME's Sound settings, Profile in KDE Plasma's). |
| pw-record is not installed | Install PipeWire's tools: the `pipewire-bin` package on Debian and Ubuntu, `pipewire-utils` on Fedora, `pipewire-audio` on Arch and CachyOS. |
| pw-record did not run: ... | The rest of the line says why. |
| PipeWire could not be read (...) | The words in parentheses say why. |
| pw-record stopped | Its tooltip gives what pw-record said, or how it ended. |

## Noise suppression

Noise suppression makes a cleaned-up input from a headset's microphone,
G432 Microphone (Noise Filter) from the G432's, Astro A50 X Microphone
(Noise Filter) from the A50 X's, so the lists of inputs tell it apart from
the microphone it is made from. It is meant for steady background noise,
such as a fan or a hum. In a test without a headset, steady white noise came
through about 18 dB lower (measured 2026-10-18). If the game or chat app has
noise suppression of its own, keep one of the two on, not both.

It is off until you switch it on. Switching it on makes it the default
input, so a game or chat app set to the default input uses it. The
headset's own microphone stays as it is, so a program that records that one
hears it unchanged. Switched on, it reads the microphone only while a
program records its input, and GNOME's microphone icon in the top bar shows
only then.

Switching it off gives back the input that was the default before, as
Outputs does with the default output. If you picked another input in the
meantime, switching it off leaves that one. An input given back that is
unplugged by then becomes the default again once it is back, and another
input is the default meanwhile. With two headsets' noise suppression on,
switching both off, in either order, gives back the input there was before
the first.

The account's last logout stops it with nothing given back (with lingering
on, a restart does). The default input is then the one you picked before it,
and switching it on and off again in the next session gives that one back.

Every headset has it but the PRO X 2 LIGHTSPEED and the G325 LIGHTSPEED,
whose noise suppression is in the headset (see [The PRO X 2, G522 and G325
LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/The-PRO-X-2,-G522-and-G325-LIGHTSPEED)). In the window it is the
Noise suppression switch in each headset page's Microphone group, above Mic
input. It stays while the headset is away, since it runs without it.

It is PipeWire's own echo-cancel module with its webrtc plugin, so nothing
is installed for it. Its automatic gain stays off, so your voice keeps the
level you set. Its echo canceler also runs, on the sound the headset plays,
whichever output is the default, so it covers a program on Gearbench Game,
Chat or Media. On the Astro A50 Gen 4 and the A50 X it reads their Game
output, so it leaves out Gearbench Chat, which plays on their Chat output.
If the headset's profile (Configuration in GNOME's Sound settings, Profile in
KDE Plasma's) has no output when you switch it on, it reads the default
output.
`gearbench-ctl headset-noise on` and `off` do the same as the switch, and
`gearbench-ctl headset-noise` says whether it runs and what it
cleans, with no daemon (`g432-noise`, its name in Gearbench 1.2.0, does the
same). It acts on a headset plugged in, chosen in this order: the one of the
G432's family the daemon drives or would drive, then the Astro A50 Gen 4,
then the others. With none plugged in, it acts on the G432.
`--headset a50x` picks one by its key, as `headset-spatial` takes it.
Switching it on writes its PipeWire configuration to
`$XDG_RUNTIME_DIR/gearbench-g432-mic.conf` and starts it as
`gearbench-g432-mic.service`; on another headset both take its key in place of
`g432`. It also stops when PipeWire does. It refuses
while the headset is not plugged in, or while its profile has no microphone.
The A50 Gen 5 and the G522 play under PipeWire's own audio profiles, so
Gearbench does not know which of their inputs is the microphone: while one
lists more than one input, switching it on refuses and names each, until a
device report from one shows which (see [Reporting a
device](https://github.com/gearbench/gearbench/wiki/Reporting-a-device)). It has been heard on the G432, the G933, the
Astro A50 Gen 4 and the A50 X (2026-10-28), not yet in a call.

Test the microphone, under the switch, lets you hear what a game or chat app
gets. Its line counts "Recording in 3", 2, 1, so you can start speaking as
it starts, then records 5 seconds of the cleaned-up input, counting down
the seconds left, then plays them back on the default output. It works while
noise suppression is on and linked to the microphone. The recording stays in
memory and goes when it has played: nothing is written to a file.
`gearbench-ctl headset-noise test` counts the same way in a terminal.

## Equalizer

The base station holds three equalizer presets, each a name and five bands,
and plays the active one. The Preset row lists them by number and name and
switches the active one, as `gearbench-ctl headset-set preset 2` does. The
rows under it edit the active preset:

- Name, sent with its apply button: 1 to 49 bytes, not spaces alone, with
  no control character. `gearbench-ctl headset-eq --name "Night"` does the same.
- Band 1 to Band 5: each row's slider is the band's gain, -7 to +7 dB, and
  its subtitle gives the frequency and the gain, as 2.5 kHz, +3 dB. Expanded, a band shows
  Frequency, 80 to 15000 Hz. Bands 2 to 4 also show Width, 0.1 to 3.0: the
  band's width as a multiple of its frequency (1/Q), where 2.0 is wide and
  0.5 narrow. Bands 1 and 5 are shelves and have no width. A gain is sent
  after 0.3 s at rest, a frequency or a width after 0.6 s. A frequency or a
  width typed outside its range, or a word, puts back the value the row showed,
  and so does one still being typed when the rows gray out.

The window waits up to 10 seconds for the base station to answer a write to
a preset: a gain, a frequency, a width, the name, Reset to default or an
import. While it waits, a spinner turns beside the Equalizer heading, and a
screen reader hears Writing to the base station.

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
control character is refused too. The window's import and `headset-import`
refuse anything but a regular file, such as a named pipe or a device, and a
file over 16 KiB. In the name, a
line or paragraph separator, or a character that turns the direction of the
text after it, becomes U+FFFD.

Reset to default, under Save as new preset…, writes the active slot's
default to the base station, its name with its gains and bands: Media in
slot 1, Gaming in 2 and Everyday in 3. Gearbench designed the three from published measurements of
the A50 Gen 4 and a model of the base station's filters. Media adds a
little bass and cuts the low mids, Gaming takes the bass down and lifts the
footstep range, and Everyday is nearest neutral. Gearbench
1.1.0 named Media "Rock and Alt" and Gaming "FPS Spatial", with the same
sound, and a slot that holds one of those names keeps it until it is
reset. The row's tooltip names the default. Like any change, a reset is
unsaved until Save, and an edit of the preset still settling is dropped.
`gearbench-ctl headset-eq --reset` does the same, `--slot 2` for slot 2,
and the other options then change the default before it is sent.

Which preset is active is not on the unsaved list, even after a switch:
the base station gives no saved value to compare it with, and Gearbench
does not mark a switch as written, as it marks Auto shut-off.

## The preset library

Gearbench keeps up to 16 presets of your own on this computer, apart from
the base station's three slots. Save as new preset… is under Load preset to
headset… in Equalizer. It keeps the active preset's sound as its rows show
it, a slider still settling included. You type its name, which starts as the active preset's own; while
the name is one a preset cannot take, the entry is red, the dialog says
why in place of its line, and Save waits. The window's other name, Hex and
DPI stage entries turn red the same way while their text would be refused,
and the text stays for you to fix. Enter in such a row says why, as Save or
Run does for a macro's name; a dialog says it in its line, and its button
waits. With
16 saved it is grayed out and the Equalizer group's line says why, as the
line over the dialog's Add from Astro Command Center… does: delete one in
Load preset to headset… first.
`gearbench-ctl headset-library --save-as "Night"` does the same, and
`gearbench-ctl headset-eq --save-as "Night"` after its other options;
`--save-as` with no name keeps the preset's own name.

Load preset to headset… is under Import from Astro Command Center… in
Equalizer. It opens a dialog that lists the presets in the library by number
and name, each with its five gains. With none in it yet,
the dialog says to use Save as new preset…. Above the list, Load into picks slot
1, 2 or 3, the active one each time the dialog opens. A preset's Load puts
it in that slot: its name, gains and all five bands. The Equalizer group
shows them when that slot is the active one; either way they are unsaved
until Save, as any change is. Load needs the base station attached and
answering, with no save running; until then it is grayed out and the line
under Load into says so. The rest of the dialog works without it,
but the dialog opens only from the Equalizer group, which shows once the
window has found the base station and its presets. Until then,
`gearbench-ctl headset-library` and `gearbench-ctl headset-import --library`
work on the library.

The menu button beside a preset's Load holds:

- Rename…, which asks for the new name.
- Replace with the active preset…, which asks first, then gives it the
  active preset's gains and bands as its rows show them and keeps its name.
  To change how one sounds, load it into the active slot, shape it with the
  Equalizer's sliders, then replace.
- Delete…, which takes it out once you confirm; those after it go a number
  lower. A slot it was loaded into keeps it.

Add from Astro Command Center…, at the bottom of the dialog, adds an
`.astroeq` file to the library, read and refused as the Equalizer's
import reads and refuses one. With 16 saved it is grayed out, as Save as
new preset… is.
`gearbench-ctl headset-import "Night.astroeq" --library` does the same.

`gearbench-ctl headset-library` lists the library's presets by number, each with
its five bands, and `headset-library 2` shows the second. With a number,
`--from-slot` takes the active slot's gains and bands, or `--from-slot 3`
slot 3's, `--gains` and `--band` change them as `headset-eq` takes them,
`--name` renames the preset, and `--write 1` then writes it to slot 1.
`--delete`, alone, deletes it. `--save-as`, with no number, saves the
active slot as a new preset, or with `--from-slot 3` slot 3. Everything
given is checked before anything is saved or sent. With `--write`, the change is saved to the library first,
and it stays there if the write to the slot then fails, as with no base
station found. The library is the file `a50-eq.json` (see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files));
the daemon never reads it, and `headset-library` asks the daemon only for
`--from-slot`, `--save-as` and `--write`.

## Stream mix

Game, Voice, Mic and Aux, 0 to 100%, set the mix the base station sends to
its stream port: `gearbench-ctl headset-set stream-game 80`, and likewise
`stream-voice` for Voice (`stream-chat`, its name in Gearbench 1.2.1, too),
`stream-mic` and `stream-aux`. These have not run on the
hardware yet.

## Base station

| Row | Command | Values |
| --- | --- | --- |
| Default balance | `gearbench-ctl headset-set default-balance 128` | 0, all Voice, to 255, all Game |
| Alert volume | `gearbench-ctl headset-set alert-volume 50` | 0 to 100% |
| Auto shut-off | `gearbench-ctl headset-set auto-shut-off 30`, or `auto-off` | 10, 15, 20, 25 or 30 minutes |

The Default balance slider has ticks at 25, 50 and 75%. Released within 10
steps (about 4%) of a tick, by the pointer or a finger on a touchscreen, it
lands on the tick, and only the tick is sent. The keyboard and the scroll
wheel move it without snapping.

The base station cannot report Auto shut-off's flash value, so Revert to
saved cannot put it back. For the same reason, Auto shut-off is on the
unsaved list from the time it is written until a save works, the base
station is unplugged or the daemon restarts. There is no row for the base
station's light brightness: the base station stores it, but setting it did
not change its lights (measured 2026-09-27).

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
runs, the banner says so with no button, and the rows of the base station's
settings and presets are grayed out (Load preset to headset… still opens,
with its Load grayed out). Until it ends,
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
the same without asking. The row is grayed out while nothing is unsaved.

Which preset is active stays as it is. A written Auto shut-off stays too,
since it has no saved value to go back to, and a note says so. A value the
base station refuses, or one Gearbench refuses before sending it, is named
in a note unless reading everything again finds it back at its flash value,
and the rest go back. So is a saved value Gearbench cannot write back
exactly, such as a band width finer than a tenth or a preset name that is
not UTF-8, which another program that drives these devices can save: it is
not sent. The tab shows a note as a toast. When something still
differs from flash afterward, or a refused value could not be read again,
`gearbench-ctl headset-revert` names it and exits 1.

A difference too fine to show, such as two widths that both read as 1.7,
still puts the preset on the unsaved list, and `gearbench-ctl headset`
prints no saved value beside it.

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
100%; WirePlumber keeps each level from then on, and the tab's Game output,
Chat output and Mic input rows set them. Beside the profile with both
outputs, the card has Game, Chat or the microphone alone, and Game or Chat
with the microphone. The profile with both outputs ranks highest, and Sound
settings can list the others as the A50's profile (Configuration in GNOME's
Sound settings, Profile in KDE Plasma's). The node names stay PipeWire's
own,
`alsa_output.usb-Astro_Gaming_Astro_A50-00.stereo-game` and `.stereo-chat`,
so a default output or a program's saved choice still points at the same
output.

WirePlumber reads the two files only when it starts, and it starts with your
user manager. Until it restarts, GNOME lists one entry, and while Gearbench
Spatial plays to the A50, the Spatial sound group shows its Headset outputs
row. To restart it, log out of every session and back in (with lingering on,
restart the machine instead), or run `systemctl --user restart wireplumber`,
which stops all sound for a moment. `install.sh` restarts a running WirePlumber
when one of its audio files is new or changed.

## The headset's own buttons

- Dolby switches the base station's Dolby processing, Pro Logic IIx and
  Dolby Headphone, on the Game channel: the headphone icon is on, the star
  off. No USB command switches it or reads it, so the tab has no Dolby
  switch and Gearbench cannot tell which state it is in. Keep it on the star
  while a game plays on Gearbench Spatial on the A50.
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
