Gearbench is made for Ubuntu 26.04 with GNOME 50 on Wayland. Install it one of
two ways, the package or a git checkout, never both.

Both install udev rules that let any program you run open each supported device
and `/dev/uinput`, through which bindings and macros type. With the `gearbench`
group, the rules are all that needs root. On the G815, G515 LIGHTSPEED TKL,
G915 TKL, G502 HERO and G502 X, a connection the rules open can also carry what
you type. So a program you run can read that typing, another account's
included; Gearbench drops it unread. [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules)
names each such connection and says how to limit the rules to one group's
accounts on a computer several people use.

To install the package, download `gearbench_X.Y.Z_all.deb` from the
[Releases page](https://github.com/gearbench/gearbench/releases). Then run this
in a terminal in the folder you saved it to; apt pulls in what it needs:

```
sudo apt install ./gearbench_*_all.deb
```

To install from a git checkout, clone it into a folder only you can write, such
as your home folder. Run `install.sh` as yourself, not with `sudo`; it asks for
your password to install the udev rules and the `gearbench` group:

```
git clone https://github.com/gearbench/gearbench.git
cd gearbench
./install.sh
```

Either way, the service starts at once in your desktop session, and at each
graphical login after it. Run no other program that drives these devices
alongside Gearbench. When the daemon finds one it knows, `gearbench-ctl status`
and a banner in the window say so.

Next, follow [First-time setup](https://github.com/gearbench/gearbench/wiki/First-time-setup).
[Install in detail](https://github.com/gearbench/gearbench/wiki/Install-in-detail) has what each way installs
and where, building the package and what the window needs.
[Upgrading and removing](https://github.com/gearbench/gearbench/wiki/Upgrading-and-removing) covers a new
version and taking Gearbench off.
