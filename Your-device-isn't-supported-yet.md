A device report is how support for a device gets built and fixed: it shows
what works and what to fix. Send one from a Logitech keyboard, mouse or
headset that [Supported devices](https://github.com/gearbench/gearbench/wiki/Supported-devices) leaves out or marks No,
or from a listed one that misbehaves.

While the Gearbench daemon runs, the report gives only what Gearbench already
knows of a device it drives. It reads no other device Gearbench supports,
since the daemon opens those as it looks for them. The report says how to
stop the daemon for the full read and start it again.

With Gearbench installed:

1. Plug the device in over USB.
2. Run this in a terminal:

   ```
   gearbench-ctl report
   ```

   It writes nothing to any device: it reads what each Logitech device on USB
   says about itself. The block it prints holds no serial number, no folder
   and no name for you, your computer or the unit. It holds nothing from the
   part of a mouse's memory that can hold your macros.
3. Paste the block into a
   [device report](https://github.com/gearbench/gearbench/issues/new?template=device-report.yml),
   with the model in the title. The form also asks how it was plugged in.

For a device no Gearbench rule lets your account open, the report prints a
`sudo setfacl` command. It lets your account open that one device until you
unplug it, and installs nothing. Run it, then run the report again. Some
devices send what is typed over that same connection, keyboards among them
and mice that send the keystrokes of a button bound to a key. For those, the
report warns that any program you run could read what is typed on the device
until you unplug it. Unplug it once the report is done; that ends the access.

[Reporting a device](https://github.com/gearbench/gearbench/wiki/Reporting-a-device) has what the report asks
each device and its `--json` form. Report a security problem privately
instead, as [SECURITY.md](https://github.com/gearbench/gearbench/blob/v1.2.0/SECURITY.md) says.
