# Bash Script Arguments

## Purpose

Pass information to a script when
executing it from the terminal.

## Positional Parameters

$0 : Script name
$1 : First argument
$2 : Second argument
$3 : Third argument
$# : Number of arguments
"$@" : All arguments as separate values
"$*" : All arguments as one combined value
${10} : Tenth argument

## Basic Example

#!/bin/bash

echo "Script: $0"
echo "First argument: $1"
echo "Second argument: $2"

Execute:

./script.sh Nicholas Linux

## Argument Validation

#!/bin/bash

if [ "$#" -ne 2 ]; then
    echo "Usage: $0 <name> <topic>"
    exit 1
fi

echo "Name: $1"
echo "Topic: $2"

## Loop Through Arguments

for argument in "$@"; do
    echo "$argument"
done

## Shift Command

shift removes the first positional
argument and shifts remaining arguments.

echo "$1"
shift
echo "$1"

## Default Values

name="${1:-Guest}"

echo "Hello $name"

Uses Guest if the first argument
is unset or empty.

## Getopts

Process short command-line options.

#!/bin/bash

while getopts "u:p:" option; do
    case "$option" in
        u)
            username="$OPTARG"
            ;;
        p)
            port="$OPTARG"
            ;;
        *)
            echo "Invalid option"
            exit 1
            ;;
    esac
done

echo "Username: $username"
echo "Port: $port"

Execute:

./script.sh -u alex -p 2222

## Getopts Concepts

OPTARG : Value associated with an option
OPTIND : Index of next argument
: : Indicates option requires a value

## Important Notes

Arguments are provided when starting
the script.

The read command collects input
while the script is running.

Always validate user-provided arguments.

Prefer "$@" when processing multiple
arguments individually.

Do not pass sensitive passwords through
command-line arguments.
