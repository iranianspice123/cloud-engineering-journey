# Day 3: PATH, Duplicates and Aliases

> Written so a complete beginner can follow along on their own machine.

**Time needed:** about 1 hour
**Cost:** £0 (nothing runs in the cloud today)
**Works on:** macOS with Homebrew installed (see Day 1).

---

## What you'll learn

| Thing | In one line |
|---|---|
| PATH | The list of folders your terminal checks when you type a command |
| `which -a` | Shows every copy of a command the terminal can find |
| Backup | A safe copy of a file before you change it |
| Alias | A short nickname for a longer command |
| `source` | Reloads your settings without closing Terminal |

## Why this matters for cloud engineering

When a tool behaves strangely, the cause is often that the terminal is running a different copy than you think. Knowing how PATH works helps you fix that. Aliases save you typing on the commands you run all day, like `git status`.

---

## Step 1: Spot a duplicate in PATH

```bash
which -a brew
```

| Part | Meaning |
|---|---|
| `which` | Shows where a command lives |
| `-a` | Shows **all** the places, not just the first |

One line is normal. **Two of the same line** means Homebrew has been added to PATH twice.

Real-life example: having the same contact saved twice in your phone. It still works, but it's messy and can cause confusion later.

You can also look at PATH itself:

```bash
echo $PATH
```

The folders are separated by `:`. Look for `/opt/homebrew/bin` appearing more than once.

---

## Step 2: Find the cause

On a Mac, two common things add Homebrew to PATH:

| Where | What it does |
|---|---|
| `/etc/paths.d/homebrew` | A system file that adds Homebrew for every user |
| `eval "$(/opt/homebrew/bin/brew shellenv)"` in `~/.zprofile` | The line the Homebrew installer asks you to add |

If you have both, you get a duplicate. Check with:

```bash
ls /etc/paths.d
cat ~/.zprofile
```

---

## Step 3: Fix it

**1. Back up first.** Always make a copy before changing a system file.

```bash
cp /etc/paths.d/homebrew ~/homebrew-paths.backup
```

| Part | Meaning |
|---|---|
| `cp` | Copy |
| `/etc/paths.d/homebrew` | The file to copy |
| `~/homebrew-paths.backup` | Where to put the copy (your home folder) |

**2. Remove the extra file.**

```bash
sudo rm /etc/paths.d/homebrew
```

| Part | Meaning |
|---|---|
| `sudo` | Run as administrator. It asks for your Mac password. |
| `rm` | Remove (delete). There's no bin, so check the path carefully. |

**3. Stop duplicates coming back.** Open `~/.zprofile`:

```bash
nano ~/.zprofile
```

Add this line at the very end, then save (`Ctrl + O`, Enter) and exit (`Ctrl + X`):

```
typeset -U path
```

`typeset -U path` tells zsh to keep only one copy of each folder in PATH (`-U` = unique).

**4. Check it worked.** Close Terminal, open a new window, then run:

```bash
which -a brew
```

You should now see just one line.

---

## Step 4: Add aliases

An alias is a nickname for a longer command. Real-life example: saving a contact as "Mum" instead of typing the full number every time.

```bash
echo "alias gs='git status'" >> ~/.zshrc
echo "alias ga='git add'" >> ~/.zshrc
echo "alias gl='git log --oneline'" >> ~/.zshrc
source ~/.zshrc
```

| Part | Meaning |
|---|---|
| `echo "..."` | Prints the text in quotes |
| `>>` | Adds the text to the **end** of the file |
| `~/.zshrc` | Your terminal settings file |
| `source ~/.zshrc` | Reloads the settings so the aliases work straight away |

> **Careful:** use `>>` (add to the end), never `>` (replace the whole file). One wrong character could wipe your settings.

Test them:

```bash
gs
gl
```

They should behave exactly like `git status` and `git log --oneline`.

---

## Day 3 checklist

- [ ] I can explain what PATH is in plain English
- [ ] I can use `which -a` to find every copy of a command
- [ ] I backed up a file before changing it
- [ ] `which -a brew` shows one line
- [ ] My aliases `gs`, `ga` and `gl` work

## Lessons learned

- **Back up before you change anything important.** It turns a mistake into a quick fix.
- **`>>` adds, `>` replaces.** One character makes a big difference.
- **`source` reloads settings** without restarting Terminal.

New word or command you don't recognise? See the [Commands and Jargon Reference](reference.md).

## Next: Day 4, VS Code

Set up a proper code editor and use Git from inside it.
