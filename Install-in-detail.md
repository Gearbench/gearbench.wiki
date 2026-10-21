Gearbench is made for Ubuntu 26.04 with GNOME 50 on Wayland. It needs Python
3.14 and a kernel with uinput.

Install it one way, the Debian package or `install.sh` from a git checkout,
never both. The checkout's service file and launcher would shadow the
package's, so `install.sh` refuses while the package is installed. A udev
rule that a checkout install left in `/usr/local/lib/udev/rules.d/` takes
the place of the package's rule of the same name. The package warns about
each one and never deletes them. After `apt remove` they keep granting
access, and `./install.sh --uninstall` in that checkout removes them.

Run no other program that drives these devices alongside Gearbench: two
programs with one device open each read the other's replies. When the daemon
finds one it knows running, `gearbench-ctl status` and a banner in the window
say so and what to do (see [Banners and messages](https://github.com/gearbench/gearbench/wiki/The-window#banners-and-messages)).

## The Debian package

Each release on the repository's
[Releases page](https://github.com/gearbench/gearbench/releases) has the
Debian package, `gearbench_X.Y.Z_all.deb`. Install it with apt, which pulls
in what it needs:

```
sudo apt install ./gearbench_*_all.deb
```

The package puts `gearbench-ctl` in `/usr/bin`, creates the `gearbench`
group and installs the udev rules (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)), applying them to
devices already plugged in. The user service starts at once in each desktop
session already open, and with each graphical login after that.

The package also carries the window's desktop entry and icons, the man page,
the README, this guide and the headsets' audio profiles. The audio profiles
list the A50's Game and Chat as two outputs and give the G432 one output
with its own volume. They are an ALSA profile set in
`/usr/share/alsa-card-profile/mixer/profile-sets/` and WirePlumber rules in
`/usr/share/wireplumber/wireplumber.conf.d/`. WirePlumber reads them when
your user manager next starts: at your next login once every session of
yours has ended or, with lingering on, when the machine next restarts.
`systemctl --user restart wireplumber` makes it read them at once, and stops
all sound for a moment (see [Game and Chat](https://github.com/gearbench/gearbench/wiki/The-headset#game-and-chat)).

The spatial sound service, `gearbench-spatial.service`, with its data in
`/usr/share/gearbench/spatial` (see [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)), and Gearbench's GNOME
Shell extension (step 7 of "First-time setup") stay off until you turn them
on.

To build the package yourself from a checkout, install `build-essential` and
the build dependencies `debian/control` lists, then run
`dpkg-buildpackage -us -uc -b`. It leaves the `.deb` in the folder above the
checkout. Install it from the checkout with
`sudo apt install ../gearbench_*_all.deb`.

## From a git checkout

`./install.sh` installs from the checkout. `./install.sh --uninstall` removes
all but your settings and the `gearbench` group, and the keyboard goes back
to its onboard profile.

```
./install.sh
```

Run it as yourself from a terminal in your desktop session, not with `sudo`;
it refuses to run as root. It creates the `gearbench` group, adds you to it
and installs the udev rules through sudo, asking for your password there.
The rest goes in as you:

- a user service that runs the checkout
- a `gearbench-ctl` launcher in `~/.local/bin`
- the icons
- the desktop entry, when GTK 4 and libadwaita import
- the headsets' audio profiles, under `~/.config/alsa-card-profile/` and
  `~/.config/wireplumber/`
- the spatial sound service, written and left off
- the GNOME Shell extension, turned on for your next login

`install.sh` starts the service. It restarts WirePlumber only when one of
the audio files is new or changed, which stops all sound for a moment. If
WirePlumber does not restart, the audio files apply when it next starts. Run
it again after moving the checkout.

Keep the checkout in a folder only you can write, such as your home folder:
the daemon runs the checkout's code as you. `install.sh` refuses a checkout
under `/tmp`, or anywhere else another account owns or can write, a write
through your own group aside.

## GTK and python3-gi

The window needs GTK 4 and libadwaita for Python (`python3-gi`,
`gir1.2-gtk-4.0`, `gir1.2-adw-1`) from the distribution, never from pip. The
daemon uses `python3-gi` too, for:

- exiting at the login screen, where the package's service also starts
- the screen lock, suspend and notices
- the tray icon
- a synced mouse's idle dimming
- the GNOME Shell extension's focus reports
- holding bindings and macros back while another account or a text console
  has the seat

Without it, the daemon runs at the login screen as well, and the others are
off. Game profiles then follow only X11 windows, a Proton game's among them
unless it runs Wine's Wayland driver. The journal says python3-gi is missing
when the service starts.
