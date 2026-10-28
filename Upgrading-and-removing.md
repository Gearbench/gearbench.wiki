A new `.deb` installs over the old one with `sudo apt install`, which
restarts a running service on the new code. From a checkout, `git pull` and
run `./install.sh` again. It restarts the service on the new code, or starts
it if it was stopped.

From 1.1.0 the app id is `io.github.gearbench.Gearbench` and the Gearbench
focus extension's id `gearbench-focus@gearbench.github.io`, named after the
gearbench organization on GitHub, which holds the repository. After the
upgrade from 1.0, if you had changed Gearbench's switch in Settings >
Notifications, set it again. Either way, log out and back in once, which
starts the Gearbench focus extension under its new id. `./install.sh`
removes the files left under the old names, moves the dock's pin to the new
app id and turns the extension on under its new id, whether it was on or off
before. With the package, the old files go with the old package. Pin
Gearbench to the dock again, and after that login turn the extension on with
the window's Turn on. Until the extension runs, game profiles follow only
X11 windows.

If you had spatial sound on before 1.1.0, switch it off and on once after
the package's update, so it starts at each login again. `./install.sh`
removes the login service for spatial sound that an install from before
1.1.0 wrote, and keeps spatial sound on where it was on.

A game whose launch option still names `gearbench-a50-spatial`, the output's
name before Gearbench 1.1.0, plays on the default output in stereo. Change
its launch option to `PULSE_SINK=gearbench-spatial %command%`. While such a
game plays, the Gearbench Spatial switch's subtitle names it (see [Spatial
sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)).

To go back to an earlier version, see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files) first. Gearbench
1.1.0 refuses a file that binds a key under a name it does not know, such as
G515-F1. A Gearbench from before 1.1.0 cannot read the files once this
version has saved them.

To remove the package:

1. If you switched spatial sound on, run
   `systemctl --user disable gearbench-spatial.service` first, so no link to
   the unit stays in your settings.
2. Run `sudo apt purge gearbench` (or `remove`, which keeps the service's
   enablement). The removal first stops the service and spatial sound of
   every account with a running user manager, one kept by lingering
   included, which hands the keyboard back.
3. Run `systemctl --user restart wireplumber`.

From a checkout, `./install.sh --uninstall` removes the files `install.sh`
installed, switches spatial sound off and restarts WirePlumber itself.
Neither touches your settings in `~/.config/gearbench/` (see [Settings
files](https://github.com/gearbench/gearbench/wiki/Settings-files)).

Removing the rules, either way, does not take away the access they gave: you
keep it to the devices plugged in until they are replugged, and to
`/dev/uinput` until the machine restarts. The G502 X PLUS's event nodes go
back to `root:input` at once. Each mouse's pointer goes back to the desktop's
own speed for its model once the mouse is next plugged in. The `gearbench`
group stays, with you in it; `sudo groupdel gearbench` removes it.
