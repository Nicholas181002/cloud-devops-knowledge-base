# Docker Monitoring and Troubleshooting

## Purpose

Monitor container performance, inspect
configuration and investigate failures.

## Common Commands

docker ps
docker logs
docker stats
docker top
docker inspect
docker events
docker port
docker system df
docker diff
docker exec

## View Container Logs

docker logs web
docker logs -f web
docker logs --tail 50 web
docker logs --since 10m web
docker logs -t web

## Common Logs Flags

-f : Follow logs in real time
-t : Display timestamps
--tail : Display recent lines
--since : Display logs after specified time
--until : Display logs before specified time

## Monitor Resource Usage

docker stats
docker stats web
docker stats --no-stream

--no-stream : Display one resource snapshot

## Common Metrics

CPU % : CPU utilisation
MEM USAGE : Memory consumption
MEM % : Percentage of memory limit
NET I/O : Network traffic
BLOCK I/O : Storage input and output
PIDS : Processes and threads

## View Container Processes

docker top web

## Inspect Container Configuration

docker inspect web

docker inspect --format '{{.State.Status}}' web

docker inspect --format '{{.State.ExitCode}}' web

docker inspect --format '{{.State.OOMKilled}}' web

--format : Customise output using templates

## View Published Ports

docker port web

## View Filesystem Changes

docker diff web

A : Added
C : Changed
D : Deleted

## Monitor Docker Events

docker events
docker events --since 10m

## Check Docker Storage Usage

docker system df
docker system df -v

-v : Display detailed information

## Access Running Container

docker exec -it web sh
docker exec -it web bash

The shell must exist inside the image.

## Check Docker Service

systemctl status docker
journalctl -u docker
journalctl -u docker -f

## Troubleshooting: Container Exited

docker ps -a
docker logs --tail 100 web
docker inspect web

Possible causes:

- Application startup failure
- Missing dependencies
- Incorrect environment variables
- Invalid startup command
- Memory exhaustion
- Main process completed

## Troubleshooting: Website Unreachable

docker ps
docker port web
docker logs web
sudo ss -tulnp
curl -I http://localhost:8080

Check:

- Container running status
- Host port mapping
- Application listening address
- Firewall configuration
- Network connectivity

## Troubleshooting: Port Already in Use

sudo ss -tulnp
docker ps

Use a different host port if required.

Example:

docker run -d -p 8081:80 nginx

## Troubleshooting: Container Networking

docker network ls
docker network inspect homelab-network
docker inspect web

## Important Notes

Check logs before restarting containers.

Restarting does not necessarily resolve
the underlying issue.

Inspect exit codes when containers stop.

Exit code 137 can indicate SIGKILL,
including possible memory exhaustion.

Confirm OOMKilled status before assuming
an out-of-memory failure.

Minimal images may not contain common
troubleshooting utilities.
