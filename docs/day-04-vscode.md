# Day 4: VS Code, Your Code Editor

> Written so a complete beginner can follow along on their own machine.

**Time needed:** about 1 hour
**Cost:** £0 (nothing runs in the cloud today)
**Works on:** macOS, Linux and Windows.

---

## What you'll learn

| Thing | In one line |
|---|---|
| VS Code | A free code editor from Microsoft |
| `code .` | Opens the current folder in VS Code from the terminal |
| Built-in terminal | A terminal inside VS Code, so you don't need to switch windows |
| Source Control | VS Code's view of your Git changes |
| Extensions | Add-ons that give VS Code extra features |

## Why this matters for cloud engineering

Terraform files, scripts and docs are all just text, and you'll edit a lot of them. A good editor shows mistakes as you type, lets you see Git changes side by side, and keeps your terminal in the same window.

---

## Step 1: Install VS Code and check the `code` command

If you don't have it yet, install it with Homebrew:

```bash
brew install --cask visual-studio-code
```

| Part | Meaning |
|---|---|
| `brew install` | Install something with Homebrew |
| `--cask` | It's a normal app with windows, not just a terminal tool |

Then check the terminal can find it:

```bash
which code
```

`/opt/homebrew/bin/code` means Homebrew set it up. If you see `code not found`, open VS Code, press `Cmd + Shift + P`, type **shell command** and choose **Install 'code' command in PATH**.

---

## Step 2: Open a project from the terminal

```bash
cd ~/projects/my-repo
code .
```

| Part | Meaning |
|---|---|
| `cd ~/projects/my-repo` | Move into your project folder |
| `code` | Start VS Code |
| `.` | "This folder" |

VS Code opens the whole project, not just one file. The files appear in the **Explorer** on the left.

---

## Step 3: Use the built-in terminal

Press **Ctrl + `** (the key above Tab) to open a terminal at the bottom of VS Code.

It works just like the normal Terminal, and it starts in your project folder. Try:

```bash
pwd
git status
```

---

## Step 4: Git in VS Code

Click the **Source Control** icon on the left (it looks like a branch).

| What you see | Meaning |
|---|---|
| **M** next to a file | **M**odified: changed since the last commit |
| **U** next to a file | **U**ntracked: a new file Git isn't saving yet |
| Click a file | Shows the old and new versions side by side |
| Curved arrow (Discard Changes) | Throws away edits you haven't committed. There's no undo, so be careful. |

**Try it:** add a line to any file, save it, and look at Source Control. Then click the file to see the change highlighted.

---

## Step 5: Manage extensions from the terminal

```bash
code --list-extensions
```

This lists the add-ons you've installed.

| Command | What it does |
|---|---|
| `code --list-extensions` | Lists your extensions |
| `code --install-extension <name>` | Installs one |
| `code --help` | Shows every option |

Useful ones for this guide:

| Extension | What it helps with |
|---|---|
| `hashicorp.terraform` | Colours and checks Terraform files |
| `timonwong.shellcheck` | Spots mistakes in shell scripts |
| `github.vscode-github-actions` | Helps with GitHub Actions files |

---

## Day 4 checklist

- [ ] `which code` shows where VS Code's command lives
- [ ] I can open a project with `code .`
- [ ] I can open the built-in terminal with Ctrl + `
- [ ] I can see changed files and their differences in Source Control
- [ ] I can list my extensions from the terminal

## Lessons learned

- **Read the output, even when it worked.** A "1 deletion" in a commit summary can reveal a line you removed by mistake.
- **Look at the changes before you commit.** The side-by-side view makes mistakes easy to spot.
- **Discard Changes has no undo.** Only use it when you're sure.

New word or command you don't recognise? See the [Commands and Jargon Reference](reference.md).

## Next: Day 5, changing permissions

Use `chmod` to lock down your secret files and folders.
