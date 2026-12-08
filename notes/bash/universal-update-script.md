# Universal Linux Update Script

## Purpose

Create a Bash script that detects an available
package manager and updates installed packages.

## Concepts Used

- Variables
- Conditional statements
- Exit codes
- Package management
- Command detection
- Error handling
- Automation

## Package Managers

APT : Ubuntu and Debian
DNF : Fedora and modern RHEL
YUM : Older RHEL-based distributions
Pacman : Arch Linux

## Detect Available Commands

command -v apt
command -v dnf
command -v pacman

command -v checks whether a command
can be located by the shell.

## Example Script

#!/bin/bash

set -e

if command -v apt >/dev/null 2>&1; then
    echo "APT detected"
    sudo apt update
    sudo apt upgrade

elif command -v dnf >/dev/null 2>&1; then
    echo "DNF detected"
    sudo dnf upgrade

elif command -v yum >/dev/null 2>&1; then
    echo "YUM detected"
    sudo yum update

elif command -v pacman >/dev/null 2>&1; then
    echo "Pacman detected"
    sudo pacman -Syu

else
    echo "Unsupported package manager"
    exit 1
fi

echo "System update completed"
exit 0

## Explanation

command -v : Detect available command

/dev/null : Discard redirected data

>/dev/null : Discard standard output

2>&1 : Redirect standard error to stdout

set -e : Stop on many unhandled failures

exit 1 : Indicate unsuccessful execution

exit 0 : Indicate successful execution

## Execute Script

chmod +x update.sh
./update.sh

## Important Notes

The script requires appropriate sudo access.

This example supports common package managers,
not every Linux distribution.

The -y flag can automatically approve updates,
but manual confirmation is safer for learning.

Test scripts inside a virtual machine before
using them on production servers.

System updates may require a reboot.
