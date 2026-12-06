# Cloud Engineering: A Hands-On Guide from Zero

A friendly, step-by-step guide to the skills a **junior Cloud Engineer** uses every day: the terminal, Git, **AWS**, **Terraform** and **automation**.

Every guide is written so you can follow along on your own computer. Each command is explained in plain English, with real-life examples, so you understand **why** it works and aren't just copying it.

---

## Who this is for

- Anyone starting out in cloud, whether from IT support, helpdesk or a completely different job
- People who learn best by **doing**
- People who want to understand what a command does before they run it

You don't need any cloud experience to start.

## How to use this guide

1. Start with **Day 1** and go in order. Each day builds on the one before.
2. Type the commands yourself. It sticks better than copying and pasting.
3. Read what the terminal says after each command. The answer (or the error) is usually right there.
4. Have a go at the **challenges** before you open the answers.
5. Stuck on a word or command? Look it up in the [Commands and Jargon Reference](docs/reference.md).

## Guides

| Day | Guide | What you'll learn |
|---|---|---|
| 1 | [Terminal, Permissions, Homebrew and jq](docs/day-01-terminal-homebrew-jq.md) | Moving around the terminal, reading file permissions, installing tools, working with JSON |
| 2 | [Git, GitHub and SSH](docs/day-02-git-github-ssh.md) | Commits, branches, pull requests, securing GitHub, SSH keys, `.gitignore` |
| 3 | [PATH, Duplicates and Aliases](docs/day-03-path-aliases.md) | How the shell finds programs, fixing a duplicate PATH entry, making shortcut commands with aliases |
| 4 | [VS Code, Your Code Editor](docs/day-04-vscode.md) | Opening projects from the terminal, the built-in terminal, Git in VS Code, managing extensions |
| 5 | [Changing Permissions with chmod](docs/day-05-permissions.md) | Reading `rwx`, permission numbers like `700` and `600`, locking down secret files |
| 6 | [Your First Shell Script](docs/day-06-first-script.md) | Writing and running a script, `chmod +x`, PATH and `~/.zshrc` |
| 7 | [Reading Input and Making Decisions](docs/day-07-input-and-if.md) | Asking for input with `read`, `if`/`else`/`fi`, checking files with `-f` and folders with `-d` |
| 8 | [Repeating Work with for Loops](docs/day-08-loops.md) | Looping over lists and files with `for`/`do`/`done`, checking if a file can run with `-x`, and the difference between `-x` and `chmod` |

More guides will be added over time.

## Extra pages

| Page | What's in it |
|---|---|
| [Commands and Jargon Reference](docs/reference.md) | Every command and term used so far, explained simply with examples |

## What's coming

| Stage | Focus |
|---|---|
| 1 | Linux, networking, Git and cloud basics |
| 2 | AWS: servers, storage, networking, users and security |
| 3 | Terraform: building cloud setups from code |
| 4 | Automation: Python, Bash, APIs and GitHub Actions |
| 5 | Docker, monitoring, logging and keeping things running |
| 6 | Bigger projects that bring it all together |

## The habits this guide teaches

| Habit | What it looks like |
|---|---|
| **Security first** | Secrets never go in Git. SSH keys have passphrases. 2FA is on everywhere. |
| **Watch the cost** | Budget alerts go on before you build anything in the cloud, and everything gets cleaned up afterwards. |
| **Check, don't assume** | After every change, check it worked (`git status`, `ls`, `terraform plan`). |
| **Understand before you run** | If you can't say what a command does, don't run it yet. |
| **Back up first** | Copy a file before you change it, so a mistake is easy to undo. |

## What you'll need

- A Mac (most steps also work on Linux)
- A few hours a week
- A free GitHub account
- An AWS account (from Stage 2). Early guides cost **£0**. Any guide that costs money says so at the start and shows you how to clean up.

## Repo layout

```
.
├── README.md            ← you are here
├── .gitignore           ← files Git must never save
└── docs/
    ├── day-01-...md     ← daily guides
    ├── day-02-...md
    ├── day-03-...md
    ├── day-04-...md
    ├── day-05-...md
    ├── day-06-...md
    ├── day-07-...md
    ├── day-08-...md
    └── reference.md     ← commands and jargon
```
