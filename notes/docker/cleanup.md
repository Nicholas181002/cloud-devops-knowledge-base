# Docker Cleanup

## Purpose

Remove unused Docker resources and
reclaim storage space.

## Check Storage Usage

docker system df
docker system df -v

## Remove Specific Container

docker rm web

Force removal:

docker rm -f web

## Remove Specific Image

docker rmi nginx
docker image rm nginx

## Remove Specific Volume

docker volume rm app-data

WARNING:

Removing a volume can permanently delete data.

## Remove Specific Network

docker network rm homelab-network

## Remove Stopped Containers

docker container prune

## Remove Dangling Images

docker image prune

## Remove All Unused Images

docker image prune -a

-a : Include images not referenced
by existing containers.

## Remove Unused Networks

docker network prune

## Remove Unused Volumes

docker volume prune

By default, current Docker versions
prune unused anonymous local volumes.

docker volume prune -a

-a : Include unused named volumes.

## Remove Build Cache

docker builder prune
docker builder prune -a

## General Cleanup

docker system prune

Removes eligible unused resources:

- Stopped containers
- Unused networks
- Dangling images
- Unused build cache

## More Extensive Cleanup

docker system prune -a

Includes unused images beyond
dangling images.

## Cleanup Including Volumes

docker system prune -a --volumes

WARNING:

This also removes eligible unused
anonymous volumes.

Review all resources before execution.

## Common Prune Flags

-a : Include additional unused resources
-f : Skip confirmation prompt
--filter : Apply supported filters
--volumes : Include eligible volumes
when using system prune

## Stop All Running Containers

docker ps -q | xargs -r docker stop

## Remove All Stopped Containers

docker container prune

## Remove All Containers

docker ps -aq | xargs -r docker rm -f

WARNING:

This forcibly removes all containers,
including running containers.

## Important Notes

Unused does not necessarily mean unimportant.

Stopped containers may contain valuable data.

Unused images may be needed for future deployments.

Volumes may contain databases and application data.

Always inspect resources before pruning.

Avoid automatic destructive cleanup
on production servers.
