# Day 8: Repeating Work with `for` Loops

> Written so a complete beginner can follow along on their own machine.

**Time needed:** about 1 to 1.5 hours
**Cost:** £0 (nothing runs in the cloud today)
**Works on:** macOS with zsh. Also works on Linux, but the `read "folder?..."` line in Step 4 is zsh only (see Common problems).
**Before you start:** finish Day 7, so you know `read`, `if` and `-f` / `-d`.

---

## What you'll learn

| Thing | In one line |
|---|---|
| `for` / `do` / `done` | Run the same commands once for each item in a list |
| `*.sh` | Matches every file ending in `.sh` in a folder |
| `"$folder"/*` | Matches everything inside the folder someone typed |
| `-x` | Checks whether a file can be run |
| `chmod -x` | Removes the "can run" permission |
| `read "var?question"` | zsh shortcut: ask a question and save the answer in one line |

## Why this matters for cloud engineering

Cloud engineers rarely deal with one thing at a time. You might have 20 servers, 50 storage buckets or 200 log files. Typing the same command 20 times is slow and easy to get wrong. A loop does it for you, the same way every time.

| Practice version (today) | Real version (later) |
|---|---|
| `for name in Alice Bob Cara` | Loop over a list of server names |
| `for file in "$folder"/*` | Loop over every log file in a folder |
| `if [ -x "$file" ]` | Check each server is running, and report the ones that aren't |

---

## Step 1: Your first loop

Type this straight into the terminal:

```bash
for name in Alice Bob Cara; do echo "Hello $name"; done
```

You should see:

```
Hello Alice
Hello Bob
Hello Cara
```

| Part | Meaning |
|---|---|
| `for name` | Make a box called `name` |
| `in Alice Bob Cara` | The list of items. Each one goes into the box in turn |
| `; do` | Start of the work to repeat |
| `echo "Hello $name"` | The work. Runs once for each item |
| `; done` | End of the work |

Real-life example: a teacher taking the register. They go down the list, call each name once, and stop when they reach the bottom.

Now add a fourth name:

```bash
for name in Alice Bob Cara Dev; do echo "Hello $name"; done
```

Four names, four lines. The loop runs **once per item, then stops**. It doesn't keep going forever, and it doesn't keep checking for new items.

---

## Step 2: Loop over files

Move into your scripts folder and try:

```bash
cd ~/lab/scripts
for file in *.sh; do echo "Found: $file"; done
```

You'll see something like:

```
Found: check.sh
Found: greet.sh
Found: hello.sh
```

| Part | Meaning |
|---|---|
| `*.sh` | "Every file ending in `.sh` in this folder". The shell builds the list for you |
| `file` | The box. Holds one file name each time round |
| `$file` | Open the box and use the name inside |

`*` is called a **wildcard**. It means "anything". So `*.sh` means "anything, followed by `.sh`".

Real-life example: instead of reading out every name, the teacher says "everyone in the red group". The list is worked out for you.

### Common mistake

| You typed | What happened |
|---|---|
| `echo "Found: $"` | You left out the box name, so the loop prints `Found: $` (or blank) for every file |
| `echo "Found: $files"` | Typo. `files` is a different, empty box, so you get `Found:` with nothing after it |

The name after `for` and the name after `$` must match exactly.

---

## Step 3: A new check, `-x`

On Day 7 you used `-f` (is it a file?) and `-d` (is it a folder?). Today's check is `-x`: **can I run it?**

It's easy to mix `-x` up with `chmod`, because both use the letter `x`. They do very different jobs:

| Command | What it does | Changes anything? |
|---|---|---|
| `[ -x hello.sh ]` | Asks "can this be run?" | No, it only looks |
| `chmod +x hello.sh` | Gives the "can run" permission | Yes |
| `chmod -x hello.sh` | Takes the "can run" permission away | Yes |

Real-life example: `[ -x ]` is a bouncer checking your ticket. `chmod +x` is the box office giving you a ticket. `chmod -x` is the box office taking it back.

Try the check on its own:

```bash
if [ -x hello.sh ]; then echo "runnable"; else echo "not runnable"; fi
```

---

## Step 4: Build `check-runnable.sh`

Now put a loop and an `if` together. The script asks for a folder, then checks every item in it.

```bash
cd ~/lab/scripts
touch check-runnable.sh
chmod +x check-runnable.sh
code check-runnable.sh
```

Paste this and save:

```bash
#!/bin/zsh
read "folder?Which folder? "
for file in "$folder"/*; do
  if [ -x "$file" ]; then
    echo "$file is runnable"
  else
    echo "$file is not runnable"
  fi
done
```

| Line | Meaning |
|---|---|
| `#!/bin/zsh` | Run with zsh. Needed because of the next line |
| `read "folder?Which folder? "` | zsh shortcut: show the question after `?`, save the answer in `folder` |
| `for file in "$folder"/*` | For every item inside that folder |
| `if [ -x "$file" ]` | Can this item be run? |
| `echo ...` | Say yes or no |
| `fi` | Ends the `if` |
| `done` | Ends the loop |

Notice the shape: the `if` sits **inside** the loop, so the check happens once for every item.

```
for ...          <- start of loop
  if ...         <- start of check
  else
  fi             <- end of check
done             <- end of loop
```

Run it and type the full path to your scripts folder (remember from Day 7 that `read` doesn't understand `~`):

```
check-runnable.sh
Which folder? /Users/your-name/lab/scripts
/Users/your-name/lab/scripts/check-runnable.sh is runnable
/Users/your-name/lab/scripts/check.sh is runnable
/Users/your-name/lab/scripts/greet.sh is runnable
/Users/your-name/lab/scripts/hello.sh is runnable
```

### How the pattern grew

| Version | What it loops over |
|---|---|
| `*.sh` | `.sh` files in the folder you're **standing in** |
| `"$folder"/*.sh` | `.sh` files in the folder you **typed** |
| `"$folder"/*` | **Everything** in the folder you typed, files and folders |

With `*`, folders show up too. On a folder, `x` doesn't mean "run". It means **you're allowed to go inside**. So most folders will say "runnable". That's normal.

Real-life example: `x` on a file is the key to start the car. `x` on a folder is the key to open the front door.

---

## Step 5: Test the `else` branch

Every file so far says "runnable". To be sure the `else` part works, make one file not runnable on purpose:

```bash
chmod -x hello.sh
check-runnable.sh
```

Now `hello.sh` should say `is not runnable`.

Put it back afterwards, and check with `ls -l`:

```bash
chmod +x hello.sh
ls -l hello.sh
```

You should see `-rwxr-xr-x`. The `x`s are back.

**Habit to keep:** whenever you write an `if`, test both the "yes" and the "no" path. Code that has never run can still be broken.

---

## Step 6: Your turn, from a blank page

Close the file and don't look at it. Write this one yourself.

**Task:** make `list-files.sh` that asks "Which folder?", then loops over everything in it and prints `file: <name>` for files and `folder: <name>` for folders.

**Hint:** use `-f` from Day 7. The shape is:

```bash
#!/bin/zsh
read "___?___"
for ___ in "$___"/*; do
  if [ ___ "$___" ]; then
    echo "file: ___"
  else
    echo "folder: ___"
  fi
done
```

Don't forget `chmod +x`.

**Test it** with the full path to `~/lab`. You should see `folder:` next to `scripts`.

<details>
<summary>Click for one possible answer</summary>

```bash
#!/bin/zsh
read "folder?Which folder? "
for item in "$folder"/*; do
  if [ -f "$item" ]; then
    echo "file: $item"
  else
    echo "folder: $item"
  fi
done
```

</details>

---

## Common problems

| What you saw | What's going on | Fix |
|---|---|---|
| Script still says "permission denied" after adding `chmod +x` **inside** the script | The script has to be runnable **before** it can run any line in it, so a `chmod` inside can never help | Run `chmod +x name.sh` in the terminal |
| `unmatched "` | A missing closing quote somewhere. The line number is where zsh **gave up looking**, often the last line, not where the mistake is | Check every `"` has a partner, starting from the top |
| `no matches found: greet.sh/*.sh` | You typed a file name when the script asked for a folder | Type a folder path |
| `not a valid identifier` next to `read` | `read "folder?..."` is zsh only. bash doesn't understand it | Use `#!/bin/zsh`, or in bash use `read -p "Which folder? " folder` |
| `no matches found: ~/lab/*` | `read` saves `~` as plain text, not your home folder | Type the full path, like `/Users/your-name/lab` |
| Expected the loop to keep running | `for` goes through the list once, then stops | That's correct. Run the script again for a fresh check |

---

## Day 8 checklist

- [ ] I ran a `for` loop over a list of names
- [ ] I looped over files with `*.sh`
- [ ] I can explain the difference between `[ -x ]`, `chmod +x` and `chmod -x`
- [ ] I built `check-runnable.sh` with an `if` inside a loop
- [ ] I tested the `else` branch with `chmod -x`, then put the permission back
- [ ] I wrote `list-files.sh` from scratch
- [ ] I can explain each line in my own words

## Lessons learned

- **`for` runs once per item, then stops.** It's a list, not a timer.
- **The box name must match.** `for file` needs `$file`, not `$` or `$files`.
- **`[ -x ]` only looks. `chmod` changes.**
- **`x` on a folder means "can go inside".**
- **Test both sides of every `if`.**
- **An error's line number is where the shell gave up**, not always where the mistake is.

New word or command you don't recognise? See the [Commands and Jargon Reference](reference.md).
