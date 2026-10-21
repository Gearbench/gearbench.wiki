A new `.deb` installs over the old one with `sudo apt install`, which
restarts a running service on the new code. From a checkout, `git pull` and
run `./install.sh` again, which restarts the service on the new code, or
starts it if it was stopped.

From 1.1.0 the app id is `io.github.gearbench.Gearbench` and the focus
extension `gearbench-focus@gearbench.github.io`, named after the gearbench
organization on GitHub, which holds the repository. After the upgrade from
1.0, set Gearbench's switch in Settings > Notifications again if you had
changed it, and log out and back in once, which starts the focus extension
under its new name. `./install.sh` removes the files left under the old
names, moves the dock's pin to the new app id, and turns the extension on
under its new name, whether it was on or off before. With the package the
old files go with the old package: pin Gearbench to the dock again, and
after that login turn the extension on with the window's Turn on. Until the
extension runs, game profiles follow only X11 windows.

If you had spatial sound on before 1.1.0, switch it off and on once after
the package's update, so it starts at each login again. `./install.sh`
removes the login service for spatial sound that an install from before
1.1.0 wrote, and keeps spatial sound on where it was on.

To remove the package, run `sudo apt purge gearbench` (or `remove`, which
keeps the service's enablement), then `systemctl --user restart wireplumber`.
The removal first stops the service and spatial sound of every account with
a running user manager, one kept by lingering included, which hands the
keyboard back. If you switched spatial sound on, run `systemctl --user
disable gearbench-spatial.service` before it, so no link to the unit stays
in your settings. From a checkout, `./install.sh --uninstall` does the same.
Neither touches your settings in `~/.config/gearbench/` (see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files)).

Removing the rules, by either route, does not take away the access they
gave: you keep it to the devices plugged in until they are replugged, and to
`/dev/uinput` until the machine restarts. The G502 X PLUS's event nodes go
back to `root:input` at once. The `gearbench` group stays, with you in it;
`sudo groupdel gearbench` removes it.
