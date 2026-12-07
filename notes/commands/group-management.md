# Group Management

## Purpose

Organise users and manage shared access
to files and directories.

## Common Commands

groupadd : Create a group
groupmod : Modify a group
groupdel : Delete a group
groups : Display group membership
getent : Retrieve system database entries

## Examples

sudo groupadd devteam
sudo groupadd -g 2000 devteam
sudo usermod -aG devteam alex
sudo groupmod -n developers devteam
sudo groupdel developers

groups alex
id alex
getent group devteam

## Common Flags

groupadd -g : Specify group ID
groupmod -n : Rename group
usermod -aG : Append supplementary group

## Primary and Supplementary Groups

Primary group:
Default group associated with a user.

Supplementary groups:
Additional groups providing extra access.

## Shared Directory Example

sudo chown root:devteam /opt/devproject
sudo chmod 2775 /opt/devproject

SGID ensures new files inherit devteam
as their group.

## Important Notes

Users may need to log out and back in
for group membership changes to take effect.
