These live under `~/.config/gearbench/`
(`$XDG_CONFIG_HOME/gearbench/` when that is an absolute path):

- `config.json`: the three M profiles, each with its lighting for each
  keyboard model, its G-key and MR layer bindings and its bindings for each
  mouse model; which M profile
  is in use, and the game profile loaded by hand, which the next start loads
  again; each keyboard model's brightness, and the saved colors; the settings
  the window and the commands set,
  `mouse_sync_color`, `lights_off_when_locked`, `idle_dim_after`,
  `idle_off_after`, `never_dim`, `dpi_notices`, `mouse_host_mode`, `tray`,
  `mouse_dpi`, the DPI last chosen for each mouse model, and `mouse_rate`,
  the report rate last set live on each mouse model whose onboard profile
  Gearbench does not write; `keyboard_link_notices`, on by default and
  set only by hand, which has the keyboard's receiver say when the keyboard
  goes off or comes back; and `sync_keyboard`, the keyboard model the mice
  follow and a keyboard with no lighting of its own starts from (see [One
  keyboard's lighting, another's](https://github.com/gearbench/gearbench/wiki/The-keyboard#one-keyboards-lighting-anothers)), or null for the keyboard connected first
  since the daemon started; a reload that changes it switches to that
  keyboard, as `sync-keyboard` does.
- `profiles/`: the game profiles, one JSON file each, named after the
  profile: its name in lowercase, with its letters and digits kept and each
  run of anything else between them made one hyphen, as in `arc-raiders.json`
  for Arc: Raiders. A name with no letter or digit gets `profile-` and a short
  hash instead, and one that comes out longer than 200 bytes is cut short and
  given a hash at its end. Each file holds the profile's name, the programs
  that load it, its lighting for each keyboard model, its G-key and MR layer
  bindings, and per mouse model its bindings and its own DPI stages and
  report rate.
- `macros/`: the macros, one JSON file each.
- `backup/`: a mouse's onboard sectors, saved before each write, and a
  copy of `config.json`, of each game profile's file and of `g432-eq.json`
  as an earlier Gearbench wrote them, `config.v1.json`, `profiles.v1/` and
  `g432-eq.v1.json`, or `config.v2.json` and `profiles.v2/` for a file of
  version 2, made once just before each file's first save in this version's
  format. If the copy cannot
  be made, nothing is saved and the message gives the copy's path and why.
  `mouse-restore` takes the newest backup only if it is a regular file, or a
  link to one, of exactly the mouse's sector size, 255 bytes, whose CRC
  checks.
- `spatial.json`: Gearbench Spatial's head, room and headset picked, written by the window
  and `gearbench-ctl headset-spatial`, never by the daemon (see [Spatial
  sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)).
- `g432-eq.json`: Logitech G432 Equalizer's presets, the shipped three and
  those saved as new, and the one that plays, written by the window and
  `gearbench-ctl g432-eq`, never by the daemon (see
  [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432)). One that cannot be read, or is of another version,
  is never written over: the equalizer plays the shipped three, the
  Equalizer group says why, and the commands refuse each change, until you
  fix the file or move it away. One holding a preset saved as new that does
  not read, or more than 16, plays the others and says what it left out;
  nothing changes the file until you fix it.
- `a50-eq.json`: the A50's saved presets, written by the window,
  `gearbench-ctl headset-eq --save-as`, `headset-library` and
  `headset-import --library`, never by the daemon (see [Saved presets](https://github.com/gearbench/gearbench/wiki/The-headset#saved-presets)). One
  that cannot be read, or is of another version, is never written over: the
  Load preset to headset dialog says so, and the commands refuse, until you
  fix the file or move it away. One holding a preset that does not read, or
  more than 16, lists the others, which still load, and says what it left
  out; nothing changes the file until you fix it.

This version keeps the lighting of `config.json` and of each game profile,
and the brightness, for each keyboard model, and the mouse bindings for each
mouse model. Settings an earlier Gearbench saved load as the G915's, and
their mouse bindings as the G502 X PLUS's. An earlier Gearbench cannot read
the files once this version has saved them: it starts on its defaults and
writes nothing over them. The exception is a build from before the G432's
presets, which plays `g432-eq.json` flat and writes over it at its next
equalizer change. To go back to one, copy each file in `backup/` over
the file it was copied from: `backup/config.v1.json` over `config.json`, each
file in `backup/profiles.v1/` over the file of that name in `profiles/`, and
`backup/g432-eq.v1.json` over `g432-eq.json`.

Each JSON file is read only if it is a regular file, or a link to one, of at
most 1 MiB. Anything else, a named pipe for example, counts as a file that
cannot be read: a game profile or macro is listed dimmed with the reason,
`config.json` leaves the daemon on the defaults at a start and is refused by
a reload, which keeps what the daemon holds, and `spatial.json` reads as the
defaults. A `config.json` that links to a file that is not there, in a
dotfiles folder not mounted yet say, counts as one too, and nothing is saved
over the link. A game profile's file that links to a file that is not there
is listed dimmed, and a new profile with its name, or a rename to that name,
is refused until the link is fixed or removed. A `profiles` folder that
cannot be listed, or that links to a folder that is not there or sits in a
folder that does, is listed dimmed as one row, and no profile in it counts
as deleted: a loaded one keeps what it held, and the one chosen to load at
the next start stays chosen until the folder can be read. A `macros` folder
like that is listed dimmed as one row in the Macros tab, and a key bound to
one of its macros starts nothing until the folder can be read. A save or
rename that would make a file larger than 1 MiB is refused, and the file
stays as it was. A save writes through a link to the file it names.

Where the service's sandbox applies, the only folders of yours the daemon
can write are `~/.config/gearbench` and `$XDG_RUNTIME_DIR`, so a save
through a link to a file in any other folder, in your home folder or outside
it, fails. With `XDG_CONFIG_HOME` set, the sandbox goes by the value
systemd's user manager started with. One set only in
`~/.config/environment.d`, or by the desktop session, reaches the daemon and
not the manager: the daemon logs an error at its start, and where the
sandbox applies nothing is saved. Set it for the manager too, with
`ManagerEnvironment=` in `~/.config/systemd/user.conf`, or leave it unset.

The A50's settings are in its base station, and the G432 keeps its sidetone
itself; of the headsets' settings, only the equalizer presets are kept here,
in `a50-eq.json` and `g432-eq.json`. The daemon's control socket is
`$XDG_RUNTIME_DIR/gearbench.sock`, which refuses a request over 1 MiB, and
its lock, which keeps a second daemon from starting, is
`$XDG_RUNTIME_DIR/gearbench.lock`. Gearbench Spatial's PipeWire
configuration, written each time its service starts the output, is
`$XDG_RUNTIME_DIR/gearbench-spatial.conf`. The daemon refuses a
`$XDG_RUNTIME_DIR` that another account owns or that other accounts may
write in, and so does switching the G432's equalizer on or off, or its noise
suppression on, since another account could put its own file in place of one
of Gearbench's there. The daemon also refuses one below, or reached through, a
folder or link that an account other than yours or root owns, and one below a
folder other accounts may write in without the sticky bit, since another
account could swap it for its own. The `/run/user/<uid>` your login gets is
none of these.

The headsets' audio files: `install.sh` writes
`~/.config/alsa-card-profile/mixer/profile-sets/gearbench-astro-a50.conf`,
`~/.config/wireplumber/wireplumber.conf.d/60-gearbench-astro-a50.conf` and
`60-gearbench-logitech-g432.conf` beside it, and
`~/.config/systemd/user/gearbench-spatial.service`; the package installs the
same under `/usr/share/alsa-card-profile/`, `/usr/share/wireplumber/` and
`/usr/lib/systemd/user/`, with the spatial data in
`/usr/share/gearbench/spatial`. When `XDG_CONFIG_HOME` is an absolute
path, `install.sh` writes these four files under it in place of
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
of "Idle, lock and suspend" go to `config.json` whatever is loaded. The
mouse's stages and rate go to the loaded game profile's file on a mouse with
host mode and `mouse-host on`, and otherwise to its onboard profile 1. On a
mouse whose onboard profile Gearbench does not write yet, that write is
refused, and a rate set in host mode goes to `config.json` in its place. The
mouse's own color and effect are not stored. A change on the A50's page
waits for Save (see [Saving](https://github.com/gearbench/gearbench/wiki/The-headset#saving)), except to a saved preset, which goes to
`a50-eq.json` as it is made (see [Saved presets](https://github.com/gearbench/gearbench/wiki/The-headset#saved-presets)). The G432's page has no
Save: a G432 change takes effect at once, its equalizer's presets go to
`g432-eq.json` as they change, and the adapter keeps its sidetone. In the
Spatial sound group, on either headset's page, the switch acts at once, and
Headset it plays to, Head and Room go to `spatial.json` as they are chosen.

You can edit a file by hand, and the daemon does not write over your edit.
Once a file has changed on disk since the daemon read it, every save to that
file is refused, and the window shows a banner with Reload…. For a macro's
file, that covers a save, a rename or a delete of it, from the Macros tab,
the G HUB import or the pack's; a macro's file deleted by hand is written
again by a save. With the Game profiles dialog open, which covers the
banner, the refusal also shows over the dialog. While the file the lighting
on show is saved to, `config.json` or the loaded game profile's, is refused
this way, a color or paint dragged in the window is refused too and shows
nothing on the keyboard. The M keys still switch profile meanwhile. Which
one is active is saved to `config.json`, so it goes unsaved only while
`config.json` is the refused file.

Reload from disk on the Keyboard tab, or `gearbench-ctl reload`, reads
`config.json`, the loaded game profile's file and the macros again, and
writes the lighting and the M and MR LEDs again. What is loaded follows
`config.json`, as at a start: a profile loaded by hand stays if
`config.json` still names it; if it names another, that one loads, and if
that one's file will not load, nothing loads and `config.json` keeps the
name; a name no profile has, with no profile file named after it, is taken
out of `config.json` when every profile file loads; one `config.json` no
longer names is unloaded. A profile a program
loaded stays, and when it unloads, the one `config.json` names comes back.
If the loaded profile's name was edited in its file, it stays loaded under
the new name, as after a rename, and a hold-off and the choice to load it at
the next start follow the new name. While one of its programs has focus, or
is running where focus is not followed, the daemon follows the new name
within 5 s without a reload; the rest of the edit still waits for one. If
another file holds the new name and is the one read for it, the profile is
unloaded as one whose file has gone.

If `config.json` will not load at a reload, nothing changes, and the reply,
`gearbench-ctl status` and the window's banner give the file's error. Fix
the file and reload, or run `gearbench-ctl save` to keep what the daemon
holds, unless the daemon has been on its defaults since a start that could
not read the file: then `save` is refused.

If the loaded profile's file will not load, the profile keeps what it held,
and the reply, `gearbench-ctl status` and the window's banner give the
file's error until a reload reads it or `gearbench-ctl save` writes over it.
Until then a change to that profile is refused: fix the file and reload, or
run `gearbench-ctl save` to keep what the daemon holds. If its file has
gone, the profile is unloaded and not loaded again at the next start.

At a start, a profile loaded by hand whose name was edited in its file loads
under the new name when that file is the one named for the profile in
`config.json` (`doom.json` when it names Doom). Following an edited name
writes the new name to `config.json` and leaves the file where it was, so if
the name is edited again and nothing follows it before the next start, the
start cannot find the profile and forgets it. If the start cannot
find it and some game profile file will not load, it stays chosen, since
that file may hold it. Once every file loads, a reload or a later start
loads it if a file holds its name or is the one named for it, and forgets
it if not.

A `lights_off_when_locked`, `mouse_sync_color`, `mouse_host_mode` or `tray`
changed in the file takes effect at a reload as `lock-lights`, `mouse-sync`,
`mouse-host` or `tray` would, and `idle_dim_after`, `idle_off_after` or
`never_dim` as `idle` would. A `sync_keyboard` changed in the file switches
to the keyboard it names, or with null to the one connected first, if that
one is plugged in and switched on beside another connected, as
`sync-keyboard` or a pick at
the top of the Keyboard tab does. Otherwise the mouse's onboard profile is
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
