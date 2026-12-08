# At - One-Time Job Scheduling

## Purpose

Schedule a command or script to execute
once at a specified time.

Unlike cron, at does not repeat jobs.

## Installation

sudo apt install at -y

## Enable Service

sudo systemctl enable --now atd
systemctl status atd

## Common Commands

at : Schedule a job
atq : List pending jobs
atrm : Remove scheduled job
batch : Execute when system load permits

## Common Flags

-f : Read commands from a file
-l : List pending jobs
-d : Delete scheduled jobs
-c : Display scheduled job contents
-m : Send mail after job completion

## Examples

at 10:30
at midnight
at now + 5 minutes
at now + 2 hours
at 9am tomorrow

After entering the scheduling command,
type the command to execute.

Press Ctrl+D to finish scheduling.

## Schedule a Script

at -f /home/alex/backup.sh 23:00

## Schedule Using a Pipe

echo "date >> /tmp/time.log" | at now + 5 minutes

## List Pending Jobs

atq
at -l

## Remove Scheduled Job

atrm 3
at -d 3

## Inspect Scheduled Job

at -c 3

## Troubleshooting

systemctl status atd
journalctl -u atd

## Cron vs At

Cron:
Recurring scheduled tasks.

At:
One-time scheduled tasks.

Systemd timers:
Scheduled tasks managed through systemd.

## Important Notes

The atd service must be running.

Use absolute paths where possible.

The machine must be available to execute
the scheduled job.

Check scheduled jobs using atq.

Mail notifications require appropriate
mail configuration.
