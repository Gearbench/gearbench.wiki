A game profile is one JSON file in `~/.config/gearbench/profiles/`, loaded
on top of the active M profile. Until it is unloaded, it replaces the
lighting, the G-key bindings with their MR layer, and the mouse button
bindings. On a mouse in host mode, DPI stages or a report rate of its own
replace onboard profile 1's too (see [Stages and rate per game profile](https://github.com/gearbench/gearbench/wiki/The-mouse#stages-and-rate-per-game-profile)).
The M keys keep switching M profiles.

While a game profile is loaded, the window and the editing commands edit it
and save its file. The editing commands are `color`, `effect`, `bind`,
`mouse-bind` and `mouse-defaults`. So are `mouse-dpi-stages` and
`mouse-rate` for a mouse that has host mode, with host mode switched on,
whether or not it took (see [Stages and rate per game profile](https://github.com/gearbench/gearbench/wiki/The-mouse#stages-and-rate-per-game-profile)). The
Keyboard and Mouse tabs say which layer they edit:
`Editing Doom, loaded for DOOMEternalx64vk.exe`, `Editing Doom` for one
loaded by hand, or `Editing M1 · Profile 1`.

The Keyboard tab's Game profile group, from the top:

- Loaded chooses the profile in force (`gearbench-ctl load`,
  `gearbench-ctl unload`). Its list opens with a search box that matches any
  part of a name, in any case: `raiders` finds Arc Raiders. While the list
  is open it does not change; a profile added or loaded meanwhile shows once
  it closes. It also lists a loaded game profile whose file could not be
  read or is gone, so it can be unloaded here. While the loaded profile's
  file will not load, the Keyboard tab keeps the lighting it showed, and Map
  G keys shows no bindings. The window then sends no binding, keyboard color
  or keyboard effect change, Save as… or Set as M default, and says why.
  Loaded and Reload from disk still work.
- Keep loaded shows while a game profile is loaded; see [Hold-offs and Keep
  loaded](#hold-offs-and-keep-loaded).
- While focus is followed and a game profile names a program, a row says
  which profile is active and why (see [Following the game in front](#following-the-game-in-front)).
- Auto-load lists the loaded profile's programs, with Edit….
- During a hold-off, a row says so, with Load it now (see [Hold-offs and
  Keep loaded](#hold-offs-and-keep-loaded)).
- Save as…, on the Save row (`gearbench-ctl save-profile`), saves what shows
  as a game profile, and the window then loads it. Saving under another game
  profile's name asks before writing over it, and names the programs that
  load it. A profile saved from an animation runs the same animation at the
  same speed. One saved from `disabled` has a black Static color and
  background.
- Set as M default, on the Save row (`gearbench-ctl promote`), writes the
  loaded game profile's lighting and its G-key, MR and mouse bindings into
  the active M profile, then unloads the game profile. The lighting keeps
  its mode, its painted keys and both colors. The game profile's own DPI
  stages and rate stay with it, since an M profile has none. With no game
  profile loaded, it saves the active M profile as it shows.

Manage…, beside the group's heading, opens the Game profiles dialog.

A file that cannot be read costs only that profile: the window lists it in a
dimmed row, with the reason. Two files can hold one name, as when a file
manager makes a copy. Names match in any case, with punctuation and symbols
counted as spaces (C and C++ are one name). In a name with no letter or
digit, punctuation and symbols count as themselves (!! and ?? are two
names). The file named for the profile is read (`doom.json` for Doom), or
else the first by file name. The other is listed dimmed, naming the file
read instead. Give the profile in the other file a name of its own and it
loads as a separate profile, or remove that file. A profile loaded from a
copy while `doom.json` was missing moves to `doom.json` within 5 seconds of
it coming back. An edit in those seconds is refused.

## Following the game in front

A profile can name programs. It is active while a window of one of them has
focus, so with two games running, the one in front shows its profile. With
focus anywhere else, on the desktop or on a program no profile names, the
keyboard shows what it showed before: the M profile, or a profile loaded by
hand. Focus counts once it has stayed on a window for 0.3 s, or 1 s after
the first of a run of changes. So an Alt-Tab through several windows within
a second repaints the keyboard once.

Focus comes from Gearbench's own GNOME Shell extension, which sees every
window, native Wayland ones included. It reports the focused window's
process id only to the daemon `gearbench.service` runs. So a daemon you run
by hand in a terminal follows focus on Xwayland.

`install.sh` installs and enables the extension, and GNOME loads it at your
next login. If GNOME's Extensions switch is off, or its settings allow no
extensions from your home folder, `install.sh` says so. The extension does
not run until that changes, and turning the switch on starts your other
extensions too. If the settings lock which extensions run, `install.sh` says
so and cannot enable the extension. Once they no longer lock it, run
`install.sh` again or the `gnome-extensions enable` command below. With the
Debian package, log out and back in once: the window's banner then has Turn
on, which enables the extension, as this command does:

```
gnome-extensions enable gearbench-focus@gearbench.github.io
```

Gearbench 1.1.0 gave the extension a new name. `install.sh` removes the old
one and turns the new one on, as each run does, whether the old one was on
or off. The new one runs from your next login. With the package, turn it on
again with the window's Turn on after that login.

While the extension is off, the daemon reads focus from Xwayland, which X11
programs draw into, and Proton games too unless they run Wine's Wayland
driver (GE-Proton's `PROTON_ENABLE_WAYLAND=1`). A native Wayland window then
counts as no program.

`gnome-extensions info gearbench-focus@gearbench.github.io` says why the
extension is off. `Enabled: No` needs the command above. A `State:` of
`ERROR` means GNOME could not load it, and
`journalctl --user -b -t gnome-shell | grep -i gearbench` shows the error.
`OUT OF DATE` means your GNOME is not version 50, the only one the extension
is marked for. `doesn't exist` means GNOME has not found it. Either it was
installed after your login, so log out and back in, or `install.sh` put it
in your home folder and GNOME's settings allow no extensions from there.

With neither the extension nor Xwayland, profiles follow running programs: a
profile loads when its program starts and hands back when it exits.

`gearbench-ctl status` names the focused program on its `focus` line, with
the profile that names it, if any. When no program has focus, the line reads
`no program` under the extension and `no X11 program` under Xwayland. Where
focus is not followed, it reads `not followed` and says game profiles load
for running programs. `gearbench-ctl status --json` always gives the source
as `focus.source`: `gnome-shell`, `xwayland` or `processes`.

A program's name matches whole, in any case, with `.exe` optional:
`r5apex_dx12` and `r5apex_dx12.exe` both match `r5apex_dx12.exe`, and
`chrome` matches Chrome but not Discord's `chrome_crashpad_handler`. A
Proton or Wine game matches by its Windows `.exe`. A profile loads for at
most 64 programs, and a program's name is at most 255 bytes, the longest a
file name can be. The dialog and `profile-programs` refuse more, and a
profile file past either does not load. The journal names the program each
time a profile loads or unloads for it.

## The Game profiles dialog

![The Game profiles dialog](https://github.com/gearbench/gearbench/raw/v1.1.0/docs/images/game-profiles.png)

Game profiles… in the main menu, or Manage… beside the Game profile heading,
lists every game profile. The filter at the top shows the profiles whose
name or programs hold what you type, in any case. `doom` finds Doom, and
`r5apex` finds the profile that loads for `r5apex_dx12.exe`. Open one to see
the programs that load it, remove a program (the dialog asks first), type
one into Add by name, or pick one from Add a running program.

Adding or removing a program loads and unloads nothing by itself. Within 5 s
the daemon checks again: it loads the profile if one of its programs has
focus, or is running where focus is not followed. It unloads a profile a
program loaded if none of its programs does. The dialog names another
program on the list that still matches the one you remove, since the profile
still loads for that program. Such a pair is `DOOM` beside `doom.exe`, or a
name Linux cut to its first 15 bytes beside the full one.
`gearbench-ctl profile-programs NAME [PROGRAM...]` sets the list, and
`gearbench-ctl apps` lists what you are running.

A game started from Steam, Lutris, Heroic, Bottles or itch is listed under
its own name while it runs, with `Running in Steam` (or the launcher's name)
under it. A Proton or Wine game is listed by its `.exe`. Adding a launcher
itself, picked or typed, asks first, since the profile would then load for
the launcher and not the game. `profile-programs` and
`save-profile --process` warn and set it anyway.

The Name row renames a profile, as `gearbench-ctl rename-profile OLD NEW`
does. Everything that named the profile follows, and nothing is loaded or
unloaded. A name another game profile has is refused. Names match in any
case, with punctuation and symbols counted as spaces (`Doom: Eternal` is
`Doom Eternal`; a name with no letter or digit keeps its symbols). Renaming
the loaded profile after its file was edited by hand is refused too, until
Reload from disk takes the edit or `gearbench-ctl save` writes over it (see
[Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files)). A profile that is not loaded is read from its file at the
rename, so a hand edit goes with it to the new file.

A profile's name and its programs cannot hold a control character (Unicode
category Cc, such as ESC or BEL) or a lone surrogate. Emoji and combining
marks are fine. A file with one does not load, and neither does a file whose
profile's name runs past 1,000 characters, a name a rename refuses too. The
white space at the two ends of a profile's name, a tab or a newline
included, is cut off before these checks. At a program's two ends only
spaces are cut off. `profile-programs`, `save-profile --process` and a file
refuse a tab or a newline there, and Add by name cuts it off first.

Delete profile removes the file, as `gearbench-ctl delete-profile NAME`
does. Deleting the loaded profile unloads it, and the confirmation says so.

## The profiles and macros pack

Gearbench comes with a pack of game lighting profiles and macros, and
imports nothing from it until you ask. It holds per-key lighting for 67
games, among them Baldur's Gate 3, Counter-Strike 2, Cyberpunk 2077, Elden
Ring, Helldivers 2 and Stardew Valley, and 10 macros.
`gearbench-ctl import-pack --list` shows what yours holds.

The pack's profiles light the keys each game binds by default, in one
scheme, on a dark gray background:

- movement red
- abilities and actions purple
- weapon and item slots orange
- menus, map and inventory blue
- chat and pings cyan
- modifiers green
- function keys and G1 to G5 yellow
- anything else pink

A few keys are off the scheme, such as No Man's Sky's white L, Y and Z, and
the green C and X of ARK: Survival Evolved and C of Valheim. A modifier with
a job of its own takes that job's color, except movement: a Shift, Ctrl or
Alt that sprints or crouches stays green. Rebind a key in the game and its
color stays where the default was; paint it on the Keyboard tab after
loading the profile.

Import pack…, at the top left of the Game profiles dialog, lists the pack's
game profiles and macros, each one ticked. A game profile's line says what
its lighting is, and opening it shows Load for and the programs that load
it. A macro opens to show every step, one a line, named as the macro editor
names them. The filter narrows both lists by name or program, and Select
all and Select none act on what it shows. A file in the pack that Gearbench
cannot read, that holds more than lighting, or that repeats another file's
name is listed under Broken, never imported.

Next shows what will be written, as the G HUB import does. A pack profile is
lighting only: it brings no G-key bindings, MR layer, mouse buttons, DPI
stages or report rate.

Where you have a game profile or macro of the same name, compared as a
rename compares names, the review page asks about each one. Keep mine, the
default, leaves yours as it is. Use the pack's writes the pack's name, as
the pack spells it, and its lighting over your game profile, and the pack's
programs while Load for is ticked. It leaves your bindings, MR layer, mouse
buttons, DPI stages and report rate. For a macro, it writes the pack's macro
over yours.

The pack's lighting is drawn for the G915. Use the pack's writes the G915's
and leaves your profile's lighting for another keyboard as it is. A keyboard
with none of its own copies the G915's (see [One keyboard's lighting,
another's](https://github.com/gearbench/gearbench/wiki/The-keyboard#one-keyboards-lighting-anothers)). A game profile of yours with the same lighting for the G915, or
a macro with the same steps and repeat mode, is already there, and nothing
is asked or written for it. The daemon writes the files, so it must be
running.

A pack profile loads for the programs the pack names for its game, such as
`r5apex_dx12.exe` and `r5apex.exe` for Apex Legends. Untick Load for to load
it by hand. A pack profile that replaces yours then keeps your programs. A
program one of your game profiles already loads stays with yours, and the
review page says which.

The pack's 10 macros:

| Macro | Runs | What it does |
| --- | --- | --- |
| Rapid fire | while held | clicks the left button 10 times a second |
| Auto-click | until pressed again | clicks the left button about every 0.65 s |
| Say gg in chat | once | presses Enter, types gg, presses Enter |
| Autorun | until pressed again | holds W |
| Skill chain 1-2-3 | once | presses 1, 2 and 3, 1.5 s apart |
| Skill 1 turbo | while held | taps 1 ten times a second |
| Bunny hop | while held | taps Space 20 times a second |
| Anti-AFK | until pressed again | taps W, then S, once a minute |
| Hold right click | until pressed again | holds the right button |
| Helldivers 2: Reinforce | once | holds Ctrl and enters W, S, D, A, W |

A game's own rules decide whether a macro is allowed there. So above the
macros, the window and `gearbench-ctl import-pack --list` say "Use at your
own risk: some games forbid macros." Games that forbid every macro include
Arc Raiders ("Using macros", Nexon's Terms of Service, effective
2025-09-21), Marvel Rivals ("Hardware macros", its Prohibited Software &
Hardware List, 2025-02-26) and Escape from Tarkov (Battlestate Games on X,
2018-05-02). Rules found for other games:

| Game | Rule | Source |
| --- | --- | --- |
| World of Warcraft | one action per key press; no repeat while held | Blizzard forum posts, 2008-05-29 and 2022-11-25 |
| Final Fantasy XIV | no automated or absentee play; turbo keys risk suspension | Square Enix Support Center; forum reply, February 2012 |
| Path of Exile | no macro that does more than one action or runs on a timer | Chris Wilson, Grinding Gear Games, 2013-07-23 |
| PUBG | mouse scripts are detected | Dev Letter, 2026-04-17 |
| Destiny 2 | advanced macros and idle automation can be banned | Bungie, 2023-04-13 and 2024-08-19 |
| Guild Wars 2 | one action per press; no farming while away | ArenaNet's policy, as quoted on the Guild Wars 2 wiki |
| RuneScape | no software that generates clicks or key presses | Jagex, "Macro and client features not permitted" |
| New World | idle automation is kicked, then penalized | Amazon, reported by MMOs.com, 2021-10-05 |
| Black Desert | hardware macros are detected and restricted | Pearl Abyss notice, 2020-10-21 |
| Counter-Strike 2 | several actions from one input may be kicked on official servers | Valve, "Side-stepping Skill", 2024-08-19 |
| Hypixel (Minecraft) | nothing that automates a gameplay action; no auto or burst clicking or macros | its rules, as quoted on its forum, 2020-01-24 |

No rule on macros was found for Helldivers 2 itself.

```
gearbench-ctl import-pack --list                      what the pack holds
gearbench-ctl import-pack --dry-run                   what importing all of it would write
gearbench-ctl import-pack "Apex Legends" "Dota 2"     only these
gearbench-ctl import-pack --replace "Apex Legends"    all of it, the pack's lighting and programs over your Apex Legends
gearbench-ctl import-pack --without-programs          each loads by hand
```

With no names, `import-pack` imports all of the pack. Wherever a name is
taken it keeps yours and imports the rest, and says so when the daemon wrote
everything it sent. `--replace NAME` takes the pack's for that name, and can
be given more than once. With names given, NAME must be one of them.

## Hold-offs and Keep loaded

Choosing by hand holds off the profile showing for a program that has focus,
or runs where focus is not followed, however that profile was loaded.
Choosing by hand is a choice in the Loaded row or the tray menu's Game
profile, with Save as… or Set as M default, or with `load`, `unload` or
`promote`. The hold-off lasts until focus moves away from the profile's
programs or, where focus is not followed, until none of them runs. So the
next check does not put the profile straight back. The hold-off follows
focus, or the running program, to another of the profile's programs.

Loading the profile already loaded holds nothing off. A profile a program
loaded stays that program's: Save as… onto it keeps it loaded for the
program, and it goes when a hold-off would end. Where focus is not followed,
several profiles can be held off at once, each until none of its own
programs runs.

The Game profile group names the latest hold-off, with Load it now
(`gearbench-ctl let-load`), which ends every hold-off and checks again at
once. The profile of the program with focus then loads again or, where focus
is not followed, the profile of a running program. With Keep loaded on, a
profile you loaded by hand stays instead. `gearbench-ctl status` names the
latest hold-off on its `game profile` line, and the journal notes each one.

Another profile that names a held-off profile's own program does not load in
its place. Where focus is not followed, another game's program that starts
during a hold-off still loads its own profile, and the hold-off stays. A
hand edit that leaves a profile's file unreadable ends no hold-off. Nor does
it unload a profile its program loaded while that program runs or has focus:
the profile keeps what it held. `gearbench-ctl status` and the window's
banner give the file's error until a reload reads it or `gearbench-ctl save`
writes over it.

Keep loaded (`gearbench-ctl keep-loaded on|off`) keeps a profile you loaded
by hand when a program that would load another profile gets focus, or starts
where focus is not followed. The journal notes each time it does. G HUB
calls this a persistent profile. Keep loaded is off whenever the daemon
starts. It keeps only a game profile: over the M profile, a program's
profile loads as it does with Keep loaded off, even when the M profile was
chosen by hand.
