# Bash Conditional Statements

## Purpose

Execute commands based on conditions.

## Syntax

if [ condition ]; then
    command
elif [ condition ]; then
    command
else
    command
fi

## Numeric Comparisons

-eq : Equal
-ne : Not equal
-gt : Greater than
-lt : Less than
-ge : Greater than or equal
-le : Less than or equal

## String Comparisons

= : Equal
!= : Not equal
-z : Empty string
-n : Non-empty string

## File Tests

-f : Regular file exists
-d : Directory exists
-e : Path exists
-r : Readable
-w : Writable
-x : Executable

## Example

#!/bin/bash

if [ -f "/etc/passwd" ]; then
    echo "File exists"
else
    echo "File not found"
fi

## Service Monitoring Example

if systemctl is-active --quiet nginx; then
    echo "Nginx is running"
else
    echo "Nginx is not running"
fi

## Exit Codes

0 : Success
Non-zero : Failure or another defined condition

## Important Notes

Spaces inside [ ] are required.

Quote variables when using test expressions.
