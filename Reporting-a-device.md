A Logitech device the README's [Supported devices](https://github.com/gearbench/gearbench/wiki/Supported-devices)
table leaves out can still be supported from what it says about itself. A
listed one that misbehaves can be fixed the same way.
`gearbench-ctl report` writes nothing to any device. It asks each Logitech
device plugged in over USB only the questions on one fixed list, each a
read, and stops before it would send anything else. Neither of the forms
below names you, your computer or the unit. They hold no serial number, no
computer or user name and no folder, and nothing from the user profiles in a
mouse's onboard memory, which can hold the text of a macro.

To send a report:

1. If the device is a model Gearbench drives, or shares a receiver with one,
   stop the daemon for the full read: `systemctl --user stop gearbench`.
   The report says so when it left a device alone.
2. Run `gearbench-ctl report` in a terminal.
3. If it says a device may be asleep, move it or press one of its keys, or
   switch it on, then run the report again.
4. If it prints a `sudo setfacl` command, your account has no permission to
   open that device. The command lets you open that one device until you
   unplug it, and installs nothing. Some devices send what is typed over the
   connection it opens, keyboards among them and mice that send the
   keystrokes of a button bound to a key. For those, the report warns that until you
   unplug the device, any program you run could read what is typed on it.
   Run the command, then run the report again.
5. Paste the block whole into the [device report
   form](https://github.com/gearbench/gearbench/issues/new?template=device-report.yml),
   with the model in the title.
6. Unplug each device you ran the `setfacl` command for, which ends that
   access, and start the daemon again: `systemctl --user start gearbench`.

A device the Supported devices table marks No under Tested on the hardware
has a note saying it is not yet tested, which asks for this report and
gives the form's address. The note is in the journal, in
`gearbench-ctl status` for the keyboard that leads and for a mouse, and in
`gearbench-ctl probe`, `mouse`, `audio` or `g432-sidetone`. Its tab has a
Not yet tested on this model row whose Device report button opens the form
in your browser.

```
gearbench-ctl report                 the report, as a block to paste into an issue
gearbench-ctl report --json          the whole report, with each question and its reply
```

The block goes on standard output, opened by a line of three backticks and
the word text, and closed by a line of three backticks. What to do next goes
on standard error, below it. For each device, the block lists:

- the product id and the connection
- the name the device gives itself
- its firmware versions
- the features it lists
- what Gearbench can read of the ones it knows:
  - the lighting zones and effects, the brightness levels and the lights a
    keyboard can color one by one
  - the number each key of a G515 or one of its newer relatives goes by in
    its custom assignments
  - the onboard memory's layout
  - the battery, the DPI, and a mouse's or a keyboard's report rate
  - a mouse's analog button settings
  - a headset's sidetone and equalizer
- five times over, whether the device keeps apart its answers to two
  questions asked at once
- last, for a model Gearbench drives, which of Gearbench's assumptions about
  that model its answers confirm and which they do not: the features
  Gearbench counts on it having, a light under each key the keyboard's
  drawing lights (on the G213 Prodigy, lit in five areas, a zone for each
  area), and the battery. A battery that gives a voltage needs the curve
  Gearbench has for that model's battery to give a charge. A voltage that
  gives one should lie on the curve for the battery's state: the charging
  curve while charging, else the discharge curve. Nothing more is asked of
  the device for it.

It also gives what PipeWire, the sound server, says of each Logitech or
Astro sound card: its profiles, the one in use and its output's volume, read
with `pw-dump` where that is installed, and not as root with no account
behind it, as after `su`. `--json` adds the factory profiles in
the onboard memory, the read-only copies every unit of a model carries, and
each question and answer in hexadecimal.

The report leaves alone a device Gearbench is driving, and anything on the
same receiver. It gives what Gearbench itself knows of it, and says to stop
the daemon for the full read. While the daemon runs, or may be running, the report leaves alone every device of a
model Gearbench drives, whether the daemon is driving it or not. The
daemon opens those as it looks for them, and two programs asking one device
at once can take each other's answers.

A wireless device asleep or switched off behind its receiver answers
nothing, and the report says it may be asleep.

A device you have no permission to open is shown from what the system says
of it without opening it. The command the report prints for it is
`sudo setfacl -m u:$USER:rw /dev/hidrawN`, with the device's own node in
place of `hidrawN`.

The exit status is 0 when the report was printed, whatever it could not read.
It is 1 when no Logitech device is on USB and no Logitech or Astro sound card
was read from PipeWire (the error gives the cause when `pw-dump` is missing,
fails or was not run). It is also 1 when the report stopped before a question that is
not on its list, with that question unsent: a fault in Gearbench to report.
