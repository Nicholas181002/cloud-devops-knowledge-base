# Common Linux Command Flags

## Common Options

-h : Human-readable or help
-a : All or append
-r : Recursive or reverse
-R : Recursive
-f : Force, file or follow
-v : Verbose
-q : Quiet
-i : Interactive, ignore case or in-place
-n : Number or numeric output
-y : Automatically answer yes
-p : Port or parents
-u : User or unit
-l : List or long format
-s : Silent, symbolic or summary
-c : Count, create or command
-t : Type or target
-d : Directory, delete or delimiter
-o : Output or options

## Examples

df -h : Human-readable disk usage
du -sh : Human-readable directory summary
apt install -y nginx : Automatically confirm
grep -i error app.log : Ignore case
sed -i : Edit file directly
ssh -i : Specify private key
ssh -p : Specify port
scp -P : Specify port
journalctl -f : Follow logs
tar -f : Specify archive filename
chmod -R : Recursively change permissions

## Getting Help

man command
command --help
info command

## Important Notes

Flags are case-sensitive.

Flags are not universal across commands.

Always verify the meaning of a flag
before using an unfamiliar command.
