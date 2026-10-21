The install started Gearbench's service, the daemon, in your desktop
session. The daemon owns the devices; the window and `gearbench-ctl` send it
requests. From then on it starts with each graphical login and stops at
logout, which hands the keyboard back to its onboard profile.

1. Run `gearbench-ctl status`. It says what the daemon found, the keyboard
   with its connection, and lists anything wrong under `problems`, a line
   each. If the service was stopped, `systemctl --user start gearbench`
   starts it. If `problems` lists `no virtual keyboard` with the rules
   installed, the daemon could not open `/dev/uinput`. When
   `getfacl /dev/uinput` lists no `user:` line with your name, the rule has
   not reached the node yet, as happens where uinput is a module not loaded
   yet. It applies at the next boot, or at once after:

   ```
   sudo modprobe uinput
   sudo udevadm trigger --subsystem-match=misc --sysname-match=uinput --action=add
   ```

2. Open the window: Gearbench in the app grid, or `gearbench-ctl gui`.
3. With a keyboard, set the Keyboard tab's Mode to Per-key and click a key
   on the drawn keyboard: it lights at once (see [Painting keys](https://github.com/gearbench/gearbench/wiki/The-keyboard#painting-keys)).
4. Coming from Windows, Import from G HUB… in the window's main menu brings
   over G HUB's profiles, bindings and macros (see [Moving from G HUB](https://github.com/gearbench/gearbench/wiki/Moving-from-G-HUB)).
   Import from G HUB before you bind G keys by hand: its desktop default, if
   you check it, replaces the G keys, MR layer and mouse buttons of M1 to M3,
   and a G915's lighting if the default has any, and nothing undoes it.
5. Bind the G keys, which ship unbound. On the Keyboard tab, turn on Map G
   keys and click a G key (see [G keys and the MR layer](https://github.com/gearbench/gearbench/wiki/The-keyboard#g-keys-and-the-mr-layer)), or run
   `gearbench-ctl bind G1 f15`.
6. On a G502 X PLUS with host mode off, G4 to G9 need your account in the
   `gearbench` group. With the package, run
   `sudo usermod -aG gearbench $USER` before you log out; `install.sh` has
   done it. With lingering on, only restarting the machine gives the daemon
   the group.
7. Log out of every session and back in, so GNOME Shell loads Gearbench's
   extension, which tells the daemon which window has focus. With the
   package, the window (step 2) then has a banner with Turn on, which
   enables the extension; `install.sh` has enabled it already. Until the
   extension runs, game profiles follow only X11 windows, a Proton game's
   among them unless it runs Wine's Wayland driver. Once it runs, the
   `focus:` line of `gearbench-ctl status` names the program you are in (see
   [Following the game in front](https://github.com/gearbench/gearbench/wiki/Game-profiles#following-the-game-in-front)).
8. On a G502 X PLUS, G4 to G9 work at once while Gearbench runs. Write the
   fallback once. Without Gearbench, at the login screen or on another
   computer, it makes G4 to G8 do what they did from the factory: back,
   forward, the DPI shift and the two DPI steps. It makes G9 do nothing,
   though from the factory G9 cycles the onboard profiles. Choose Write
   fallback… under Onboard profile 1 on the Mouse tab, or run
   `gearbench-ctl mouse-fallback-buttons`. It is written into the mouse, so
   each G502 X PLUS needs its own. With host mode turned off, run Enable…
   (or `gearbench-ctl mouse-enable-buttons`) instead, so G4 to G9 reach
   Gearbench. Without Gearbench they then do nothing, G4 and G5 included
   (see [The buttons, G4 to G9](https://github.com/gearbench/gearbench/wiki/The-mouse#the-buttons-g4-to-g9)). The G305 needs nothing.
9. For the A50, set the base station's switch to PC. With Gearbench's audio
   profile, GNOME's Sound settings list two outputs, Astro A50 Game and
   Astro A50 Chat, and a microphone, Astro A50 Chat. Games go on Game and
   voice chat on Chat: set your voice chat program's output to Astro A50
   Chat in its own settings. Game becomes the default output unless another
   one was chosen before. If Chat was, pick Astro A50 Game in Sound settings
   (see [Game and Chat](https://github.com/gearbench/gearbench/wiki/The-headset#game-and-chat)).
10. For lighting made for a game, choose Import pack… at the top left of
    the Game profiles dialog: per-key lighting for 67 games and 10 macros,
    imported only as you choose (see [The profiles and macros pack](https://github.com/gearbench/gearbench/wiki/Game-profiles#the-profiles-and-macros-pack)).
