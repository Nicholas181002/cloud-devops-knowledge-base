# Grep

## Purpose

Search for matching patterns within text,
files or command output.

## Common Flags

-i : Ignore case
-r : Search directories recursively
-n : Display line numbers
-v : Invert match
-c : Count matching lines
-w : Match whole words
-l : Display matching filenames
-E : Extended regular expressions
-A : Display lines after match
-B : Display lines before match
-C : Display surrounding lines

## Examples

grep "error" app.log
grep -i "error" app.log
grep -n "failed" app.log
grep -r "password" /etc/
grep -v "success" app.log
grep -c "error" app.log
grep -E "error|failed" app.log
grep -A 3 "error" app.log

ps aux | grep nginx

## Important Notes

Grep searches file contents.
Find searches filesystem entries.

Grep is case-sensitive by default.
