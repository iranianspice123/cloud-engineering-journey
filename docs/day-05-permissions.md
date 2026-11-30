# Day 5: Changing Permissions with chmod

> Written so a complete beginner can follow along on their own machine.

**Time needed:** about 1 hour
**Cost:** £0 (nothing runs in the cloud today)
**Works on:** macOS. Also works on Linux.

---

## What you'll learn

| Thing | In one line |
|---|---|
| `ls -l` | Shows a file's permissions (who can do what) |
| `ls -ld` | Shows the permissions of a folder itself, not what's inside it |
| `rwx` | Read, write and run (or enter, for a folder) |
| `chmod` | Changes permissions |
| Permission numbers | A short way to write permissions, such as `700` or `600` |

## Why this matters for cloud engineering

Your computer holds keys that unlock your cloud accounts, in folders like `~/.aws` and `~/.ssh`. If other people (or other programs) can read them, your accounts are at risk. Some tools, like SSH, even refuse to work if a key is too open.

---

## Step 1: Read permissions with `ls -l`

Make a practice file:

```bash
mkdir -p ~/lab/day5 && cd ~/lab/day5
echo "practice" > notes.txt
ls -l notes.txt
```

You'll see something like:

```
-rw-r--r--  1  your-name  staff  9  Nov 30 10:00  notes.txt
```

The first part, `-rw-r--r--`, is the permissions. Read it like this:

```
-    rw-    r--    r--
│    YOU    GROUP  EVERYONE ELSE
└── - = file, d = folder
```

| Letter | Meaning |
|---|---|
| `r` | Read (open and look) |
| `w` | Write (change) |
| `x` | Run a file, or enter a folder |
| `-` | Not allowed |

Real-life example: a house key. **Read** lets you look through the window, **write** lets you move the furniture, **x** lets you walk through the door.

---

## Step 2: Check a folder with `ls -ld`

```bash
ls -l ~/lab
ls -ld ~/lab
```

| Command | What it shows |
|---|---|
| `ls -l ~/lab` | The things **inside** the folder |
| `ls -ld ~/lab` | The folder **itself** (`-d` = "directory", meaning folder) |

Real-life example: `ls -l` is looking at the boxes in a cupboard. `ls -ld` is checking whether the cupboard door is locked.

---

## Step 3: Permission numbers

Each letter has a number. Add them up for each group.

| Letter | Number |
|---|---|
| `r` | 4 |
| `w` | 2 |
| `x` | 1 |
| `-` | 0 |

So `rwx` = 4 + 2 + 1 = **7**, `rw-` = 4 + 2 = **6**, and `r--` = **4**.

Three numbers make one setting: **you**, then **group**, then **everyone else**.

| Number | Letters | Plain English | Common use |
|---|---|---|---|
| `700` | `rwx------` | Only you can open, read and change it | Secret folders like `~/.aws` and `~/.ssh` |
| `600` | `rw-------` | Only you can read and change it | Private keys, like `~/.ssh/id_ed25519` |
| `755` | `rwxr-xr-x` | You do everything, others can look and enter | Normal folders and scripts |
| `644` | `rw-r--r--` | You change it, others can read it | Normal files, and public keys (`.pub`) |

---

## Step 4: Change permissions with `chmod`

```bash
chmod 600 notes.txt
ls -l notes.txt
```

| Part | Meaning |
|---|---|
| `chmod` | **ch**ange **mod**e (mode = permissions) |
| `600` | The new setting: only you can read and change it |
| `notes.txt` | The file to change |

You should now see `-rw-------`.

**Tip:** if `chmod` prints nothing, it worked. In the terminal, no news is usually good news. Always check with `ls -l` afterwards.

### Challenge

Make the folder `~/lab/day5` open only to you, then check it.

<details>
<summary>Stuck? Click for the answer</summary>

```bash
chmod 700 ~/lab/day5
ls -ld ~/lab/day5
```

You should see `drwx------`.

</details>

---

## Step 5: Check your own setup

Look at your secret folders. These commands show **names and permissions only**, never what's inside the files.

```bash
ls -ld ~/.aws ~/.ssh
ls -l ~/.ssh
```

`No such file or directory` just means you don't have that folder yet. That's fine.

Compare what you see with this table:

| Path | Should be | Fix if not |
|---|---|---|
| `~/.aws` | `drwx------` | `chmod 700 ~/.aws` |
| `~/.ssh` | `drwx------` | `chmod 700 ~/.ssh` |
| `~/.ssh/id_ed25519` (private key) | `-rw-------` | `chmod 600 ~/.ssh/id_ed25519` |
| `~/.ssh/id_ed25519.pub` (public key) | `-rw-r--r--` | `chmod 644 ~/.ssh/id_ed25519.pub` |

> **Never** use `cat` on files in `~/.aws`, and never paste their contents anywhere, including chat apps or forums.

---

## Day 5 checklist

- [ ] I can read `-rw-r--r--` and `drwx------` in plain English
- [ ] I know the difference between `ls -l` and `ls -ld`
- [ ] I can work out a number like `640` from `r = 4`, `w = 2`, `x = 1`
- [ ] I've used `chmod` and checked the result with `ls -l`
- [ ] My secret folders and keys have safe permissions

## Lessons learned

- **Secrets should be "only me".** Use `700` for secret folders and `600` for private keys.
- **No output often means success.** But check anyway.
- **Look at names, not contents.** You can check a secret file's permissions without opening it.

New word or command you don't recognise? See the [Commands and Jargon Reference](reference.md).
