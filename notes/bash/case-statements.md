# Bash Case Statements

## Purpose

Execute different commands based on
matching input patterns.

Useful for interactive menu scripts.

## Example

#!/bin/bash

echo "1. Check memory"
echo "2. Check storage"
echo "3. Check network"
echo "4. Exit"

read -p "Select an option: " choice

case "$choice" in
    1)
        free -h
        ;;
    2)
        df -h
        ;;
    3)
        ip -br addr
        ;;
    4)
        exit 0
        ;;
    *)
        echo "Invalid option"
        ;;
esac

## Important Concepts

case : Begin case statement
in : Begin matching patterns
) : End pattern definition
;; : End matching branch
* : Default matching pattern
esac : End case statement

## Important Notes

Case statements are useful for building
menu-driven system administration scripts.

They can be combined with while loops
to create interactive toolkits.
