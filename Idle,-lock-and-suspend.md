The keyboard's lights go off, where it lists Off, while the screen is
locked or blank, and a mouse or a headset's lights that follow the keyboard
go off with them; a mouse with its own color keeps it. While the screen is
still locked, any input brings them back: a key, the pointer, or a G, M or
MR key. After 30 s without input they dim to half, and after 60 s they go
off again, even while a game keeps the screen from going idle. Unlocking
brings them back. The brightness you chose is not touched: dim is half of
every color. A lighting change made while the lights are down is saved and
shows in full once they are back.

This is on by default. `gearbench-ctl lock-lights off`, or the Lights off
when locked switch on the Keyboard tab, turns it off. It follows GNOME:
logind's lock, GNOME's screen blank (which comes without a lock when locking
is off), and Mutter's idle monitor for the input. Under another desktop, the
lock works if the desktop sets logind's lock hint, and before the unlock
only a G, M or MR key brings the lights back. It needs `python3-gi`; without
it the lights stay on, and `gearbench-ctl status` and the switch's row say
why.

With the switch on, the lights go off before the machine suspends. The
daemon holds a logind delay inhibitor for this, which `systemd-inhibit
--list` shows as `Gearbench`. After the resume the daemon sets up the
keyboard and every mouse again, and the lights stay off while the screen is
locked.

The keyboard also dims when left alone: a minute after the last keypress it
dims to half, and five minutes after that its lights go off. The next
keypress brings them back, and so does setting the keyboard up again:
switched off and on, linked to its receiver again, or the computer resumed.
With more than one keyboard connected, they dim together, once none has
been typed on for that minute, and a key on any, or one switched back on or
plugged in again, brings them all back. So does a lighting change from the
window or `gearbench-ctl`, which counts as activity at the keyboard: made
while the keyboard is lit, it starts the count to the dim again, so the
keyboard does not dim while you edit its lighting with the mouse. Reading
the settings or
changing the mouse does not count. `gearbench-ctl idle --dim-after SECONDS
--off-after SECONDS` changes the two times, 10 to 3600 s each.
`gearbench-ctl idle --never-dim on` keeps the lights from dimming or going
off, and lights a keyboard already dimmed or dark.
`gearbench-ctl idle --never-dim-with-game-profile on` does the same
while a game profile is loaded, and lights a keyboard that dimmed or went
dark before the profile loaded; once none is loaded, the keyboard dims again the Dim
after time after a keypress. The screen lock still turns the lights off.
New times given while the keyboard is dimmed or dark wake it. The
Keyboard tab has the same under the Lights off when locked switch: Never dim,
Dim after, Lights off after and Never dim with a game profile, the last three
grayed out while Never dim is on. A time is sent once it has stayed put for
0.6 s, or when the window closes. The times are saved either way; when the
keyboard did not get them, a toast says why: it refused them, is not attached
or not answering, or has no lighting Gearbench drives.

When the idle dimming and the screen lock overlap, the darker of the two
shows. Locking over a dimmed keyboard turns it off. Unlocking without a key,
with the pointer or a fingerprint, leaves it dimmed until a key is pressed,
or off once Lights off after has passed since it dimmed. A keypress while
locked wakes both. A lighting change while locked wakes the keyboard from
its idle dimming but not from the lock: it is saved, and shows at the
unlock.

A mouse that follows the keyboard dims with it only when you have left both
alone. While you use the mouse it stays lit, even with the keyboard dimmed
or dark. Once nothing on the desktop has been touched for the keyboard's Dim
after time, a minute by default, the mouse takes the keyboard's level: half
if the keyboard has dimmed, off if the keyboard is already off, lit if it
has not dimmed yet. From then on it follows the keyboard, so it goes off
when the keyboard does. Moving the mouse lights it again, and the keyboard
stays as it is until a key; a key lights both. A game that keeps the screen
from going idle does not keep the mouse lit. With the keyboard switched off
or out of range, the mouse goes by the keyboard's times without it: half
after Dim after, and off once Lights off after has passed as well. A
headset's lights that follow the keyboard dim and go off as a mouse that
follows it does.

A new Dim after or Never dim starts the mouse over, lit, and so does its
Follow switch turned on or off while no headset's lights follow the keyboard.
A headset's Follow switch starts its lights over the same way while the
mouse's is off. With the keyboard on and in range, a mouse that follows it
lights with it when a new Lights off after wakes the keyboard. With the
keyboard off or out of range, a new Lights off after alone moves only the
time the mouse goes off: a mouse already off comes back to half while the
longer time has not run out, and goes off when it does. Never dim keeps the
mouse lit too, and so does a game profile loaded while Never dim with a game
profile is on. With Lights off when locked on, the mouse also goes off with
the screen lock, the blank and a suspend, and shows the darker of the lock's
level and this one.
Gearbench learns that the desktop is idle from Mutter's idle monitor:
without `python3-gi`, or under a desktop that is not GNOME, a mouse that
follows the keyboard stays lit while the keyboard dims.

A lock, GNOME's screen blank or a suspend also stops a running macro, keeps any macro
from starting until the screen is back, and releases what the G keys, MR and
the mouse buttons hold, whatever the switch says (see [Macros](https://github.com/gearbench/gearbench/wiki/Macros)). A
button bound to DPI shift and held through any of them still puts the DPI
back when you let go of it.

Switching to another account or a text console does the same, and until
your session is back on the screen no G key or mouse button binding types
either. The lights are left as they are, and the M keys still switch
profiles, except on a G915 TKL or PRO X TKL: it gets its own profile back until then, so
its F1 to F12 type for whoever has the screen. Whether its own lighting
shows meanwhile has not been checked.

Stopping the daemon hands the keyboard back: it shows its own stored effect,
and where it has them, its own power saving turns it off a few minutes after
the last key and its G keys type its onboard bindings. When the machine shuts down or reboots,
the daemon turns the keyboard's lights off instead, and those of a mouse
and a headset that follow it with them, so the keyboard does not light up again
with the PC off. By 2026-10-03 this had run at reboots, not yet at a
power-off. A mouse or a headset that does not follow it gets its own
lighting back, as at a stop. A keyboard the daemon has
found not answering, such as one switched off behind its receiver, is sent
nothing at either stop.
A G915 TKL or PRO X TKL is handed back its own profile after the lights go off, or its
F1 to F12 would type nothing until it is switched off and on; whether it
lights up again at that has not been checked.
