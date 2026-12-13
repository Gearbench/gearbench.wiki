A device report is how support for a device gets built and fixed: it shows
what works and what to fix. Send one from a Logitech keyboard, mouse or
headset that [Supported devices](https://github.com/gearbench/gearbench/wiki/Supported-devices) leaves out or marks No,
or from a listed one that misbehaves.

`gearbench-ctl report` writes nothing to any device: it reads what each
Logitech device on USB says about itself. For a model Gearbench already
drives, it then checks the device's answers against what Gearbench assumes
about that model: the features Gearbench counts on it having, a keyboard's
lighting zones and the battery. It says which assumptions the answers
confirm and which they do not. The block it prints holds no serial
number, no folder and no name for you, your computer or the unit, and
nothing from the part of a mouse's memory that can hold your macros.

With Gearbench installed:

1. Plug the device in over USB.
2. Run this in a terminal:

   ```
   gearbench-ctl report
   ```

   While the Gearbench daemon runs, the report gives only what Gearbench
   already knows of a device it drives, and reads no other device Gearbench
   supports: the daemon opens those as it looks for them. For the full read,
   the report says how to stop the daemon and how to start it again.
3. If the report prints a `sudo setfacl` command, your account has no
   permission to open that device. The command lets your account open that
   one device until you unplug it, and installs nothing. Some devices send
   what is typed over that same connection, keyboards among them and mice
   that send the keystrokes of a button bound to a key. For those, the
   report warns that any program you run could read what is typed on the
   device until you unplug it. Run the command, then run the report again.
4. Paste the block into a
   [device report](https://github.com/gearbench/gearbench/issues/new?template=device-report.yml),
   with the model in the title. The form also asks how it was plugged in.
5. If you ran the `sudo setfacl` command, unplug the device once the report
   is done; that ends the access.

[Reporting a device](https://github.com/gearbench/gearbench/wiki/Reporting-a-device) has what the report asks
each device and its `--json` form. Report a security problem privately
instead, as [SECURITY.md](https://github.com/gearbench/gearbench/blob/v1.3.3/SECURITY.md) says.
