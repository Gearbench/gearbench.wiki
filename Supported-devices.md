| Device | Physically tested | What Gearbench drives |
| --- | --- | --- |
| G915 keyboard (cable or receiver) | Yes | G1 to G5, M1 to M3, MR, per-key lighting, animations, brightness, battery |
| G515 TKL keyboard (cable) | Yes | per-key lighting, animations, brightness |
| G515 LIGHTSPEED TKL keyboard (cable or receiver) | No | per-key lighting, animations, brightness, battery |
| G915 TKL and G913 TKL keyboards (cable or receiver) | No | F1 to F12 as G keys, M1 to M3, MR, per-key lighting, animations, brightness, battery |
| G815 and G813 keyboards (cable) | No | G1 to G5, M1 to M3, MR, per-key lighting, animations, brightness |
| G502 X PLUS mouse (cable or receiver) | Yes | G4 to G9, DPI stages, report rate, lighting, battery |
| G305 mouse (receiver) | Yes | DPI stages and its DPI button, report rate, a coarse battery level |
| G502 HERO mouse (cable) | Yes | G4 to G9, DPI stages, report rate, lighting |
| G502 X LIGHTSPEED mouse (cable or receiver) | No | G4 to G9, DPI, report rate, battery |
| PRO X SUPERLIGHT mouse (cable or receiver) | No | G4 and G5, DPI, report rate, battery |
| G502 X mouse (cable) | No | G4 to G9, DPI, report rate |
| G502 X PLUS MILLENNIUM FALCON mouse (cable or receiver) | No | G4 to G9, DPI, report rate, lighting, battery |
| G502 LIGHTSPEED mouse (cable or receiver) | No | G4 to G9, DPI, report rate, lighting, battery |
| PRO WIRELESS mouse (cable or receiver) | No | G4 to G8, DPI, report rate, lighting, battery |
| G903 LIGHTSPEED HERO mouse (cable or receiver) | No | G4 to G9, DPI, report rate, lighting, battery |
| Astro A50 Gen 4 headset (base station on USB, its switch on PC) | Yes | microphone, EQ presets, base station settings, Game and Chat outputs, spatial sound, battery |
| Logitech G432 headset (USB adapter) | Yes | sidetone, a ten-band equalizer, microphone noise suppression, spatial sound |

Gearbench attaches to these models by their product ids, and to no other.
Several mice can be attached at once, and one keyboard is driven at a time.
The G915 and the G915 TKL are not driven over Bluetooth.

The ten marked No were built with none on hand, from published sources, G HUB's
files and, for some, their firmware. On the seven mice marked No, Gearbench
drives the buttons and sets the report rate live, in host mode, the default.
It writes nothing to their onboard memory, or to that of the G915 TKL or the
G815. Until a model has been physically tested,
`gearbench-ctl status`, the journal and its tab ask for a device report from
it, as [Your device isn't supported yet?](https://github.com/gearbench/gearbench/wiki/Your-device-isn't-supported-yet)
says.

The G502 HERO's G4 to G9 and its report rate are not physically tested yet,
nor are some features of the A50 and the G432.
[The models and their ids](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids) lists them,
with each model's ids and what it was built from.
[Why and how we built it](https://github.com/gearbench/gearbench/wiki/Why-and-how-we-built-it) says how
Gearbench was built and tested.
