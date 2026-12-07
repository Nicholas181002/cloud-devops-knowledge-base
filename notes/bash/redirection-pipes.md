# Redirection and Pipes

## Standard Streams

0 : Standard input (stdin)
1 : Standard output (stdout)
2 : Standard error (stderr)

## Operators

> : Write output and overwrite file
>> : Append output to file
< : Read input from file
2> : Redirect error output
2>> : Append error output
2>&1 : Redirect stderr to current stdout
| : Pipe output into another command

## Examples

echo "Hello" > file.txt
echo "World" >> file.txt

ls /invalid 2> error.log

./script.sh > output.log 2>&1

ps aux | grep nginx
df -h | grep /dev
journalctl -u nginx | grep -i error

## Tee

Display and save output simultaneously.

echo "Hello" | tee file.txt
echo "World" | tee -a file.txt

-a : Append instead of overwriting

## Command Operators

&& : Execute next command if successful
|| : Execute next command if unsuccessful
; : Execute commands sequentially

sudo apt update && sudo apt upgrade

## Important Notes

A single > overwrites existing file content.

Pipes normally transfer stdout, not stderr.

Redirection order matters.
