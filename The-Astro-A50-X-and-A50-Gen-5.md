Gearbench reads the Astro A50 X (`046d:0b0b`) and the Astro A50 Gen 5
(`046d:0b1c`) through their base station on USB. It changes the A50 X's
settings, its two equalizers and its stream mix, each tested on one on
2026-10-22. Until the A50 Gen 5 has been tested on one, Gearbench changes
nothing on it: the tab shows what the headset holds with its controls off,
and `gearbench-ctl audio-set`, `audio-mix`, `audio-presets --pick` and
`audio-eq` with gains or a preset refuse with nothing sent; `audio-eq` with
only the equalizer's name shows it. `gearbench-ctl status` names the headset
while its base station is plugged in, and for the A50 Gen 5 `gearbench-ctl
audio`, the journal and its page ask for a device report from it.

The A50 X's reads were checked on one on 2026-10-21, and its settings'
messages read from G HUB changing each of them. The A50 Gen 5 was built from
a published account of its control messages, which the person who published
it checked on one.

The Headset tab shows its page while its base station is plugged in. With
another headset plugged in too, a switcher at the top of the tab picks one,
each button named for its model. A headset that does not answer has
Switched off under its name and its button grayed out, as on the Mouse
tab's switcher; it comes back when the headset answers. The page, from the top:

- Astro A50 X, or Astro A50 Gen 5. Its Status row says Through its base
  station, with the base station's node in its tooltip and description. Then Battery; on the A50 Gen 5, Not
    yet tested on this model, with its Device report button; Read only,
  while Gearbench changes nothing on it; Battery notices (see [Low
  battery](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices#low-battery)); and Balance, the mix of Game and
  Voice that the headset's balance dial sets. On the A50 X, Game output and
  Chat output follow, the volume GNOME's Sound settings give A50 X Game and
  A50 X Chat, as on the A50 Gen 4's page (see [Status and battery](https://github.com/gearbench/gearbench/wiki/The-headset#status-and-battery)).
- Microphone: Boom, Live with the microphone's boom down or Muted with it
  up; Sidetone: your voice in the earcups, from 0 to 6; Noise gate, Off,
  Night, Home or Tournament, each entry with a tooltip that says what it is
  for, as on the A50 Gen 4; Noise suppression and Test the microphone under
  it (see [Noise suppression](https://github.com/gearbench/gearbench/wiki/The-headset#noise-suppression)); Mic input (see [Mic
  input](https://github.com/gearbench/gearbench/wiki/The-headset#mic-input)); and Input level (see [Input level](https://github.com/gearbench/gearbench/wiki/The-headset#input-level)).
- Equalizer: Microphone and Headphones, the headset's two equalizers, each
  with its Preset and its ten bands, from -6 to +6 dB. On the A50 X, the
  microphone's presets are Default, Competition and Broadcast and the
  headphones' Default, Gaming and Media, G HUB's three for each, which the
  headset holds, listed under Headset by name. The A50 Gen 5's are not
  read, so its Preset row has no Headset list and shows once your library
  holds a preset for that equalizer. Under Library come the presets of
  your library on this computer, by number and name, so the headset's
  Gaming and your library's
  Gaming are told apart by where they are listed, and last Custom, any
  other setting of the bands. Picking one copies its bands
  into the equalizer. Under Preset, while a preset of the library plays,
  Name renames it. Under the bands, Save as new preset… asks for a name
  and saves the bands the sliders show as a preset of your own, unless
  a preset of the library has them already. While a preset of the library
  plays, Save as new preset… is grayed out, its tooltip naming that
  preset, and Delete preset deletes it.
- Stream mix: what the base station's stream port sends (the Stream Out
  input in the desktop's sound settings), for streaming software to record:
  Stream port level, then Game, Voice, Mic and Bluetooth, each from 0 to
  32, G HUB's 0 to 100%; each source has a button that mutes it.
- Settings:
  - Headset volume, from 0 to 21
  - Auto sleep, how long the headset waits idle before it sleeps: Never, 15,
    30 or 60 minutes
  - Deep sleep (on the A50 X), which puts the base station to sleep after 15
    minutes idle
  - Base station brightness, of its light, from 0 to 100%
  - Tones, the sounds the headset plays: None, All or Minimal
  - Put back…, which asks first, then writes back every setting, the
    balance and Microphone's too, as Gearbench first read it. The stream mix
    and the equalizers are not put back.
- Headset for computer sound, while more than one headset is plugged in or
  once you have picked one, then Outputs and Spatial sound: the same groups
  as on the A50 Gen 4's page (see [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs) and [Spatial
  sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)).

![The Headset tab on the Astro A50 X, picked on its switcher beside the Astro A50 Gen 4: its group with Balance and the Game and Chat outputs, Microphone, its two equalizers, Stream mix and Settings](https://github.com/gearbench/gearbench/raw/v1.3.3/docs/images/a50x.png)

A row says Not read where the headset gave no value, and its control stays
off; Balance and Boom are hidden instead. The ranges are those G HUB gives
the A50 X.

Tones set which turns of the headset's controls play a tone. All plays one
at each end of the volume wheel, and at each end and the middle of the
balance dial; Minimal plays the balance dial's alone; None plays none, as
the A50 X's test heard them. One click of the balance dial can move the
balance by two.

The equalizers are the headset's own. On the A50 X, a band moved in the tab
goes to the headset; on the A50 Gen 5 it does once its test lets its writes
through. The other bands stay as they were, with no cut anywhere else, so a
boost raises its band on top of the volume.

A slider follows a drag live: its number, and the headset, up to five times
a second, about as fast as the headset's own volume wheel changes it, and
the value where you let go is sent, unless it is the value last sent or last
read from the headset. A slider moved with the arrow keys sends once the keys stop.

Each model's library of presets is kept on this computer, up to 16, in a
file of its own: `a50x-eq.json` for the A50
X, `a50gen5-eq.json` for the A50 Gen 5 (see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files)). The tab and
`gearbench-ctl audio-presets` show the library of the model plugged in.
Picking a preset of the library writes its bands into the equalizer the
headset plays, the same place a band you move goes, so the three presets
the headset holds stay as they are.

The A50 X's library starts with three presets for the headphones,
Media, Gaming and Everyday, tuned by ear on an A50 X. Everyday adds a
little deep bass, takes a narrow dip at 1.15 kHz and lifts the range near
3.9 kHz. Gaming keeps the dip and the lift, takes the bass down and lifts
2.6 kHz too, where footsteps are heard. Media is Everyday with more bass,
from 40 to 90 Hz, and a little air at 16 kHz. They are yours to rename or
delete, as any you save; one you delete does not come back. The
A50 Gen 5's library starts with its own Media, Gaming and Everyday, made to
sound like the A50 X's: on one published rig that measured both, the A50
Gen 5 has less deep bass and a little more at 1.15 kHz, so its three lift
the bass more and cut deeper there. Gearbench sends none of them until the
A50 Gen 5's changes are tested.

The daemon reads the headset when its base station is plugged in, and after
a resume. After that the headset says what changes: its battery, its volume
wheel, its balance dial, its noise gate and its microphone's boom.
`gearbench-ctl audio --read`
reads everything again. The A50 X's base station answers for the headset
while the headset is switched off, so the tab shows the headset's settings
then too; whether the A50 Gen 5's does is not yet checked.
Gearbench reads no firmware version from it yet.

```
gearbench-ctl audio                  the battery, settings and equalizers as last read
gearbench-ctl audio --read           everything read from the headset again
gearbench-ctl audio-set volume 12    the volume; put-back puts back the first reads; refused on the Gen 5
gearbench-ctl audio-eq headphones    the headphones' ten bands; --gains 0,2,0,... sets their ten gains
gearbench-ctl audio-eq headphones --pick gaming    the Gaming preset copied in
gearbench-ctl audio-mix game 24      the stream mix's Game at 24 of 32; --mute or --unmute a source
gearbench-ctl audio-presets          your preset library; --save-as NAME saves the headphones' bands
gearbench-ctl audio-presets 2 --pick    library preset 2 into its equalizer; --name or --delete
gearbench-ctl headset-volume a50x chat 75   A50 X Chat's volume in GNOME's Sound settings; game, chat or mic; alone, each one's
```

The A50 X's base station has two outputs, Voice and Game, and two inputs,
the microphone and Stream Out, and PipeWire on its own shows only Voice and
the microphone. `install.sh` and the package give it an ALSA profile set,
`gearbench-astro-a50x.conf`, and a WirePlumber rule,
`60-gearbench-astro-a50x.conf`, that selects it, as for the A50 Gen 4. With
them, GNOME's Sound settings list A50 X Game and A50 X Chat, the headset's
Voice, as two outputs you can pick, and the microphone and Stream Out as
inputs. The first time, each output starts at 75%, where the A50 Gen 4's
start at 40%; WirePlumber keeps each level from then on, and the page's Game
output and Chat output rows set it. Games and music go to Game, and the Game and Voice balance mixes
the two in the headset. Gearbench Spatial plays to A50 X Game (see [Spatial
sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)). The A50 Gen 5 gets no rule: Gearbench Spatial plays to the first output PipeWire lists for it,
taken to be its Game output. HDMI and switching to a console are not
driven.

`70-astro-a50x.rules` and `70-astro-a50-gen5.rules` let you open the base
station's control interface (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)). Only Gearbench should
talk to it: another program that drives these devices sees Gearbench's
replies and mixes its own in.
