# Awk

## Purpose

Process structured text, columns and records.

## Common Flags

-F : Specify field separator
-v : Assign a variable
-f : Read an awk program from a file

## Built-in Variables

$0 : Entire current line
$1 : First field
$2 : Second field
NF : Number of fields
NR : Current record number
FS : Field separator
OFS : Output field separator

## Examples

awk '{print $1}' file.txt
awk '{print $1, $3}' file.txt
awk -F: '{print $1}' /etc/passwd
awk -F, '{print $2}' data.csv
awk '{print NR, $0}' file.txt
awk '$3 > 100 {print $0}' file.txt

df -h | awk '{print $1, $5}'
ps aux | awk '{print $1, $2}'

## Important Notes

Awk uses whitespace as the default separator.

Grep is useful for searching.
Sed is useful for text replacement.
Awk is useful for processing columns and data.
