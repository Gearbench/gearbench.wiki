<div align="center">

![Gearbench's icon](https://github.com/gearbench/gearbench/raw/v1.3.2/desktop/icons/scalable/io.github.gearbench.Gearbench.svg)


</div>

Gearbench is an open-source Linux app for Logitech G keyboards, mice and
headsets. It imports your G HUB profiles, bindings and macros from a copy of
G HUB's settings file. The keyboards and mice get per-key lighting, G keys,
macros, DPI stages, game profiles and a G-Shift layer, used while you hold
MR, or a G key or mouse button you bind to G-Shift. The headsets get
equalizers, spatial sound and outputs of their own for games, voice chat and
music.

<div align="center">

**[Install](https://github.com/gearbench/gearbench/wiki/Install)** ·
[Download](https://github.com/gearbench/gearbench/releases/latest) ·
[Supported devices](https://github.com/gearbench/gearbench/wiki/Supported-devices) · [User guide](https://github.com/gearbench/gearbench/blob/v1.3.2/docs/GUIDE.md) ·
[Moving from G HUB](https://github.com/gearbench/gearbench/wiki/Moving-from-G-HUB) ·
[Troubleshooting](https://github.com/gearbench/gearbench/wiki/Troubleshooting)

![The Keyboard tab: a G915 painted key by key](https://github.com/gearbench/gearbench/raw/v1.3.2/docs/images/hero.png)

[Keyboard](https://github.com/gearbench/gearbench/wiki/The-keyboard): keys painted by click or drag, G keys and M profiles

</div>

It is made for Ubuntu 26.04 with GNOME 50 on Wayland and has also run on
[Fedora 44, Arch Linux and CachyOS](https://github.com/gearbench/gearbench/wiki/Install-in-detail#systems-and-desktops),
tested there with a mouse and a headset but no keyboard. It is
[tested on the hardware](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids) on the G915,
G515 TKL, PRO X 60 LIGHTSPEED and G915 X LIGHTSPEED keyboards, the G502 X PLUS,
G502 HERO and G305 mice, and the Astro A50 Gen 4, Astro A50 X, G432 and G933
headsets. [Forty more models](https://github.com/gearbench/gearbench/wiki/Supported-devices) are built and wait for their
first test on the hardware.

Gearbench needs no online account and sends nothing over the network. Its
daemon runs as you, not as root, and the window and `gearbench-ctl` reach it
through a socket in your runtime folder. It opens a web page in your browser
only when you click a link to one: the Device report button of a model not
yet tested, or the website and license links in About Gearbench.

<div align="center">

| ![The Mouse tab: a G502 X PLUS's DPI, report rate and DPI stages](https://github.com/gearbench/gearbench/raw/v1.3.2/docs/images/gallery-mouse.png) | ![The Headset tab: the Astro A50 Gen 4's balance, Game output, Chat output and microphone](https://github.com/gearbench/gearbench/raw/v1.3.2/docs/images/gallery-headset.png) |
| :---: | :---: |
| [Mouse](https://github.com/gearbench/gearbench/wiki/The-mouse): DPI stages and the report rate | [Headset](https://github.com/gearbench/gearbench/wiki/The-headset): the A50 Gen 4's Game output and Chat output, microphone and sidetone |
| ![The Macros tab: a macro of keys, a click and a line of text](https://github.com/gearbench/gearbench/raw/v1.3.2/docs/images/gallery-macros.png) | ![The Game profiles dialog: a profile that loads for PioneerGame.exe](https://github.com/gearbench/gearbench/raw/v1.3.2/docs/images/gallery-game-profiles.png) |
| [Macros](https://github.com/gearbench/gearbench/wiki/Macros): keys, text, clicks and delays, added or recorded | [Game profiles](https://github.com/gearbench/gearbench/wiki/Game-profiles): lighting and bindings that load for their game |

</div>
