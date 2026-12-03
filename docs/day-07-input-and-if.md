# Day 7: Asking Questions and Making Decisions in Scripts

> Written so a complete beginner can follow along on their own machine.

**Time needed:** about 1 to 1.5 hours
**Cost:** £0 (nothing runs in the cloud today)
**Works on:** macOS with zsh. Also works on Linux (use `#!/bin/bash` if you don't have zsh).
**Before you start:** finish Day 6, so `~/lab/scripts` is on your PATH.

---

## What you'll learn

| Thing | In one line |
|---|---|
| `read` | Waits for the user to type something and saves it |
| Variables (`$name`) | Named boxes that hold a value |
| `if` / `then` / `else` / `fi` | Do one thing or another, depending on a check |
| `-d` | Checks whether a folder exists |
| `-f` | Checks whether a file exists |
| `/bin` | The folder where basic commands like `ls` live |

## Why this matters for cloud engineering

Real scripts have to make decisions. "If the backup folder exists, upload it, otherwise stop." "Which region should I use?" A script that checks before it acts is much safer than one that charges ahead and breaks something.

| Practice version (today) | Real version (later) |
|---|---|
| `read folder` | Ask which AWS region to use |
| `if [ -d "$folder" ]` | Check the backup folder exists before uploading |
| `ls "$folder"` | `aws s3 ls` to list cloud storage |

---

## Step 1: Ask a question with `read`

Create a new script:

```bash
cd ~/lab/scripts
touch greet.sh
chmod +x greet.sh
code greet.sh
```

Paste this and save:

```bash
#!/bin/zsh
echo "What's your name?"
read name
echo "Hello, $name!"
```

| Line | Meaning |
|---|---|
| `echo "What's your name?"` | Print the question |
| `read name` | Wait for typing, then save it in a box called `name` |
| `$name` | Open the box and use what's inside |

Real-life example: a waiter writes your order on a notepad (`read`), then reads it back to you later (`$name`).

Run it:

```bash
greet.sh
```

---

## Step 2: Make a decision with `if`

Add a second question that lists a folder, but only if the folder is real. Replace everything in `greet.sh` with:

```bash
#!/bin/zsh
echo "What's your name?"
read name
echo "Hello, $name!"
echo "Which folder should I look in?"
read folder
if [ -d "$folder" ]; then
  echo "Here are the files in $folder:"
  ls "$folder"
else
  echo "Sorry, $folder is not a valid directory."
fi
```

| Part | Meaning |
|---|---|
| `if [ ... ]; then` | Ask a yes/no question |
| `-d "$folder"` | "Is this a real folder?" (`d` for directory) |
| Quotes around `"$folder"` | Keep a folder name with spaces as one name |
| `else` | What to do if the answer is no |
| `fi` | `if` spelt backwards. Ends the check |

Think of `if` and `fi` as an opening and closing bracket. Anything after `fi` runs every time.

```bash
if [ "$eggs" = "yes" ]; then
  echo "Make an omelette"
else
  echo "Make toast"
fi
echo "Wash up"
```

Here "Wash up" always happens, because it comes after `fi`.

**Rules to remember:** spaces inside `[ ]`, `; then` after the question, and always close with `fi`. Forget `fi` and zsh reaches the end of the file still waiting, and shows an error.

---

## Step 3: The `~` surprise

Run `greet.sh` and type `~/lab` as the folder:

```
Which folder should I look in?
~/lab
Sorry, ~/lab is not a valid directory.
```

The folder exists, so why "not valid"?

When you type `~` at the prompt, zsh swaps it for your home folder before running the command. `read` doesn't do that. It saves exactly what you typed.

| You type | At the prompt it becomes | `read` saves |
|---|---|---|
| `~/lab` | `/Users/your-name/lab` | `~/lab` (as typed) |
| `$HOME/lab` | `/Users/your-name/lab` | `$HOME/lab` (as typed) |

Real-life example: writing "my house" on a parcel. You know where that is, but the postman doesn't.

Type the full path instead and it works:

```
/Users/your-name/lab
Here are the files in /Users/your-name/lab:
day1    scripts
```

**Optional fix:** add this line straight after `read folder` to swap a leading `~` for your home folder:

```bash
folder="${folder/#\~/$HOME}"
```

---

## Step 4: Peek inside `/bin`

```bash
ls /bin
```

`bin` is short for "binaries", which means ready-to-run programs. You'll spot `ls`, `cat`, `cp`, `mkdir`, `echo`, `chmod` and `zsh`. Even `[` is in there: it's the program doing your `if [ ... ]` checks.

That's also why the shebang says `#!/bin/zsh`: "run this script with the zsh program in `/bin`".

Just look. Don't change anything in `/bin`.

---

## Step 5: Your turn, from a blank page

Following steps is not the same as knowing them. Write this one yourself without copying.

**Task:** make `check.sh` that asks "Which file should I check?", then says whether the file exists.

**Hint:** use `-f` for a file (instead of `-d` for a folder). The shape is:

```bash
if [ ___ "___" ]; then
  echo "___"
else
  echo "___"
fi
```

Don't forget `chmod +x`, or you'll see "permission denied".

**Test it:**

| You type | Script should say |
|---|---|
| `greet.sh` | it exists |
| `banana.txt` | it does not exist |

<details>
<summary>Click for one possible answer</summary>

```bash
#!/bin/zsh
echo "Which file should I check?"
read file
if [ -f "$file" ]; then
  echo "$file exists."
else
  echo "$file does not exist."
fi
```

You never write `greet.sh` into the script. `-f` looks on the disk for whatever name you typed, like a librarian checking the shelf for the book you asked about.

</details>

---

## Day 7 checklist

- [ ] I used `read` to save what the user typed
- [ ] I wrote an `if` / `then` / `else` / `fi` check
- [ ] I know the difference between `-d` (folder) and `-f` (file)
- [ ] I can explain why `~/lab` fails inside `read`
- [ ] I wrote `check.sh` from scratch and both tests passed
- [ ] I can explain each line in my own words

## Lessons learned

- **`read` saves text exactly as typed.** It doesn't expand `~` or `$HOME`.
- **Every `if` needs a `fi`.**
- **Quote your variables:** `"$folder"`, not `$folder`.
- **New scripts need `chmod +x`** before they will run.
- **Write it yourself.** Copying feels quick, but writing from a blank page is what makes it stick.

New word or command you don't recognise? See the [Commands and Jargon Reference](reference.md).
