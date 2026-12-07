# Special Permissions

## SUID - Set User ID

Numeric value: 4

Allows an executable to run with the effective
user ID of the file owner.

If the owner is root, the executable may run
with elevated privileges.

chmod u+s executable
chmod 4755 executable

Example:

ls -l /usr/bin/passwd

## SGID - Set Group ID

Numeric value: 2

On executables:
Runs with the effective group ID of the file.

On directories:
New files inherit the directory's group.

chmod g+s shared-directory/
chmod 2775 shared-directory/

## Sticky Bit

Numeric value: 1

On shared directories, restricts file deletion
and renaming to the file owner, directory owner
or a privileged user.

chmod +t shared-directory/
chmod 1777 shared-directory/

Example:

ls -ld /tmp

## Finding Special Permissions

find /usr/bin -perm -4000 -type f
find /usr/bin -perm -2000 -type f
find /tmp -perm -1000 -type d

## Removing Special Permissions

chmod u-s executable
chmod g-s shared-directory/
chmod -t shared-directory/

## Important Notes

SUID: Effective file owner privileges.
SGID: Effective group or group inheritance.
Sticky bit: Restricted deletion and renaming.

Lowercase s or t means execute is also set.
Uppercase S or T means execute is not set.

Incorrect SUID configuration can introduce
serious security vulnerabilities.
