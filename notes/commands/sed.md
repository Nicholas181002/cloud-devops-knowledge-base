# Sed - Stream Editor

## Purpose

Search, replace, delete and transform text.

## Common Flags

-i : Modify file directly
-n : Suppress automatic printing
-e : Specify editing expression
-E : Extended regular expressions

## Common Expressions

s : Substitute
g : Replace all matches on each line
d : Delete matching lines
p : Print matching lines

## Examples

sed 's/old/new/' file.txt
sed 's/old/new/g' file.txt
sed -i 's/old/new/g' file.txt
sed -i.bak 's/old/new/g' file.txt

sed '/error/d' file.txt
sed -n '1,5p' file.txt
sed -n '/error/p' file.txt

## Important Notes

Without -i, sed does not modify the original file.

Without g, substitution replaces only the first
match on each line.

Use -i.bak to create a backup before editing.
