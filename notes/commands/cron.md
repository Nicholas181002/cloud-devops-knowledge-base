# Cron and Crontab

## Purpose

Automatically execute scheduled tasks.

## Common Commands

crontab -e : Edit scheduled tasks
crontab -l : List scheduled tasks
crontab -r : Remove user's entire crontab
crontab -i -r : Confirm before removing
sudo crontab -u alex -l : View user's crontab

## Cron Syntax

Minute Hour Day Month Weekday Command

Minute: 0-59
Hour: 0-23
Day: 1-31
Month: 1-12
Weekday: 0-7 (0 and 7 are Sunday)

## Special Characters

* : Every value
, : Multiple values
- : Range
/ : Step interval

## Examples

Every day at midnight:

0 0 * * * /home/alex/backup.sh

Every 5 minutes:

*/5 * * * * /home/alex/monitor.sh

Every Monday at 9 AM:

0 9 * * 1 /home/alex/report.sh

Run at system startup:

@reboot /home/alex/startup.sh

## Logging

*/5 * * * * /home/alex/monitor.sh >> /home/alex/monitor.log 2>&1

## Important Notes

Use absolute paths in cron jobs.

Cron has a limited environment compared
with an interactive terminal.

Ensure scripts have the required permissions.

Check cron service on Ubuntu:

systemctl status cron
journalctl -u cron
