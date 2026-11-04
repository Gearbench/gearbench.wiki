The install started Gearbench's service, the daemon, in your desktop
session. After that it starts at each graphical login and stops at logout,
which hands the keyboard back to its onboard profile. These steps
check it, light a key, bring over your G HUB setup and bind your G keys.

1. Run `gearbench-ctl status`. It lists the keyboard, each mouse and each
   headset the daemon found, with its connection. Under `problems` it says
   `none`, or lists each thing wrong on a line. If it says the daemon is
   not running, start it with `systemctl --user start gearbench`. If
   `problems` lists `no virtual keyboard` or `no virtual mouse`, see [No virtual
   keyboard](https://github.com/gearbench/gearbench/wiki/Troubleshooting#no-virtual-keyboard) under "Troubleshooting".
2. Open the window: Gearbench among your applications, or `gearbench-ctl
   gui`. It opens on the Keyboard tab.
3. With a keyboard, set the Keyboard tab's Effect to Per-key (Per-area on a
   G213 Prodigy) and click a key on the drawn keyboard: it lights at once
   (see [Painting keys](https://github.com/gearbench/gearbench/wiki/The-keyboard#painting-keys)). With a mouse alone, type a DPI in
   the Mouse tab's DPI row and press Enter: the mouse takes it about half a
   second later (see [DPI and stages](https://github.com/gearbench/gearbench/wiki/The-mouse#dpi-and-stages)).
4. If you come from Windows, choose Import from G HUB… in the window's main
   menu to bring over G HUB's profiles, bindings and macros (see [Moving from
   G HUB](https://github.com/gearbench/gearbench/wiki/Moving-from-G-HUB)). Do it before you bind G keys by hand.
   If you check G HUB's desktop default, it replaces the bindings of M1 to
   M3, and a G915's per-key lighting if the default has any. Nothing undoes
   it: step 3 of [Moving from G HUB](https://github.com/gearbench/gearbench/wiki/Moving-from-G-HUB) says what to copy
   first.
5. Bind the G keys, which ship unbound. On the Keyboard tab, turn on Bind G
   keys and click a G key (see [G keys and G-Shift](https://github.com/gearbench/gearbench/wiki/The-keyboard#g-keys-and-g-shift)), or run
   `gearbench-ctl bind G1 f15`.
6. On a G502 X PLUS with host mode off, or where it did not take, G4 to G9
   need your account in the `gearbench` group (see [Host mode](https://github.com/gearbench/gearbench/wiki/The-mouse#host-mode)).
   With the package, run `sudo usermod -aG gearbench $USER`; from a
   checkout, `install.sh` has done it. The daemon gets the group once you
   log out of every session and back in. If lingering is on for your account
   (`loginctl show-user $USER -p Linger` says `Linger=yes`), it gets the
   group only when the machine restarts.
7. Under GNOME, log out of every session and back in, so GNOME Shell loads
   the Gearbench focus extension. The extension tells the daemon which window
   has focus; on another desktop there is none (see [Systems and
   desktops](https://github.com/gearbench/gearbench/wiki/Install-in-detail#systems-and-desktops)).
   With the package, the window then shows a banner: press its Turn on
   button to enable the extension. From a checkout, `install.sh` has enabled it
   already. Until the extension runs, game profiles follow only X11 windows,
   which include a Proton game's unless it runs Wine's Wayland driver. Once
   it runs, the `focus:` line of `gearbench-ctl status` names the program you
   are in (see [Following the game in front](https://github.com/gearbench/gearbench/wiki/Game-profiles#following-the-game-in-front)).

## For your device

- On a G502 X PLUS, G4 to G9 work at once while Gearbench runs. To set what
  they do without Gearbench, or with host mode off, write one of these two
  to the mouse; each G502 X PLUS needs its own.
  Gearbench backs up every profile sector first (see [The onboard profile
  and its backups](https://github.com/gearbench/gearbench/wiki/The-mouse#the-onboard-profile-and-its-backups)).
  - With host mode on, the default, write the fallback once: choose Write
    fallback… under Onboard profile 1 on the Mouse tab, or run
    `gearbench-ctl mouse-fallback-buttons`. Without Gearbench, at the login
    screen or on another computer, the fallback gives G4 to G8 their factory
    jobs: back, forward, the DPI shift and the two DPI steps. G9 then does
    nothing, though from the factory it cycles the onboard profiles.
  - With host mode turned off, run Enable… (or
    `gearbench-ctl mouse-enable-buttons`) instead, so G4 to G9 reach
    Gearbench. Without Gearbench they then do nothing, G4 and G5 included
    (see [The buttons, G4 to G9](https://github.com/gearbench/gearbench/wiki/The-mouse#the-buttons-g4-to-g9)).
- The G305 needs nothing. For any other mouse, see [Mouse models](https://github.com/gearbench/gearbench/wiki/Mouse-models) for its
  section.
- For the Astro A50 Gen 4, set the base station's switch to PC. With
  Gearbench's audio profile, the headset has two outputs, Astro A50 Game and
  Astro A50 Chat, and one microphone, Astro A50 Chat. Games go on Game and
  voice chat on Chat: in your voice chat program's own settings, set its
  output to Astro A50 Chat. Game becomes the default output unless another
  output was chosen before; if Chat was, pick Astro A50 Game in your
  desktop's sound settings (see [Game and Chat](https://github.com/gearbench/gearbench/wiki/The-headset#game-and-chat)). For any other headset, see its section:
  [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432), [Other Logitech G
  headsets](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432#other-logitech-g-headsets), [The Astro A50 X and A50 Gen
  5](https://github.com/gearbench/gearbench/wiki/The-Astro-A50-X-and-A50-Gen-5) or [The PRO X 2, G522 and G325
  LIGHTSPEED](https://github.com/gearbench/gearbench/wiki/The-PRO-X-2,-G522-and-G325-LIGHTSPEED).
- For lighting made for a game, in the Game profiles dialog, choose Import
  pack… at its top left: per-key lighting for 67 games and 10 macros,
  imported only as you choose (see [The profiles and macros pack](https://github.com/gearbench/gearbench/wiki/Game-profiles#the-profiles-and-macros-pack)).
