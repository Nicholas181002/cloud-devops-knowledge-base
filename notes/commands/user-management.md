# User Management

## useradd

Create a new user.

-m : Create home directory
-s : Specify login shell
-u : Specify user ID
-g : Specify primary group
-G : Specify supplementary groups
-c : Add account description

sudo useradd -m alex
sudo useradd -m -s /bin/bash alex

## usermod

Modify an existing user.

-a : Append supplementary groups
-G : Specify supplementary groups
-g : Change primary group
-L : Lock password
-U : Unlock password
-s : Change login shell
-l : Change login name

sudo usermod -aG devteam alex
sudo usermod -s /bin/bash alex

## passwd

Manage user passwords.

sudo passwd alex
sudo passwd -l alex
sudo passwd -u alex
sudo passwd -S alex

-l : Lock password
-u : Unlock password
-S : Display password status

## userdel

Remove a user.

sudo userdel alex
sudo userdel -r alex

-r : Remove home directory and mail spool

## Related Commands

id alex : Display user and group IDs
whoami : Display current username
who : Display logged-in users
w : Display logged-in users and activity
last : Display login history

## Configuration Files

/etc/passwd : User account information
/etc/shadow : Password hashes and ageing
/etc/group : Group information

## Important Notes

- Always use -aG when adding a supplementary
  group without removing existing groups.
- Password locking does not necessarily block
  SSH key authentication.
- userdel -r permanently removes user data.
