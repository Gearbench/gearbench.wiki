For the G502 X PLUS and the G305, see [The mouse](https://github.com/gearbench/gearbench/wiki/The-mouse); each other mouse's
section is here. Of these thirteen, the G502 HERO has been tested on one, and
Gearbench writes its onboard profile 1, as its section says. None of the
other twelve has been tested on one yet; Gearbench writes nothing to their
onboard memory. What the thirteen share comes first. Each section then says
what its model was built from, does and lacks.

The DPI row and `gearbench-ctl mouse-dpi` set the DPI live.
The DPI goes from 100 to 25600 on the G502 HERO, the G502 X LIGHTSPEED, the
PRO X SUPERLIGHT, the G502 X, the G502 X PLUS MILLENNIUM FALCON, the G502
LIGHTSPEED, the PRO WIRELESS and the G903 LIGHTSPEED HERO, and from 200 to
8000 on the G203 LIGHTSYNC, both in steps of 50. On the PRO X SUPERLIGHT 2
models and the PRO X2 SUPERSTRIKE, they set it in host mode alone, as their
sections say. The
daemon puts back the DPI you chose when a wired one is plugged in again, and
when a wireless one is switched on again or moves between its receiver and
its cable.

On the twelve, in host mode (the default), the Report rate row and
`mouse-rate` set the rate live; writing it to profile 1 is refused (below).
With host mode on and a game profile loaded, the stage and rate rows stay
on. They, `mouse-dpi-stages` and `mouse-rate` then edit that profile's own
stages and rate, which apply in host mode (see [Stages and rate per game
profile](https://github.com/gearbench/gearbench/wiki/The-mouse#stages-and-rate-per-game-profile)). With host mode off, a mouse's buttons do what the onboard profile
it runs gives them.

On each of the twelve, the report rate, the stages and onboard profile 1 show
as the mouse holds them. Writing any of them is refused with nothing written.
The stage rows, Programmable buttons and Profile backup are grayed out. The
DPI stages and Onboard profile 1 groups say writes to onboard profile 1 wait
for a test on this model. Outside host mode, the rate row is grayed out too
and says the rate is set live in host mode only. `mouse-rate`,
`mouse-dpi-stages`, `mouse-enable-buttons`, `mouse-fallback-buttons` and
`mouse-restore` refuse the same way.

Gearbench never switches one of the twelve to profile 1, since whether that
switch stays in the mouse's memory is not known yet. The mouse keeps the
profile it runs, and `gearbench-ctl mouse` says so when that is another.

On the G502 HERO, the G502 X and the G203 LIGHTSYNC, the udev rule grants the
interface that carries the mouse's control protocol. That interface also
carries the keystrokes the mouse sends for a button its onboard profile binds
to a key; a program you run can read them there. Going by the kernel's
source, a mouse's own node behind its receiver carries them too. [The udev
rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules) says how to limit these grants to one group's accounts
on a machine several people use.

## The G502 HERO

The G502 HERO was built from published logs of the mouse, its firmware and
G HUB's description of it, and tested in part on a G502 SE HERO on
2026-10-17 and, its lighting included, on 2026-10-18. It
attaches on its cable alone. Its tab has the mouse's group, Tuning with the
DPI and Report rate rows, DPI stages, Lighting, Buttons and Onboard profile 1.

Its Lighting group, `gearbench-ctl mouse-color`, `mouse-effect` and
`mouse-sync` drive its two zones, the logo and the DPI lights, with
the effects the mouse reports: static, breathe, cycle and `disabled`, which
the Effect row calls Off. The DPI lights, which `gearbench-ctl mouse`
calls `primary`, show the zone's color on the light of the stage in use
alone. Until the mouse is given a color or an effect, it shows the lighting
its onboard profile holds. Until then, Gearbench writes nothing to its
lighting, after a replug or a resume too. The one exception is a release as
it connects, in case a daemon that crashed still held its lighting. The
first color or effect set for it, or its Follow switch turned on, hands its
lighting to Gearbench. When no color or effect has been set for it since the
daemon started, its Follow switch turned off gives it its own lighting back.
So does Show its own lighting under Lighting, or
`gearbench-ctl mouse-effect --release`, which also forgets the color or
effect set for it. The Lighting group says under its title which of the two
the mouse shows, and `gearbench-ctl status` says it under its `mouse:` line.

Its onboard profile 1 is written as the G502 X PLUS's is: the stages, the
default and shift stage and Use factory stages…, the report rate, Write
fallback… and Restore profile backup…, each after the profile's sectors are
backed up. The stage write was tested on the hardware on 2026-10-21 with
host mode off: a stage changed and put back, with a replug between. The
stage write in host mode, the default, and the others have not run on it
yet.
Enable… is not offered on it, and `gearbench-ctl mouse-enable-buttons` is
refused with nothing sent: Gearbench reads its buttons in host mode
alone, so enabled they would do nothing outside it. Found on another
profile, it is switched back to profile 1, as the G502 X PLUS is. Its
factory stages are 1200, 2400, 3200 and 6400, default
2400, shift 1200, on the G502 SE HERO Gearbench was tested on.

Each color and effect is sent for the mouse's working memory alone, which a
replug clears. Unplugged and plugged in again while Gearbench was stopped, a
G502 HERO showed its onboard profile's lighting again (tested on
2026-10-18).

In host mode, G4 to G9 reach Gearbench through the mouse's button reports
and take their bindings, as on the G502 X PLUS. The G502 HERO's buttons are
G4 and G5 on the side, G6 the sniper button in front of them, G7 and G8 the
DPI buttons beside the left button, and G9 behind the wheel. The wheel tilts
scroll sideways, the daemon making each notch. None of this has been tested
on a G502 HERO yet. With host mode off, the Buttons group shows what profile 1
gives the buttons, its rows grayed out. When the mouse leaves host mode, at
the switch or when the daemon stops, its firmware writes its running
profile's two lighting records, unchanged, into its own settings memory.

If another program that drives these devices never wrote to the mouse, its
profile 1 may be blank, which fails its CRC. Gearbench then refuses each
edit of it and does not switch the mouse to it; Restore profile backup…
writes the newest good backup over it. With no backup of it to restore, RECOVERY in `man gearbench-ctl` says how to write the factory
copy back.

## The G502 X LIGHTSPEED

The G502 X LIGHTSPEED is the G502 X PLUS without lighting. It was built from
G HUB's description of the model and a published listing of its features. It
attaches through its LIGHTSPEED receiver and on its cable. Its tab has the
mouse's group with the battery, Tuning with the DPI and Report rate rows,
DPI stages, Buttons and Onboard profile 1, with no Lighting group.

In host mode, the default, its G4 to G9 and wheel tilts work as the G502 X
PLUS's, whose button layout it is taken to have. As on the G502 X PLUS, a
setup puts back the wheel's high resolution (see [Asleep or switched off](https://github.com/gearbench/gearbench/wiki/The-mouse#asleep-or-switched-off)).

## The PRO X SUPERLIGHT

The PRO X SUPERLIGHT was built from its firmware, a published listing of its
features and G HUB's description of it. It attaches through its LIGHTSPEED
receiver and on its cable. It has five buttons and no lighting you can set.
So its tab has the mouse's group with the battery, Tuning with the DPI and
Report rate rows, DPI stages, Buttons and Onboard profile 1, with no
Lighting group.
`mouse-color` and `mouse-effect` say it has no lighting Gearbench drives,
and it does not follow the keyboard.

In host mode, the default, its side buttons, G4 and G5, reach Gearbench and
take their bindings, back and forward unless you bind them to something
else. The left, right and middle buttons work as any mouse's.

When the DPI is one of its stages, the mouse's DPI light takes the
stage's color: yellow, white, orange, pink and purple, stage 1 first.

## The G502 X

The G502 X is the wired model of the G502 X family, with no lighting you can
set and no battery. It was built from a published log of one unit and published
listings of its features. It attaches on its cable. Its tab has the mouse's
group, Tuning with the DPI and Report rate rows, DPI stages, Buttons and
Onboard profile 1, with no Battery row and no Lighting group. In host mode, the
default, its G4 to G9 and wheel tilts work as the G502 X PLUS's.

## The G502 X PLUS MILLENNIUM FALCON

The G502 X PLUS MILLENNIUM FALCON is an edition of the G502 X PLUS with ids
of its own. No published source lists its features, so all of them are taken
to be the G502 X PLUS's, as G HUB's description of it has them. It attaches
through its LIGHTSPEED receiver and on its cable. Its tab has the mouse's
group with the battery, Tuning with the DPI and Report rate rows, DPI
stages, Lighting, Buttons and Onboard profile 1. In host mode, the default,
its G4
to G9 and wheel tilts work as the G502 X PLUS's.

Its Lighting group, `gearbench-ctl mouse-color`, `mouse-effect` and
`mouse-sync` drive its lights as the G502 X PLUS's, each write for the
mouse's working memory alone. So, switched off and on while Gearbench is
stopped, the mouse should show the lighting its onboard profile holds again.
That has not been tested on one yet, and `gearbench-ctl status` says its
lighting is not yet tested until it has. Its two signature effects, which on the
G502 X PLUS are snipe-pulse and neural-wave, are its own animations.
Gearbench names them as G HUB does, Millennium Falcon: `millennium-falcon`
for the one G HUB offers and `millennium-falcon-inactive` for the one it
keeps for power saving. The G502 X PLUS's names are refused on it.

## The G502 LIGHTSPEED

The G502 LIGHTSPEED, the G502 HERO's wireless model, was built from G HUB's
description of it and published logs of the mouse. It attaches through its
LIGHTSPEED receiver, or a POWERPLAY mat's, and on its cable. Its tab has the
mouse's group with the battery, Tuning with the DPI and Report rate rows,
DPI stages, Lighting, Buttons and Onboard profile 1.

Its two zones, the primary zone and the logo, take colors and effects as the
G502 HERO's do: static, breathe, cycle and `disabled`, which the Effect row
calls Off, each for the mouse's working memory alone. The mouse shows its
own lighting until it is given a color or an effect, or its Follow switch
is turned on. Gearbench takes hold
of the lighting right before each color or effect it sends, and sends it
only once the mouse has answered that: going by the firmware of the PRO
WIRELESS, whose lighting answers the same, a color sent otherwise can be
stored in the mouse. `gearbench-ctl status` says its lighting is not yet
tested.

The mouse reports only its voltage, and the Battery row's percentage comes
from G HUB's curves for its cell. While it charges, the percentage climbs to
66% at 4.19 V, just under the 4.20 V the charger holds until the cell is
full. From there it reads "charging, nearly full" with no number.

In host mode, the default, its G4 to G9 and wheel tilts work as the G502
HERO's, G6 the sniper button. Without Gearbench, its G9 shows the battery
level. Through its receiver, as on the G502 X PLUS, a setup puts back the
wheel's high resolution (see [Asleep or switched off](https://github.com/gearbench/gearbench/wiki/The-mouse#asleep-or-switched-off)). Its cable has no
high-resolution wheel to keep.

## The PRO WIRELESS

The PRO WIRELESS, an ambidextrous mouse, was built from its firmware, a
published log of the mouse and G HUB's description of it. It attaches
through its LIGHTSPEED receiver and on its cable. Gearbench treats it as the
G502 LIGHTSPEED (see [The G502 LIGHTSPEED](#the-g502-lightspeed)): the same tab and the same
battery curves, which G HUB gives both mice. It has the same two zones,
taken hold of right before each color or effect, here because its own
firmware stores a color sent otherwise. It has no high-resolution wheel.

Its buttons are G4 and G5 on the left side, G6 its DPI button, and G7 and G8
on the right side. In host mode, the default, they reach Gearbench as on the
G502 LIGHTSPEED, each at its own default: back and forward on each side, and
DPI cycle on the DPI button, as from the factory. Its firmware keeps host
mode in its working memory and reloads the profile it runs on leaving it.
With host mode off, the Buttons group shows what profile 1 gives the
buttons, grayed out.

## The G903 LIGHTSPEED HERO

The G903 LIGHTSPEED HERO was built from its firmware, a published log of the
mouse and G HUB's description of it. It is not the older G903, which
Gearbench does not match. It attaches through its LIGHTSPEED receiver, or a
POWERPLAY mat's, and on its cable. Its tab has the mouse's group with the
battery, Tuning with the DPI and Report rate rows, DPI stages, Lighting,
Buttons and Onboard profile 1.

Its Lighting group, `gearbench-ctl mouse-color`, `mouse-effect` and
`mouse-sync` drive its two zones, the primary zone and the logo, with the
effects the mouse reports: static, breathe, cycle and `disabled`, which the
Effect row calls Off, each for the mouse's working memory alone. Holding its
lighting also hands the mouse's power saving to Gearbench, which puts no
mouse to sleep. So, as on the G502 HERO, Gearbench takes the lighting only
once the mouse is given a color or an effect, or its Follow switch is turned
on. Until then Gearbench writes nothing to its lighting but one release when
it connects, and the mouse dims and sleeps on its own. The Lighting group
says under its title which lighting it shows. A color is each zone's static
effect: the mouse has no per-key lighting. Whether the mouse still dims and
goes to sleep on its own while Gearbench holds its lighting has not been
tested. `gearbench-ctl status` says its lighting is not yet tested.

Its buttons are G4 and G5 on the left side, G6 and G7 on the right side, and
G8 and G9, its DPI down and up buttons. Which DPI button has which printed
label has not been read off a mouse. In host mode, the default, they reach
Gearbench as on the G502 LIGHTSPEED, each at its own default: back and
forward on each side, and the DPI steps. In host mode its wheel tilts
scroll. Its firmware keeps host mode in its working memory. Its profile
button does nothing in host mode, where no onboard profile runs, and has no
binding. With host mode off, the Buttons group shows what profile 1 gives
the buttons, grayed out.

Its battery reads as the G502 LIGHTSPEED's does, from G HUB's curves for its
own cell. It reads "charging, nearly full" from 4.18 V, at 86%, just under the
4.198 V where its charging curve ends at 88%. Through its receiver, as on
the G502 X PLUS, a setup puts back the wheel's high resolution. On its
cable, the kernel leaves the wheel in low resolution, which Gearbench keeps.

## The PRO X SUPERLIGHT 2, DEX and 2c

The PRO X SUPERLIGHT 2, the PRO X SUPERLIGHT 2 DEX and the PRO X
SUPERLIGHT 2c were built from published listings and logs of their features
and G HUB's description of them; their firmware cannot be read. No source
lists the 2c's features, so all of them are taken to be the SUPERLIGHT 2's.
The PRO X SUPERLIGHT 2 SE has the SUPERLIGHT 2's ids and shows under that
name. Each attaches through its LIGHTSPEED receiver and on its cable. Each
has five buttons and no lighting you can set, so its tab has the mouse's
group with the battery, Tuning with the DPI and Report rate rows, DPI
stages, Buttons and Onboard profile 1, with no Lighting group. `mouse-color` and
`mouse-effect` say it has no lighting Gearbench drives, and it does not
follow the keyboard.

These mice take a DPI and a report rate from Gearbench in host mode alone,
the default. With host mode off, the mouse runs the DPI and the rate of the
onboard profile it runs: `mouse-dpi` and the DPI row say the mouse refused
the DPI outside host mode, the Report rate row is grayed out, and the
daemon puts back no DPI. In host mode its side buttons, G4 and G5, reach
Gearbench and take their bindings, back and forward unless you bind them to
something else.

The DPI goes from 100 to 32000, or to 44000 on later firmware, in steps that
grow with it, as the published logs list them: steps of 1 up to 200, 2 up to
500, 5 up to 1000, 10 up to 2000, 20 up to 5000, 50 up to 10000, 100 up to
20000, 125 up to 32000 and 200 up to 44000. A DPI between two steps snaps to
the nearer. The
DPI row's tooltip gives the range with its finest and its coarsest step, and
a click on its + or - moves the DPI by the coarsest.
The mouse's lift-off distance stays as the mouse holds it. The mice list
report rates up to 2000 Hz, or 8000 Hz on later firmware; Gearbench sets
125 to 1000 Hz. Each stage's row has a dot in the color G HUB's description
gives the DPI light for that stage: white, orange, green, yellow
and pink, stage 1 first. The DPI Gearbench sets names no stage, so the light
is expected to stay dark.

The receiver can pair a second device. Pair nothing else to it: going by
the kernel's source, a keyboard paired after the mouse could type on the
mouse's node, which the udev rule opens to the programs you run.

## The PRO X2 SUPERSTRIKE

The PRO X2 SUPERSTRIKE was built from a published listing of its features
and G HUB's description of it. It lists the PRO X SUPERLIGHT 2's features
and its main buttons' tuning, and attaches on the same kind of receiver and
on its cable. Gearbench drives it as the PRO X SUPERLIGHT 2 (see [The PRO X
SUPERLIGHT 2, DEX and 2c](#the-pro-x-superlight-2-dex-and-2c)): the battery, and in host mode alone G4
and G5, the DPI, to 44000 by retailers' figures, and the report rate. Its own
settings, the main buttons' actuation point, rapid trigger and click
haptics, are not set yet: they stay as the mouse holds them, and wait for a
device report from one (see [Reporting a device](https://github.com/gearbench/gearbench/wiki/Reporting-a-device)), which reads them.

## The G203 LIGHTSYNC

The G203 LIGHTSYNC was built from a published listing of its features,
published logs of two units and G HUB's description of it. The G102
LIGHTSYNC is the same mouse under another name and shares its ids: it shows
as the G203 LIGHTSYNC. It attaches on its cable alone and has no battery.
Its tab has the mouse's group, Tuning with the DPI and Report rate rows, DPI
stages, Lighting, Buttons and Onboard profile 1.

Its Lighting group, `gearbench-ctl mouse-color`, `mouse-effect` and
`mouse-sync` drive its lights the way they drive the G502 X PLUS's: a color
sets the logo zone and its three lights, each for the
mouse's working memory alone, and the effects are the ones the mouse
reports. As on the G502 HERO, Gearbench takes the lighting only once the
mouse is given a color or an effect, or its Follow switch is turned on; until then
the mouse shows its own. The Lighting group says under its title which
lighting it shows. `gearbench-ctl status` says its lighting is not yet tested.

Its buttons are G4 and G5 on the left side and G6, the DPI button behind the
wheel. In host mode, the default, they reach Gearbench at their own
defaults: back, forward, and the DPI cycle through the stages, from the last
round to the first, with a DPI notice. With host mode off, the Buttons group
shows what profile 1 gives the buttons, grayed out.
