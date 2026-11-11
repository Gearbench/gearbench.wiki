These live under `~/.config/gearbench/`
(`$XDG_CONFIG_HOME/gearbench/` when that is an absolute path):

- `config.json`: the three M profiles, each with its lighting for each
  keyboard model, its G-key and G-Shift layer bindings, and its bindings for each
  mouse model and for that model's G-Shift layer (`mouse_shift`); which M
  profile is in use, and the game profile loaded by
  hand, which the next start loads again; and each keyboard model's
  brightness and the saved colors. It also keeps the settings the window and
  the commands set: `mouse_sync_color`, `headset_sync_color`,
  `lights_off_when_locked`, `idle_dim_after`, `idle_off_after`, `never_dim`,
  `dpi_notices`, `mouse_host_mode` and `tray`; `mouse_dpi`, the DPI last
  chosen for each mouse model; `mouse_rate`, the report rate last set live
  on each mouse model whose onboard profile Gearbench does not write; and
  `mouse_selected`, the mouse picked last on the Mouse tab or with
  `mouse-select`, which the next start picks again. `sync_keyboard` is the
  keyboard model that leads (see [More than one keyboard](https://github.com/gearbench/gearbench/wiki/The-keyboard#more-than-one-keyboard) for
  what follows it), or null for the one connected first since the daemon
  started of those still connected. `follow_leader` holds each keyboard model's follow switch
  by its id, true or false, which the window's follow switch and
  `keyboard-follow` set; a model not in it follows. `keyboard_link_notices`,
  on by default and set only by hand, has the keyboard's receiver say when
  the keyboard goes off or comes back. `battery_notices` holds each device's
  low-battery notices, `30/15`, `10/5`, `off` or `30/15-urgent`, by its
  model's id, as in `"c33e": "10/5"`, or by a headset's key, the one
  `spatial.json` uses, as in `"a50": "off"`. [Low battery](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices#low-battery)
  says what each does. A device not in it takes
  `30/15`. A device or a setting this version does not know stays in the
  file, the setting read as `30/15`. `never_dim_with_game_profile`, false
  by default, keeps the keyboards from dimming or going dark for idleness
  while a game profile is loaded (see
  [Idle, lock and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend)).
- `profiles/`: the game profiles, one JSON file each, named after the
  profile: its name in lowercase, with its letters and digits kept and each
  run of anything else between them made one hyphen, as in `arc-raiders.json`
  for Arc: Raiders. A name with no letter or digit gets `profile-` and a short
  hash instead, and one that comes out longer than 200 bytes is cut short and
  given a hash at its end. Each file holds the profile's name, the programs
  that load it, its lighting for each keyboard model, its G-key and G-Shift layer
  bindings, per mouse model its bindings, those of its G-Shift layer and its
  own DPI stages and report rate, and the color a mouse and a headset's
  lights that follow the keyboard show while it is loaded.
- `macros/`: the macros, one JSON file each.
- `backup/`: a mouse's onboard sectors, saved before each write, and
  copies of `config.json` and each game profile's file as an earlier
  Gearbench wrote them, made once just before each file's first save in
  this version's format. They are `config.v3.json` and `profiles.v3/` for a
  file Gearbench 1.1.0, 1.2.0 or 1.2.1 saved, and `config.v1.json` and
  `profiles.v1/` for one of version 1.
  If a copy cannot be made, nothing is saved and the message gives the
  copy's path and why.
  `mouse-restore` takes the newest backup only if it is a regular file, or a
  link to one, of exactly the sector size the mouse gives (255 bytes on a
  G305 or a G502 X PLUS), whose CRC checks.
- `spatial.json`: Gearbench Spatial's head and room, and the headset picked,
  which it and Outputs play to while more than one is plugged in, written by
  the window and `gearbench-ctl headset-spatial`, never by the daemon (see
  [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)).
- `outputs.json`: the balance Outputs keeps and the default output you had when
  you switched it on, written by the window, `gearbench-ctl headset-outputs on`
  and the Outputs service while it runs, never by the daemon (see
  [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs)).
- `g432-eq.json`: Logitech G432 Equalizer's presets, the shipped three and
  those saved as new, and the one that plays, written by the window and
  `gearbench-ctl g432-eq`, never by the daemon (see
  [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432)). The G431, G433, G533, G535, G635, G733 and PRO X
  Wireless keep theirs the same way, each in a file of its own:
  `g431-eq.json`, `g433-eq.json`, `g533-eq.json`, `g535-eq.json`,
  `g635-eq.json`, `g733-eq.json` and `pro_x_wireless-eq.json` (see [Other
  Logitech G headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets)). One that cannot be read, or is of another version,
  is never written over: the equalizer plays the shipped three, the
  Equalizer group says why, and the commands refuse each change, until you
  fix the file or move it away. One holding a preset saved as new that does
  not read, or more than 16, plays the others and says what it left out;
  nothing changes the file until you fix it.
- `g933-eq.json`, `g935-eq.json` and `g633-eq.json`: the preset library of
  the equalizer in the G933, the G935 and the G633, written by the window
  and `gearbench-ctl g432-headset-presets`, never by the daemon (see [Other
  Logitech G headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets)). A missing one reads
  as the model's three starting presets; one that cannot be read, or holds a
  preset that does not read, is kept as the A50 Gen 4's below is.
- `g933-eq-picked.json`, `g935-eq-picked.json` and `g633-eq-picked.json`: the
  preset picked on that model, its name and gains, written by the daemon
  when you pick one, which it sends again each time the headset connects;
  Flat and `gearbench-ctl g432-headset-eq --flat` remove it. While it, or
  a folder above it, is a link to something not there, such as a dotfiles
  folder not mounted yet, the headset is sent no equalizer as it connects.
  Flat then removes a link to the file itself, and says the pick could not
  be removed while a folder's link is the one that is not there.
- `a50x-eq.json`, `a50gen5-eq.json`, `pro_x_2-eq.json`, `g522-eq.json` and
  `g325-eq.json`: the preset library of the A50 X, the A50 Gen 5, the PRO X
  2, the G522 and the G325, each model's its own, written by the window and
  `gearbench-ctl audio-presets`, never by the daemon (see [The Astro A50 X
  and A50 Gen 5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5)). A missing one reads as the model's three starting
  presets. One that cannot be
  read, or holds a preset that does not read, is kept as the A50 Gen 4's
  below is.
- `a50-eq.json`: the Astro A50 Gen 4's preset library, written by the window,
  `gearbench-ctl headset-eq --save-as`, `headset-library` and
  `headset-import --library`, never by the daemon (see [The preset library](https://github.com/gearbench/gearbench/wiki/The-headset#the-preset-library)). One
  that cannot be read, or is of another version, is never written over: the
  Load preset to headset dialog and Save as new preset say so, and the
  commands refuse, until you
  fix the file or move it away. One holding a preset that does not read, or
  more than 16, lists the others, which still load, and says what it left
  out; nothing changes the file until you fix it.

This version keeps the lighting of `config.json` and of each game profile,
and the brightness, for each keyboard model, and the mouse bindings for each
mouse model. Settings a Gearbench from before 1.1.0 saved load as the G915's, and
their mouse bindings as the G502 X PLUS's. The files are version 4, which no
earlier Gearbench reads: once this version has saved them, Gearbench 1.2.1
or an earlier one starts on its defaults, lists each game profile as one it
cannot read, and writes nothing over them. To go back to 1.2.1, 1.2.0 or 1.1.0,
copy `backup/config.v3.json` over `config.json`, and each file in
`backup/profiles.v3/` over the file of that name in `profiles/`; for a
Gearbench from before 1.1.0, do the same with `config.v1.json` and
`profiles.v1/`. What changed since the copies were made is lost. Gearbench
1.1.0 refuses a copy that binds a key under a name it does not know, such
as G515-F1, G915X-G1 or G933-G1, and writes nothing over it: delete each
such key's line from it by hand first.

Each JSON file is read only if it is a regular file, or a link to one, of at
most 1 MiB, that names each field once in each object. Anything else, a
named pipe or a block of fields pasted in twice for example, counts as a file
that cannot be read: a game profile or macro is listed dimmed with the reason,
`config.json` leaves the daemon on the defaults at a start and is refused by
a reload, which keeps what the daemon holds, and `spatial.json` reads as the
defaults. A `config.json`, a `g432-eq.json` or a preset library that links
to a file that is not there, in a dotfiles folder not mounted yet say, counts
as one too, and nothing is saved over the link. A game profile's file that links to a file that is not there
is listed dimmed, and a new profile with its name, or a rename to that name,
is refused until the link is fixed or removed. A `profiles` folder that
cannot be listed, or that links to a folder that is not there or sits in a
folder that does, is listed dimmed as one row, and no profile in it counts
as deleted: a loaded one keeps what it held, and the one chosen to load at
the next start stays chosen until the folder can be read. A `macros` folder
like that is listed dimmed as one row in the Macros tab, and a key bound to
one of its macros starts nothing until the folder can be read. A save or
rename that would make a file larger than 1 MiB is refused, and the file
stays as it was. A save writes through a link to the file it names. A
rename of a game profile or macro whose file is a link moves the link to the
new file name and writes through it.

Where the service's sandbox applies, the only folders of yours the daemon
can write are `~/.config/gearbench` and `$XDG_RUNTIME_DIR`, so a save or a
rename through a link to a file in any other folder, in your home folder or
outside it, fails. With `XDG_CONFIG_HOME` set, the sandbox goes by the value
systemd's user manager started with. One set only in
`~/.config/environment.d`, or by the desktop session, reaches the daemon and
not the manager: the daemon logs an error at its start, and where the
sandbox applies nothing is saved. Set it for the manager too, with
`ManagerEnvironment=` in `~/.config/systemd/user.conf`, or leave it unset.

The A50's settings are in its base station, and the G432 keeps its sidetone
itself. The daemon's control socket is
`$XDG_RUNTIME_DIR/gearbench.sock`, which refuses a request over 1 MiB, and
its lock, which keeps a second daemon from starting, is
`$XDG_RUNTIME_DIR/gearbench.lock`. Gearbench Spatial's PipeWire
configuration, written each time its service starts the output, is
`$XDG_RUNTIME_DIR/gearbench-spatial.conf`. The daemon refuses a
`$XDG_RUNTIME_DIR` that another account owns or that other accounts may
write in, since another account could put its own file in place of one
of Gearbench's there. So do switching on or off the equalizer that runs on
the computer for the G432's family, switching on the noise
suppression that runs on the computer for any headset, and Gearbench Spatial
and Outputs, whose services fail at their start. All of them also refuse one
below,
or reached through, a folder other accounts may write in without the sticky
bit, or a folder or link that an account other than yours or root owns,
since another account could swap it for its own. `gearbench.service`
checks `$XDG_RUNTIME_DIR` before each start, and makes it when it is
missing. The `/run/user/<uid>` your login gets is none of these.

The headsets' audio files: `install.sh` writes
`~/.config/alsa-card-profile/mixer/profile-sets/gearbench-astro-a50.conf`,
`gearbench-astro-a50x.conf` beside it,
`~/.config/wireplumber/wireplumber.conf.d/60-gearbench-astro-a50.conf`,
`60-gearbench-logitech-g432.conf`, `60-gearbench-hidpp-headsets.conf` and
`60-gearbench-astro-a50x.conf` beside it,
`~/.config/systemd/user/gearbench-spatial.service` and
`~/.config/systemd/user/gearbench-outputs.service`; the package installs the
same under `/usr/share/alsa-card-profile/`, `/usr/share/wireplumber/` and
`/usr/lib/systemd/user/`, with the spatial data in
`/usr/share/gearbench/spatial`. When `XDG_CONFIG_HOME` is an absolute
path, `install.sh` writes these files under it in place of
`~/.config`. It removes `gearbench-spatial-login.service`, which an install
from before Gearbench Spatial wrote.

The profiles and macros pack is read, never written, from `pack/` in a
checkout and from `/usr/share/gearbench/pack` when installed by the
package: `profiles/` and `macros/` there, in the same formats as yours,
and `notes.json`, the line shown under an item.

Every keyboard change and every mouse binding is saved as it is made, and a
color being dragged is saved at the release. Lighting and bindings go to the
loaded game profile's own file, or to the M profile in `config.json` when
none is loaded. The brightness, the saved colors, and the switches and times
of [Idle, lock and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend) go to `config.json` whatever is loaded. The
mouse's stages and rate go to the loaded game profile's file on a mouse with
host mode and `mouse-host on`, and otherwise to its onboard profile 1. On a
mouse whose onboard profile Gearbench does not write yet, that write is
refused, and a rate set in host mode goes to `config.json` in its place. The
mouse's own color and effect are not stored. A change on the A50 Gen 4's
page waits for Save (see [Saving](https://github.com/gearbench/gearbench/wiki/The-headset#saving)), except to a library preset, which goes to
`a50-eq.json` as it is made (see [The preset library](https://github.com/gearbench/gearbench/wiki/The-headset#the-preset-library)), to Noise
suppression, which acts at once (see [Noise suppression](https://github.com/gearbench/gearbench/wiki/The-headset#noise-suppression)),
to Battery notices, which goes to `config.json` as it is picked, and to Game
output, Chat output and Mic input, which set GNOME's volumes as the slider moves
(see [Status and battery](https://github.com/gearbench/gearbench/wiki/The-headset#status-and-battery) and [Mic input](https://github.com/gearbench/gearbench/wiki/The-headset#mic-input)). The G432's page has no
Save: a G432 change takes effect at once, its equalizer's presets go to
`g432-eq.json` as they change, and the adapter keeps its sidetone. On the
page of another headset of the G432's family, a change takes effect at once too, and
the presets go to a file of the model's own, such as `g733-eq.json`; on a
G933, G935 or G633, a preset picked goes to the model's `-eq-picked.json`,
such as `g933-eq-picked.json`, as it is picked. The page of the A50 X, the
A50 Gen 5, the PRO X 2, the G522 and the G325 has no Save either: a change
goes to the headset at once on a model whose changes are tested, and a
library preset goes to a file of the model's own, such as `a50x-eq.json`, as
it is made. On any headset's page, the Headset for
computer sound group's Headset goes to `spatial.json` as it is chosen; in
the Spatial sound group the switch acts at once, and Head and Room go to
`spatial.json` as they are chosen.
In the Outputs group, the switch and a program's move act at once, and the
Outputs service keeps the balance in `outputs.json` as it settles.

You can edit a file by hand, and the daemon does not write over your edit,
apart from `g933-eq-picked.json`, `g935-eq-picked.json` and
`g633-eq-picked.json`, which picking a preset writes over and Flat removes.
Once `config.json`, a game profile's file or a macro's file has changed on
disk since the daemon read it, every save to that file is refused, and the
window shows a banner with Reload…. For a macro's
file, that covers a save, a rename or a delete of it, from the Macros tab,
the G HUB import or the pack's; a macro's file deleted by hand is written
again by a save. With the Game profiles dialog open, which covers the
banner, the refusal also shows over the dialog. While saves to the file that
holds the lighting you see are refused this way, a color or paint dragged in
the window is refused too and shows nothing on the keyboard. That file is
`config.json` or the loaded game profile's. The M keys still switch profile meanwhile. Which
one is active is saved to `config.json`, so it goes unsaved only while
`config.json` is the refused file.

Reload from disk on the Keyboard tab or in the main menu, or
`gearbench-ctl reload`, reads
`config.json`, the loaded game profile's file and the macros again, and
writes the lighting and the M and MR LEDs again. What is loaded follows
`config.json`, as at a start. A profile loaded by hand stays while
`config.json` names it. If it names another, that one loads in its place,
and if it names none, nothing stays loaded. If no profile file that can be
read holds the name it gives, or is the file named for it, nothing loads:
the name stays in `config.json` while some profile file cannot be read,
since that file may hold it, and is taken out once every one can. A profile a program
loaded stays, and when it unloads, the one `config.json` names comes back.
If the loaded profile's name was edited in its file, it stays loaded under
the new name, as after a rename, and a hold-off and the choice to load it at
the next start follow the new name. While one of its programs has focus, or
is running where focus is not followed, the daemon follows the new name
within 5 s without a reload; the rest of the edit still waits for one.
Deleting it under the new name unloads it, and a save to it is refused until
the reload, as for any file changed on disk. If another file holds the new
name and is the one read for it, the profile is unloaded as one whose file
has gone.

If `config.json` cannot be read at a reload, nothing changes, and the reply,
`gearbench-ctl status` and the window's banner give the file's error. Fix
the file and reload, or run `gearbench-ctl save` to keep what the daemon
holds, unless the daemon has been on its defaults since a start that could
not read the file: then `save` is refused. If the file could not be opened,
as with `Permission denied`, `gearbench-ctl save` reads it first and fails
until it can be read again: fix it, then reload, or save over it. If a folder
or a link to one stands at its path, it is a link into a folder that is not
there, as a dotfiles folder not mounted, or its folder cannot be written, as
a read-only mount, `gearbench-ctl save` has nowhere to write: fix that, then
reload.

If the loaded profile's file cannot be read, the profile keeps what it held,
a change to it is refused, and the reply, `gearbench-ctl status` and the
window's banner give the file's error. Fix the file and reload, or run
`gearbench-ctl save` to keep what the daemon holds. If the file could not be
opened, as with `Permission denied`, `gearbench-ctl save` reads it first
and fails until it can be read again: fix it, then reload, or save over it.
A folder at the file's name, or a link to one, fails the save too: move it
away first. So does a folder that cannot be written, as a read-only mount:
make it writable first.
If the error says the
profiles folder could not be listed, only fixing the folder and reloading
helps: `gearbench-ctl save` writes through that folder and fails. If its file
has gone,
the profile is unloaded and not loaded again at the next start.

At a start, a profile loaded by hand whose name was edited in its file loads
under the new name when that file is the one named for the profile in
`config.json` (`doom.json` when it names Doom). Following an edited name
writes the new name to `config.json` and leaves the file where it was, so if
the name is edited again and nothing follows it before the next start, the
start cannot find the profile and, once every game profile file can be
read, forgets it.

A `lights_off_when_locked`, `mouse_sync_color`, `headset_sync_color`,
`follow_leader`, `dpi_notices`, `mouse_host_mode` or `tray` changed in the
file takes effect at a reload as `lock-lights`, `mouse-sync`,
`headset-sync`, `keyboard-follow`, `dpi-notices`, `mouse-host` or `tray`
would, and `idle_dim_after`, `idle_off_after`, `never_dim` or
`never_dim_with_game_profile` as `idle` would. A `sync_keyboard` changed in
the file makes the keyboard it names lead, or with null the one connected
first, as `sync-keyboard` or the Leader row in the Keyboard tab's Lighting
group does. A `mouse_selected` changed in the file
picks that mouse, as at a start. Otherwise the mouse's onboard profile is
left alone. In host mode the loaded game profile's own DPI stages and rate follow
its file, and on a mouse whose onboard profile Gearbench does not write yet,
a `mouse_rate` changed in `config.json` is sent live unless the loaded game
profile has a rate of its own for that mouse.

`gearbench-ctl save` writes the daemon's copy of `config.json` and of the
loaded game profile over your edit instead. It does not write over a
`config.json` the daemon could not read at its start, which left it on the
defaults, and then saves neither file: fix `config.json` and reload. It
writes no macro, since the daemon keeps no copy of one: a macro's file is
saved over only after a reload.
