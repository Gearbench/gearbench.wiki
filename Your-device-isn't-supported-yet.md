If you have a Logitech keyboard, mouse or headset that
[Supported devices](https://github.com/gearbench/gearbench/wiki/Supported-devices) leaves out, or one it lists that
misbehaves, a report from it is how support gets built and fixed. With
Gearbench installed:

1. Plug the device in over USB.
2. Run `gearbench-ctl report`. It reads what each Logitech device on USB says
   about itself and writes nothing to any of them. Nothing in the block it
   prints names you, your computer or the unit. It holds no serial number, no
   computer or user name, no folder, and nothing from the part of a mouse's
   memory that can hold your macros.
3. Paste the block into a
   [device report](https://github.com/gearbench/gearbench/issues/new?template=device-report.yml),
   with the model in the title.

While the service runs, the report gives only what Gearbench already knows of a
device it drives, and reads no other device Gearbench supports, since the
service opens those as it looks for them. It says how to stop the service for
the full read and start it again.

Your account may not be allowed to open a device that no rule of Gearbench's
grants. The report then prints a `sudo setfacl` command that lets it open that
one device until you unplug it; nothing is installed. Some devices send what is
typed over that same connection, keyboards among them and mice that send the
keystrokes of a button bound to a key. For those the report warns that until
you unplug the device, any program you run could read what is typed on it.
Unplug it once the report is done, which ends that access.

[Reporting a device](https://github.com/gearbench/gearbench/wiki/The-command-line#reporting-a-device) has what the report asks
each device, and its `--json` form.
