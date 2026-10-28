`gearbench-ctl` sends a request to the daemon and prints its reply. `--json`,
before or after the subcommand, prints JSON instead of the formatted output:
the daemon's raw reply, with the library added for `headset-eq --save-as`;
what the command read itself, as `probe`, `report`, `headset-library` and
`audio-presets` do; or, with `--dry-run`, the requests an import would send.
`gui` and `daemon` ignore it. The exit code is:

- 0 when the command did what was asked
- 1 when the daemon refused or the command refused its arguments or failed,
  with `error:` and the reason on standard error, or with `--json` the reply
  on standard output
- 2 when the daemon could not be reached, did not answer in time, closed the
  connection without answering or sent a reply that could not be read, and
  when the command line did not parse, as with an unknown command or option,
  or a value of the wrong type or outside its choices, such as `m-profile 4`

`gearbench-ctl --version` prints the version. `probe`, `report`, `keys`,
`config`, `gui`, `daemon`, `headset-spatial`, `headset-volume`, `g432-eq`,
`g432-noise` and `headset-import --library` need no daemon; `headset-library`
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
gearbench-ctl probe                  read-only dump of the keyboard, or with --keyboard the one named; refuses while the daemon runs, unless --force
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
gearbench-ctl m-profile 2            switch the M profile, as M2 does
gearbench-ctl color '#ff2200'        the Static color, or the per-key background
gearbench-ctl preview '#ff2200'      repaint without saving, as a color drag does
gearbench-ctl effect wave            static, breathe, cycle, wave, ripple, pulsar-point, remind-me-of, neon, outer-space or disabled, with --speed, --direction and --second-color
gearbench-ctl brightness 50          rounded down to 0, 12, 25, 50 or 100
gearbench-ctl color '#00ff00' --keyboard c358   color, preview, effect and brightness act on the keyboard that leads, or with --keyboard on another
gearbench-ctl keyboard-follow off --keyboard c358   that keyboard keeps its own lighting while another leads; on to follow again
gearbench-ctl bind G1 ctrl+f15       bind a G key, a headset's too, such as G933-G1; --mr for the MR layer, macro:NAME for a macro
gearbench-ctl keys volume            find key names; --modifiers lists the modifiers
gearbench-ctl lock-lights off        keep the lights on while the screen is locked
gearbench-ctl idle --dim-after 120   the idle dimming: --dim-after, --off-after, --never-dim; alone, shows it
```

Macros (see [Macros](https://github.com/gearbench/gearbench/wiki/Macros)):

```
gearbench-ctl macros                 list the macros, the running one starred
gearbench-ctl macro-run Spam         run a saved macro after 3 s (--delay SECONDS)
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
gearbench-ctl save-profile Shooter --mouse-color '#ff7000'   with the color a mouse that follows the keyboard shows while it is loaded
gearbench-ctl profile-programs Shooter shooter.exe         the programs that load a profile
gearbench-ctl profile-mouse-color Shooter '#ff7000'        its mouse color alone, or none
gearbench-ctl rename-profile Shooter "Night shooter"
gearbench-ctl promote                save what shows to the active M profile and unload the game profile
gearbench-ctl delete-profile Shooter
gearbench-ctl apps                   list the running programs a game profile can load for
gearbench-ctl import-ghub settings.db --list   what G HUB's database holds
gearbench-ctl import-pack --list     the game profiles and macros that come with Gearbench
```

The mouse (see [The mouse](https://github.com/gearbench/gearbench/wiki/The-mouse)):

```
gearbench-ctl mouse                  the selected mouse: DPI, rate, profile 1, buttons, bindings
gearbench-ctl mouse-select G305      which mouse the mouse commands act on, kept for the next start
gearbench-ctl mouse-dpi 1600 --mouse c08b   a command for one mouse, on the mouse named instead
gearbench-ctl mouse-dpi 1600         set the DPI live
gearbench-ctl mouse-bind G6 dpi-shift   bind the selected mouse's button: back, forward, dpi-shift, dpi-up, dpi-down, dpi-cycle, a key, a macro
gearbench-ctl mouse-factory-bindings   put the selected mouse's buttons back to their factory bindings
gearbench-ctl mouse-color '#ff00aa'  the mouse's own color
gearbench-ctl mouse-effect breathe   an effect gearbench-ctl mouse lists, with --color
gearbench-ctl mouse-sync on          the mouse takes the keyboard's color
gearbench-ctl headset-sync on        a headset's lights take the keyboard's color
gearbench-ctl sync-keyboard G915     the keyboard model that leads, which the others with keyboard-follow on and the mouse follow, or first
gearbench-ctl mouse-host off         each mouse with host mode runs its onboard profile, not host mode
gearbench-ctl dpi-notices off        no desktop notice when a DPI button steps the DPI
```

These write the mouse's onboard profile 1, after backing up every profile
sector. On a mouse whose onboard profile Gearbench does not write yet, they
are refused with nothing sent; in host mode, `mouse-rate` sets the rate
live instead and keeps it for the model. With a game profile loaded and
`mouse-host on`, on a mouse with host mode, `mouse-rate` and
`mouse-dpi-stages` save the game profile's own rate and stages instead, and
`--remove-own` drops them:

```
gearbench-ctl mouse-enable-buttons     make G4 to G9 send mouse buttons 11 to 16 (G502 X PLUS)
gearbench-ctl mouse-fallback-buttons   G4 to G8 as from the factory, G9 nothing, for use without Gearbench
gearbench-ctl mouse-rate 1000          1000, 500, 250 or 125 Hz
gearbench-ctl mouse-dpi-stages 800,1600,3200 --default 1600 --shift 800
gearbench-ctl mouse-dpi-stages --remove-own   the loaded game profile goes back to profile 1's stages
gearbench-ctl mouse-dpi-stages --factory   the stages, default and shift of the mouse's factory profile
gearbench-ctl mouse-restore            write this model's newest backup of profile 1 back
```

The headsets (see [The headset](https://github.com/gearbench/gearbench/wiki/The-headset), [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432), [Other Logitech G
headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets), [The Astro A50 X and A50 Gen 5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5), [The PRO X 2, G522 and G325
LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/The-PRO-X-2,-G522-and-G325-LIGHTSPEED) and [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound)):

```
gearbench-ctl headset                the A50: on or off, battery, settings, equalizer presets, what is not saved; --read reads them again
gearbench-ctl headset-set sidetone 40   mic-level, sidetone, noise-gate, mic-eq, stream-game, preset and the rest
gearbench-ctl headset-eq --gains 0,2,0,-1,3   an equalizer preset's --name, --gains or --band 3:2750:1.5
gearbench-ctl headset-import night.astroeq   an .astroeq preset file into an equalizer preset; --library into the library
gearbench-ctl headset-library        the A50's preset library: list it; with a number, --from-slot, --gains, --band, --name, --write SLOT, --delete
gearbench-ctl headset-save           write the settings and presets to the base station's flash
gearbench-ctl headset-revert         put back what the base station's flash holds
gearbench-ctl headset-spatial        the spatial output: on or off, headset, head, room, the launch option
gearbench-ctl headset-spatial on --headset g432   on or off, --headset a50, g432, another G432 relative's key, a50x, a50gen5, pro_x_2, g522, g325 or first, --head ku100 or kemar, --room competitive or immersive
gearbench-ctl headset-volume         the volume of each plugged-in headset's microphone and of the A50's and the A50 X's Game and Chat outputs, as GNOME's Sound settings show it
gearbench-ctl headset-volume g432 mic 80   set one: the headset's key, as headset-spatial takes it but not first, before the volume or with --headset; mic, or game or chat on a50 and a50x; 0 to 100
gearbench-ctl g432-sidetone 20       the G432's sidetone, 0 to 100; put-back puts back the level first read; alone, shows it, the battery too on its wireless relatives
gearbench-ctl g432-auto-off 30       a wireless relative's auto shut-off: never, 5, 15, 30 or 60 minutes; alone, shows it
gearbench-ctl g432-headset-eq        the equalizer in a G933, G935 or G633: --gains G1,G2,... a gain a band, --flat every band at 0 dB
gearbench-ctl g432-headset-presets   its preset library on this computer: --save-as NAME, or with a number --name, --pick or --delete
gearbench-ctl g432-lights static     the lights of a G733, G933, G935, G633 or G635: an effect and its --color, --release, --store, or --startup on or off
gearbench-ctl g432-eq on             Logitech G432 Equalizer: on or off, --pick N, --preset N, --name, --reset, --save-as NAME, --delete, --band FREQ:GAIN, --bass, --treble, --flat; --headset KEY a relative's
gearbench-ctl g432-noise on          the G432's noise suppression, Logitech G432 Microphone: on or off; alone, its state; --headset KEY a relative's
gearbench-ctl audio --read           the A50 X, A50 Gen 5, PRO X 2, G522 or G325: battery, settings and equalizers; --read reads them again
gearbench-ctl audio-set volume 12    sidetone, volume, balance, noise-gate, auto-sleep, deep-sleep, brightness, tones, noise-suppression or eco-mode, or put-back; refused but on the A50 X
gearbench-ctl audio-eq headphones    the headphones' or, on the A50 X and A50 Gen 5, the microphone's ten bands; ten gains or --pick set them on the A50 X
gearbench-ctl audio-mix game 24      the stream mix: stream, game, voice, mic or bluetooth, 0 to 32, or --mute or --unmute; refused but on the A50 X
gearbench-ctl audio-presets          the preset library on this computer: --save-as NAME, --from microphone, or with a number --name, --pick or --delete
```
