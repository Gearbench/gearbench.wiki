The install started Gearbench's service, the daemon, in your desktop
session. From then on it starts with each graphical login and stops at
logout, which hands the keyboard back to its onboard profile. These steps
check it, light a key, bring over your G HUB setup and bind your G keys.

1. Run `gearbench-ctl status`. It lists the keyboard, each mouse and each
   headset the daemon found, with its connection. Under `problems` it says
   `none`, or lists anything wrong, a line each. If the daemon was stopped,
   `systemctl --user start gearbench` starts it. If `problems` lists
   `no virtual keyboard`, see [No virtual keyboard](https://github.com/gearbench/gearbench/wiki/Troubleshooting#no-virtual-keyboard) under "Troubleshooting".
2. Open the window: Gearbench in the app grid, or `gearbench-ctl gui`. It
   opens on the Keyboard tab.
3. With a keyboard, set the Keyboard tab's Effect to Per-key (Per-area on a
   G213 Prodigy) and click a key on the drawn keyboard: it lights at once
   (see [Painting keys](https://github.com/gearbench/gearbench/wiki/The-keyboard#painting-keys)).
4. If you come from Windows, choose Import from G HUB… in the window's main
   menu to bring over G HUB's profiles, bindings and macros (see [Moving from
   G HUB](https://github.com/gearbench/gearbench/wiki/Moving-from-G-HUB)). Do it before you bind G keys by hand. Nothing undoes its desktop
   default, if you check it: it replaces the G keys, MR layer and mouse
   buttons of M1 to M3, and a G915's lighting if the default has any.
5. Bind the G keys, which ship unbound. On the Keyboard tab, turn on Bind G
   keys and click a G key (see [G keys and the MR layer](https://github.com/gearbench/gearbench/wiki/The-keyboard#g-keys-and-the-mr-layer)), or run
   `gearbench-ctl bind G1 f15`.
6. On a G502 X PLUS, G4 to G9 need your account in the `gearbench` group
   while host mode is off or did not take (see [Host mode](https://github.com/gearbench/gearbench/wiki/The-mouse#host-mode)). With the
   package, run `sudo usermod -aG gearbench $USER` before you log out. From a
   checkout, `install.sh` has done it. If lingering is on for your account
   (`loginctl show-user $USER -p Linger` says `Linger=yes`), the daemon gets
   the group only when the machine restarts.
7. Log out of every session and back in, so GNOME Shell loads the Gearbench
   focus extension. The extension tells the daemon which window has focus.
   With the package, the window (step 2) then shows a banner: press its Turn
   on to enable the extension. From a checkout, `install.sh` has enabled it
   already. Until the extension runs, game profiles follow only X11 windows,
   which include a Proton game's unless it runs Wine's Wayland driver. Once
   it runs, the `focus:` line of `gearbench-ctl status` names the program you
   are in (see [Following the game in front](https://github.com/gearbench/gearbench/wiki/Game-profiles#following-the-game-in-front)).

## For your device

- On a G502 X PLUS, G4 to G9 work at once while Gearbench runs. Then give
  the mouse one of these two writes; each G502 X PLUS needs its own.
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
  Gearbench's audio profile, GNOME's Sound settings list two outputs, Astro
  A50 Game and Astro A50 Chat, and one microphone, Astro A50 Chat. Games go
  on Game and voice chat on Chat: in your voice chat program's own settings,
  set its output to Astro A50 Chat. Game becomes the default output unless
  another output was chosen before; if Chat was, pick Astro A50 Game in Sound
  settings (see [Game and Chat](https://github.com/gearbench/gearbench/wiki/The-headset#game-and-chat)). For any other headset, see its section,
  from "The Logitech G432" on.
- For lighting made for a game, in the Game profiles dialog, choose Import
  pack… at its top left: per-key lighting for 67 games and 10 macros,
  imported only as you choose (see [The profiles and macros pack](https://github.com/gearbench/gearbench/wiki/Game-profiles#the-profiles-and-macros-pack)).
