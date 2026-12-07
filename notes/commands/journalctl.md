# Journalctl

## Purpose

View and troubleshoot systemd journal logs.

## Common Flags

-u : Filter by systemd unit
-f : Follow logs in real time
-n : Specify number of recent entries
-b : Filter by boot
-p : Filter by priority
-r : Display newest entries first
-k : Display kernel messages
--since : Filter by starting time
--until : Filter by ending time
--no-pager : Display without pager

## Examples

journalctl -u nginx
journalctl -u ssh
journalctl -u nginx -f
journalctl -u nginx -n 50

journalctl -b
journalctl -b -1
journalctl -p err
journalctl -k

journalctl --since today
journalctl --since "1 hour ago"
journalctl --disk-usage
journalctl --list-boots

## Log Priorities

0 : Emergency
1 : Alert
2 : Critical
3 : Error
4 : Warning
5 : Notice
6 : Informational
7 : Debug

## Traditional Log Files

/var/log/syslog
/var/log/auth.log
/var/log/nginx/access.log
/var/log/nginx/error.log

## Important Notes

- Previous boot logs must be retained to view them.
- sudo may be required to access all logs.
- Log file availability varies by distribution.
- Use Ctrl+C to stop following logs.
