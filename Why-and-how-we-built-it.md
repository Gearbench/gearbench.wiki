The vendor apps for these devices run on Windows, some on macOS too, and none
on Linux. Linux is our daily system, games under Steam and Proton included,
and we wanted everything this hardware can do without booting Windows to set
it. The Linux tools that exist each cover part of that, one device family or
one feature at a time, and two programs with one device open each read the
other's replies. So Gearbench drives every device it supports, and it has to
be the only program that does.

Four kinds of work went into it. First, published research: we researched
other open-source code for the keyboards' and mice's protocol and for the
headsets', and copied no source code from it. Second, our own captures of the
USB traffic of Logitech's G HUB driving the keyboards, mice and headsets on
Windows. Third, reverse engineering: G HUB's own files, two builds of Astro's
control app, and the firmware of the G915, the G915 TKL, the G316 X, the G512
X, four of the mice and the A50 Gen 4's base station answered what the
captures and the research could not. Last, testing on the wire: what
Gearbench does with a device it has tested rests on requests sent to it and
its replies measured. The README's
[Supported devices](https://github.com/gearbench/gearbench/wiki/Supported-devices) says which devices and
features are built but not yet tested on the hardware, and so does this
guide (see [The models and their ids](https://github.com/gearbench/gearbench/wiki/The-models-and-their-ids)).
