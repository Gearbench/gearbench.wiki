Gearbench is made for Ubuntu 26.04 with GNOME 50 on Wayland. It has also
been tested on Fedora 44 and Arch Linux with GNOME and on CachyOS with KDE
Plasma, each on Wayland and installed both ways below. Those tests used a
G305 mouse and a G432 headset, but no keyboard. Under KDE Plasma, game
profiles follow only X11 windows, and while the screen is locked only a G, M
or MR key brings the keyboard's lights back. Other distributions and
desktops are not tested. Gearbench needs Python 3.14 and a kernel with
uinput, through which bindings and macros type.
[Systems and desktops](https://github.com/gearbench/gearbench/wiki/Install-in-detail#systems-and-desktops) has the versions
tested and what changes on another desktop.

Install it one of two ways, a package or a git checkout, never both. Run no
other program that drives these devices alongside Gearbench: when two
programs have one device open, each reads the other's replies. When
Gearbench's service, the daemon, recognizes another program that drives
these devices, `gearbench-ctl status` and a banner in the window say so.

Gearbench runs as you, not as root, so both ways install udev rules that let
any program you run open each supported device and `/dev/uinput`. They also
add each supported mouse to the system's hardware database, so its pointer
moves at the DPI you set. The rules, that entry and the `gearbench` group
are all that needs root.

On the models below, a connection the rules open also carries what you type,
or the modifier keys you press, so a program you run can read them, what a
later account types included. Gearbench reads only FN, and the F keys it
types itself on the G915 TKL, G913 TKL and PRO X TKL LIGHTSPEED, and drops
the rest unread.

- What you type, on the G815, G813 and G213 Prodigy keyboards; through
  their receivers, on the G515 LIGHTSPEED TKL, PRO X TKL LIGHTSPEED, PRO X 60
  LIGHTSPEED, G915 X LIGHTSPEED and G915 X LIGHTSPEED TKL, and on Linux 7.3
  or later the G915 TKL and G913 TKL; on the G502 HERO, G502 X, G203 LIGHTSYNC and G102
  LIGHTSYNC mice; and on each mouse through its receiver.
- The modifier keys you press, on the G515 TKL, the G515 LIGHTSPEED TKL and
  the PRO X 60 LIGHTSPEED on their cables and the G915 X, G316 X and G512 X
  models: each press and release
  of Ctrl, Shift, Alt and Super, and of FN while its
  [custom assignments](https://github.com/gearbench/gearbench/wiki/Battery-and-DPI-notices#custom-assignments) are on, once a
  program asks the keyboard for them. Gearbench asks each time it sets the
  keyboard up. The keyboard keeps sending them until it loses power:
  switched off, or unplugged where it has no battery. A program can also
  set the keyboard's keys to come over that connection in place of typing,
  and read them there.

Through `/dev/uinput`, a program you run can also type, even into a later
account's session. On a computer several people use, limit the rules to one
group's accounts, as [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules) says; it
also names each such connection.

To install a package:

1. Download the one for your system from the
   [Releases page](https://github.com/gearbench/gearbench/releases):
   `gearbench_X.Y.Z_all.deb` for Ubuntu, `gearbench-X.Y.Z-1.fc44.noarch.rpm`
   for Fedora, or `gearbench-X.Y.Z-1-any.pkg.tar.zst` for Arch and CachyOS.
2. In a terminal, in the folder you saved it to, run the lines for your
   system. apt and dnf pull in what it needs. On Ubuntu:

   ```
   sudo apt install ./gearbench_*_all.deb
   ```

   On Fedora:

   ```
   sudo dnf install ./gearbench-*.noarch.rpm
   ```

   On Arch and CachyOS, the first line installs what the window and the
   headsets' sound need:

   ```
   sudo pacman -S --needed gtk4 libadwaita pipewire-audio
   sudo pacman -U ./gearbench-*-any.pkg.tar.zst
   ```

To install from a git checkout, clone it into a folder only you can write,
such as your home folder: the daemon runs the checkout's code as you. The
window needs GTK 4 and libadwaita for Python from the distribution, never
from pip: on Ubuntu `python3-gi`, `gir1.2-gtk-4.0` and `gir1.2-adw-1`
([GTK and python3-gi](https://github.com/gearbench/gearbench/wiki/Install-in-detail#gtk-and-python3-gi) names Fedora's and
Arch's). Without them, `install.sh` installs the daemon and the command line
without the window, and names the packages to install before you run it
again.
Run `install.sh` as yourself, not with `sudo`. It asks for your password to
install the udev rules, the mice's hardware database entry and the
`gearbench` group:

```
git clone https://github.com/gearbench/gearbench.git
cd gearbench
./install.sh
```

Either way, the daemon starts as soon as the install ends, in your desktop
session, and at each graphical login after that. Then, under GNOME, log out
of every session and back in once: GNOME loads the Gearbench focus extension
only at a login. The extension lets game profiles follow every window. After
a package install, the Turn on button in the window's banner then enables it.

Next, follow [First-time setup](https://github.com/gearbench/gearbench/wiki/First-time-setup). In it,
`gearbench-ctl status` shows what the daemon found and says `none` under
`problems` when nothing is wrong. The window opens as Gearbench from your
applications and, with a keyboard, a key lights at a click.
[Install in detail](https://github.com/gearbench/gearbench/wiki/Install-in-detail) has what each way installs
and where, how to build the packages and what the window needs.
[Upgrading and removing](https://github.com/gearbench/gearbench/wiki/Upgrading-and-removing) covers a new
version and taking Gearbench off. If something does not work,
[Troubleshooting](https://github.com/gearbench/gearbench/wiki/Troubleshooting) says what to gather and where
to report it.
