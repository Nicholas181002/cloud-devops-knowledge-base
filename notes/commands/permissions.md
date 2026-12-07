# Linux Permissions

## Purpose

Control who can read, write and execute
files and directories.

## Permission Values

r = Read    = 4
w = Write   = 2
x = Execute = 1
- = No permission

## Ownership Categories

u : User (owner)
g : Group
o : Others
a : All categories

## Numeric Permissions

7 = rwx
6 = rw-
5 = r-x
4 = r--
3 = -wx
2 = -w-
1 = --x
0 = ---

## chmod

Change file or directory permissions.

chmod 755 script.sh
chmod 644 file.txt
chmod 600 private.txt
chmod 700 private-directory/

chmod u+x script.sh
chmod g+w file.txt
chmod o-r file.txt
chmod a+r file.txt

## chown

Change file ownership.

sudo chown nicholas file.txt
sudo chown nicholas:devteam file.txt
sudo chown -R nicholas:devteam project/

## chgrp

Change group ownership.

sudo chgrp devteam file.txt

## Common Flags

-R : Apply changes recursively
-v : Verbose output
-c : Report changes made

## umask

Controls permissions removed from newly
created files and directories.

umask
umask 022
umask 027

Typical results with umask 022:

Files: 644
Directories: 755

## Directory Permissions

Read: List directory contents.
Write: Modify directory entries, with execute.
Execute: Traverse or access the directory.

## Important Notes

- Avoid chmod 777 unless absolutely necessary.
- Use the principle of least privilege.
- File deletion depends mainly on permissions
  of the parent directory.
