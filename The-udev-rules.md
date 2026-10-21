Only the udev rules and the `gearbench` group need root. The daemon always
runs as you: manage its service with `systemctl --user`, never with `sudo`.
Both routes put the same rules in place, the package in
`/usr/lib/udev/rules.d/` and `install.sh` in `/usr/local/lib/udev/rules.d/`.

Some of the nodes the rules grant also carry what you type. With the rule
installed, any program you run can read your typing there; Gearbench drops
those reports unread. They are the G515 LIGHTSPEED TKL's node through its
receiver and the G815's control interface on its cable. On Linux 7.3 or
later, going by the kernel's source, the G915 TKL's node of its own behind
its receiver is one too. The control interface of the G502 HERO and of the
G502 X carries the keystrokes the mouse sends for a button its onboard
profile binds to a key. A program you run can read those the same way.
`70-gearbench-uinput.rules` lets any program you run create a virtual
keyboard.

These grants cross accounts. A program that opened `/dev/uinput` keeps its
keyboard after a user switch, or after a logout that leaves its processes
running. It can type into a later account's session. A program that opened a
node that carries keystrokes keeps reading it the same way, so it reads what
a later account types on that device. On a keyboard, that includes a
password typed at the login screen. On a machine several people use, the
group grant from the uinput rule's comment, put into a copy of each of these
rules in `/etc/udev/rules.d/`, limits these grants to the group's accounts.

Each rule and what it grants:

- `70-g915.rules`, `70-g502x.rules` and `70-g305.rules` let you open the
  control interface of the keyboard and of the cabled G502 X PLUS, and the
  node of each mouse behind its receiver. That node carries the mouse's
  motion and buttons too. The G502 X PLUS's event node, where the daemon
  reads G4 to G9 with host mode off, is readable by the `gearbench` group
  and writable by root alone. A program that could write it could move the
  pointer and click, and, through the receiver, type. No other node of the
  devices is granted. With host mode on, the default, G4 to G9 come in the
  mouse's button reports. The group is still needed for G4 to G9 whenever
  host mode does not take, and for the warning about a keyboard paired to
  the mouse's receiver (see [The mouse](https://github.com/gearbench/gearbench/wiki/The-mouse)).

  Both routes create the group. `install.sh` adds you to it; with the
  package, run `sudo usermod -aG gearbench $USER`. The daemon gets the group
  at your next login once every session of yours has ended. With lingering
  on for your account (`loginctl show-user $USER -p Linger` says
  `Linger=yes`), it gets the group when the machine next restarts. Until
  then, with host mode off or not taken, `gearbench-ctl status` says what is
  missing.
- `70-g515.rules` lets you open the G515 TKL's control interface on its
  cable, interface 02 on the wired G515 TKL, read on the hardware. On the
  G515 LIGHTSPEED TKL's cable, which interface is the control one has not
  been checked. The rule's comment says how to check it and, if it is not
  02, how to take back the rule's grant of interface 02 with a copy in
  `/etc/udev/rules.d/`.
  Through its receiver, the rule grants the G515 LIGHTSPEED TKL's own node,
  which also carries what you type on the keyboard. With the rule installed,
  any program you run can read your typing on it; Gearbench drops those
  reports unread.
- `70-g915-tkl.rules` lets you open the G915 TKL's control interface on its
  cable and through its receiver. Which interfaces those are has not been
  checked on the hardware. The rule's comment says how to check them and, if
  one is not 02, how to take back the rule's grant of interface 02 there
  with a copy in `/etc/udev/rules.d/`. On a kernel that gives the keyboard a
  node of its own behind its receiver, Linux 7.3 or later going by the
  kernel's source, the rule grants that node. That node also carries what
  you type on the keyboard, so a program you run can read it.
- `70-g815.rules` lets you open the G815's control interface on its cable.
  That interface also carries what you type on the G815. With the rule
  installed, any program you run can read your typing on it; Gearbench drops
  those reports unread. Which of its interfaces is the control one has not
  been checked on the hardware.
- `70-g502hero.rules` lets you open the G502 HERO's control interface on its
  cable. That interface also carries the keystrokes the mouse sends for a
  button its onboard profile binds to a key, so a program you run can read
  those.
- `70-g502x-lightspeed.rules` lets you open the G502 X LIGHTSPEED's own node
  through its receiver, and its control interface on its cable, as the
  G502 X PLUS's rule does for that mouse. Which of its cable's interfaces is
  the control one has not been checked on the hardware.
- `70-pro-x-superlight.rules` does the same for the PRO X SUPERLIGHT, on the
  interface its firmware gives the control protocol.
- `70-g502x-wired.rules` lets you open the G502 X's control interface. As
  the G502 HERO's does, it carries the keystrokes of a button bound to a
  key, so a program you run can read those.
- `70-g502x-falcon.rules` does for the G502 X PLUS MILLENNIUM FALCON what
  `70-g502x-lightspeed.rules` does for its mouse. Which of its cable's
  interfaces is the control one has not been checked on the hardware.
- `70-g502-lightspeed.rules` lets you open the G502 LIGHTSPEED's own node
  through its receiver, and its control interface on its cable. Which of its
  cable's interfaces is the control one has not been checked on the hardware.
  Its receiver pairs one device, so no keyboard can share its node.
- `70-pro-wireless.rules` does the same for the PRO WIRELESS, on the
  interface its firmware gives the control protocol.
- `70-g903-hero.rules` does the same for the G903 LIGHTSPEED HERO, on the
  interface its firmware gives the control protocol.
- `70-astro-a50.rules` lets you open the A50 base station's one control
  interface, which carries its settings and no keystrokes. Its audio needs
  no rule.
- `70-g432.rules` lets you open the G432 adapter's one control interface,
  which carries its sidetone, its volume wheel and its mute, and no
  keystrokes. Its audio needs no rule.
- `70-gearbench-uinput.rules` lets you open `/dev/uinput`, where the daemon
  makes the virtual keyboard and mouse that bindings and macros type
  through. It is the line the steam-devices package ships. The rule's
  comment has the trade-off and, for a machine several people use, a group
  grant to use instead. The rule is in `/usr/lib/udev/rules.d/` with the
  package or `/usr/local/lib/udev/rules.d/` from a checkout. Without the
  rule, a bound key types nothing, and a G915 TKL keeps its own profile, so
  Gearbench drives none of its lighting or keys. The other devices' lighting
  works. `gearbench-ctl status` lists `no virtual keyboard` and the window
  shows a banner. The daemon tries again every 30 seconds, so a rule added
  later needs no restart of the service.

Removing the rules does not take away the access they gave (see [Upgrading
and removing](https://github.com/gearbench/gearbench/wiki/Upgrading-and-removing)).
