Only the udev rules, the mice's hardware database entry and the `gearbench`
group need root. The daemon always runs as you: manage its service with
`systemctl --user`, never with `sudo`. Both ways of installing put the same
rules in place, the package in `/usr/lib/udev/rules.d/` and `install.sh` in
`/usr/local/lib/udev/rules.d/`.

Some of the nodes the rules grant (the files under `/dev` that programs open
to talk to a device) also carry what you type. With their rules installed,
any program you run can read your typing on them; Gearbench drops those
reports unread. They are the node through its receiver of the G515
LIGHTSPEED TKL, the PRO X TKL LIGHTSPEED, the PRO X 60 LIGHTSPEED, the G915 X
LIGHTSPEED and the G915 X LIGHTSPEED TKL, and the control interface on its
cable of the G815, the
G813 and the G213 Prodigy, whose interface is taken to be one as the G815's
is. On Linux 7.3 or later, going by the kernel's source, the G915 TKL's and
the G913 TKL's own node behind its receiver is one too. Pair
nothing else to the receiver of one of these keyboards. Going by the
kernel's source, a keyboard or mouse paired there after it could have the
keystrokes it sends arrive on the node of the one paired first.

The control interface of the G502 HERO, the G502 X, the G203 LIGHTSYNC and
the G102 LIGHTSYNC carries the keystrokes the mouse sends for a button its onboard profile binds
to a key, and so, going by the kernel's source, does the node of each mouse
behind its receiver. A program you run can read those the same way.

The control interface of the G515 TKL, of the G515 LIGHTSPEED TKL and the
PRO X 60 LIGHTSPEED on their cables and of the G915 X, G316 X and G512 X
models carries each press and
release of Ctrl, Shift, Alt and Super, and of FN while its custom
assignments are on, once a program asks the keyboard for them. Gearbench
asks each time it sets one of these keyboards up, to light its FN keys, and
reads only FN. Even after Gearbench stops, the keyboard is taken to keep
sending them until it loses power: switched off, or unplugged where it has
no battery. A wired G515 TKL did, and a G915 X LIGHTSPEED kept sending them
with its cable unplugged and plugged back in; the others are taken to. Any
program you run can ask for them itself. It can also set one of these
keyboards' keys to come there in place of typing, read them and type them
back, so the control interface can carry what you type. F1 to F4 came there
on a wired G515 TKL and G1 to G9 on a G915 X LIGHTSPEED on its cable; other
keys are taken to do the same.

While Gearbench has the G915 TKL, the G913 TKL or the PRO X TKL LIGHTSPEED
in host mode, that keyboard's control interface is taken to carry each press
of an F key, since Gearbench types those keys itself. Any program you run can
make the keyboard send them there.

`70-gearbench-uinput.rules` lets any program you run create a virtual
keyboard.

These grants cross accounts. A program that opened `/dev/uinput` keeps its
keyboard after a user switch, or after a logout that leaves its processes
running. It can type into a later account's session. A program that opened a
node that carries keystrokes keeps reading it the same way, so it reads what
a later account types on that device. On a keyboard, that includes a
password typed at the login screen.

On a machine several people use, the group grant from the uinput rule's
comment limits these grants to the group's accounts. A member's programs can
then open those nodes from any session, an SSH login included, whoever has
the seat. So put only your own account in the group. To set it up:

1. Copy `70-gearbench-uinput.rules`, and each rule below whose node carries
   what you type or press, into `/etc/udev/rules.d/`. A copy there overrides
   the installed rule by name, and a reinstall or upgrade leaves it alone.
2. In each copy, put `GROUP="<group>", MODE="0660"` in place of
   `TAG+="uaccess"`.
3. Put only your own account in that group.
4. Run `sudo udevadm control --reload`, then restart the machine. The access
   the installed rules gave lasts until each device is plugged in again, and
   to `/dev/uinput` until the machine restarts. The daemon gets a group your
   account has just joined when your user manager next starts: at your next
   login once every session of yours has ended or, with lingering on, when
   the machine next restarts. Plugged in again before that, the keyboards and
   mice the copies cover are not driven.

With the steam-devices package installed, its own rule grants
`/dev/uinput` too; the uinput rule's comment says what to do about it.

Each rule and what it grants:

- `70-g915.rules`, `70-g502x.rules` and `70-g305.rules` let you open the
  control interface of the G915, on its cable and through its receiver, and
  of the cabled G502 X PLUS. They also grant the node of the G502 X PLUS and
  of the G305 behind its receiver. That node carries the mouse's motion and
  buttons too and, going by the kernel's source, the keystrokes of a button
  its onboard profile binds to a key. The G502 X PLUS's event node, where the
  daemon reads G4 to G9 with host mode off, carries the same through the
  receiver, and its pointer's node on its cable, interface 00, is granted the
  same way. Each is readable by the `gearbench` group and writable by root
  alone. A program that could write one could move the pointer and click,
  and, through the receiver, type. A program of any account in the group
  that has it open can still take the mouse from your session until it lets
  go, or change what its buttons send until the mouse is plugged in again,
  going by the kernel's source. No other node of the devices is granted.
  With host mode on, the default, G4 to G9 come in the mouse's button
  reports.
  The group is still needed for G4 to G9 whenever host mode does not take,
  and for the warning about a keyboard paired to the mouse's receiver (see
  [The mouse](https://github.com/gearbench/gearbench/wiki/The-mouse)).

  Both ways of installing create the group. `install.sh` adds you to it;
  with the package, run `sudo usermod -aG gearbench $USER`. The daemon gets
  the group at your next login once every session of yours has ended. With
  lingering on for your account (`loginctl show-user $USER -p Linger` says
  `Linger=yes`), it gets the group when the machine next restarts. Until
  then, with host mode off or not taken, `gearbench-ctl status` says what is
  missing.
- `70-g515.rules` lets you open the G515 TKL's control interface on its
  cable: interface 02 on the wired G515 TKL, read on the hardware. On the
  G515 LIGHTSPEED TKL's cable, which interface is the control one has not
  been checked. The rule's comment says how to check it and, if it is not
  02, how to take back the rule's grant of interface 02 with a copy in
  `/etc/udev/rules.d/`. The control interface also carries the Ctrl, Shift,
  Alt, Super and FN keys you press, as said above. Through its receiver, the
  rule grants the G515 LIGHTSPEED TKL's own node, which also carries what you
  type on the keyboard, so a program you run can read it.
- `70-g915-tkl.rules` lets you open the control interface of the G915 TKL
  and of the G913 TKL, on its cable and through its receiver. Which interfaces those are has not been
  checked on the hardware. The rule's comment says how to check them and, if
  one is not 02, how to take back the rule's grant of interface 02 there
  with a copy in `/etc/udev/rules.d/`. On a kernel that gives the keyboard a
  node of its own behind its receiver, Linux 7.3 or later going by the
  kernel's source, the rule grants that node. That node also carries what
  you type on the keyboard, so a program you run can read it.
- `70-g815.rules` lets you open the G815's control interface on its cable,
  and the G813's, which has the same id. That interface also carries what
  you type on the keyboard, so a program you run can read it. Which of its interfaces is the control one has not been
  checked on the hardware.
- `70-pro-x-tkl.rules` lets you open the PRO X TKL LIGHTSPEED's control
  interface on its cable, taken to be 02 as on the G515 TKL. Which interface
  that is has not been checked on the hardware; the rule's comment says how
  to check it and, if it is not 02, how to take back the rule's grant with a
  copy in `/etc/udev/rules.d/`. Through its receiver, the rule grants the
  keyboard's own node, which also carries what you type on the keyboard, so
  a program you run can read it.
- `70-pro-x-60.rules` lets you open the PRO X 60 LIGHTSPEED's control
  interface on its cable, interface 02, as a device report of one read it.
  That interface carries FN as you press it while the keyboard's custom
  assignments are on, and is taken to carry the Ctrl, Shift, Alt and Super
  keys you press too, as said above. Through its receiver, the rule grants the
  keyboard's own node, which also carries what you type on the keyboard, so
  a program you run can read it.
- `70-g915-x.rules`, `70-g316-x.rules` and `70-g512-x.rules` let you open
  the control interface of the G515's newer relatives on their cable,
  interface 02, as on the wired G515 TKL. Which interface that is has been
  checked on the G915 X LIGHTSPEED alone. Each rule's comment says how to
  check it and, if it is not 02, how to take back the rule's grant with a
  copy in `/etc/udev/rules.d/`. On the G915 X LIGHTSPEED the control
  interface also carries the Ctrl, Shift, Alt, Super and FN keys you press,
  as said above, and on the others it is taken to. Through its
  receiver, `70-g915-x.rules` grants the G915 X LIGHTSPEED's and the G915 X
  LIGHTSPEED TKL's own node, which also carries what you type on the
  keyboard, so a program you run can read it.
- `70-g213.rules` lets you open the G213 Prodigy's control interface on its
  cable. That interface is taken to carry what you type on the G213 too, as
  the G815's does, so a program you run can read it. Which of its interfaces
  is the control one has not been checked on the hardware.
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
  through its receiver, and its control interface on its cable. Which of
  its cable's interfaces is the control one has not been checked on the
  hardware. Its c539 receiver pairs one device, so no keyboard can share
  its node; on a POWERPLAY mat's c53a the other slot is the mat's own chip,
  which the rule does not grant. Going by the kernel's source, the node
  still carries the keystrokes of a button bound to a key.
- `70-pro-wireless.rules` does the same for the PRO WIRELESS, on the
  interface its firmware gives the control protocol.
- `70-g903-hero.rules` does the same for the G903 LIGHTSPEED HERO, on the
  interface its firmware gives the control protocol.
- `70-pro-x-superlight-2.rules` lets you open the PRO X SUPERLIGHT 2's, its
  DEX's and its 2c's own node through their receiver, and their control
  interface on their cable. Which of their cable's interfaces is the control
  one has not been checked on the hardware. Their receiver can pair a second
  device: pair nothing else there.
- `70-pro-x2-superstrike.rules` does the same for the PRO X2 SUPERSTRIKE.
- `70-g203-lightsync.rules` lets you open the G203 LIGHTSYNC's control
  interface, on both its ids. As the G502 HERO's does, it carries the
  keystrokes of a button bound to a key, so a program you run can read those.
- `70-astro-a50.rules` lets you open the A50 base station's one control
  interface, which carries its settings and no keystrokes. Its audio needs
  no udev rule; it has an ALSA profile set and a WirePlumber rule (see [Game
  and Chat](https://github.com/gearbench/gearbench/wiki/The-headset#game-and-chat)).
- `70-g432.rules` lets you open the G432 adapter's one control interface,
  which carries its sidetone, its volume wheel and its mute, and no
  keystrokes. Its audio needs no udev rule; it has a WirePlumber rule (see
  [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432)).
- `70-hidpp-headsets.rules` does the same for the rest of the G432's family (see
  [Other Logitech G headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets)): the one control interface of the G431's and
  G433's adapters, the G633's and G635's cables and the G533's, G535's,
  G733's, G933's, G935's and PRO X Wireless's receivers. On the G432 that
  interface carries no keystrokes; the others' are assumed alike.
- `70-astro-a50x.rules` and `70-astro-a50-gen5.rules` let you open the
  control interface, 08, of the A50 X's and the A50 Gen 5's base station,
  which carries its settings and no keystrokes. The A50 X's audio has an
  ALSA profile set and a WirePlumber rule (see [The Astro A50 X and A50 Gen 5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5)).
- `70-lightspeed-headsets.rules` lets you open the control interface,
  03, of the PRO X 2 LIGHTSPEED's, G522 LIGHTSPEED's and G325 LIGHTSPEED's
  receivers and of the G522 on its cable. On a G325's receiver, as one
  owner listed it, that interface also carries the headset's volume and mute
  keys, and no keystrokes; each model's first test checks its own.
- `70-gearbench-uinput.rules` lets you open `/dev/uinput`, where the daemon
  makes the virtual keyboard and mouse that bindings and macros type
  through. It is the line the steam-devices package ships. The rule's
  comment has the trade-off and, for a machine several people use, a group
  grant to use instead. Without the rule, a bound key types nothing. A G915
  TKL or PRO X TKL keeps its own profile, so Gearbench drives none of its
  lighting or keys; the other devices' lighting works.
  `gearbench-ctl status` lists `no virtual keyboard` and the window shows a
  banner. The daemon tries again every 30 seconds, so a rule added later
  needs no restart of the service.

Removing the rules does not take away the access they gave (see [Upgrading
and removing](https://github.com/gearbench/gearbench/wiki/Upgrading-and-removing)). Report privately, as [SECURITY.md](https://github.com/gearbench/gearbench/blob/v1.3.3/SECURITY.md) says, any
way around what these rules grant.
