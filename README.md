# GNU RCS (Revision Control System) Cheatsheet

Dec 9, 2026 · @neurosignal

## Quick start: the mental model

RCS tracks the history of single files. Each file `notes.txt` gets a history file `notes.txt,v` that stores every checked-in revision. You never edit the `,v` file. You check a file out, edit it, and check it in.

- **Check in (`ci`)** saves your current file as a new revision and records a log message.
- **Check out (`co`)** pulls a revision out of the `,v` file into a working file.
- **Lock** means only the person who holds the lock on a revision can check in a new one. This is RCS's way of preventing two people editing the same file at once.
- **Revision numbers** look like `1.1`, `1.2`, `1.3`. Each check-in adds one.
- **`RCS/` subdirectory:** if a directory named `RCS` exists next to your file, the `,v` files go there. Otherwise they sit beside the file.

### The five commands to learn first

| Command | What it does |
| --- | --- |
| `ci -u file` | Save the file as a new revision and keep a read-only working copy |
| `co -l file` | Check out the latest revision for editing (takes the lock) |
| `rcsdiff file` | Show what changed in your working file since the last revision |
| `rlog file` | Show the revision history and log messages |
| `rcs -u file` | Release your lock without checking in |

### Your first ten minutes

1. `mkdir RCS` in your working directory, once.
2. `ci -u notes.txt` to create the history. RCS asks for a description of the file. End the text with a line containing only `.` and press Enter.
3. `co -l notes.txt` to make the file editable.
4. Edit the file, then run `rcsdiff notes.txt` to review the changes.
5. `ci -u -m"Fix typo in intro" notes.txt` to check in with a message.
6. `rlog notes.txt` to see both revisions.

## Setup

Commands in this cheatsheet were tested on GNU RCS 5.10.1 (Ubuntu/Debian package).

```bash
sudo apt install rcs        # Ubuntu / Debian
rcs --version               # confirm it is installed
mkdir RCS                   # once per project directory: history files go here
```

| Item | What to know |
| --- | --- |
| History file | `name,v`, kept in `RCS/` if that directory exists, otherwise next to the working file |
| Working file | The normal file you read and edit. It is read-only unless you hold a lock |
| `RCSINIT` | Environment variable with options added to every RCS command, for example `export RCSINIT="-q"` to silence the chatter |
| Author name | RCS records your login name as the author of each revision |
| Suffix `-x` | Option to change the `,v` suffix, rarely needed |
| Backups | Copy the `RCS/` directory. It contains all history. The working files are just checked-out copies |

Never edit a `,v` file by hand and never delete it unless you want that file's whole history gone.

## Daily workflow

The whole cycle is: lock and check out, edit, review, check in.

1. `co -l file` checks out the latest revision for editing and takes the lock.
2. Edit the file with any editor.
3. `rcsdiff file` shows your changes against the last revision.
4. `ci -u -m"What and why" file` checks in and leaves a read-only copy. Use `ci -l` instead if you will keep editing.
5. `rlog file` confirms the new revision.

```bash
co -l report.tex
vim report.tex
rcsdiff -u report.tex
ci -u -m"Add results section" report.tex
rlog report.tex
```

### What `ci` does to the working file

| Command | Revision created | Working file afterwards |
| --- | --- | --- |
| `ci file` | yes | **deleted** (you get a surprise if you forget) |
| `ci -u file` | yes | kept, read-only, lock released |
| `ci -l file` | yes | kept, writable, lock kept |
| `ci -f -u file` | yes, even if unchanged | kept, read-only |

If the file is unchanged, `ci` creates no revision and prints "file is unchanged; reverting to previous revision". That is normal.

### First check-in of a new file

```bash
ci -u -t-"Notes on the pipeline" notes.txt   # description given on the command line
ci -u notes.txt                             # or: RCS prompts, finish with a line containing only a dot
```

RCS then records "Initial revision" as the log message automatically.

### Reading without editing

```bash
co file               # latest revision, read-only working copy
co -p -r1.2 file      # print revision 1.2 to the screen, touch nothing
co -p -r1.2 file > old.txt
```

### Rules of thumb

- Always write a log message. Future you will read it in `rlog`.
- Run `rcsdiff` before every check-in.
- `co` refuses to overwrite a writable working file. In a script it aborts with "writable file exists". Move the file away or use `co -f`.
- Use `co -f -l file` to throw away your edits and start again from the last revision.

## Command reference

An option written `-r[rev]` means the revision is optional and has no space after the flag. A revision can be a number such as `1.3` or a symbolic name such as `REL_1`.

### ci: check in

| Option | Meaning |
| --- | --- |
| `-u` | Check in, then check out a read-only copy |
| `-l` | Check in, then check out a locked, writable copy |
| `-m"msg"` | Log message (otherwise RCS prompts) |
| `-t-"text"` / `-tfile` | Description of the file, on first check-in |
| `-r[rev]` | Check in as this revision, for example `-r2` makes 2.1 |
| `-f` | Force a revision even if nothing changed |
| `-nNAME` / `-NNAME` | Give the new revision a symbolic name (`-N` moves an existing name) |
| `-sSTATE` | Set the state (default `Exp`), for example `Stab` |
| `-q` | Quiet |
| `-M[rev]` | Set the working file's modification time to the revision date |
| `-i` | Only for first check-in, error if history exists |
| `-d[date]`, `-wLOGIN` | Set date or author. The date may not precede the previous revision |

### co: check out

| Option | Meaning |
| --- | --- |
| `-l[rev]` | Check out and lock for editing |
| `-u[rev]` | Check out and release your lock |
| `-r[rev]` | Check out this revision (read-only unless `-l`) |
| `-p[rev]` | Print to standard output, no working file written |
| `-f[rev]` | Overwrite a writable working file without asking |
| `-j rev1:rev2` | Merge the changes from rev1 to rev2 into the checked-out file |
| `-d"date"` | Latest revision on or before this date, for example `-d"2026/12/09 12:00"` |
| `-sSTATE`, `-wLOGIN` | Latest revision with this state or author |
| `-kSUBST` | Keyword mode: `kv` (default), `kvl`, `k`, `v`, `o`, `b` |
| `-M[rev]`, `-q` | Set file time to revision date, quiet |

### rcs: administer

| Command | Meaning |
| --- | --- |
| `rcs -i -t-"desc" file` | Create an empty history without checking in |
| `rcs -l[rev] file` / `rcs -u[rev] file` | Lock / unlock a revision |
| `rcs -U file` / `rcs -L file` | Non-strict / strict locking |
| `rcs -nNAME:rev file` | Give revision a symbolic name. `-nNAME:` names the head |
| `rcs -NNAME:rev file` | Same, overwriting an existing name |
| `rcs -nNAME file` | Delete a symbolic name |
| `rcs -m1.2:"new msg" file` | Change a log message |
| `rcs -o1.2 file` | Delete (outdate) a revision. Destroys history |
| `rcs -sSTATE:rev file` | Set a revision's state |
| `rcs -b[rev] file` | Set the default branch |
| `rcs -aLOGIN,...` / `rcs -e[LOGIN]` | Add to / remove from the access list |
| `rcs -kSUBST file` | Set the default keyword mode, for example `-kb` for binary |

### rlog: history

| Option | Meaning |
| --- | --- |
| (none) | Full history with log messages |
| `-h` | Header only: head, locks, symbolic names |
| `-t` | Header plus the file description |
| `-R` | Only the file name, handy with `-L` |
| `-L` | Only files that are locked |
| `-l[LOGIN]` | Only revisions locked by this user |
| `-r[revs]` | Only these revisions, for example `-r1.2:1.4` |
| `-d"dates"` | Only revisions in a date range, for example `-d">2026/01/01"` |
| `-sSTATES`, `-wLOGINS` | Filter by state or author |
| `-N` | Do not print symbolic names |

### rcsdiff, rcsmerge, rcsclean, ident

| Command | Meaning |
| --- | --- |
| `rcsdiff file` | Working file vs the latest revision |
| `rcsdiff -r1.1 -r1.3 file` | Revision vs revision |
| `rcsdiff -u file` / `-c` | Unified or context format |
| `rcsmerge -r1.2 -r1.2.1.1 file` | Apply the changes from 1.2 to 1.2.1.1 onto the working file |
| `rcsmerge -p ...` | Print the merge result instead of writing the file |
| `rcsclean file` | Delete the working file if unchanged |
| `rcsclean -n file` | Dry run: show what would be removed |
| `rcsclean -u file` | Also unlock the file if unchanged |
| `ident file` | List the RCS keyword strings embedded in a file, including binaries |

`rcsdiff` exits 0 for no differences, 1 for differences, 2 for trouble, like `diff`, which makes it easy to use in scripts.

## Revisions, names and branches

### Revision numbers

| Number | Meaning |
| --- | --- |
| `1.1`, `1.2`, `1.3` | Trunk revisions. Each check-in adds one |
| `2.1` | Created by `ci -r2 file`, a way to mark a major version |
| `1.2.1.1` | First revision on the first branch that starts at 1.2 |
| `1.2.1.2` | Second revision on that branch |

```text
1.1 --- 1.2 --- 1.3 --- 1.4        (trunk)
          \
           1.2.1.1 --- 1.2.1.2     (branch from 1.2)
```

### Symbolic names (tags)

```bash
rcs -nREL_1: file          # name the latest revision REL_1
rcs -nREL_1:1.2 file       # name revision 1.2
rcs -NREL_1:1.3 file       # move an existing name to 1.3
co -rREL_1 file            # check out by name
rcs -nREL_1 file           # delete the name
rcs -nREL_1: RCS/*,v       # tag every file in the project at its latest revision
co -rREL_1 RCS/*,v         # check out the whole project as it was at REL_1
```

### Make a branch and merge it back

Use a branch when you need to fix an old release while the trunk keeps moving.

```bash
rm -f file                     # co refuses to overwrite a writable file
co -l -r1.2 file               # lock revision 1.2 and check it out
vim file
ci -u -m"Fix on old release" file     # creates 1.2.1.1

co -l file                     # back to the trunk head
rcsmerge -r1.2 -r1.2.1.1 file # bring the branch's changes into the working file
# or in one step: co -l -j1.2:1.2.1.1 file
ci -u -m"Merge branch 1.2.1" file
```

### Merge conflicts

When both sides changed the same lines, `rcsmerge` exits with status 1, warns "conflicts during merge", and writes markers into the file:

```text
<<<<<<< file
your version
=======
other version
>>>>>>> 1.2.1.2
```

Edit the file to keep the right text, remove the markers, then check it in.

### Gotchas

- If you already hold a lock on 1.3 and also run `co -l -r1.2`, you now hold two locks. Later `ci` and `co -l` fail with "multiple revisions locked; please specify one". Release the extra lock first with `rcs -u1.3 file`.
- `co -r1.2.1.1` says "no side branches present for 1.2" until a branch has actually been checked in.
- Branches get heavy quickly in RCS, which has no whole-project view. If you branch often, use Git instead.

## Keywords and locking

### Keyword substitution

Put a keyword such as `$Id$` in a file. On every checkout RCS expands it, for example to `$Id: notes.txt,v 1.2 2026/12/09 11:58:41 root Exp $`. The file then carries its own revision, date and author.

| Keyword | Expands to |
| --- | --- |
| `$Id$` | File name, revision, date, author, state. The most useful one |
| `$Revision$` | Revision number |
| `$Date$`, `$Author$`, `$State$` | Check-in date and time, author, state |
| `$RCSfile$`, `$Source$` | File name only, full path of the `,v` file |
| `$Header$` | Like `$Id$` with the full `,v` path |
| `$Locker$` | Who holds the lock, if anyone |
| `$Name$` | Symbolic name used in the checkout |
| `$Log$` | The log message of every revision, appended into the file itself |

Use `ident file` to list the keyword strings in any file, including compiled programs.

`$Log$` grows the file with each check-in and often causes merge conflicts, because every branch adds lines at the same place. Prefer `$Id$` and read history with `rlog`.

| Mode | Flag | Result |
| --- | --- | --- |
| Default | `-kkv` | Keyword and value: `$Id: ... $` |
| With locker | `-kkvl` | Like default, plus the locker name |
| Keyword only | `-kk` | `$Id$` |
| Value only | `-kv` | Just the text, no dollar signs. Good for generated output |
| Old value | `-ko` | No substitution at all |
| Binary | `-kb` | No substitution and no line-ending changes. Use for images and other non-text files |

Set a permanent mode for a file with `rcs -kb file`.

### Locking

- **Strict locking** is the default. Nobody, even the owner of the files, can check in a revision without first locking it. This is why `ci` says "no lock set by USER" if you edited without `co -l`.
- **Non-strict locking** (`rcs -U file`) lets the file's owner check in without a lock. Others still need one. Use `rcs -L file` to return to strict.
- Only one lock can exist on a revision. If a colleague holds the lock, `co -l` reports it and refuses.
- `rlog -L -R RCS/*,v` lists every locked file in the project. `rlog -h file` shows who holds the lock.
- To release your own lock without checking in: `rcs -u file`.
- To break someone else's lock, `rcs -u file` asks for confirmation and a message and notifies them. Use it only after you have asked them. I did not test this prompt here, so check `man rcs` on your system.

### Shared project directory

Make `RCS/` group-writable and use a shared Unix group, so all users can create and update `,v` files. RCS records the Unix login of whoever runs `ci` as the author.

## Recipes

All commands in this section were run successfully in a test directory with RCS 5.10.1.

### Everyday tasks

| Task | Commands |
| --- | --- |
| Put existing files under RCS | `mkdir RCS`, then `ci -u -t-"desc" -m"Initial" *.txt` |
| Check in several files with one message | `ci -u -m"Update docs" a.txt b.txt` |
| Review changes before check-in | `rcsdiff -u file` |
| Compare two revisions | `rcsdiff -u -r1.1 -r1.3 file` |
| See history | `rlog file`, or `rlog -h file` for just the header |
| See one revision's message | `rlog -r1.2 file` |
| See revisions after a date | `rlog -d">2026/01/01" file` |
| See what a colleague changed | `rlog -wLOGIN file` |
| List locked files | `rlog -L -R RCS/*,v` |
| Clean up unchanged working files | `rcsclean`, preview first with `rcsclean -n` |

### Undo and recovery

| Situation | Commands |
| --- | --- |
| Throw away my edits and restart from the last revision | `co -f -l file` |
| Look at an old version without touching the working file | `co -p -r1.2 file > /tmp/old.txt` |
| Go back to an old version as a new revision | `co -l file`, then `co -p -r1.1 file > file`, then `ci -u -m"Revert to 1.1" file` |
| Edited a read-only file without a lock | `rcs -l file`, then `ci -u -m"msg" file` |
| Typo in a log message | `rcs -m1.2:"Corrected message" file` |
| Check-in made with the wrong date or author | Not changeable later with `ci`. Fix on the next revision. `ci -d` cannot set a date before the previous revision |
| Deleted my working file by accident | `co file` or `co -l file` |
| Deleted a revision I need | Restore the `,v` file from your backup. `rcs -o` is permanent |

### Releases

```bash
rcs -nREL_1_0: RCS/*,v      # tag every file at its latest revision
co -rREL_1_0 RCS/*,v        # later: get the whole project at that tag
rlog -h file | sed -n '/symbolic/,/keyword/p'   # list the tags on a file
```

### Remove old revisions (careful, permanent)

```bash
rcs -o1.1 file              # delete revision 1.1
rcs -o1.2:1.4 file          # delete a range (inclusive), only if nothing else depends on it
```

Back up `RCS/` first and check with `rlog` afterwards.

### Scripting

```bash
rcsdiff -q file || echo "file changed"      # exit status 1 means differences
ci -q -u -m"Automated snapshot" file       # quiet check-in
export RCSINIT="-q"                         # make everything quiet
```

### Move or rename a file

```bash
mv RCS/old.txt,v RCS/new.txt,v
mv old.txt new.txt
```

Rename the history file and the working file together.

## Troubleshooting, RCS vs Git, and a learning path

### Messages you will see

| Message | Cause | Fix |
| --- | --- | --- |
| `ci: ... no lock set by USER` | You edited without locking | `rcs -l file`, then `ci -u -m"msg" file`. Next time start with `co -l` |
| `ci: ... no lock set by USER for revision 1.3` | You gave `-r` but hold no lock on that revision | Lock it first: `rcs -l1.3 file` |
| `co: writable file exists; checkout aborted` | A writable working file is in the way | Move it, or `co -f -l file` to overwrite it |
| `file is unchanged; reverting to previous revision` | Nothing changed since the last check-in | Normal. Use `ci -f` only if you really want an empty revision |
| `multiple revisions locked by USER; please specify one` | You hold two or more locks | `rcs -u1.3 file` to release one, then retry |
| `no side branches present for 1.2` | The branch you asked for does not exist | Check numbers with `rlog -h file` and `rlog file` |
| `Date ... precedes ... in revision` | `ci -d` was given a date before the previous revision | Use a later date, or omit `-d` |
| `warning: conflicts during merge` | `rcsmerge` found overlapping edits | Fix the `<<<<<<<` markers in the file and check in |
| Working file vanished after `ci` | You used `ci` without `-u` or `-l` | `co file` brings it back |

### RCS or Git?

|  | RCS | Git |
| --- | --- | --- |
| Scope | One file at a time | Whole project in one commit |
| Collaboration | Shared directory with locks | Clones, branches, remotes, pull requests |
| Branching and merging | Possible but clumsy | Central feature |
| Setup | `mkdir RCS`, nothing else | `git init` and a bit of learning |
| Best for | Config files, scripts, a few documents, legacy projects that already use it | Software projects and anything with several contributors |

Use RCS where you are told to, or for small private files. For anything shared or multi-file, Git is the better tool.

### Learning path

1. **Week 1: the cycle.** Practise `co -l`, edit, `rcsdiff`, `ci -u -m`, `rlog` on a throwaway file until it is automatic.
2. **Week 2: look back.** Use `rlog` filters, `rcsdiff -r` between revisions, `co -p -r` to view old versions, and symbolic names for releases.
3. **Week 3: recover and clean.** Practise `co -f -l`, reverting to an older revision, `rcsclean`, and fixing log messages with `rcs -m`.
4. **Week 4: branches and keywords.** Make a branch, merge it back with `rcsmerge`, resolve a conflict on purpose, and add `$Id$` to a file.

Tip: practise in a copy of a real directory, for example `cp -r project /tmp/rcs-practice`, so mistakes cost nothing.
