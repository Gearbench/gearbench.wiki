A Logitech device the [Supported devices](https://github.com/gearbench/gearbench/wiki/Supported-devices)
table in the README leaves out can still be supported from what it says about
itself, and a listed one that misbehaves can be fixed the same way.
`gearbench-ctl report` writes nothing to any device. It reads what each
Logitech device plugged in over USB says about itself: it asks each device
only the questions on one fixed list, each a read, and stops before anything
else would be sent. A device that table lists as not yet tested on the
hardware has a note saying so, which asks for this report and gives the
form's address. The note is in the journal, in `gearbench-ctl status`
for a keyboard or mouse, and in `gearbench-ctl mouse`, `audio` or
`g432-sidetone`. Its tab has a Not yet tested on this model row whose Device
report button opens the form in your browser.

```
gearbench-ctl report                 the report, as a block to paste into an issue
gearbench-ctl report --json          the whole report, with each question and its reply
```

The block goes on standard output, opened by a line of three backticks and
the word text, and closed by a line of three backticks. Paste it whole into a
device report, the issue form at
https://github.com/gearbench/gearbench/issues/new?template=device-report.yml,
with the model in the title. What to do next goes on standard error, below
it. For each device, the block lists:

- the product id and the connection
- the name the device gives itself
- its firmware versions
- the features it lists
- what Gearbench can read of the ones it knows: the lighting zones and
  effects, the brightness levels, the lights a keyboard can color one by
  one, the number each key of a G515 or one of its newer relatives goes by
  in its custom assignments, the onboard memory's layout, the battery, the
  DPI, a mouse's or a keyboard's report rate and a headset's sidetone and
  equalizer
- last, five times over, whether the device keeps apart its answers to two
  questions asked at once

It also gives what PipeWire, the sound server, says of each Logitech or
Astro sound card: its profiles, the one in use and its output's volume, read
with `pw-dump` where that is installed. `--json` adds the factory profiles in
the onboard memory, the read-only copies every unit of a model carries, and
each question and answer in hexadecimal.

Nothing in either form names you, your computer or the unit: no serial
number, no computer or user name, no folder, and nothing from the user
profiles in a mouse's onboard memory, which can hold the text of a macro.

The report leaves alone a device Gearbench is driving, and anything on the
same receiver. It gives what Gearbench itself knows of it, and says to stop
the service for the full read, with `systemctl --user stop gearbench`, and
to start it again after with `systemctl --user start gearbench`. While the
service runs, or may be running, the report leaves alone every device of a
model Gearbench drives, whether the service is driving it or not. The
service opens those as it looks for them, and two programs asking one device
at once can take each other's answers.

A device you have no permission to open is shown from what the system says
of it without opening it. The report prints the command that lets you open
that one device until you unplug it:
`sudo setfacl -m u:$USER:rw /dev/hidrawN`, with the device's own node in
place of `hidrawN`. Some devices send what is typed over that same node,
keyboards among them and mice that send the keystrokes of a button bound to
a key. For those, the report warns that until you unplug the device, any
program you run could read what is typed on it. Nothing is installed. Run
the report again after the command, and unplug the device once the report
is done, which ends that access.

The exit code is 0 when the report was printed, whatever it could not read.
It is 1 when no Logitech device is on USB and no Logitech or Astro sound card
was read from PipeWire (the error gives the cause when `pw-dump` is missing
or fails). It is also 1 when the report stopped before a question that is
not on its list, with that question unsent: a fault in Gearbench to report.
