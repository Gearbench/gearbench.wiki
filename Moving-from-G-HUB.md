G HUB has no per-profile export. It keeps every profile, binding and macro in
one SQLite database on Windows, `%LOCALAPPDATA%\LGHUB\settings.db`: on most
machines, `C:\Users\<you>\AppData\Local\LGHUB\settings.db`. A
`settings.db-wal` beside it, if there is one, holds your newest changes.

1. On Windows, quit G HUB from its tray icon, so nothing is writing the
   files.
2. Copy `settings.db`, and `settings.db-wal` if there is one, into one
   folder that Linux can read.
3. If you will import G HUB's desktop default, copy
   `~/.config/gearbench/config.json` first in case you want your own M
   profiles back. The desktop default replaces the G keys, MR layer and mouse
   buttons of your M1 to M3, and a G915's lighting if it has any; nothing
   undoes it.
4. On Linux, in the window's main menu, choose Import from G HUB… and pick
   `settings.db`, or run `gearbench-ctl import-ghub settings.db --list`. The
   daemon writes each file, so it must be running.

The window lists the G HUB profiles found, each with a check box, its G keys,
mouse buttons and lighting and the macros it uses. Nothing is written until
you press Import on the review page that follows, which lists what will be
written. Gearbench reads the database from a private copy and never writes
it.

Each profile is named by its application. Where G HUB has more than one
profile for an application, a profile with a name of its own is named by
both, as "Apex Legends: Ranked". `--profile` takes these names. Under each
macro is each of its steps, a line each, named as the macro editor names
them. The review page, `import-ghub --list` and `--dry-run` list them too. In
the list, a row under a profile that runs past 2,000 lines or 50,000
characters, as Macros can, shows its first lines and how many more there
are. The review page still shows every step. A filter narrows the list, and
Select all and Select none act on the profiles the filter shows.

## What comes over

- Each G HUB profile becomes a game profile: its per-key lighting (the keys
  G HUB left out stay dark), the G keys of its M1 bank, its G-Shift layer as
  the MR layer and the buttons of each mouse G HUB has. A G915 TKL's G1 to
  G12 come over as its F1 to F12, beside the G915's G1 to G5, and a PRO X
  TKL's as PROXTKL-F1 to PROXTKL-F12. A G815's G1 to G5 come over as the
  G915's would. Where both keyboards hold different bindings of yours on one
  key, the G915's comes over and Not imported lists the G815's. No G HUB
  file with a G915 TKL, a G815 or a PRO X TKL in it has been tested yet.
- A binding of one key and its modifiers becomes a plain binding. A sequence
  becomes a Gearbench macro, with G HUB's delays as delay steps; "Repeat
  while holding" becomes `while_held` and "Toggle" becomes `toggle`. Only
  the macros the chosen profiles use come over.
- Where you added the program to G HUB yourself, the profile can load for
  its `.exe`, but only when you ask. Check Load for, the first line under
  the profile once you open it in the list, or give `import-ghub`
  `--with-programs`, which takes the programs of every imported profile that
  G HUB names programs for. Otherwise the profile loads by hand, or, if it
  replaces a game profile of yours, keeps that profile's programs. Names
  match with `.exe` optional: a profile for `firefox.exe` also loads for a
  Linux program named `firefox`. So a file from someone else could name a
  program you run every day. The list's Notes line and the review page say
  which way each profile loads. A game G HUB recognizes by itself carries no
  program name, so its profile loads by hand until you add one. Under Proton
  the process can have another name, which `gearbench-ctl apps` shows while
  the game runs. At most 64 programs come over per profile, each at most 255
  bytes; Not imported says when a profile had more or a longer one.
  When the programs come over, a program a game profile of yours already
  loads for stays with yours, and the import comes without it. Two names are
  one program when one running game would load both profiles. Linux keeps a
  program's first 15 bytes as its process name, so under Proton
  `Warhammer 40000 Space Marine 2.exe` and
  `Warhammer 40000 Space Marine 2 - Retail.exe` are one. When two chosen
  G HUB profiles would load for one program, as two profiles of one
  application do, the program goes to the one G HUB had active for that
  application, else to the first in the list. The other comes without it.
  In both cases the review page and the command line say which.
- The desktop's default profile comes over only when you check it or name
  it with `--profile Desktop`. Nothing undoes it: copy
  `~/.config/gearbench/config.json` first if you may want back what it
  changes (step 3). It replaces the G keys and MR layer of your M1, M2 and
  M3 with its three banks. It gives all three its mouse buttons, for each
  mouse G HUB has buttons for, and its lighting on a G915 if it has any.
  Your other mice keep their bindings, and other keyboards keep their
  lighting. A G915 TKL or PRO X TKL keeps its F1 to F12 unless the desktop
  default has that keyboard. Keys of another model bound under names of
  their own, such as G515-F1 or G933-G1, keep yours.

## What does not come over

The list and `import-ghub --list` name what does not come over, including:

- a macro that acts when its key is released
- G HUB's actions (OBS, audio presets and the like)
- the wheel tilt and the mouse's G-Shift layer
- a G key disabled on the G-Shift layer alone (with MR held it sends its
  binding)
- a game profile's M2 and M3 banks
- lighting other than a per-key layout
- other devices, 20 by name and then how many more

Gearbench drops control characters from G HUB's names. A line or paragraph
separator (U+2028, U+2029) and a character that turns the direction of the
text after it (U+202A to U+202E, U+2066 to U+2069) show as U+FFFD.
Application, profile and card names are cut at 256 characters, and Not
imported lists each cut.

## Files and their limits

Gearbench reads `settings.db`, or a JSON file holding the same document. Each
file must be a regular file or a link to one, of at most 64 MiB for
`settings.db` and `settings.db-wal` and 16 MiB for a JSON file.
`settings.db-wal` must belong to the account that owns the `settings.db`
beside it; where `settings.db` is a link, the account that owns the link
itself. The settings the database holds must fit in 16 MiB too. A card is
what G HUB puts on a key, a button or a profile, such as a keystroke, a
macro or the profile's lighting. Gearbench refuses a file with more than
10,000 profiles or more than 10,000 cards. It stops SQLite's read of a
database after 10 s, or once SQLite holds 256 MiB of memory. Each refusal
names the file, and a size or count refusal names its cap.

## Names Gearbench already has

A G HUB game profile counts as already there when Gearbench has a game
profile of the same name with the same G keys, MR layer, mouse buttons,
lighting and macros. The review page and the command line say so in one
line, and nothing is written for it. Programs are not compared. Names match
in any case, with punctuation and symbols counted as spaces: "Apex: Legends"
is "apex legends". A name with no letter or digit keeps its symbols. Keys
match in any case. Modifiers side by side before a binding's last key match
in any order: `shift+ctrl+q` is `ctrl+shift+q`, but `shift+ctrl` is not
`ctrl+shift`, whose last keys differ. The keys go down in the order the
binding names them, so `a+ctrl+b` is not `ctrl+a+b`. A macro with the same
steps and repeat mode under another name is the same macro.

Gearbench asks about any other name it already has, with three answers:

- Keep both, the window's default, imports it under a new name such as
  "Apex Legends (2)". A game profile kept beside yours loads by hand, so it
  does not take its program over from yours.
- Replace writes over yours. A game profile still keeps its own DPI stages,
  report rate and mouse color, and its lighting on keyboards other than the
  G915. With Load for or `--with-programs` it takes the import's programs,
  where G HUB names any. Otherwise it keeps yours, and the review page and
  `--dry-run` say so, or say that it loads by hand when yours has none. The
  list's Notes line, written before you answer, still says it loads by hand.
- Keep mine leaves it out, as the pack's Keep mine does. Keep mine for a
  macro keeps yours, and the imported bindings use it.

Gearbench does not ask about a macro when yours of that name has the same
steps and repeat mode: the imported bindings use yours, and nothing is
written for it. Nor does it ask when the steps or repeat mode differ but a
game profile already there binds yours of that name. The imported macro then
comes in under a new name, so that profile keeps playing yours. Two imported
macros of one name are asked about once at most and are never both written
under it: the second, if written, comes in under a new name.

## A macro that could not be saved

If a macro could not be saved, Gearbench does not write a game profile, or
an M profile of yours from the desktop default, that binds it. Its key would
run your own macro of that name, or none. The window and the command line
list it, and the command line exits 1. When the daemon gave no answer to the
macro's save, as when it was busy for more than 10 seconds, the window says
it may not have been saved. The daemon can still save the macro once it gets
to it. The command line waits 3 seconds for each answer. At a request that
gets none it stops, sends nothing after it and exits 2. After any error the
command line prints what it wrote and the errors, and leaves out its lines
on what became of a name or a program.

## From the command line

```
gearbench-ctl import-ghub settings.db --list                  what the file holds
gearbench-ctl import-ghub settings.db --all --dry-run         what importing every game profile would write
gearbench-ctl import-ghub settings.db --profile "Apex Legends" --profile Desktop
gearbench-ctl import-ghub settings.db --all --on-clash keep-both   keep both wherever a name is taken
gearbench-ctl import-ghub settings.db --all --with-programs   each loads for the programs G HUB names for it
```

`--on-clash` takes `replace`, `keep-both` or `keep-mine`. It also takes
`keep` and `skip`, its words in Gearbench 1.1.0 for the last two. `--all` is
every game profile, never the desktop default. Without `--on-clash`, an
import or a dry run that meets a name Gearbench already has lists the names
and exits 1, writing nothing and showing no plan.
