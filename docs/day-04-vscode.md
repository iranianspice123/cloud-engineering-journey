# Day 4: VS Code, your code editor

## Goal
Open a project in VS Code from the terminal and use Git inside it.

## 1. Check it's installed
```
which code
```
Shows where the `code` command lives. `/opt/homebrew/bin/code` means Homebrew installed it.

## 2. Open a project
```
cd ~/projects/cloud-engineering-journey && code .
```
`.` means "this folder". VS Code opens the whole project, not just one file.

## 3. Built-in terminal
Press **Ctrl + `** to open a terminal inside VS Code. It works just like the normal one.

## 4. Git in VS Code
- **Source Control** (branch icon on the left) shows changed files.
- **M** = Modified. Click a file to see old and new side by side.
- The curved arrow (Discard Changes) undoes edits you haven't committed.

## 5. Extensions from the terminal
```
code --list-extensions
```
Lists installed add-ons. `code --help` shows every option.

## Key lesson
Always read the output. A "1 deletion" in a commit summary can reveal a line you removed by mistake.