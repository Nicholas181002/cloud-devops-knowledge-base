# SSH - Secure Shell

## Purpose

Securely connect to and manage remote servers
over a network.

Default port: TCP 22

## Syntax

ssh [options] username@ip_address

## Common Flags

-p : Specify port number
-i : Specify private key file
-v : Verbose output
-vvv : Maximum debugging verbosity
-L : Local port forwarding
-N : Do not execute a remote command
-X : Enable X11 forwarding

## Examples

ssh nicholas@192.168.56.101
ssh -p 2222 nicholas@192.168.56.101
ssh -i ~/.ssh/id_ed25519 nicholas@192.168.56.101
ssh -v nicholas@192.168.56.101

## SSH Key Generation

ssh-keygen -t ed25519 -C "homelab"

-t : Specify key type
-C : Add a comment
-f : Specify key filename

ssh-keygen -t ed25519 -f ~/.ssh/homelab_key

## Copy Public Key

ssh-copy-id nicholas@192.168.56.101

## Secure File Transfer

scp file.txt nicholas@192.168.56.101:/tmp/
scp -r documents/ nicholas@192.168.56.101:/tmp/

-r : Recursively copy directories
-P : Specify SSH port for scp

## Important Notes

- Private keys must never be shared.
- Public keys can be shared with remote servers.
- Key authentication is preferred over passwords.
- SSH uses lowercase -p for port.
- SCP uses uppercase -P for port.
- Avoid direct root login where possible.

## Configuration Files

/etc/ssh/sshd_config : SSH server configuration
~/.ssh/config : SSH client configuration
~/.ssh/authorized_keys : Authorised public keys
~/.ssh/known_hosts : Known server host keys
