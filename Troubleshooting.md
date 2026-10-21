About Gearbench, in the window's main menu, has a Troubleshooting page. Its
Debugging Information page gathers these, ready to copy or save:

- the version
- the daemon's status and problems
- whether you may open each device's node and `/dev/uinput`
- the state of spatial sound
- the daemon's last 30 journal lines

From a terminal, start with `gearbench-ctl status` and
`journalctl --user -u gearbench`. `-u` also shows any line another program
of yours logs under the service's name. The Debugging Information page
leaves those out: its journal section shows only the daemon's lines and
systemd's about it. RECOVERY in `man gearbench-ctl` covers a mouse write or
restore that failed, and a keyboard or headset left in a bad state.

Report a problem at https://github.com/gearbench/gearbench/issues, with the
Debugging Information page's text. The project takes issues, not pull
requests. For a device Gearbench does not drive yet, or one that misbehaves,
send a device report (see [Reporting a device](https://github.com/gearbench/gearbench/wiki/The-command-line#reporting-a-device)). Report a security problem
privately instead, as [SECURITY.md](https://github.com/gearbench/gearbench/blob/v1.1.0/SECURITY.md) says.
