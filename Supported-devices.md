Gearbench attaches to these models by their product ids, and to no other.
It drives no device over Bluetooth. Several mice and several keyboards can be
attached at once. One keyboard leads: the others show its lighting unless
set to keep their own, and a mouse's or a headset's lights can follow it.

The Tested on the hardware column says Yes for a model Gearbench has run on,
and the row names what is not tested on it yet. The models marked No were
built without one on hand, from published sources, G HUB's files and, for
some, their firmware.

Until a model is tested on the hardware, its tab, the journal and the
`gearbench-ctl` command ask for a device report from it.
[Your device isn't supported yet?](https://github.com/gearbench/gearbench/wiki/Your-device-isn't-supported-yet) says how
to make one. [The models and their ids](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids)
lists each model's ids, what it was built from and what is not tested on it
yet.

## Keyboards

Gearbench writes nothing to the onboard memory of the G915 TKL or the G815.
The PRO X 60 LIGHTSPEED keeps the brightness Gearbench sets through a
power-off, as a G515 does, and the PRO X TKL LIGHTSPEED may; nothing else is
written to their onboard memory.

| Device | Tested on the hardware | What Gearbench drives |
| --- | --- | --- |
| G915 (cable or receiver) | Yes | G1 to G5, M1 to M3, MR, per-key lighting, animations, brightness, battery |
| G515 TKL (cable) | Yes | per-key lighting, animations, brightness, FN keys lit while FN is held, Game Mode's state; F1 to F12 bind after they are tested on the model |
| G515 LIGHTSPEED TKL (cable or receiver) | No | per-key lighting, animations, brightness, FN keys lit while FN is held, battery, Game Mode's state; F1 to F12 bind after they are tested on the model |
| G915 TKL and G913 TKL (cable or receiver) | No | F1 to F12 as G keys, M1 to M3, MR, per-key lighting, animations, brightness, battery |
| G815 and G813 (cable) | No | G1 to G5, M1 to M3, MR, per-key lighting, animations, brightness |
| PRO X TKL LIGHTSPEED (cable or receiver) | No | F1 to F12 as G keys, per-key lighting, animations, brightness, battery |
| PRO X 60 LIGHTSPEED (cable or receiver) | Yes | per-key lighting, animations, brightness, FN keys lit while FN is held, battery, Game Mode's state; none of its keys binds; its lighting sent again after the keyboard's own animation key is not tested on it yet |
| G915 X (cable) | No | per-key lighting, animations, brightness, FN keys lit while FN is held, Game Mode's state; G1 to G9 bind, not yet tested on the model: turned on from a device report of one |
| G915 X LIGHTSPEED (cable or receiver) | Yes | G1 to G9, per-key lighting, animations, brightness, FN keys lit while FN is held, battery, Game Mode's state; wave's six directions are not tested on it yet |
| G915 X LIGHTSPEED TKL (cable or receiver) | No | per-key lighting, animations, brightness, FN keys lit while FN is held, battery, Game Mode's state; F1 to F12 bind after they are tested on the model |
| G316 X and G316 X 98 (cable) | No | per-key lighting, animations, brightness, FN keys lit while FN is held, Game Mode's state; F1 to F12 bind after they are tested on the model; the light bar is not drawn on the tab |
| G512 X 75 and G512 X 98 (cable) | No | per-key lighting, animations, brightness, FN keys lit while FN is held, Game Mode's state; F1 to F12 bind after they are tested on the model; the analog keys are not set yet, and the light bar is not drawn on the tab |
| G213 Prodigy (cable) | No | lighting in five areas, a color each, animations |

## Mice

Gearbench writes nothing to the onboard memory of the mice marked No. On
those it drives the buttons and sets the report rate live, in
[host mode](https://github.com/gearbench/gearbench/wiki/The-mouse#host-mode), the default, where the mouse runs no
onboard profile. Before each write to a mouse's onboard profile 1,
Gearbench backs up the mouse's onboard profiles. Restore profile backup… on
the Mouse tab writes the newest backup back
([The onboard profile and its backups](https://github.com/gearbench/gearbench/wiki/The-mouse#the-onboard-profile-and-its-backups)).

| Device | Tested on the hardware | What Gearbench drives |
| --- | --- | --- |
| G502 X PLUS (cable or receiver) | Yes | G4 to G9, DPI stages, report rate, lighting, battery |
| G305 (receiver) | Yes | DPI stages and its DPI button, report rate, a coarse battery level |
| G502 HERO (cable) | Yes | G4 to G9, DPI stages, report rate, lighting; not yet tested: G4 to G9, the DPI stage write in host mode, and every other write to its onboard memory, the report rate included |
| G502 X LIGHTSPEED (cable or receiver) | No | G4 to G9, DPI, report rate, battery |
| PRO X SUPERLIGHT (cable or receiver) | No | G4 and G5, DPI, report rate, battery |
| G502 X (cable) | No | G4 to G9, DPI, report rate |
| G502 X PLUS MILLENNIUM FALCON (cable or receiver) | No | G4 to G9, DPI, report rate, lighting, battery |
| G502 LIGHTSPEED (cable or receiver) | No | G4 to G9, DPI, report rate, lighting, battery |
| PRO WIRELESS (cable or receiver) | No | G4 to G8, DPI, report rate, lighting, battery |
| G903 LIGHTSPEED HERO (cable or receiver) | No | G4 to G9, DPI, report rate, lighting, battery |
| PRO X SUPERLIGHT 2 and PRO X SUPERLIGHT 2 SE (cable or receiver) | No | G4 and G5, DPI and report rate in host mode alone, battery |
| PRO X SUPERLIGHT 2 DEX (cable or receiver) | No | G4 and G5, DPI and report rate in host mode alone, battery |
| PRO X SUPERLIGHT 2c (cable or receiver) | No | G4 and G5, DPI and report rate in host mode alone, battery |
| PRO X2 SUPERSTRIKE (cable or receiver) | No | G4 and G5, DPI and report rate in host mode alone, battery; its analog button settings are not set yet |
| G203 LIGHTSYNC and G102 LIGHTSYNC (cable) | No | G4 to G6, DPI, report rate, lighting |

## Headsets

Gearbench reads the A50 Gen 5, PRO X 2 LIGHTSPEED, G522 LIGHTSPEED and G325
LIGHTSPEED but changes nothing on them until each change is tested.

| Device | Tested on the hardware | What Gearbench drives |
| --- | --- | --- |
| Astro A50 Gen 4 (base station on USB, its switch on PC) | Yes | microphone and its noise suppression, equalizer presets, base station settings, the base station's Game and Chat outputs and their volume, spatial sound, battery; some features not yet tested, named in [The models and their ids](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids) |
| G432 (USB adapter) | Yes | sidetone, a ten-band equalizer, microphone noise suppression, spatial sound; some features not yet tested, named in [The models and their ids](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids) |
| G431 and G433 (USB adapter) | No | sidetone, a ten-band equalizer, microphone noise suppression, spatial sound |
| G633 and G635 (cable) | No | sidetone, lights, the G633's equalizer in the headset and its presets, the G635's ten-band equalizer, G1 to G3, microphone noise suppression, spatial sound |
| G533 (receiver) | No | sidetone, battery, a ten-band equalizer, microphone noise suppression, spatial sound |
| G535 (receiver) | No | sidetone, battery, a ten-band equalizer, microphone noise suppression, spatial sound |
| G733 (receiver) | No | sidetone, battery, lights, a ten-band equalizer, microphone noise suppression, spatial sound |
| G933 (receiver) | Yes | sidetone, battery, lights, the equalizer in the headset and its presets, G1 to G3, microphone noise suppression, spatial sound; its lights following the keyboard not yet tested |
| G935 (receiver) | No | sidetone, battery, lights, the equalizer in the headset and its presets, G1 to G3, microphone noise suppression, spatial sound |
| PRO X Wireless (receiver) | No | sidetone, battery, a ten-band equalizer, microphone noise suppression, spatial sound |
| Astro A50 X (base station on USB) | Yes | battery, sidetone, volume, Game and Voice balance, noise gate, auto sleep, tones, the stream mix, the microphone's boom, the base station's deep sleep and brightness, and the headset's two equalizers, their presets and presets of your own<br>the base station's Game and Chat outputs and their volume, microphone noise suppression, spatial sound; some features not yet tested, named in [The models and their ids](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids) |
| Astro A50 Gen 5 (base station on USB) | No | read-only until tested: battery, sidetone, volume, Game and Voice balance, noise gate, auto sleep, tones, the stream mix, the microphone's boom, the base station's brightness and the headset's two equalizers; microphone noise suppression, spatial sound |
| PRO X 2 LIGHTSPEED (receiver) | No | read-only until tested: battery, sidetone, auto sleep, microphone noise suppression and the equalizer in the headset; spatial sound |
| G522 LIGHTSPEED (receiver or cable) | No | read-only until tested: battery, sidetone, auto sleep, eco mode and the equalizer in the headset; microphone noise suppression, spatial sound |
| G325 LIGHTSPEED (receiver) | No | read-only until tested: battery, sidetone, auto sleep, eco mode, microphone noise suppression and the equalizer in the headset; spatial sound |

Each headset's page in the Headset tab also sets its microphone's volume, the
level GNOME's Sound settings show for it. Every headset but the PRO X 2
LIGHTSPEED and the G325 LIGHTSPEED also has a Noise suppression switch, run
on the computer, and under it a 5-second test that plays your voice back.
Those two have their noise suppression in the headset, read-only on their
pages until tested. Every headset in the table also gets Gearbench Game, Chat
and Media, three outputs for games, voice chat and music. They are off until
you switch them on in its page's Outputs group, which also moves each program
to one of them ([Outputs](https://github.com/gearbench/gearbench/wiki/Outputs)).

Ten of the headsets are the rest of the G432's family: the G431, G433, G533,
G535, G633, G635, G733, G933, G935 and PRO X Wireless. Gearbench drives one
of these or the G432 at a time, and names any other plugged in. Of the
settings these headsets keep, Gearbench writes the sidetone. On the G933, the
one of them tested on the hardware, it also writes its auto shut-off time, its
startup effect and the lighting it shows on its own.

[Why and how we built it](https://github.com/gearbench/gearbench/wiki/Why-and-how-we-built-it) says how
Gearbench was built and tested.
