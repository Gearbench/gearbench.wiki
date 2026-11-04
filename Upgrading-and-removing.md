A new `.deb` installs over the old one with `sudo apt install`, which
restarts a running service on the new code, and so does a new `.rpm` with
`sudo dnf install` and a new Arch package with `sudo pacman -U`. From a checkout, `git pull` and
run `./install.sh` again. It restarts the service on the new code, or starts
it if it was stopped. Neither the package nor `./install.sh` restarts
Outputs, which would pause the players on its outputs. The package does not
restart spatial sound either, and `./install.sh` restarts it when its
service file changed. What is not restarted takes the new version at its
next start (see [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs) and [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)).

To move from a checkout to a package, run `./install.sh --uninstall` in the
checkout, then install the package. Your settings stay. The uninstall
switches spatial sound and Outputs off, and the Headset tab switches them on
again. It also switches the Gearbench focus extension off: under GNOME, log
out and back in, then turn it on with the window's Turn on. Where the package went in first,
see [Install in detail](https://github.com/gearbench/gearbench/wiki/Install-in-detail).

From 1.1.0 the app id is `io.github.gearbench.Gearbench` and the Gearbench
focus extension's id `gearbench-focus@gearbench.github.io`. After the
upgrade from 1.0, if you had changed Gearbench's switch in Settings >
Notifications, set it again. Either way, log out and back in once, which
loads the Gearbench focus extension under its new id. `./install.sh`
removes the files left under the old names, moves the dock's pin to the new
app id and turns the extension on under its new id, whether it was on or off
before. With the package, the old files go with the old package. Pin
Gearbench to the dock again, and after that login turn the extension on with
the window's Turn on. Until the extension runs, game profiles follow only
X11 windows.

If you had spatial sound on before 1.1.0, switch it off and on once after
the package's update, so it starts each time PipeWire does. If you switched
it on with 1.1.0 to 1.2.1, the daemon does it itself when it starts after
the update. `./install.sh` does it in both cases: it keeps spatial
sound on where it was on, and removes the login service for spatial sound
that an install from before 1.1.0 wrote.

A game whose launch option still names `gearbench-a50-spatial`, the output's
name before Gearbench 1.1.0, plays on the default output in stereo. Change
its launch option to `PULSE_SINK=gearbench-spatial %command%`. While such a
game plays, the Gearbench Spatial switch's subtitle names it (see [Spatial
sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)).

To go back to an earlier version, see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files) first:
no earlier Gearbench reads `config.json` or the game profiles once this
version has saved them, and the copies in `backup/` put them back as they were.

To remove the package:

1. If you switched spatial sound or Outputs on, run
   `systemctl --user disable gearbench-spatial.service gearbench-outputs.service`
   first, so no link to either unit stays in your settings.
2. Run `sudo apt purge gearbench` (or `remove`, which keeps the service's
   enablement), `sudo dnf remove gearbench` or `sudo pacman -R gearbench`.
   The removal first stops the service, spatial sound and
   Outputs of every account with a running user manager, one kept by
   lingering included, which hands the keyboards and mice back.
3. Run `systemctl --user restart wireplumber`.

From a checkout, `./install.sh --uninstall` removes the files `install.sh`
installed, switches spatial sound and Outputs off and restarts
WirePlumber itself.
Neither touches your settings in `~/.config/gearbench/` (see [Settings
files](https://github.com/gearbench/gearbench/wiki/Settings-files)).

Removing the rules, either way, does not take away the access they gave: you
keep it to the devices plugged in until they are replugged, and to
`/dev/uinput` until the machine restarts. The G502 X PLUS's event nodes go
back to `root:input` at once. Each mouse's pointer goes back to the desktop's
own speed for its model once the mouse is next plugged in or you log in
again. The `gearbench` group stays, with every account that was added to
it; `sudo groupdel gearbench` removes it.
