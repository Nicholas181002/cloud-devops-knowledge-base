# Process Management

## Purpose

Monitor, manage and troubleshoot running processes.

## ps - Process Status

ps aux : Display processes across users
ps -ef : Display all processes in full format
ps -eF : Display extended full-format information

BSD-style options:

a : Include other users' terminal processes
u : Display user-oriented format
x : Include processes without terminals

UNIX-style options:

-e : Display all processes
-f : Full-format listing
-F : Extra full-format listing
-p : Filter by process ID

## Top and Htop

top : Real-time process monitoring
htop : Interactive process monitoring

top -d 2 : Refresh every 2 seconds
top -p 1234 : Monitor specific PID

## Kill

kill 1234 : Send SIGTERM
kill -15 1234 : Request graceful termination
kill -9 1234 : Force termination
kill -l : List available signals

## Related Commands

pgrep nginx : Find matching process IDs
pkill nginx : Signal matching processes
jobs : List shell jobs
bg : Resume job in background
fg : Bring job to foreground

## Watch

watch -n 2 free -h
watch -n 5 df -h

-n : Specify refresh interval
-d : Highlight differences

## Important Notes

PID means Process ID.
PPID means Parent Process ID.

Use SIGTERM before SIGKILL where possible.
SIGKILL does not allow graceful cleanup.
