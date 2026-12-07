# Systemctl

## Purpose

Manage systemd services and units.

## Common Subcommands

start : Start service
stop : Stop service
restart : Stop and start service
reload : Reload supported service configuration
enable : Configure service startup
disable : Remove automatic startup configuration
status : Display service status
mask : Prevent service activation
unmask : Remove service mask
is-active : Check whether service is active
is-enabled : Check whether service is enabled

## Common Flags

--now : Also start or stop the service
--all : Include inactive units when listing
--failed : Display failed units
--type : Filter by unit type
--user : Manage user-level units

## Examples

sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
sudo systemctl enable --now nginx

systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx

systemctl list-units
systemctl list-units --type=service
systemctl list-unit-files
systemctl --failed

sudo systemctl daemon-reload

## Important Notes

Start does not automatically enable startup.
Enable does not automatically start a service.
Disable does not automatically stop a service.

Daemon-reload reloads systemd unit definitions.
Reload reloads an application's configuration
if the application supports it.
