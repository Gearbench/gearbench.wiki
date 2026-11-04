Gearbench reads the PRO X 2 LIGHTSPEED (`046d:0af7`), G522 LIGHTSPEED
(`046d:0b18`) and G325 LIGHTSPEED (`046d:0b21`) headsets through their USB
receiver, which passes each request on to the headset, and the G522 on its
USB cable too (`046d:0b19`). They were built with no headset on hand, from
published listings of each one's features and published accounts of their
messages. Until a model's changes have been tested on the hardware,
Gearbench changes nothing on it: the tab shows what the headset holds with
its controls off, and `gearbench-ctl audio-set` refuses with nothing sent.
`gearbench-ctl status` names the headset while its receiver is plugged in,
and `gearbench-ctl audio`, the journal and its page ask for a device report
from it.

Its page is the A50 X's (see [The Astro A50 X and A50 Gen 5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5)), with the
rows each model has:

- The model's name, with Status, which says Through its receiver, or On its
  cable for the G522 on its cable; Battery; Not yet tested on this model,
  with its Device report button; Read only, while Gearbench changes nothing
  on it; and Battery notices.
- Microphone: Sidetone: your voice in the earcups, from 0 to 100% on the PRO
  X 2 and from 0 to 9 on the G522 and the G325; Noise suppression, the
  headset's own on the PRO X 2 and the G325 and the computer's on the G522,
  with Test the microphone under it on the G522 (see [Noise
  suppression](https://github.com/gearbench/gearbench/wiki/The-headset#noise-suppression)); Mic input (see [Mic
  input](https://github.com/gearbench/gearbench/wiki/The-headset#mic-input)); and Input level (see [Input level](https://github.com/gearbench/gearbench/wiki/The-headset#input-level)).
- Equalizer: Headphones. On the PRO X 2, the five bands the headset keeps
  in itself, at 80, 240 and 750 Hz and 2.2 and 6.6 kHz, from -12 to +12
  dB, which Gearbench shows and does not change, as the group's line says; its library on this
  computer keeps presets of these five bands, in whole dB. On the G522 and the G325, the ten
  bands it plays, from 20 Hz to 20 kHz, each from -6 to +6 dB.
- Settings: Auto sleep, the minutes the headset waits idle before it
  sleeps, from 1 to 255, or Never at 0, a number you type or step with
  its buttons, sent once you stop, as the Keyboard tab's idle times are;
  Eco mode, the headset's battery saver, on the G522 and the G325; and Put
  back…, which asks first, as on the A50 X's page.
- Headset for computer sound, while more than one headset is plugged in or
  once you have picked one, then Outputs and Spatial sound, as on the A50 X's
  page.

Each model's library starts with Media, Gaming and Everyday for the
headphones, in the model's own bands; on the PRO X 2 and the G522 they are
fitted from published measurements of each to sound like the A50 X's (see
[The Astro A50 X and A50 Gen 5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5)). On the PRO X 2 they take its bass down,
since it has more than the A50 X, and lift 6.6 kHz. On the G522 they lift
4 to 6 kHz, where it has less, by up to 12 dB together, so near full
volume a loud sound there can distort.
The G325's three are untuned: no measurement of a G325 is published, so
they are the A50 X's bands as they are, and how close they come to the A50
X's sound on a G325 is not known. Gearbench sends none of them until the
model's changes are tested, and the PRO X 2's equalizer is read and not
changed.

With the headset switched off or out of its receiver's reach, the page's
Status row has an amber warning sign and says the headset is asleep or
switched off, and to switch it on or bring it near its receiver, as for a
keyboard or a mouse that does not answer. The page keeps the last
readings, the battery's with the time it was read, and every control that
writes to the headset is grayed out; `gearbench-ctl audio` says the
headset is not answering and gives the same readings, and the tray keeps
its battery line. Gearbench asks again after 5 seconds, then less often, up to
once a minute, and reads the headset once it answers. When the headset
goes away, the page shows it asleep as soon as its receiver says so, or
as soon as the headset does not answer a read, as after the computer
resumes. On
its cable, the G522 is read the same way with no receiver between, and
unplugging the cable is the headset gone. With its receiver plugged in too,
Gearbench reads the G522 on its cable; plugged in while the headset is in
use through its receiver, the cable takes over as soon as the system has set
it up.

```
gearbench-ctl audio                  the battery, settings and equalizer as last read
gearbench-ctl audio-set sidetone 4   refused on a headset whose writes are not tested yet
gearbench-ctl audio-set eco-mode on  the G522's or the G325's, refused the same way
```

Gearbench Spatial plays to the headset's first output (the receiver's, or
the G522's on its cable) under PipeWire's default profile set. That output
is taken to be the headset's only one; no test on the hardware has checked
it yet. With the G522 on its cable and
its receiver plugged in too, it plays to the one of the two plugged in last
that has an output. `70-lightspeed-headsets.rules` lets you open the control
interface of the receiver, or of the G522 on its cable (see [The udev
rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)).
