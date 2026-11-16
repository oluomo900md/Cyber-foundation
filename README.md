# Linux Fundamental Basics

## Overview
This repository documents my practical learning in Linux fundamentals
as part of my cybersecurity training. It covers accessing the Linux
Command Line Interface (CLI), basic commands, file management, and
secure file transfer.

## What I Learned

### 1. Accessing the Linux Command Line Interface (CLI)

Learned how to access the CLI locally through:
- Text login
- GNOME Menus (CentOS)
- GNOME Shell (Fedora)
- KDE (Kubuntu)

Learned how to access the CLI remotely through:
- SSH command, with the basic syntax: `ssh username@hostname`
- Graphical programs such as PuTTY, one of the most common tools to access the CLI

Also learned the difference between using my personal username on my own server vs using `git` as the username for GitHub.

### 2. Basic Commands
Learned how to use the following basic commands:
- `who` - Shows who is logged into the system
- `tty` - Shows the current terminal
- `hostname` - Shows the current hostname
- `file` - Identifies the type of a file
- `history` - Shows all previous commands, with `!` to execute a command directly from history

### 3. Getting Help in Linux
Learned how to get help around the system with:
- `man` - The go-to manual for command documentation
- `info` - Detailed info pages
- `--help` - Viewing syntax and options for a command
- `whatis` - Brief description of a command

Also learned how to interpret usage syntax and options used with commands.

### 4. Manipulating Files and Directories
Learned how to navigate and inspect the filesystem:
- `pwd` - Shows the current directory
- `ls` - Lists the contents of a directory, with useful options
- `cd` - Changes directory, using the concepts of absolute path and relative path

### 5. Reading Files
Learned how to read files with:
- `cat` - Concatenates files and prints to standard output
- `head` - Outputs the first 10 lines of a file by default
- `tail` - Outputs the last lines of a file
- `more` - Outputs one page at a time
- `less` - Like `more`, with additional features for navigation

### 6. Organizing Files
Learned how to organize files using:
- `touch` - Creates a file
- `mkdir` - Creates a directory
- `cp` - Copies files
- `mv` - Moves or renames files
- `rmdir` - Removes an empty directory
- `rm` - Removes files and directories with options
- `ln` - Creates links, including hard links and symbolic links

Also learned how to use multiple options with commands, e.g. `ls -l`, `cd -`, `cd /`, `cp -ri`, `rm -ri`, `mkdir -p`, `ln -s`, and TAB completion for commands, file paths, and file names.

### 7. Managing Files with Wildcards
Learned how to manage a large number of files using name expansion:
- `*` - Matches any number of characters. Example: `ls file*`
- `?` - Matches a single character. Example: `ls file?`
- `[ ]` - Matches a set of characters. Example: `ls file[12]`
- `[^ ]` - Negates a set. Example: `ls file[^12]`
- `{ }` - Creates multiple files and directories. Example: `mkdir dir{1,2,3}`

### 8. Transferring Files to/from a Remote System
Learned how to transfer files using `scp` (Secure Copy Protocol), which uses SSH for secure transfer.

Basic syntax:
```bash
scp /path/to/file username@hostname:/destination/path

