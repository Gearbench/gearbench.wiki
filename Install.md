Gearbench is made for Ubuntu 26.04 with GNOME 50 on Wayland. It needs Python
3.14 and a kernel with uinput. Other distributions and desktops are not
tested. [Install in detail](https://github.com/gearbench/gearbench/wiki/Install-in-detail) says what changes on
another desktop. Install it one of two ways, the package or a git checkout,
never both. Run no other program that drives these devices alongside
Gearbench: two programs with one device open each read the other's replies.
The daemon starts as soon as the install ends.

Both ways install udev rules that let any program you run open each
supported device and `/dev/uinput`, through which bindings and macros type.
They also add each supported mouse to the system's hardware database, so its
pointer moves at the DPI you set. The rules, that entry and the `gearbench`
group are all that needs root.

On the models below, a connection the rules open also carries what you type,
or the modifier keys you press, so a program you run can read them, another
account's included. Gearbench reads only FN and drops the rest unread.
Through `/dev/uinput`, a program you run can also type, even into a later
account's session. [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules) names
each such connection. For a computer several people use, it says how to
limit the rules to one group's accounts.

- A connection the rules open can also carry what you type on the G815 and
  G813, G515 LIGHTSPEED TKL, G915 TKL and G913 TKL, PRO X TKL LIGHTSPEED,
  G915 X LIGHTSPEED, G915 X LIGHTSPEED TKL and G213 Prodigy keyboards, the G502 HERO, G502 X, G203
  LIGHTSYNC and G102 LIGHTSYNC mice, and each mouse through its receiver.
- The control connection of the G515 TKL, the G515 LIGHTSPEED TKL on its
  cable and the G915 X, G316 X and G512 X models carries each press and
  release of Ctrl, Shift, Alt, Super and FN once a program asks the keyboard
  for them. Gearbench asks each time it sets the keyboard up. The keyboard keeps sending them until it loses power:
  switched off, or unplugged where it has no battery.

To install the package, download `gearbench_X.Y.Z_all.deb` from the
[Releases page](https://github.com/gearbench/gearbench/releases). Then run this
in a terminal in the folder you saved it to; apt pulls in what it needs:

```
sudo apt install ./gearbench_*_all.deb
```

To install from a git checkout, clone it into a folder only you can write,
such as your home folder: the daemon runs the checkout's code as you. The
window needs `python3-gi`, `gir1.2-gtk-4.0` and `gir1.2-adw-1` from the
distribution, never from pip (see
[GTK and python3-gi](https://github.com/gearbench/gearbench/wiki/Install-in-detail#gtk-and-python3-gi)).
Run `install.sh` as yourself, not with `sudo`. It asks for your password to
install the udev rules, the mice's hardware database entry and the
`gearbench` group:

```
git clone https://github.com/gearbench/gearbench.git
cd gearbench
./install.sh
```

Either way, Gearbench's service, the daemon, starts at once in your desktop
session and at each graphical login after that. Then log out and back in
once: GNOME loads the Gearbench focus extension, which lets game profiles
follow every window, only at a login. After a package install, Turn on in
the window's banner then enables it. When the daemon recognizes
another program that drives these devices, `gearbench-ctl status` and a
banner in the window say so.

Next, follow [First-time setup](https://github.com/gearbench/gearbench/wiki/First-time-setup):
`gearbench-ctl status` shows what the daemon found, the window opens from the
app grid and a key lights at a click.
[Install in detail](https://github.com/gearbench/gearbench/wiki/Install-in-detail) has what each way installs
and where, how to build the package and what the window needs.
[Upgrading and removing](https://github.com/gearbench/gearbench/wiki/Upgrading-and-removing) covers a new
version and taking Gearbench off. If something does not work,
[Troubleshooting](https://github.com/gearbench/gearbench/wiki/Troubleshooting) says what to gather and where
to report it.
