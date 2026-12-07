# Find

## Purpose

Search for files and directories using
names, sizes, permissions and other conditions.

## Common Options

-name : Search by name
-iname : Search name ignoring case
-type : Specify file type
-size : Search by size
-mtime : Search by modification time
-user : Search by owner
-perm : Search by permissions
-maxdepth : Limit search depth
-exec : Execute command on matching entries

## Examples

find /home -name "file.txt"
find . -iname "*.log"
find . -type f
find . -type d
find . -type f -size +100M
find . -type f -mtime -7
find /home -user alex
find . -maxdepth 2 -type f
find . -type f -perm 644

find . -name "*.log" -exec ls -lh {} \;

## Important Notes

-type f : Regular files
-type d : Directories
-type l : Symbolic links

The dot represents the current directory.

Always verify search results before using
-delete or destructive -exec commands.
