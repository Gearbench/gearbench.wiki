Gearbench attaches to the models below by their product ids, and to no
other. Several mice can be attached at once, and one keyboard is driven at a
time (see [One keyboard's lighting, another's](https://github.com/gearbench/gearbench/wiki/The-keyboard#one-keyboards-lighting-anothers)). The G915 and the G915 TKL
are not driven over Bluetooth, and the A50's base station only with its
switch on PC. The G305 has no lights and no buttons to bind.

| Device | Ids | How it was built |
| --- | --- | --- |
| G915 | 046d:c33e on its cable, its receiver 046d:c541 | on a G915 |
| G515 TKL | 046d:c358 on its cable | from Logitech's setup guide and published listings of its features, then tried on one on 2026-10-17 and 2026-10-18 |
| G515 LIGHTSPEED TKL | 046d:c355 on its cable, 046d:40b4 on receiver 046d:c547 | from the G515 TKL's sources |
| G915 TKL, G913 TKL | 046d:c343 on its cable; 046d:c545, or 046d:408e on receiver 046d:c545 where the kernel gives the keyboard a node of its own (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)) | from its firmware, the key layout Logitech's G HUB draws for it and published listings of its features |
| G815, G813 | 046d:c33f on its cable | from published listings and logs of its features and its quick-start guide |
| G502 X PLUS | 046d:4099 on receiver 046d:c547, 046d:c095 on its cable | on a G502 X PLUS |
| G305 | 046d:4074 on receiver 046d:c53f | on a G305 |
| G502 HERO | 046d:c08b on its cable | from published logs of the mouse, then tried on a G502 SE HERO on 2026-10-17 and, its lighting included, on 2026-10-18 |
| G502 X LIGHTSPEED | 046d:409f on receiver 046d:c547, 046d:c098 on its cable | from G HUB's description of the model and a published listing of its features |
| PRO X SUPERLIGHT | 046d:4093 on receiver 046d:c547, 046d:c094 on its cable | from its firmware, a published listing of its features and G HUB's description of it |
| G502 X | 046d:c099 on its cable | from a published log of one unit and published listings of its features |
| G502 X PLUS MILLENNIUM FALCON | 046d:40b2 on receiver 046d:c547 (assumed), 046d:c09e on its cable | from G HUB's description of it, which matches the G502 X PLUS's; no published source lists its features, so all of them are assumed |
| G502 LIGHTSPEED | 046d:407f on receiver 046d:c539, 046d:c08d on its cable | from G HUB's description of it and published logs of the mouse |
| PRO WIRELESS | 046d:4079 on receiver 046d:c539, 046d:c088 on its cable | from its firmware, a published log of the mouse and G HUB's description of it |
| G903 LIGHTSPEED HERO | 046d:4087 on receiver 046d:c539, 046d:c091 on its cable | from its firmware, a published log of the mouse and G HUB's description of it; it is not the older G903, which Gearbench does not match |
| Astro A50 Gen 4 | 9886:002c, its base station | on an A50 |
| Logitech G432 | 046d:0a9c, its USB adapter | from what others report of the headset, then tried on one on 2026-10-17 and 2026-10-18 |

The G915, the G502 X PLUS and the G305, which Gearbench was built on, and the
wired G515 TKL have run on the hardware. Three others have run in part:

- The G502 HERO: its DPI, its lighting, and the report rate and onboard
  profile 1 as the mouse holds them. G4 to G9 in host mode and the writes
  to onboard profile 1 are built and not yet checked.
- The Astro A50 Gen 4: the battery, the microphone, the three EQ presets, the
  base station's settings, Game and Chat as two outputs, and Gearbench
  Spatial, its 7.1 output for games. The library of your own EQ presets to
  load into the three, and Reset to default for each of the three, were
  checked once. The stream port mix, the library's Load preset to headset…
  dialog, the low-battery notices and Auto shut-off's idle wait are built and
  not yet checked.
- The Logitech G432: the sidetone; one analog output with the adapter's own
  volume; Logitech G432 Equalizer, an output that holds that volume at 0 dB
  while it runs, after a replug too, carries the volume and the default
  output across as it goes on and off, and plays its three presets or an A50
  preset copied or imported onto its ten bands; Gearbench Spatial, through
  the equalizer too; and noise suppression for its microphone, heard on it.
  Noise suppression in a call, what the Spatial sound group says while
  Gearbench Spatial plays, and the equalizer's switch-on waiting for
  Gearbench Spatial to move onto it are built and not yet checked.

The other ten have not run on one yet. Until one has, `gearbench-ctl status`,
`gearbench-ctl mouse`, the journal and its tab ask for a device report from
it (see [Reporting a device](https://github.com/gearbench/gearbench/wiki/The-command-line#reporting-a-device)). On each mouse among them, Gearbench writes
nothing to the mouse's onboard memory until that write has been tested on
the hardware (see [Host mode](https://github.com/gearbench/gearbench/wiki/The-mouse#host-mode)), and it writes nothing to the onboard memory
of the G915 TKL or the G815. It writes the G502 HERO's for that test (see
[The G502 HERO](https://github.com/gearbench/gearbench/wiki/Mouse-models#the-g502-hero)).

![A PRO X SUPERLIGHT's group on the Mouse tab, with the row Not yet checked on this model and its Device report button](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/untested-row.png)

Each model's own section says what it does and lacks: "The keyboard" for the
five keyboards, "The G502 HERO", "The G502 X LIGHTSPEED", "The PRO X
SUPERLIGHT", "The G502 X", "The G502 X PLUS MILLENNIUM FALCON", "The G502
LIGHTSPEED", "The PRO WIRELESS" and "The G903 LIGHTSPEED HERO" under "Mouse
models", and "The headset" with "The Logitech G432".
