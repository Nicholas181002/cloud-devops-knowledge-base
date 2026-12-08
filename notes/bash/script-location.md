# Bash Script Locations

## Purpose

Organise scripts and make them executable
from different working directories.

## Common Locations

~/scripts/
Personal scripts and learning projects.

~/.local/bin/
Personal executable commands.

~/bin/
Alternative personal executable directory.

/usr/local/bin/
Locally installed system-wide commands.

/usr/local/sbin/
Locally installed administration commands.

/opt/
Optional applications and associated scripts.

/usr/bin/
System and package-managed commands.

## Create Personal Script Directory

mkdir -p ~/scripts
mkdir -p ~/.local/bin

## Shebang

#!/bin/bash

Alternative:

#!/usr/bin/env bash

The shebang specifies the interpreter
used when executing the script directly.

## Make Script Executable

chmod +x script.sh

## Execute Script

bash script.sh
./script.sh
~/scripts/script.sh

## PATH Environment Variable

PATH contains directories searched
when executing commands by name.

echo "$PATH"

## Add Directory to PATH

export PATH="$HOME/.local/bin:$PATH"

To make the change persistent for
interactive Bash sessions, add it to:

~/.bashrc

Reload configuration:

source ~/.bashrc

## Install Personal Script

cp update.sh ~/.local/bin/update-system
chmod +x ~/.local/bin/update-system

Run from any directory if the directory
is included in PATH:

update-system

## Install System-Wide Script

sudo install -m 755 update.sh \
    /usr/local/bin/update-system

## Related Commands

which bash
command -v bash
type bash
whereis bash

## Important Notes

Avoid manually placing personal scripts
inside package-managed directories.

Do not add untrusted directories to PATH.

Scripts do not require a .sh extension.

Use descriptive script names.

Avoid storing passwords or API keys
inside scripts.
