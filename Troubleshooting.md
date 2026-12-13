Find what you see, then the section that fixes it:

| What you see | Where to look |
| --- | --- |
| `gearbench-ctl status` lists `no virtual keyboard` or `no virtual mouse` under `problems`, or a bound key types nothing | see [No virtual keyboard](#no-virtual-keyboard) and [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules) |
| A tab says Keyboard not available, Mouse not available or Headset not available | see [The device tabs](https://github.com/gearbench/gearbench/wiki/The-window#the-device-tabs) |
| A banner says the daemon is not running or did not answer, or names another program that drives these devices | see [Banners and messages](https://github.com/gearbench/gearbench/wiki/The-window#banners-and-messages) |
| A banner says the Gearbench focus extension is not running, or a game profile does not load while its game has focus | see [Following the game in front](https://github.com/gearbench/gearbench/wiki/Game-profiles#following-the-game-in-front) and [Hold-offs and Keep loaded](https://github.com/gearbench/gearbench/wiki/Game-profiles#hold-offs-and-keep-loaded) |
| Super does nothing, the Activities overview included | see [How the keys behave](https://github.com/gearbench/gearbench/wiki/The-keyboard#how-the-keys-behave) (the Game Mode button or switch) |
| The keyboard's lights dimmed or went off | see [Idle, lock and suspend](https://github.com/gearbench/gearbench/wiki/Idle,-lock-and-suspend) |
| G4 to G9 do nothing | see [Host mode](https://github.com/gearbench/gearbench/wiki/The-mouse#host-mode) and [The buttons, G4 to G9](https://github.com/gearbench/gearbench/wiki/The-mouse#the-buttons-g4-to-g9) |
| The G502 X PLUS's wheel scrolls about an eighth as far per notch | see [Asleep or switched off](https://github.com/gearbench/gearbench/wiki/The-mouse#asleep-or-switched-off) |
| A change is refused and a banner offers Reload… | see [Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files) |
| GNOME lists one `Headphones – Astro A50` entry, not Astro A50 Game and Astro A50 Chat | see [Game and Chat](https://github.com/gearbench/gearbench/wiki/The-headset#game-and-chat) |
| The Gearbench Spatial switch shows an amber or red sign, or a game plays on it in stereo | see [Spatial sound](https://github.com/gearbench/gearbench/wiki/Spatial-sound) |
| A headset plugged back in is no longer the default output, and another, such as Gearbench Spatial, is | see [Outputs](https://github.com/gearbench/gearbench/wiki/Outputs) |
| No sidetone heard on a G432 | see [The Logitech G432](https://github.com/gearbench/gearbench/wiki/The-Logitech-G432) |
| Input level says why it cannot read | see [Input level](https://github.com/gearbench/gearbench/wiki/The-headset#input-level) |
| No tray icon | see [The tray icon](https://github.com/gearbench/gearbench/wiki/The-tray-icon) |
| A mouse write or a restore failed | RECOVERY in `man gearbench-ctl` |

About Gearbench, in the window's main menu, has a Troubleshooting page. Its
Debugging Information page gathers these, ready to copy or save:

- the version
- the daemon's problems and status
- whether you may open each device's node and `/dev/uinput`
- the state of spatial sound
- the last 30 journal lines of the daemon and of systemd about it

It writes your home folder as `~`, so a path under it does not give your
user name.

From a terminal, start with `gearbench-ctl status` and
`journalctl --user -u gearbench --no-hostname`. `-u` also shows any line
another program of yours logs under the service's name. The Debugging
Information page leaves those out: its journal section shows only the
daemon's lines and systemd's about it. Both commands can print your home folder's full path:
write it as `~` before you post their output. RECOVERY in
`man gearbench-ctl` covers a mouse write or restore that failed, and a
keyboard or headset left in a bad state.

Report a problem at https://github.com/gearbench/gearbench/issues, with the
Debugging Information page's text. The project takes issues, not pull
requests. For a device Gearbench does not drive yet, or one that misbehaves,
send a device report (see [Reporting a device](https://github.com/gearbench/gearbench/wiki/Reporting-a-device)). Report a security problem
privately instead, as [SECURITY.md](https://github.com/gearbench/gearbench/blob/v1.3.3/SECURITY.md) says.

## No virtual keyboard

If `problems` lists `no virtual keyboard` or `no virtual mouse` with the
rules installed, the daemon could not open `/dev/uinput`. Run
`getfacl /dev/uinput`. When it lists no `user:` line with your name, the rule has not reached the node; that
happens where uinput is a module not loaded yet. The rule applies at the
next boot, or at once after these two commands load the module and apply
the rule to the node:

```
sudo modprobe uinput
sudo udevadm trigger --subsystem-match=misc --sysname-match=uinput --action=add
```

Where the rule is not installed, see [The udev rules](https://github.com/gearbench/gearbench/wiki/The-udev-rules).
