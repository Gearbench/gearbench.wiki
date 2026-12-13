Gearbench is made for Ubuntu 26.04 with GNOME 50 on Wayland, and has also
run on Fedora 44, Arch Linux and CachyOS (see [Systems and
desktops](#systems-and-desktops)). It needs Python 3.14 and a kernel with
uinput. Both ways of installing put in udev rules that let any program you
run open each supported device and `/dev/uinput`. On some models a node they
open also carries what you type. [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules) names
those models and says how to limit `/dev/uinput` and those nodes to one
group's accounts on a machine several people use.

Install it one way, a package or `install.sh` from a git checkout,
never both. The checkout's service file and launcher would shadow the
package's, so `install.sh` refuses while a package is installed. The udev
rules that a checkout install left in `/usr/local/lib/udev/rules.d/` take
the place of the package's rules of the same names. The package names them in
a warning and never deletes them, and after the package's removal they keep
granting access. In that checkout, run `git pull`, then
`./install.sh --uninstall`, which removes them and leaves the package's
service and the Gearbench focus extension on. An `install.sh` from 1.2.1 or
earlier does not see an `.rpm` or an Arch package: it would stop the service
until your next login, and one from 1.1.0 on would turn the extension off.

Run no other program that drives these devices alongside Gearbench: two
programs with one device open each read the other's replies. When the daemon
recognizes one running, `gearbench-ctl status` and a banner in the window
say so and what to do (see [Banners and messages](https://github.com/gearbench/gearbench/wiki/The-window#banners-and-messages)).

## Systems and desktops

On Ubuntu 26.04 with GNOME 50 on Wayland, Gearbench has been tested with
each model that [The models and their ids](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids) lists
as tested. Its test suite, kept outside the public repository, passes there
and on Fedora 44. On Arch Linux the suite is not run: there, the install from
a git checkout and the package's install are checked in a clean container at
each change.

On 2026-10-28, and again on 2026-11-11, it was tested on
three more systems, each a virtual machine with a G305 mouse on its receiver
and a G432 headset passed through to it.
No keyboard was. On each, the package installed from its file and the
install from a git checkout both started the daemon, which found the two
devices. The window showed them, a press of the G305's DPI button stepped
its DPI, Gearbench Game played on the G432 under Outputs, and Spatial sound
linked to the G432.

For release 1.3.2, on 2026-11-15, the same checks ran with nobody at the
devices. On each of the three the package installed from its file and the
install from a git checkout both started the daemon, which found the G432,
and on Fedora the G305, asleep on the other two. The window showed what the
daemon found, and Gearbench Game played to the G432 under Outputs. No button was pressed
and nobody listened.

Release 1.3.3, which changes one keyboard's bindings, was not run on
them.

| System | Desktop | Kernel | PipeWire | WirePlumber | Python |
| --- | --- | --- | --- | --- | --- |
| Fedora 44 Workstation | GNOME 50.0 on Wayland | 6.19.10 | 1.6.2 | 0.5.13 | 3.14.3 |
| Arch Linux | GNOME 51.1 on Wayland | 7.2.11 | 1.6.10 | 0.5.18 | 3.14.8 |
| CachyOS | KDE Plasma 6.8.1 on Wayland | 7.3.0 | 1.6.10 | 0.5.18 | 3.14.8 |

Under GNOME on Fedora and Arch, the Gearbench focus extension ran once
turned on, and a game profile loaded when its program took focus. Neither
had a tray (see [The tray icon](https://github.com/gearbench/gearbench/wiki/The-tray-icon)). Under KDE Plasma the tray
icon showed in the panel. Game profiles there follow only X11 windows: a
native Wayland window counts as no program. And KDE Plasma has no GNOME idle
monitor, so while the screen is locked only a G, M or MR key brings the
keyboard's lights back.

On a GNOME other than 50 and 51, the Gearbench focus extension, marked for
those two alone, does not run, so game profiles follow only X11 windows. On
another desktop:

- game profiles follow only X11 windows, or with no X server the running
  programs
- the lights go off at a lock only where the desktop sets logind's lock
  hint, and before the unlock only a G, M or MR key brings them back
- a mouse or a headset's lights that follow the keyboard stay lit while the
  keyboard dims
- the tray icon shows only where the desktop has a tray

See [Following the game in front](https://github.com/gearbench/gearbench/wiki/Game-profiles#following-the-game-in-front), [Idle, lock
and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend) and [The tray icon](https://github.com/gearbench/gearbench/wiki/The-tray-icon).

## The Debian package

Each release on the repository's
[Releases page](https://github.com/gearbench/gearbench/releases) has the
Debian package, `gearbench_X.Y.Z_all.deb`. Install it with apt, which pulls
in what it needs, the window's packages and PipeWire's tools (`pipewire-bin`)
among them:

```
sudo apt install ./gearbench_*_all.deb
```

The package puts `gearbench-ctl` in `/usr/bin`, creates the `gearbench`
group and installs the udev rules (see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)), applying them to
devices already plugged in. The user service starts at once in each desktop
session already open, and with each graphical login after that.

Each supported mouse gets an entry in the system's hardware database, in
`/usr/lib/udev/hwdb.d/`, so its pointer moves at the DPI Gearbench sets.
Without it the desktop slows some models down, the G502 HERO among them. A
mouse already plugged in when you install moves at the new speed once you
plug it in again or log in again.

The package also carries the window's desktop entry and icons, the man page,
the README, this guide, SECURITY.md and the headsets' audio files. The audio files
list the A50's and the A50 X's Game and Chat as two outputs, give the G432
one output with its own volume, and give the ten others of its family their
analog output alone (see [Other Logitech G headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets)). They are two ALSA profile sets in
`/usr/share/alsa-card-profile/mixer/profile-sets/` and WirePlumber rules in
`/usr/share/wireplumber/wireplumber.conf.d/`. WirePlumber reads them when
your user manager next starts: at your next login once every session of
yours has ended or, with lingering on, when the machine next restarts.
`systemctl --user restart wireplumber` makes it read them at once, and stops
all sound for a moment (see [Game and Chat](https://github.com/gearbench/gearbench/wiki/The-headset#game-and-chat)).

The spatial sound service, `gearbench-spatial.service`, with its data in
`/usr/share/gearbench/spatial` (see [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)), the Outputs service,
`gearbench-outputs.service`, and the Gearbench
focus extension (see [First-time setup](https://github.com/gearbench/gearbench/wiki/First-time-setup), step 7) stay off until you turn them
on. Where an earlier removal left spatial sound or Outputs on, the install
starts it again in each desktop session already open.

To build the package yourself from a checkout, install `build-essential` and
the build dependencies `debian/control` lists, then run
`dpkg-buildpackage -us -uc -b`. It leaves the `.deb` in the folder above the
checkout. Install it from the checkout with
`sudo apt install ../gearbench_*_all.deb`.

## The Fedora and Arch packages

Each release also has an `.rpm` for Fedora,
`gearbench-X.Y.Z-1.fc44.noarch.rpm`, and a package for Arch and CachyOS,
`gearbench-X.Y.Z-1-any.pkg.tar.zst`. Each holds the Debian package's files
and does what it does at an install and an upgrade. A removal does the same,
but disables the service for every account, where `apt remove` keeps it enabled
until a purge.

dnf installs the window's packages and PipeWire's tools (`pipewire-utils`)
with the `.rpm`. pacman installs `python-gobject` with the Arch package,
since the service needs it (see [GTK and python3-gi](#gtk-and-python3-gi)),
and leaves the rest to you: on Arch and CachyOS, first install `gtk4` and
`libadwaita` for the window and `pipewire-audio` for the headsets' sound,
spatial sound and Outputs.

```
sudo pacman -S --needed gtk4 libadwaita pipewire-audio
```

Then install the one for your system from the folder you saved it to:

```
sudo dnf install ./gearbench-*.noarch.rpm
sudo pacman -U ./gearbench-*-any.pkg.tar.zst
```

The Arch package runs only on the Python it was built for. Once Arch moves
to a newer Python, `sudo pacman -Syu` stops with a "breaks dependency"
error that names gearbench: remove the package with
`sudo pacman -R gearbench`, upgrade, then install the release built for the
new Python, or build the package again from a checkout as below.

The license is in `/usr/share/licenses/gearbench/`, where the installed README
links it.

To build either from a checkout, make an archive of it named for the version
in `gearbench/__init__.py`, X.Y.Z below. On Fedora, in the checkout:

```
sudo dnf install rpm-build
sudo dnf builddep packaging/fedora/gearbench.spec
mkdir -p ~/rpmbuild/SOURCES
git archive --prefix=gearbench-X.Y.Z/ -o ~/rpmbuild/SOURCES/gearbench-X.Y.Z.tar.gz HEAD
rpmbuild -bb packaging/fedora/gearbench.spec
```

The `.rpm` lands in `~/rpmbuild/RPMS/noarch/`. On Arch, install
`base-devel`, then:

```
git archive --prefix=gearbench-X.Y.Z/ -o packaging/arch/gearbench-X.Y.Z.tar.gz HEAD
cd packaging/arch
makepkg -si
```

`makepkg -si` installs what the build needs, builds the package beside the
`PKGBUILD` and installs it.

## From a git checkout

`./install.sh` installs from the checkout. `./install.sh --uninstall` removes
all but your settings and the `gearbench` group. Then the keyboards and
mice go back to their onboard profiles, unless the gearbench package is
installed too: its daemon drives them.

```
./install.sh
```

Run it as yourself from a terminal in your desktop session, not with `sudo`;
it refuses to run as root. It creates the `gearbench` group, adds you to it
and installs the udev rules and the mice's hardware database entry, in
`/etc/udev/hwdb.d/`, through sudo, asking for your password there. A mouse
already plugged in moves at the DPI Gearbench sets once you plug it in
again or log out and back in, and the install says so when that entry is
new or changed. The rest goes in as you:

- a user service that runs the checkout
- a `gearbench-ctl` launcher in `~/.local/bin`
- the icons
- the desktop entry, when GTK 4 and libadwaita import
- the headsets' audio files, under `~/.config/alsa-card-profile/` and
  `~/.config/wireplumber/`
- the spatial sound service, off until you switch it on
- the Outputs service, off until you switch it on
- the Gearbench focus extension, turned on for your next login

The service and the launcher run `/usr/bin/python3`, or
`/usr/bin/python3.14` where `python3` is missing, does not run or is older
than 3.14. With neither,
`install.sh` stops before it changes anything and says what it found.

`install.sh` starts the service. It restarts a running WirePlumber only when
one of the audio files is new or changed, which stops all sound for a moment.
If WirePlumber is stopped or does not restart, the audio files apply when it
next starts. Run it again after moving the checkout.

Keep the checkout in a folder only you can write, such as your home folder:
the daemon runs the checkout's code as you. `install.sh` refuses a checkout
under `/tmp`, or anywhere else another account owns or can write. A write
through your account's primary group passes where that group is named after
your account, no other account is in it or has it as its primary group, and no
other group has its id; one through a shared group, such as
`users`, does not. It also refuses one that holds a link to
nothing or out of the checkout, such as a Python virtual environment's link
to its interpreter. These refusals, and the ones `./install.sh --uninstall`
makes before it removes anything, name the path and what to change.
The checks need GNU find (findutils): where the `find` first on `PATH` is
another, such as BusyBox's, both stop and say so.

## GTK and python3-gi

The window needs GTK 4 and libadwaita for Python (`python3-gi`,
`gir1.2-gtk-4.0`, `gir1.2-adw-1`) from the distribution, never from pip.
Fedora's packages are `python3-gobject`, `gtk4`, `libadwaita` and
`gobject-introspection`, and Arch's
`python-gobject`, `gtk4` and `libadwaita`; `install.sh` and
`gearbench-ctl gui` name them when they are missing. The daemon uses
`python3-gi` too, for:

- exiting at the login screen, where the package's service also starts
- the screen lock, GNOME's screen blank, suspend and notices
- the tray icon
- the idle dimming of a mouse or a headset's lights that follow the keyboard
- the Gearbench focus extension's reports
- holding bindings and macros back while another account or a text console
  has the seat

Without it, the daemon runs at the login screen as well, and the others are
off. Game profiles then follow only X11 windows, a Proton game's among them
unless it runs Wine's Wayland driver. The journal says python3-gi is missing
when the service starts.
