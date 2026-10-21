"The mouse" covers the G502 X PLUS and the G305; each other mouse's section
is here. Each of these eight is a trial. The G502 HERO has been tried on
one, as its section says; none of the seven others has run on one yet. What
the eight share comes first; each section then says what its model was built
from, does and lacks. Gearbench writes the G502 HERO's onboard profile, as
its section says, so the next three paragraphs hold for the seven others
alone.

On each of the seven, the report rate, the stages and onboard profile 1 show
as the mouse holds them. Writing any of them is refused with nothing written.
The stage rows and Restore profile backup… are grayed out and say beneath
them that Gearbench does not write that model's onboard profile until that
is tested on this hardware. Outside host mode, so is the rate row.
`mouse-rate`, `mouse-dpi-stages`, `mouse-enable-buttons`,
`mouse-fallback-buttons` and `mouse-restore` answer the same. Each then says
what stays as it is for that write: the rate or the stages as the profile
holds them, the buttons doing what it holds outside host mode and without
Gearbench, or the profile itself.

In host mode, the default, the Report rate row and `mouse-rate` set the rate
live instead, and a loaded game profile's own stages and rate apply (see
[Host mode](https://github.com/gearbench/gearbench/wiki/The-mouse#host-mode)). With host mode off, a mouse's buttons do what the onboard
profile it runs gives them.

Gearbench never switches one of the seven to profile 1, since whether that
switch stays in the mouse's memory is not known yet. The mouse keeps the profile it
runs, and `gearbench-ctl mouse` says so when that is another.

On the G502 HERO, the G502 X LIGHTSPEED, the PRO X SUPERLIGHT, the G502 X,
the G502 X PLUS MILLENNIUM FALCON and the G502 LIGHTSPEED, the DPI row and
`gearbench-ctl mouse-dpi` set the DPI live, from 100 to 25600 in steps of 50.
The daemon puts back the DPI you chose when a wired one is plugged in again,
and when a wireless one is switched on again or moves between its receiver
and its cable.

On the G502 HERO and the G502 X, the udev rule grants the interface that
carries the mouse's control protocol. That interface also carries the
keystrokes the mouse sends for a button its onboard profile binds to a key.
A program you run can read those keystrokes there.

## The G502 HERO

The G502 HERO was built from published logs of the mouse, and tried on a
G502 SE HERO on 2026-10-17 and, its lighting included, on 2026-10-18. It
attaches on its cable alone. Its tab has the mouse's group, the DPI and
Report rate rows, the DPI stages, Lighting, Buttons and Onboard profile 1.

Its Lighting group, `gearbench-ctl mouse-color`, `mouse-effect` and
`mouse-sync` drive its two zones, the logo and the DPI stage lights, with
the effects the mouse reports: static, breathe, cycle and disabled. The DPI
stage lights, which `gearbench-ctl mouse` calls `primary`, show the zone's
color on the light of the stage in use alone. Until the mouse is given a
color or an effect, it shows the lighting its onboard profile holds. Until
then, Gearbench sends it nothing for its lighting, after a replug or a
resume too. The one exception is a release as it connects, in case a daemon
that crashed still held its lighting. The first color or effect set for it,
or color sync turned on, hands its lighting to Gearbench. When no color or
effect has been set for it since the daemon started, color sync turned off
gives it its own lighting back. The Lighting group says under its title
which of the two the mouse shows, and `gearbench-ctl status` says it under
its `mouse:` line.

Its onboard profile 1 is written as the G502 X PLUS's is: the stages, the
default and shift stage and Use factory stages…, the report rate, Write
fallback… and Restore profile backup…, each after the profile's sectors are
backed up. The stage write was tested on the hardware on 2026-10-21, a
stage changed and put back, with a replug between; the others have not run
on it yet.
Enable… is not offered on it, and `gearbench-ctl mouse-enable-buttons` is
refused with nothing written: Gearbench reads its buttons in host mode
alone, so enabled they would do nothing outside it. Found on another
profile, it is switched back to profile 1, as the G502 X PLUS is. Its
factory stages are 1200, 2400, 3200 and 6400, default
2400, shift 1200, on the G502 SE HERO Gearbench was tried on.

Each color and effect is sent for the mouse's working memory alone, which a
replug clears. Unplugged and plugged in again while Gearbench was stopped, a
G502 HERO showed its onboard profile's lighting again (tested on
2026-10-18).

In host mode, G4 to G9 reach Gearbench through the mouse's button reports
and take their bindings, as on the G502 X PLUS. The G502 HERO's buttons are
G4 and G5 on the side, G6 the sniper button in front of them, G7 and G8 the
DPI buttons beside the left button, and G9 behind the wheel. The wheel tilts
scroll sideways, the daemon making each notch. None of this has run on a
G502 HERO yet. With host mode off, the Buttons group shows what profile 1
gives the buttons, its rows grayed out. When the mouse leaves host mode, at
the switch or when the daemon stops, its firmware writes its running
profile's two lighting records, unchanged, into its own settings memory.

If another program that drives these devices never wrote to the mouse, its
profile 1 may be blank, which fails its CRC. Gearbench then writes nothing
over it and does not switch the mouse to it. With no backup of it to
restore, RECOVERY in gearbench-ctl(1) writes the factory copy back.

## The G502 X LIGHTSPEED

The G502 X LIGHTSPEED is the G502 X PLUS without lighting. It was built from
G HUB's description of the model and a published listing of its features. It
attaches through its LIGHTSPEED receiver and on its cable. Its tab has the
mouse's group with the battery, the DPI and Report rate rows, the DPI
stages, Buttons and Onboard profile 1, with no Lighting group.

In host mode, the default, its G4 to G9 and wheel tilts work as the G502 X
PLUS's, whose button layout it is taken to have. As on the G502 X PLUS, a
setup puts back the wheel's high resolution (see [Asleep or switched off](https://github.com/gearbench/gearbench/wiki/The-mouse#asleep-or-switched-off)).

## The PRO X SUPERLIGHT

The PRO X SUPERLIGHT was built from its firmware, a published listing of its
features and G HUB's description of it. It attaches through its LIGHTSPEED
receiver and on its cable. It has five buttons and no lighting you can set.
So its tab has the mouse's group with the battery, the DPI and Report rate
rows, the DPI stages, Buttons and Onboard profile 1, with no Lighting group.
`mouse-color` and `mouse-effect` say it has no lighting, and color sync
leaves it as it is.

In host mode, the default, its side buttons, G4 and G5, reach Gearbench and
take their bindings, back and forward unless you bind them to something
else. The left, right and middle buttons work as any mouse's.

When the DPI is one of its stages, the mouse's DPI indicator light takes the
stage's color: yellow, white, orange, pink and purple, stage 1 first.
Outside host mode the rate cannot be set, since while it runs its onboard
profile the mouse refuses a rate sent to it and takes one from that profile
alone.

## The G502 X

The G502 X is the wired model of the G502 X family, with no lights and no
battery. It was built from a published log of one unit and published
listings of its features. It attaches on its cable. Its tab has the mouse's
group, the DPI and Report rate rows, the DPI stages, Buttons and Onboard
profile 1, with no Battery row and no Lighting group. In host mode, the
default, its G4 to G9 and wheel tilts work as the G502 X PLUS's.

## The G502 X PLUS MILLENNIUM FALCON

The G502 X PLUS MILLENNIUM FALCON is an edition of the G502 X PLUS with ids
of its own. No published source lists its features, so Gearbench takes all
of them from the G502 X PLUS, as G HUB's description of it does. It attaches
through its LIGHTSPEED receiver and on its cable. Its tab has the mouse's
group with the battery, the DPI and Report rate rows, the DPI stages,
Lighting, Buttons and Onboard profile 1. In host mode, the default, its G4
to G9 and wheel tilts work as the G502 X PLUS's.

Its Lighting group, `gearbench-ctl mouse-color`, `mouse-effect` and
`mouse-sync` drive its lights as the G502 X PLUS's, each write for the
mouse's working memory alone. So, switched off and on while Gearbench is
stopped, the mouse should show the lighting its onboard profile holds again.
That has not been checked on one yet, and `gearbench-ctl status` says its
lighting is under test until it has. Its two signature effects, which on the
G502 X PLUS are snipe-pulse and neural-wave, are its own animations.
Gearbench names them as G HUB does, Millennium Falcon: `millennium-falcon`
for the one G HUB offers and `millennium-falcon-inactive` for the one it
keeps for power saving. The G502 X PLUS's names are refused on it.

## The G502 LIGHTSPEED

The G502 LIGHTSPEED, the G502 HERO's wireless model, was built from G HUB's
description of it and published logs of the mouse. It attaches through its
LIGHTSPEED receiver, or a POWERPLAY mat's, and on its cable. Its tab has the
mouse's group with the battery, the DPI and Report rate rows, the DPI
stages, Lighting, Buttons and Onboard profile 1.

Its two zones, the primary zone and the logo, take colors and effects as the
G502 HERO's do: static, breathe, cycle and disabled, each for the mouse's
working memory alone. The mouse shows its own lighting until it is given
one. Going by the firmware of the PRO WIRELESS, whose lighting answers the
same, a color sent while Gearbench does not hold the lighting is stored in
the mouse. The mouse lets go of that hold when its power state changes, as
when it goes to sleep. So Gearbench takes hold of the lighting again right
before each color or effect it sends. `gearbench-ctl status` says its
lighting is under test.

The mouse reports only its voltage, and the Battery row's percentage comes
from G HUB's curves for its cell. While it charges, the percentage climbs to
66 % at 4.19 V, just under the 4.20 V the charger holds until the cell is
full. From there it reads "charging, nearly full" with no number.

In host mode, the default, its G4 to G9 and wheel tilts work as the G502
HERO's, G6 the sniper button. Without Gearbench, its G9 shows the battery
level. Outside host mode the rate cannot be set, since while it runs its
onboard profile the mouse refuses a rate sent to it. Through its receiver,
as on the G502 X PLUS, a setup puts back the wheel's high resolution (see
[Asleep or switched off](https://github.com/gearbench/gearbench/wiki/The-mouse#asleep-or-switched-off)). Its cable has no high-resolution wheel to keep.

## The PRO WIRELESS

The PRO WIRELESS, an ambidextrous mouse, was built from its firmware, a
published log of the mouse and G HUB's description of it. It attaches
through its LIGHTSPEED receiver and on its cable. Gearbench treats it as the
G502 LIGHTSPEED (see [The G502 LIGHTSPEED](#the-g502-lightspeed)): the same tab, the same live DPI
and refusals, and the same battery curves, which G HUB gives both mice. It
has the same two zones, taken hold of right before each color or effect,
here because its own firmware stores a color sent otherwise. It has no
high-resolution wheel.

Its buttons are G4 and G5 on the left side, G6 its DPI button, and G7 and G8
on the right side. In host mode, the default, they reach Gearbench as on the
G502 LIGHTSPEED, each at its own default: back and forward on each side, and
DPI cycle on the DPI button. DPI cycle steps up through the stages and from
the last back to the first, as from the factory. Its firmware keeps host
mode in its working memory and reloads the profile it runs on leaving it.
With host mode off, the Buttons group shows what profile 1 gives the
buttons, grayed out.

## The G903 LIGHTSPEED HERO

The G903 LIGHTSPEED HERO was built from its firmware, a published log of the
mouse and G HUB's description of it. It is not the older G903, which
Gearbench does not match. It attaches through its LIGHTSPEED receiver, or a
POWERPLAY mat's, and on its cable. Its tab has the mouse's group with the
battery, the DPI and Report rate rows, the DPI stages, Lighting, Buttons and
Onboard profile 1.

Its Lighting group, `gearbench-ctl mouse-color`, `mouse-effect` and
`mouse-sync` drive its two zones, the primary zone and the logo, with the
effects the mouse reports: static, breathe, cycle and disabled, each for the
mouse's working memory alone. Holding its lighting also hands the mouse's
power saving to Gearbench, which puts no mouse to sleep. So, as on the G502
HERO, Gearbench takes the lighting only once the mouse is given a color or
an effect, or color sync is turned on. Until then the mouse is sent nothing
for its lighting but one release when it connects, and it dims and sleeps on
its own. The Lighting group says under its title which lighting it shows. A
color is each zone's static effect: the mouse has no per-key lighting.
Whether the mouse still dims and goes to sleep on its own while Gearbench
holds its lighting has not been checked. `gearbench-ctl status` says its
lighting is under test.

Its buttons are G4 and G5 on the left side, G6 and G7 on the right side, and
G8 and G9, its DPI down and up buttons. Which DPI button has which printed
label has not been read off a mouse. In host mode, the default, they reach
Gearbench as on the G502 LIGHTSPEED, each at its own default: back and
forward on each side, and the DPI steps. In host mode its wheel tilts
scroll. Its firmware keeps host mode in its working memory. Its profile
button does nothing in host mode, where no onboard profile runs, and has no
binding. With host mode off, the Buttons group shows what profile 1 gives
the buttons, grayed out.

As on the G502 LIGHTSPEED (see [The G502 LIGHTSPEED](#the-g502-lightspeed)), its DPI is set live
and put back, and its report rate is set live in host mode alone. Its
battery reads as the G502 LIGHTSPEED's does, from G HUB's curves for its own
cell. It reads "charging, nearly full" from 4.18 V, at 86 %, just under the
4.198 V where its charging curve ends at 88 %. Through its receiver, as on
the G502 X PLUS, a setup puts back the wheel's high resolution. On its
cable, the kernel leaves the wheel in low resolution, which Gearbench keeps.
