# Day 6: Your First Shell Script

> Written so a complete beginner can follow along on their own machine.

**Time needed:** about 1 hour
**Cost:** £0 (nothing runs in the cloud today)
**Works on:** macOS with zsh. Also works on Linux (use `#!/bin/bash` if you don't have zsh).

---

## What you'll learn

| Thing | In one line |
|---|---|
| `touch` | Makes an empty file |
| Shebang (`#!/bin/zsh`) | The first line of a script; says which program runs it |
| `echo` | Prints text on the screen |
| `$(date)` | Runs a command and drops its answer into your text |
| `chmod +x` | Makes a file runnable |
| `./`, `~` and relative paths | Different ways to point at a file |
| `PATH` | The list of folders your shell searches for commands |
| `~/.zshrc` and `source` | Your shell's settings file, and how to reload it |
| `tail` | Shows the last lines of a file |

## Why this matters for cloud engineering

Cloud engineers automate everything they do more than twice. Scripts are where that starts: setting up servers, checking costs, running backups. Knowing how scripts run, and how your shell finds commands, saves hours of "command not found" confusion later.

---

## Step 1: Make a home for your scripts

```bash
mkdir -p ~/lab/scripts
cd ~/lab/scripts
pwd
```

| Part | Meaning |
|---|---|
| `mkdir -p` | Make a folder, plus any missing parent folders |
| `cd` | Move into a folder |
| `pwd` | Print where you are now |

You should see `/Users/your-name/lab/scripts`.

---

## Step 2: Create an empty script file

```bash
touch hello.sh
ls -l
```

| Part | Meaning |
|---|---|
| `touch` | Make an empty file (like taking a blank sheet of paper) |
| `hello.sh` | The file name. `.sh` tells people it's a shell script |

You'll see something like:

```
-rw-r--r--  1  your-name  staff  0  Dec 2 12:46  hello.sh
```

There is **no `x`**, so the file can't be run yet. The `0` means it's empty.

---

## Step 3: Write the script

Open the file in VS Code (or any text editor):

```bash
code hello.sh
```

Paste these two lines, press Enter after the last one, and save:

```bash
#!/bin/zsh
echo "Hello! Today is $(date)"
```

| Line | Meaning |
|---|---|
| `#!/bin/zsh` | The "shebang". Tells your computer to run this file with zsh |
| `echo "..."` | Print the text between the quotes |
| `$(date)` | Run `date` and put its answer into the sentence |

Check it saved:

```bash
cat hello.sh
```

**Tip:** if you see a `%` straight after your last line, the file has no empty line at the end. It's harmless, but it's good habit to add one.

---

## Step 4: Make it runnable with `chmod +x`

```bash
chmod +x hello.sh
ls -l
```

| Part | Meaning |
|---|---|
| `chmod` | Change permissions (see Day 5) |
| `+x` | Add "can run" for everyone |

You should now see `-rwxr-xr-x`. Three `x`s: you, your group and everyone else can run it.

Real-life example: before, you could read the car manual. Now you have the key to start the engine.

---

## Step 5: Run it

```bash
./hello.sh
```

You should see something like:

```
Hello! Today is Wed Dec  2 12:54:06 GMT 2026
```

### Why the `./`?

When you type a command like `ls`, your shell doesn't search your whole computer. It only looks in a short list of folders called your **PATH**. Your scripts folder isn't on that list, so you have to point at the file yourself.

| You type | What happens |
|---|---|
| `hello.sh` | The shell searches PATH only, so you get "command not found" |
| `./hello.sh` | `.` means "this folder", so it runs the file right here |
| `~/lab/scripts/hello.sh` | The full address. Works from anywhere |

Any `/` in a command tells the shell "this is a path, don't search PATH". That's why `./` works.

### Common mistakes

| You typed | What went wrong |
|---|---|
| `./ hello.sh` | The space splits it into two words. The shell tries to run the folder `./` and says "permission denied" |
| `~/hello.sh` | `~` is your **home** folder, not the folder you're in. There's no `hello.sh` there |
| `cd hello.sh` | `cd` only goes into folders. `hello.sh` is a file, so you get "not a directory" |
| `scripts/hello.sh` | This is a **relative** path. It only works if you're standing in `~/lab` |

Real-life example: `~` is "my house". `.` is "the room I'm standing in". `scripts/hello.sh` is "go into the next room and get the file", which only works if that room is next to you.

### Challenge

From your home folder (`cd ~`), which of these runs your script?

a) `./hello.sh`
b) `lab/scripts/hello.sh`
c) `scripts/hello.sh`

<details>
<summary>Click for the answer</summary>

**b.** From `~`, the path `lab/scripts/hello.sh` leads straight to the file.

</details>

---

## Step 6: Look at your PATH

```bash
echo $PATH
```

You'll see a long line of folders joined by `:`. The important ones:

| Folder | What lives there |
|---|---|
| `/opt/homebrew/bin` | Tools Homebrew installed, like `git` |
| `/usr/bin` and `/bin` | Built-in commands, like `ls` and `cat` |

**Tip:** in zsh, lowercase `echo $path` shows the same list split by spaces. Uppercase `$PATH` works in every shell.

Is `~/lab/scripts` in the list? No. That's why `hello.sh` on its own says "command not found".

---

## Step 7: Add your scripts folder to PATH

Your settings live in `~/.zshrc`.

| Part of the name | Meaning |
|---|---|
| `~/` | It lives in your home folder |
| `.` at the start | Hidden file (`ls -a` shows it) |
| `zsh` | The shell it belongs to |
| `rc` | "Run commands": commands to run every time a new terminal opens |

Real-life example: it's your morning routine card. Every time you open a terminal, the shell follows it.

Add one line to the end of it. Copy this exactly:

```bash
echo 'export PATH="$HOME/lab/scripts:$PATH"' >> ~/.zshrc
```

| Part | Meaning |
|---|---|
| `export PATH=...` | Set PATH for this shell and anything it starts |
| `$HOME/lab/scripts:` | Put your folder at the front of the list |
| `$PATH` | Keep all the old folders after it |
| `>>` | **Add** to the end of the file |

> **Careful:** `>>` adds. A single `>` replaces the whole file and wipes your settings.

Check the line went in:

```bash
tail -3 ~/.zshrc
```

`tail` shows the end of a file, like skipping to the last page of a book. `-3` means the last 3 lines. Its twin, `head`, shows the start.

---

## Step 8: Reload and test

Your open terminal read `.zshrc` before you changed it. Tell it to read it again:

```bash
source ~/.zshrc
```

Now test from your home folder:

```bash
cd ~
hello.sh
```

It works from anywhere, with no `./` needed.

---

## Day 6 checklist

- [ ] I made a script with a shebang, `echo` and `$(date)`
- [ ] I used `chmod +x` and saw the `x` appear in `ls -l`
- [ ] I can explain `./`, `~` and relative paths
- [ ] I know what PATH is and why "command not found" happens
- [ ] I added a folder to PATH in `~/.zshrc` and reloaded it with `source`

## Lessons learned

- **A script is just a text file plus the `x` permission.**
- **"Command not found" usually means "not on your PATH".** Check with `echo $PATH`.
- **`>>` adds, `>` replaces.** Double-check before writing to a settings file.
- **Spaces matter.** `./hello.sh` and `./ hello.sh` are very different commands.

New word or command you don't recognise? See the [Commands and Jargon Reference](reference.md).
