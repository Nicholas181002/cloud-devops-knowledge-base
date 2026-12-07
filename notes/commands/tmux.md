# TMUX - Terminal Multiplexer

## Purpose

Manage multiple terminal sessions, windows
and panes within a single terminal.

Sessions can continue running even when
the SSH connection is disconnected.

## Common Commands

tmux : Create a session
tmux new -s lab : Create named session
tmux ls : List sessions
tmux attach -t lab : Attach to session
tmux kill-session -t lab : Terminate session
tmux rename-session -t lab homelab : Rename session

## Common Flags

-s : Specify session name when creating
-t : Specify target session
-d : Create a detached session with new-session

## Keyboard Shortcuts

Default prefix: Ctrl + B

Prefix + d : Detach session
Prefix + c : Create window
Prefix + n : Next window
Prefix + p : Previous window
Prefix + % : Split into left and right panes
Prefix + " : Split into top and bottom panes
Prefix + Arrow Key : Switch panes
Prefix + , : Rename window
Prefix + $ : Rename session
Prefix + z : Zoom or unzoom pane
Prefix + x : Close pane

## Configuration

~/.tmux.conf

Reload configuration:

tmux source-file ~/.tmux.conf

## Important Notes

- Detaching does not terminate the session.
- Exiting the last shell normally ends the session.
- Sessions do not normally survive server reboot.
- Useful for remote administration and long-running tasks.
- Multiple panes can run different applications.
