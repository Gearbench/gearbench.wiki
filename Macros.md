![The Macros tab: a macro of keys, a click and a line of text](https://github.com/gearbench/gearbench/raw/v1.3.3/docs/images/macros.png)

A G key or a mouse button bound to `macro:NAME` runs a macro: a list of
steps, kept as one JSON file per macro in `~/.config/gearbench/macros/`.

The Macros tab has the list of macros on the left, with New and Delete…, and
one macro's editor on the right: its Name and Repeat rows and its Steps,
with Run and Save in a bar that stays at the bottom.
Pick a step type from the dropdown and press Add, or press Record…. A Key,
Key down or Key up step has Change… to pick another key; the other steps are
edited on their rows. A step's menu, at the row's end, has Move up, Move
down and Remove. Drag a step by its handle, at the row's start, onto another
row to take that row's place. Undo, on the message that says a step was
removed, puts it back if the macro is below the 64-step limit and no step
has been removed, moved or replaced since. Opening a macro, New and a
recording replace the steps. Each macro in the list says which keys and
buttons run it, and in which profile, such as "G1 on M1" or, for a binding
on the G-Shift layer, "G502 X PLUS G4 with G-Shift on M1"; deleting a macro
names them. Past eight, each says the first eight and how many more. While
`config.json` or the loaded game profile's file cannot be read, while a game
profile's file is listed dimmed, or before the window has read the game
profiles, which it does once the daemon answers, the daemon or that file may
hold bindings the window does not. A macro the window finds bound to no key or button then says nothing of
which run it, and deleting it says only that the file is removed.

A file that cannot be read costs only that macro, and the Macros tab lists it
in a dimmed row, with the reason. Two files can hold one name, compared as
game profile names are (see [Game profiles](https://github.com/gearbench/gearbench/wiki/Game-profiles)), as when a file manager makes
a copy. Then the file named for the macro is read (`spam.json` for Spam), or
else the first by file name; the other is listed dimmed, naming the file
read instead.

A macro file edited by hand runs as edited at the next press. Until a
reload, the daemon refuses to save over it, rename it or delete it (see
[Settings files](https://github.com/gearbench/gearbench/wiki/Settings-files)). Saving a new macro under the name of a file added by hand
since the Macros tab read its list is refused. The tab then reads the list
again and asks whether to replace that macro, as it does for a name already
listed. Once a reload, from the window or `gearbench-ctl reload`, has read
an edit, the editor shows the open macro as its file holds it. If the editor
has unsaved changes, it keeps them and says the file changed; Save writes
them over it.

## Steps

A macro file looks like this:

```
{"version": 1, "name": "Reload and heal", "repeat": "once",
 "steps": [{"type": "key",      "value": "ctrl+shift+f5"},
           {"type": "text",     "value": "gg"},
           {"type": "key_down", "value": "g"},
           {"type": "delay",    "ms": 120},
           {"type": "key_up",   "value": "g"},
           {"type": "click",    "button": "left"}]}
```

| Type | Field | What it does |
| --- | --- | --- |
| `key` | `value` | presses the keys of a binding, `ctrl+c` or `a+b`, and releases them in reverse |
| `key_down` | `value` | presses them in the binding's order and holds them |
| `key_up` | `value` | releases them, in reverse |
| `text` | `value` | types a string, one tap per character |
| `delay` | `ms` | waits |
| `click` | `button` | presses and releases `left`, `right`, `middle`, `side` or `extra` on the virtual mouse; the window calls `side` Back and `extra` Forward |
| `click_down` | `button` | presses that button and holds it |
| `click_up` | `button` | releases it |

The `_down` and `_up` pairs hold something across a delay: press `g`, wait,
release `g`. A press of something the macro already holds does nothing, so
a `key_down` in a repeating macro presses once. A `key_down` of a key that
a G key or a mouse button holds keeps that key down after the G key or
button comes up, until the macro lets go of it or stops. A `key` or `text`
step leaves alone a key that is already held, by the macro's own
`key_down`, a G key or a mouse button. A `key_up` or `click_up`, or the end
of the macro, releases only what the macro itself holds.

Nothing stays held when a macro stops. The daemon releases what the macro
pressed, in reverse order, when:

- the macro ends, a While held one at the end of the pass in progress when
  its key or button comes up, or it is toggled off;
- another macro takes over;
- the keyboard, mouse or headset that started it is unplugged, or the daemon
  stops;
- the keyboard or mouse that started it moves between its receiver and its
  cable;
- the mouse that started it is switched off or goes out of range, or the
  keyboard that started a While held macro does;
- the Host mode switch is turned on or off, for a macro started by a button
  of a mouse the switch concerns (see [Host mode](https://github.com/gearbench/gearbench/wiki/The-mouse#host-mode));
- the macro is deleted or saved over while it runs, or its key no longer
  runs it after a rebind, an M profile switch, or a game profile loading or
  unloading;
- the screen locks, GNOME blanks the screen, the machine is about to suspend,
  or another account or a text console takes the screen;
- Stop or `gearbench-ctl macro-stop` stops it.

A Toggle or Once macro a G key started keeps running while its keyboard or
headset is switched off or out of range. A While held one a headset's G key
started stops at the end of the pass in progress, as if its key had come up.

A macro that presses without releasing is allowed. The editor warns about
it under the steps, and about a release of a key no earlier step left down,
and saves the macro anyway. Each key of a combination counts on its own:
Key down `ctrl+c` and then Key up `c` leave ctrl down until the macro ends,
and the editor says so. A macro that repeats keeps its keys down from one
pass into the next, so a Key up `a` first and a Key down `a` later lift `a`
once a pass, and the editor warns about neither.

The editor puts a 50 ms delay in front of a step added after another,
unless either one is a delay or only one step is left before the 64-step
limit. A recording puts at least that much between two actions, except the
releases Stop adds at the end, which follow at once. The added delay is an
ordinary step you can change or delete, and nothing is added at playback. A
delay added by hand starts at 50 ms too.

Text steps send key codes, so what they type depends on your keyboard
layout; they assume US ANSI. A text step takes only what that layout types:
letters, digits, its punctuation, space, tab and newline. Any other
character is refused when the macro is saved; in the window, Save and Run
say which step by the number on its row and which character by its place
in the text. The pack import, in the window and
on the command line, shows a newline in a text step as ⏎ and a tab as ⇥.

## Repeat modes and limits

The Repeat row, `repeat` in the file, is Once (`once`), While held
(`while_held`) or Toggle (`toggle`). A While held macro starts again at the
end of each pass until its key or mouse button comes up, then stops at the
end of the pass in progress. A Toggle macro starts at one press and runs
until the same key or button is pressed again, even if its file was deleted,
broken or renamed by hand after it started. A pass starts at least 50 ms
after the previous one started, so a macro with no delay in it repeats 20
times a second. End a repeating macro with a delay longer than 0 ms, or a
game may read a release and the next press as no release at all; the editor
warns when it does not.

One macro runs at a time: starting one cancels the one running. A toggled
macro has no key held down, so `gearbench-ctl status` names the macro
running, `gearbench-ctl macros` stars it, and the window shows a banner with
Stop.

The limits are 1,000 characters in a name, 64 steps, 256 characters in a
text step, 60 s in a delay, and 50 ms between the starts of two passes.

No macro starts while the screen is locked, while GNOME has blanked it, or
while the machine is about to suspend. The journal says when a lock, a blank
or a suspend stops a macro or keeps a key or button from starting one, and
Run and `macro-run` are refused with the reason. A G key bound to a key
still works while the screen is locked.

While your session is not the one on the screen, after Switch User or
Ctrl+Alt+F3, no macro starts, no G key or mouse button binding types,
`back` and `forward` included, and the wheel tilt of a mouse in host mode
scrolls nothing: they would reach the other session. A G915 TKL's or PRO X
TKL's F1 to F12 type their own keys there, from the keyboard's onboard profile. Switching
away stops a running macro and lets go of held keys. The journal notes when the
session goes inactive and when it comes back. The keys pressed in between
belong to whoever has the screen, so only `gearbench-ctl daemon --verbose`,
the daemon run in a terminal, names them. To follow a lock, a blank, a
suspend or a switch to another session, the daemon needs `python3-gi`;
without it, none of the four stops or refuses anything.

## Editing and saving

New opens a macro named "New macro", set to Once and with no steps, and Run
and Save are grayed out until it has a step. Choosing another macro, pressing New or closing
the window with unsaved changes asks first. Save writes the open macro
without asking, and asks only when its name belongs to another macro. Names
match the way the files are named, so "my macro" belongs to "My Macro".
Changing the name and saving renames the macro, and every binding that names
it follows, except in a file changed on disk since the daemon read it, one
that could not be read, one listed dimmed because another file of the same
name is read instead, or one whose save failed: that file keeps the old
name. The journal warns of each, but the rename does not read a game
profile file listed dimmed, other than the loaded profile's: the journal
names that file only as skipped. A name cannot hold a control character, such as ESC, and a file
whose macro's name holds one, or runs past 1,000 characters, cannot be read;
the white space at a name's two ends is cut off first. A save the daemon
refuses stays in the editor, unsaved, with the reason. While a save or a
delete is on its way, the list, New, Delete… and Save are grayed out. One the
daemon does not answer keeps them grayed out until the daemon answers a
later request, or that one goes unanswered too. The tab then says whether it
went through, or why the macros could not be read.

## Running a macro

Run starts the macro in the editor, unsaved changes included, 3 s after the
click. A macro types wherever the focus is, and the 3 s are the time to click
into the window it is meant for. Nothing is saved. A banner counts down, then
says the macro is running, with Stop. The same banner is up whenever a macro
runs, whatever started it, and its Stop stops any of them.

A macro run this way has no key held down, so Once and While held run one pass,
and Toggle runs until it is stopped: by Stop, `gearbench-ctl macro-stop`,
another macro, a save or delete of it, a lock, GNOME's screen blank, a
suspend, a switch to another session, or the daemon stopping. Rebinding a key or switching
profile leaves it running.

`gearbench-ctl macro-run NAME` runs a saved macro the same way, and `--delay
SECONDS` sets the wait, from 0 (none) to 60. The daemon counts down, so
the prompt comes back at once, and `gearbench-ctl status` shows the
countdown on its `macro` line. `macro-stop` cancels the countdown too. With
no delay, or with the terminal still in front, the macro types into the
terminal.

A desktop shortcut for `gearbench-ctl macro-stop` stops a runaway macro
whatever has the focus. Give the shortcut Shift and no other modifier: the
modifier you hold applies to the keys the macro is typing, and with Ctrl,
Alt or Super held they act as shortcuts (Super with a typed `l` locks the
screen). In GNOME, add it under Settings, Keyboard, View and Customize
Shortcuts, Custom Shortcuts, or from a terminal with the commands below. The
first `gsettings set` in them replaces the list of custom shortcuts; if you
have others, add the path in `P` to the list instead:

```
P=/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/gearbench-macro-stop/
S=org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:$P
gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "['$P']"
gsettings set "$S" name 'Gearbench: stop the running macro'
gsettings set "$S" command "$(command -v gearbench-ctl) macro-stop"
gsettings set "$S" binding '<Shift>Pause'
```

## Recording a macro

Record… on the Macros tab opens a dialog that records the keys and clicks
you make in it, with the time between them as delay steps. Nothing outside
the dialog is recorded.

- A key is read as a hardware code, so a recording follows the physical keys
  whatever the layout. Modifiers held with a key become one step,
  `ctrl+shift+f5`, spelled the same for the left or the right modifier, and
  AltGr is Alt: AltGr+Q is `alt+q`, as the Press a key dialog binds it. A
  modifier pressed alone is recorded like any other key, keeping its side:
  tapped, the left Shift is `key shift` and the right `key rshift`; held, it
  is `key_down`, a delay, `key_up`. A Super tapped alone goes to GNOME's
  Activities overview and is not recorded.
- A modifier held over a click is recorded where it went down and where it
  came up, and the macro plays it that way. Held over keys typed one after
  another, it goes into each key's step instead: Shift held over A and then
  B records `key shift+a`, a delay and `key shift+b`. When a left modifier
  has been recorded on its own, as when a click came under it, and is still
  held, it stays out of the steps of keys pressed under it and comes up at
  its own `key_up`. A right one stays in their steps, spelled without its
  side: the right Shift held over a click and a held A records
  `key_down rshift`, the click, `key_down shift+a`, `key_up shift+a` and
  `key_up rshift`. When keys overlap under a modifier, as in fast typing, a
  key's `key_up` can leave the modifier out, or the modifier can get a
  `key_down` or `key_up` step of its own, as it does when a click follows a
  capital with Shift still down.
- A key or button released in under 35 ms, with nothing recorded in between,
  is one `key` or `click` step. Held longer, it becomes a `_down` step, a
  delay and an `_up` step. Auto-repeat is dropped.
- Gaps are rounded to 10 ms. A gap under 50 ms is recorded as 50 ms, and one
  over a minute as 60 s, the most a delay step holds.
- A mouse button with no click step, a sixth button or a wheel tilt, is
  ignored.
- A finger on a touchscreen is the left button, so a tap records as a left
  click. A second finger is ignored.
- A key held when the keyboard focus leaves the dialog, for another window
  or the overview, is recorded as released at that moment, since its real
  release goes where the focus went. A modifier pressed on its own, with
  nothing recorded since, is left out.
- Whatever is still held at Stop gets its release at the end. The recording
  keeps room for those releases, and the dialog says when it stops at the
  64-step limit. A modifier pressed on its own, with nothing recorded since,
  is recorded as held when you press Stop, unless fewer than three steps are
  left before the limit: then it is left out, and nothing says so. A
  modifier still held after the key it went with, as Shift after a capital,
  with nothing recorded since, is left out at Stop.

Stop hands the steps to the editor, replacing what is there, and asks first
if the editor holds any steps. A recording with no steps replaces nothing: a
toast says Nothing was recorded and the editor keeps its steps. Nothing is
written until Save, so you can correct the delays or delete a stray click
first. Cancel and Escape throw the recording away; Escape itself is never
recorded. A key still held as the dialog opens or closes does nothing until
you let go of it: Space held on Record… is not recorded.
