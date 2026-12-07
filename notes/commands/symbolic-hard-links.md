# Symbolic and Hard Links

## Purpose

Create additional references to files
or directories.

## Common Flags

-s : Create symbolic link
-f : Force replacement of destination
-v : Verbose output

## Symbolic Link

ln -s original.txt shortcut.txt

A symbolic link points to a path.

- Can reference directories.
- Can cross filesystem boundaries.
- Becomes broken if the target path disappears.

## Hard Link

ln original.txt hardlink.txt

A hard link references the same inode.

- Normally cannot reference directories.
- Cannot cross filesystem boundaries.
- Remains accessible if the original name
  is removed.

## Examples

ln -s /var/log/nginx/access.log nginx.log
ln original.txt copy.txt

ls -li original.txt copy.txt
readlink nginx.log

## Important Notes

Hard links share the same underlying file data.

Symbolic links have their own inode.

Removing a symbolic link does not remove
its target file.
