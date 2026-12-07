# Systemd

## Purpose

Systemd is a system and service manager
used by many Linux distributions.

It normally runs as PID 1 and manages
system startup, services and dependencies.

## Common Unit Types

.service : System service
.socket  : Socket activation
.timer   : Scheduled task
.mount   : Filesystem mount
.target  : Group of related units

## Common Tools

systemctl : Manage systemd units
journalctl : View systemd journal logs
hostnamectl : Manage hostname
timedatectl : Manage system time

## Unit File Locations

/etc/systemd/system/
 /usr/lib/systemd/system/
 /lib/systemd/system/

Local customisations are normally placed
under /etc/systemd/system/.

## Example Service File

[Unit]
Description=Example Application
After=network.target

[Service]
ExecStart=/usr/bin/python3 /opt/app.py
Restart=on-failure
User=alex

[Install]
WantedBy=multi-user.target

## Important Notes

Systemd is the service manager.
Systemctl is the management command.
Journalctl is the log viewing command.

After creating or modifying a unit file:

sudo systemctl daemon-reload
