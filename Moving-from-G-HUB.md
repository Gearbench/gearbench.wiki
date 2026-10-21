G HUB has no per-profile export. It keeps every profile, binding and macro in
one SQLite database on Windows, `%LOCALAPPDATA%\LGHUB\settings.db`, which is
`C:\Users\<you>\AppData\Local\LGHUB\settings.db` on most machines. Beside it
there can be `settings.db-wal`, which holds your newest changes.

1. On Windows, quit G HUB from its tray icon, so nothing is writing the
   files.
2. Copy `settings.db`, and `settings.db-wal` if there is one, into one
   folder that Linux can read.
3. On Linux, choose Import from G HUB… in the window's main menu and pick
   `settings.db`, or run `gearbench-ctl import-ghub settings.db --list`.

The window lists the G HUB profiles found, each with its G keys, mouse buttons,
lighting and the macros it uses, and a check box. Each is named by its
application, or, for a profile with a name of its own in an application G HUB
has more than one profile for, by both, as "Apex Legends: Ranked"; that is the
name `--profile` takes. Under each macro is every step it holds, one a line,
named as the macro editor names them. The review page, `import-ghub --list` and
`--dry-run` list them too. A filter narrows the list, and Select all and
Select none act on the profiles the filter shows. Nothing is written until
you press Import on the review page that follows, which lists what will be
written. The daemon writes each file, so it has to be running.

What comes over:

- Each G HUB profile becomes a game profile: the G keys of its M1 bank, its
  G-Shift layer as the MR layer, the buttons of each mouse G HUB has, and its
  per-key lighting, with the keys G HUB left out dark. Where a profile has a
  G915 TKL, its G1 to G12 come over as its F1 to F12, beside the G915's G1
  to G5. A G815's G1 to G5 come over as the G915's would; where both
  keyboards hold different bindings of yours on one key, the G915's comes
  over and Not imported lists the G815's. No G HUB file with a G915 TKL or
  a G815 in it has been tried yet.
- A binding of one key and its modifiers becomes a plain binding. A sequence
  becomes a Gearbench macro, with G HUB's delays as delay steps; "Repeat
  while holding" becomes `while_held` and "Toggle" becomes `toggle`. Only
  the macros the chosen profiles use come over.
- Where you added the program to G HUB yourself, the profile can load for
  its `.exe`, but only when you ask: check Load for, the first line under
  the profile once you open it in the list, or give `import-ghub`
  `--with-programs`, which takes the programs of every profile it imports
  that G HUB names programs for. Otherwise the profile loads by hand, or,
  replacing a game profile of yours, keeps that profile's programs. Names
  match with `.exe` optional, so a profile for `firefox.exe` also loads for
  a Linux program named `firefox`, and a file from someone else could name a
  program you run every day. The list's Notes line and the review page say
  which way each profile loads. At most 64 programs come over per profile,
  each at most 255 bytes; Not imported says when a profile had more or a
  longer one. A game G HUB recognizes by itself carries no program name, so
  its profile loads by hand until you add one; under Proton the process can
  have another name, which `gearbench-ctl apps` shows while the game runs.
  When the programs come over, one that a game profile of yours already
  loads stays with yours, and the import comes without it. Two names are one
  program when one running game would load both profiles: Linux keeps a
  program's first 15 bytes as its process name, so under Proton
  `Warhammer 40000 Space Marine 2.exe` and
  `Warhammer 40000 Space Marine 2 - Retail.exe` are one. When two chosen
  G HUB profiles would load for one program, as two profiles of one
  application do, it goes to the one G HUB had active for that application,
  else the first in the list, and the other comes without it. In both cases
  the review page and the command line say which.
- The desktop's default profile replaces the G keys and the MR layer of your
  M1, M2 and M3 with its three banks, and gives all three its mouse buttons,
  for each mouse G HUB has buttons for, and its lighting on a G915 if it has
  any; your other mice keep their bindings, other keyboards keep their
  lighting, and a G915 TKL keeps its F1 to F12 unless the desktop default has
  that keyboard. It comes over only when you
  check it, or name it with `--profile Desktop`, and nothing undoes it: copy
  `~/.config/gearbench/config.json` first if you may want yours back.

The list and `import-ghub --list` name what does not come over, including a
macro that acts when its key is released, G HUB's actions (OBS, audio
presets and the like), the wheel tilt and the mouse's G-Shift layer, a G key
disabled on the G-Shift layer alone (with MR held it sends its binding), a
game profile's M2 and M3 banks, lighting other than a per-key layout, and other
devices, 20 by name and then how many more. Control characters in G HUB's
names are dropped, a line or paragraph separator (U+2028, U+2029) and a
character that turns the direction of the text after it (U+202A to U+202E,
U+2066 to U+2069) show as U+FFFD, and application, profile and card names
are cut at 256 characters; Not imported lists each cut.

Gearbench reads the database from a private copy and never writes it. A JSON
file holding the same document works too. Each file must be a regular file,
or a link to one: `settings.db` and `settings.db-wal` of at most 64 MiB, and
a JSON file of at most 16 MiB. The settings the database holds must fit in
16 MiB too. A file with more than 10,000 profiles or more than 10,000 cards
(what G HUB puts on a key, a button or a profile, such as a keystroke, a
macro or the profile's lighting) is refused, and SQLite's read of a database
is stopped after 10 s, or once SQLite holds 256 MiB of memory. Each refusal
names the file, and a size or count refusal names its cap.

A G HUB game profile is already there when Gearbench has a game profile of
the same name with the same G keys, MR layer, mouse buttons, lighting and
macros: the review page and the command line say so in one line, and nothing
is written for it. Programs are not compared. Names match in any case, with
punctuation and symbols counted as spaces: "Apex: Legends" is "apex
legends", but a name with no letter or digit keeps its symbols. Keys match
in any case. Modifiers side by side before a binding's last key match in any
order: `shift+ctrl+q` is `ctrl+shift+q`, but `shift+ctrl` is not
`ctrl+shift`, whose last keys differ. The keys go down in the order the
binding names them, so `a+ctrl+b` is not `ctrl+a+b`. A macro with the same
steps and repeat mode under another name is the same macro.

Any other name Gearbench already has is asked about. A macro is not asked
about when yours of that name has the same steps and repeat mode: the
imported bindings use yours, and nothing is written for it. Replace writes over
yours, though a game profile keeps its own DPI stages, report rate and
lighting on keyboards other than the G915. With
Load for or `--with-programs` it takes the import's programs, where G HUB
names any; otherwise it keeps yours, and the review page and `--dry-run` say
so, or that it loads by hand when yours has none. The list's Notes line,
written before you answer, still says it loads by hand. Keep both imports it
under a new name like "Apex Legends (2)", and Skip leaves it out. Keep both
is the window's default. A game profile kept beside yours loads by hand, so
it does not take its program over from yours. Skipping a macro keeps yours,
and the imported bindings use it. Two imported macros of one name are asked
about once at most, and are never both written under it: the second, when
it is written, comes in under a new name.

A game profile, or one of your M profiles from the desktop default, that
binds a macro which could not be saved is not written, since its key would
play your own macro of that name, or none. The window and the command line
list it, and the command line exits 1. When the daemon gave no answer to the
macro's save, as when it was busy for more than 10 seconds, the window says
it may not have been saved: the daemon can still save the macro once it gets
to it. The command line waits 3 seconds for each answer. At a request that
gets none it stops, sends nothing after it and exits 2. After any error the
command line prints what it wrote and the errors, and leaves out its lines
on what became of a name or a program.

```
gearbench-ctl import-ghub settings.db --list                  what the file holds
gearbench-ctl import-ghub settings.db --all --dry-run         what importing every game profile would write
gearbench-ctl import-ghub settings.db --profile "Apex Legends" --profile Desktop
gearbench-ctl import-ghub settings.db --all --on-clash keep   keep both wherever a name is taken
gearbench-ctl import-ghub settings.db --all --with-programs   each loads for the programs G HUB names for it
```

`--all` is every game profile, never the desktop default. Without
`--on-clash`, an import or a dry run that meets a name Gearbench already has
lists the names and exits 1, writing nothing and showing no plan.
