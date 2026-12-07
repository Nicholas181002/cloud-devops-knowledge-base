# Bash Variables

## Purpose

Store values for reuse in shell scripts.

## Examples

name="Nicholas"
echo "$name"

server="192.168.56.101"
ping -c 4 "$server"

## User Input

read -p "Enter your name: " name
echo "Hello $name"

## Environment Variables

export APP_ENV=development
printenv
echo "$PATH"
echo "$HOME"
echo "$USER"

## Special Variables

$0 : Script name
$1 : First argument
$2 : Second argument
$# : Number of arguments
"$@" : All arguments individually
$? : Previous command exit status
$$ : Current shell process ID

## Echo Flags

-e : Interpret backslash escapes
-n : Do not print trailing newline

echo -e "Hello\nWorld"

## Important Notes

Do not put spaces around variable assignment.

Double quotes allow variable expansion.
Single quotes prevent variable expansion.

Quote variables to avoid unwanted splitting.

Export makes variables available to
child processes.
