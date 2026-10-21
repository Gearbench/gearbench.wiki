`gearbench-ctl` sends a request to the daemon and prints its reply. `--json`,
before or after the subcommand, prints the raw JSON reply instead, with the
library added for `headset-eq --save-as`. The exit
code is 0 when the command did what was asked, and 1 when the daemon refused
or the command refused its arguments or failed, with `error:` and the reason
on standard error, or with `--json` the reply on standard output. It is 2 when
the daemon could not be reached, did not answer in time, closed the
connection without answering or sent a reply that could not be read, and when
the command line did not parse, as with an unknown command or option, or a
value of the wrong type or outside its choices, such as `profile 4`.
`gearbench-ctl --version` prints the version. `probe`, `report`, `keys`,
`config`, `gui`, `daemon`, `headset-spatial`, `g432-eq`, `g432-noise` and
`headset-import --library` need no daemon; `headset-library`
needs it only to read or write a slot, and `import-ghub` and `import-pack`
only to import. `man gearbench-ctl` has every option; from a checkout,
`man ./man/gearbench-ctl.1`.

Names in the output come from devices, files, running programs and
PipeWire, and any of them can hold a character a terminal would act on or
not show. The formatted output prints each such character as its escape,
`\x1b` for ESC or `\u202e` for a right-to-left override; `--json` escapes
them itself. The names of running programs, and of the streams and the output
in Gearbench Spatial's report, show U+FFFD in place of such a character, in the
window too. A stream's or output's name over 100 characters is cut to its
first 99 and an ellipsis. G HUB's names are changed as they are read (see
[Moving from G HUB](https://github.com/gearbench/gearbench/wiki/Moving-from-G-HUB)).

The daemon and its state:

```
gearbench-ctl status                 what the daemon and the devices are doing, and any problems
gearbench-ctl gui                    open the window
gearbench-ctl daemon --verbose       run the daemon in the foreground with debug logging; a macro's steps show by type only
gearbench-ctl probe                  read-only dump of the keyboard; refuses while the daemon runs, unless --force
gearbench-ctl report                 what every Logitech device on USB says about itself, to paste into an issue (see "Reporting a device")
gearbench-ctl config                 the configuration on disk
gearbench-ctl save                   write the daemon's copy over a hand edit (see "Settings files")
gearbench-ctl reload                 read config.json, the loaded game profile and the macros again
gearbench-ctl tray off               no tray icon
```

`gearbench-ctl daemon` refuses to start as root: run it as yourself, not
with `sudo`. It refuses while another daemon runs too, the service's
included, and names the lock it found. Stop the service first
(`systemctl --user stop gearbench`).

The keyboard (see [The keyboard](https://github.com/gearbench/gearbench/wiki/The-keyboard) and [Idle, lock and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend)):

```
gearbench-ctl profile 2              switch the M profile, as M2 does
gearbench-ctl color '#ff2200'        the Static color, or the per-key background
gearbench-ctl preview '#ff2200'      repaint without saving, as a color drag does
gearbench-ctl effect wave            static, breathe, cycle, wave, ripple or disabled, with --speed and --direction
gearbench-ctl brightness 50          rounded down to 0, 12, 25, 50 or 100
gearbench-ctl bind G1 ctrl+f15       bind a G key; --shift for the MR layer, macro:NAME for a macro
gearbench-ctl keys volume            find key names; --modifiers lists the modifiers
gearbench-ctl lock-lights off        keep the lights on while the screen is locked
gearbench-ctl idle --dim-after 120   the idle dimming: --dim-after, --off-after, --never-dim; alone, shows it
```

Macros (see [Macros](https://github.com/gearbench/gearbench/wiki/Macros)):

```
gearbench-ctl macros                 list the macros, the running one starred
gearbench-ctl macro-run Spam         play a saved macro after 3 s (--delay SECONDS)
gearbench-ctl macro-stop             stop the running macro, however it started
```

Game profiles (see [Game profiles](https://github.com/gearbench/gearbench/wiki/Game-profiles) and [Moving from G HUB](https://github.com/gearbench/gearbench/wiki/Moving-from-G-HUB)):

```
gearbench-ctl profiles               list the game profiles
gearbench-ctl load Shooter           load a game profile over the M profile
gearbench-ctl unload                 back to the M profile
gearbench-ctl let-load               end every hold-off and check again at once, as Load it now does
gearbench-ctl keep-loaded on         a profile loaded by hand stays when another profile's program gets focus or starts
gearbench-ctl save-profile Shooter --process shooter.exe   save what shows as a game profile
gearbench-ctl profile-programs Shooter shooter.exe         the programs that load a profile
gearbench-ctl rename-profile Shooter "Night shooter"
gearbench-ctl promote                make what shows the active M profile's default and unload the game profile
gearbench-ctl delete-profile Shooter
gearbench-ctl apps                   the programs you are running that a profile can name
gearbench-ctl import-ghub settings.db --list   what G HUB's database holds
gearbench-ctl import-pack --list     the game lighting profiles and macros that come with Gearbench
```

The mouse (see [The mouse](https://github.com/gearbench/gearbench/wiki/The-mouse)):

```
gearbench-ctl mouse                  the selected mouse: DPI, rate, profile 1, buttons, bindings
gearbench-ctl mouse-select G305      which mouse the mouse commands act on
gearbench-ctl mouse-dpi 1600         set the DPI live
gearbench-ctl mouse-bind G6 dpi-shift   bind the selected mouse's button: back, forward, dpi-shift, dpi-up, dpi-down, dpi-cycle, a key, a macro
gearbench-ctl mouse-defaults         put the selected mouse's buttons back to their default bindings
gearbench-ctl mouse-color '#ff00aa'  the mouse's own color
gearbench-ctl mouse-effect breathe   an effect gearbench-ctl mouse lists, with --color
gearbench-ctl mouse-sync on          the mouse takes the keyboard's color
gearbench-ctl sync-keyboard G915     the keyboard model driven, which the mouse follows, or first
gearbench-ctl mouse-host off         each mouse with host mode runs its onboard profile, not host mode
gearbench-ctl dpi-notices off        no desktop notice when a DPI button steps the DPI
```

These write the mouse's onboard profile 1, after backing up every profile
sector. On a mouse whose onboard profile Gearbench does not write yet, they
are refused with nothing written; in host mode, `mouse-rate` sets the rate
live instead and keeps it for the model. With a game profile loaded and
`mouse-host on`, on a mouse with host mode, `mouse-rate` and
`mouse-dpi-stages` save the game profile's own rate and stages instead, and
`--reset` drops them:

```
gearbench-ctl mouse-enable-buttons     make G4 to G9 send mouse buttons 11 to 16 (G502 X PLUS)
gearbench-ctl mouse-fallback-buttons   G4 to G8 as from the factory, G9 nothing, for use without Gearbench
gearbench-ctl mouse-rate 1000          1000, 500, 250 or 125 Hz
gearbench-ctl mouse-dpi-stages 800,1600,3200 --default 1600 --shift 800
gearbench-ctl mouse-dpi-stages --reset     the loaded game profile goes back to profile 1's stages
gearbench-ctl mouse-dpi-stages --factory   the stages, default and shift of the mouse's factory profile
gearbench-ctl mouse-restore            write this model's newest backup of profile 1 back
```

The headset (see [The headset](https://github.com/gearbench/gearbench/wiki/The-headset)):

```
gearbench-ctl headset                the A50: on or off, battery, settings, EQ presets, what is not saved; --read reads them again
gearbench-ctl headset-set sidetone 40   mic-level, sidetone, noise-gate, mic-eq, stream-game, preset and the rest
gearbench-ctl headset-eq --gains 0,2,0,-1,3   an EQ preset's --name, --gains or --band 3:2750:1.5
gearbench-ctl headset-import night.astroeq   an .astroeq preset file into an EQ preset; --library into the saved presets
gearbench-ctl headset-library        the A50's saved presets: list them; with a number, --from-slot, --gains, --band, --name, --write SLOT, --delete
gearbench-ctl headset-save           write the settings and presets to the base station's flash
gearbench-ctl headset-revert         put back what the base station's flash holds
gearbench-ctl headset-spatial        the spatial output: on or off, headset, head, room, the launch option
gearbench-ctl headset-spatial on --headset g432   on or off, --headset a50, g432 or first, --head ku100 or kemar, --room competitive or immersive
gearbench-ctl g432-sidetone 20       the G432's sidetone, 0 to 100; reset puts back the level first read; alone, shows it
gearbench-ctl g432-eq on             Logitech G432 Equalizer: on or off, --select N, --preset N, --name, --reset, --save-as NAME, --delete, --band FREQ:GAIN, --bass, --treble, --flat
gearbench-ctl g432-noise on          the G432's noise suppression, Logitech G432 Microphone: on or off; alone, its state
```

## Reporting a device

A Logitech device the "Supported devices" table in the README leaves out
can still be supported, and a listed one that misbehaves fixed, from what it
says about itself. A keyboard or mouse that table lists as not yet run on
the hardware has a note saying so in `gearbench-ctl status`,
`gearbench-ctl mouse`, the journal and its tab, which asks for this report
from it and gives the form's address. `gearbench-ctl report` reads what each
Logitech device plugged in over USB says about itself and writes nothing to
any of them: it asks each device only the questions on one fixed list, each
a read, and stops before anything else would be sent.

```
gearbench-ctl report                 the report, as a block to paste into an issue
gearbench-ctl report --json          the whole report, with each question and its reply
```

The block goes on standard output, opened by a line of three backticks and
the word text and closed by a line of three backticks; paste it whole into a
device report, the issue form at
https://github.com/gearbench/gearbench/issues/new?template=device-report.yml,
with the model in the title.
What to do next goes on standard error, below it. For each device it lists
the product id and the connection, the name the device gives itself, its
firmware versions, the features it lists, and what Gearbench can read of
the ones it knows: the lighting zones and effects, the brightness levels,
the lights a keyboard can color one by one,
the onboard memory's layout, the battery, the DPI and report rate, and a
headset's sidetone and equalizer; last, five times over, whether the device
keeps apart its answers to two questions asked at once. For a headset it
also gives what PipeWire, the sound server, says of its sound card: the
card's profiles,
the one in use, and its output's volume, read with `pw-dump` where that is
installed. `--json` adds the factory profiles in the
onboard memory, the read-only copies every unit of a model carries, and
each question and answer in hexadecimal.

Nothing in either form names you, your computer or the unit: no serial
number, no computer or user name, no folder, and nothing from the user
profiles in a mouse's onboard memory, which can hold the text of a macro.

A device Gearbench is driving is left alone, as is anything on the same
receiver: the report gives what Gearbench itself knows of it and says to
stop the service, `systemctl --user stop gearbench`, for the full read, and
to start it again after with `systemctl --user start gearbench`. While the
service runs, or may be running, every device of a model Gearbench drives
is left alone, whether the service is driving it or not: the service opens
those as it looks for them, and two programs asking one device at once can
take each other's answers.

A device no rule of Gearbench's grants you is shown from what the system
says of it without opening it, and the report prints the command that lets
you open that one device until you unplug it:
`sudo setfacl -m u:$USER:rw /dev/hidrawN`, with the device's own node in
place of `hidrawN`. Nothing is installed; run the report again after it.
Some devices send what is typed over that same node, keyboards among them
and mice that send the keystrokes of a button bound to a key, and the
report says so for those: until you unplug the device, any program you run
could read what is typed on it.

The exit code is 0 when the report was printed, whatever it could not read,
and 1 when no Logitech device is on USB, or when it stopped before a
question that is not on its list, with that question unsent: a fault in
Gearbench to report.
