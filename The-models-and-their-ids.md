Gearbench attaches to the models below by their product ids, and to no
other. Several mice and several keyboards can be attached at once (see [More
than one keyboard](https://github.com/gearbench/gearbench/wiki/The-keyboard#more-than-one-keyboard)). Gearbench drives no device over Bluetooth,
and the A50 Gen 4's base station only with its switch on PC. The G305
has no lighting you can set and no buttons to bind.

| Device | Ids | How it was built |
| --- | --- | --- |
| G915 | 046d:c33e on its cable, its receiver 046d:c541 | on a G915 |
| G515 TKL | 046d:c358 on its cable | from Logitech's setup guide and published listings of its features, then tested on one on 2026-10-17 and 2026-10-18; its lit FN keys from a recording of what G HUB sends one (2026-10-21), tried on one on 2026-10-22 |
| G515 LIGHTSPEED TKL | 046d:c355 on its cable, 046d:40b4 on receiver 046d:c547 | from the G515 TKL's sources |
| G915 TKL, G913 TKL | 046d:c343 on its cable; 046d:c545, or 046d:408e on receiver 046d:c545 where the kernel gives the keyboard a node of its own (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)) | from its firmware, the key layout Logitech's G HUB draws for it and published listings of its features |
| G815, G813 | 046d:c33f on its cable | from published listings and logs of its features and its quick-start guide |
| PRO X TKL LIGHTSPEED | 046d:c352 on its cable, 046d:40b0 on receiver 046d:c547 | from a published listing of its features, the key layout G HUB draws for it and its setup guide |
| PRO X 60 LIGHTSPEED | 046d:c351 on its cable, 046d:40af on receiver 046d:c547 | from two device reports of one (2026-11-14), the key layout G HUB draws for it and its setup guide, then tested on that one the same day |
| G915 X | 046d:c359 on its cable | from a published listing of its features, its setup guide and the key layout G HUB draws for it; its G keys from a device report of one (2026-12-01) |
| G915 X LIGHTSPEED | 046d:c356 on its cable, 046d:40b5 on receiver 046d:c547 | from published listings of its features and the key layout G HUB draws for it, then tested on one on 2026-10-23 |
| G915 X LIGHTSPEED TKL | 046d:c357 on its cable, 046d:40b6 on its receiver, taken to be a 046d:c547 | from the G915 X LIGHTSPEED's features, which G HUB's description of it matches, and the key layout G HUB draws for it |
| G316 X, G316 X 98 | 046d:c361 and 046d:c36b on its cable | from its firmware and the key layout G HUB draws for it, which is the 98% board for both |
| G512 X 75, G512 X 98 | 046d:c35f and 046d:c360 on its cable | from its firmware, its setup guide and the key layout G HUB draws for it |
| G213 Prodigy | 046d:c336 on its cable | from a published listing of its features, G HUB's description of it and the key layout and lighting areas G HUB draws for it |
| G502 X PLUS | 046d:4099 on receiver 046d:c547, 046d:c095 on its cable | on a G502 X PLUS |
| G305 | 046d:4074 on receiver 046d:c53f | on a G305 |
| G502 HERO | 046d:c08b on its cable | from published logs of the mouse, its firmware and G HUB's description of it, then tested on a G502 SE HERO on 2026-10-17 and, its lighting included, on 2026-10-18 |
| G502 X LIGHTSPEED | 046d:409f on receiver 046d:c547, 046d:c098 on its cable | from G HUB's description of the model and a published listing of its features |
| PRO X SUPERLIGHT | 046d:4093 on receiver 046d:c547, 046d:c094 on its cable | from its firmware, a published listing of its features and G HUB's description of it |
| G502 X | 046d:c099 on its cable | from a published log of one unit and published listings of its features |
| G502 X PLUS MILLENNIUM FALCON | 046d:40b2 on receiver 046d:c547 (assumed), 046d:c09e on its cable | from G HUB's description of it, which matches the G502 X PLUS's; no published source lists its features, so all of them are assumed |
| G502 LIGHTSPEED | 046d:407f on receiver 046d:c539 or a POWERPLAY mat's 046d:c53a, 046d:c08d on its cable | from G HUB's description of it and published logs of the mouse |
| PRO WIRELESS | 046d:4079 on receiver 046d:c539, 046d:c088 on its cable | from its firmware, a published log of the mouse and G HUB's description of it |
| G903 LIGHTSPEED HERO | 046d:4087 on receiver 046d:c539 or a POWERPLAY mat's 046d:c53a, 046d:c091 on its cable | from its firmware, a published log of the mouse and G HUB's description of it; it is not the older G903, which Gearbench does not match |
| PRO X SUPERLIGHT 2, PRO X SUPERLIGHT 2 SE | 046d:40a9 on receiver 046d:c54d, 046d:c09b on its cable | from published listings and logs of its features and G HUB's description of it |
| PRO X SUPERLIGHT 2 DEX | 046d:40b8 on receiver 046d:c54d, 046d:c0a0 on its cable | from a published listing and log of its features and G HUB's description of it |
| PRO X SUPERLIGHT 2c | 046d:40b7 on receiver 046d:c54d (assumed), 046d:c09f on its cable | from G HUB's description of it, which matches the PRO X SUPERLIGHT 2's; no published source lists its features, so all of them are assumed |
| PRO X2 SUPERSTRIKE | 046d:40bd on receiver 046d:c54d, 046d:c0a8 on its cable | from a published listing of its features and G HUB's description of it |
| G203 LIGHTSYNC, G102 LIGHTSYNC | 046d:c092 and 046d:c09d on its cable | from a published listing of its features, published logs of two units and G HUB's description of it |
| Astro A50 Gen 4 | 9886:002c, its base station | on an A50 |
| G432 | 046d:0a9c, its USB adapter | from what others report of the headset, then tested on one on 2026-10-17 and 2026-10-18 |
| G431, G433 | 046d:0a9b and 046d:0a6d, each its USB adapter | from G HUB's description of each and the G432's code, since another program drives the three alike |
| G633, G635 | 046d:0a5c and 046d:0a89 (the G633s's too), each on its cable | from G HUB's description of each and another program's driver for them |
| G533, G535 | 046d:0a66 and 046d:0ac4, each its receiver | from G HUB's description and battery curves of each, a published listing of the G535's features and another program's drivers |
| G733 | 046d:0ab5, 046d:0afe and 046d:0b1f, each its receiver | from G HUB's description and battery curves of each id and published listings of its features |
| G933 | 046d:0a5b, its receiver | from G HUB's description and battery curve of it and a published listing of its features, then tested on one on 2026-10-25 |
| G935 | 046d:0a87 (the G933s's too), its receiver | from G HUB's description and battery curve of it and a published listing of its features |
| PRO X Wireless | 046d:0aba, its receiver | from G HUB's description and battery curve of it and a published listing of its features |
| Astro A50 X | 046d:0b0b, its base station | from Gearbench's reads of one and G HUB's messages to it, then tested on one on 2026-10-22 |
| Astro A50 Gen 5 | 046d:0b1c, its base station | from a published account of its control messages, which the person who published it checked on one, and G HUB's description of it |
| PRO X 2 LIGHTSPEED | 046d:0af7, its receiver | from a published listing of its features, published logs of a receiver like it and another program's driver for it |
| G522 LIGHTSPEED | 046d:0b18, its receiver, and 046d:0b19 on its cable | from published listings of its features through its receiver and on its cable, and another program's driver for it |
| G325 LIGHTSPEED | 046d:0b21, its receiver | from published logs of its features and messages and G HUB's description of it |

These have been tested on the hardware: the G915, the G502 X PLUS and the
G305, which Gearbench was built on; the wired G515 TKL; and the PRO X 60
LIGHTSPEED and the G915 X LIGHTSPEED, each on its cable and through its
receiver. Five others have been
tested in part:

- The G502 HERO: its DPI, its lighting, the report rate and onboard
  profile 1 as the mouse holds them, and the stage write to profile 1 with
  host mode off. Built and not yet tested: G4 to G9 in host mode, and the
  stage write in host mode and its other writes to profile 1, which
  Gearbench makes all the same (see [The G502 HERO](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-hero)).
- The Astro A50 Gen 4: the battery, the microphone, the three equalizer
  presets, the base station's settings, Game and Chat as two outputs, and
  Gearbench Spatial, its 7.1 output for games. The library of your own
  equalizer presets to load into the three, and Reset to default for each of
  the three, were tested once. Built and not yet tested: the stream mix, the
  library's Load preset to headset… dialog, the low-battery notices and Auto
  shut-off's idle wait.
- The Logitech G432: the sidetone; one analog output with the adapter's own
  volume; Gearbench Spatial, through the equalizer too; and noise
  suppression for its microphone, heard on it. Its equalizer output, Logitech
  G432 Equalizer, was tested too. It holds that volume at 0 dB while it
  runs, after a replug too, and carries the volume and the default output
  across as it goes on and off. It plays its three presets or an A50 preset
  copied or imported onto its ten bands.
  Built and not yet tested: noise suppression in a call; what the Spatial
  sound group says while Gearbench Spatial plays; and the equalizer's
  switch-on waiting for Gearbench Spatial to move onto it, then for sound
  that plays straight to the G432 to leave it.
- The G933: the sidetone, the battery, the equalizer in the headset, the
  lights, G1 to G3, and the three settings it keeps, its auto shut-off,
  startup effect and own lighting. Built and not yet tested: its lights
  following the keyboard.
- The Astro A50 X: the battery and the microphone's boom, read; every
  setting, both equalizers and their presets and the stream mix, read and
  changed, each change still there after the base station was unplugged.
  Game and Chat were tested as two outputs, on a copy of its audio profile.
  Gearbench Spatial on A50 X Game was tested on a checkout (2026-10-22);
  the release's install is not yet tested. Built and not yet tested: the
  preset library on this computer and a slider that follows a drag live.

The others have not been tested on one yet. Until one has, its tab and the
journal ask for a device report from it (see [Reporting a device](https://github.com/gearbench/gearbench/wiki/Reporting-a-device)). So do
`gearbench-ctl status` for a mouse or the keyboard that leads,
`gearbench-ctl mouse` for a mouse, and `gearbench-ctl audio` or
`gearbench-ctl g432-sidetone` for a headset. What Gearbench writes to them:

- Each mouse among them: nothing to the mouse's onboard memory until that
  write has been tested on the hardware (see [Host mode](https://github.com/gearbench/gearbench/wiki/The-mouse#host-mode)).
- The G915 TKL and the G815: nothing to their onboard memory.
- The PRO X TKL LIGHTSPEED: Gearbench sets its brightness each time it
  lights the board, as on the G915. Its lighting is the G515's, and a G515
  stores each level it is sent, so it may too (see [Brightness](https://github.com/gearbench/gearbench/wiki/The-keyboard#brightness)).
  Nothing else is written to its onboard memory.
- The G515 LIGHTSPEED TKL and the G515's newer relatives (the G915 X, G316 X
  and G512 X keyboards), except the G915 X LIGHTSPEED: Gearbench still sets
  their brightness, on the strength of the wired G515 TKL's test, though a
  G515 stores each level it is sent and they may (see
  [Brightness](https://github.com/gearbench/gearbench/wiki/The-keyboard#brightness)). Nothing else is written to their onboard
  memory.
- The A50 Gen 5, the PRO X 2 LIGHTSPEED, the G522 LIGHTSPEED and the G325
  LIGHTSPEED: Gearbench changes nothing on them until each write is tested
  (see [The Astro A50 X and A50 Gen 5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5) and [The PRO X 2, G522 and G325
  LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/The-PRO-X-2,-G522-and-G325-LIGHTSPEED)).
- The rest of the G432's family among them: Auto shut-off, Startup effect and Save as
  its own lighting… wait for a test on the model, since the headset keeps
  what they set. The equalizer of a headset that reports the first version
  of its equalizer, as the G935 in one published listing does, waits too,
  since that version may keep the gains it is sent (see [Other Logitech G
  headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets)).

Each model's own section says what it does and lacks:

- the G915: see [The keyboard](https://github.com/gearbench/gearbench/wiki/The-keyboard)
- the fourteen other keyboards, under "Keyboard models": see [The G515 TKL
  and G515 LIGHTSPEED TKL](https://github.com/gearbench/gearbench/wiki/Keyboard-models#the-g515-tkl-and-g515-lightspeed-tkl), [The G915 TKL](https://github.com/gearbench/gearbench/wiki/Keyboard-models#the-g915-tkl), [The G815](https://github.com/gearbench/gearbench/wiki/Keyboard-models#the-g815), [The PRO X TKL
  LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/Keyboard-models#the-pro-x-tkl-lightspeed), [The PRO X 60 LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/Keyboard-models#the-pro-x-60-lightspeed), [The G915 X, G316 X and G512 X models](https://github.com/gearbench/gearbench/wiki/Keyboard-models#the-g915-x-g316-x-and-g512-x-models) and [The G213 Prodigy](https://github.com/gearbench/gearbench/wiki/Keyboard-models#the-g213-prodigy)
- the G502 X PLUS and the G305: see [The mouse](https://github.com/gearbench/gearbench/wiki/The-mouse)
- each other mouse, under "Mouse models": see [The G502 HERO](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-hero), [The G502 X
  LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-x-lightspeed), [The PRO X SUPERLIGHT](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-pro-x-superlight), [The G502 X](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-x), [The G502 X PLUS
  MILLENNIUM FALCON](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-x-plus-millennium-falcon), [The G502 LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-lightspeed), [The PRO WIRELESS](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-pro-wireless), [The G903
  LIGHTSPEED HERO](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g903-lightspeed-hero), [The PRO X SUPERLIGHT 2, DEX and 2c](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-pro-x-superlight-2-dex-and-2c), [The PRO X2
  SUPERSTRIKE](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-pro-x2-superstrike) and [The G203 LIGHTSYNC](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g203-lightsync)
- the headsets: see [The headset](https://github.com/gearbench/gearbench/wiki/The-headset), [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432), [Other Logitech G
  headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets), [The Astro A50 X and A50 Gen 5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5) and [The PRO X 2, G522 and G325
  LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/The-PRO-X-2,-G522-and-G325-LIGHTSPEED)
