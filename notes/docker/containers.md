# Docker Containers

## Purpose

A container is an instance of a Docker image.

Containers provide isolated environments
for running applications.

## Docker Run Syntax

docker run [OPTIONS] IMAGE [COMMAND] [ARGUMENTS]

docker run creates and starts a new container.

## Common Docker Run Flags

-d : Run in detached mode
-i : Keep standard input open
-t : Allocate a pseudo-terminal
-it : Interactive terminal
-p : Publish container ports
-P : Publish exposed ports to random host ports
--name : Assign container name
--rm : Remove container automatically after exit
-v : Mount a volume or host directory
--mount : Explicit mount configuration
-e : Set environment variable
--env-file : Load environment variables from file
--network : Connect to a network
--restart : Configure restart policy
--memory : Limit memory usage
--cpus : Limit CPU usage
-w : Specify working directory
-u : Specify user
-h : Set container hostname

## Basic Examples

docker run hello-world

docker run -it ubuntu /bin/bash

docker run -d --name web nginx

docker run -d --name web -p 8080:80 nginx

docker run --rm -it ubuntu bash

## Interactive Mode

docker run -it ubuntu /bin/bash

-i keeps standard input open.

-t provides a terminal interface.

Ubuntu is the image.

/bin/bash is the command executed inside
the container.

## Detached Mode

docker run -d --name web nginx

The container runs in the background.

## List Containers

docker ps
docker ps -a
docker ps -q
docker ps -aq
docker ps --filter status=running

-a : Include stopped containers
-q : Display container IDs only
--filter : Filter displayed containers

## Container Lifecycle

docker create --name web nginx
docker start web
docker stop web
docker restart web
docker pause web
docker unpause web
docker kill web
docker rm web

## Command Differences

docker run:
Create and start a new container.

docker create:
Create without starting.

docker start:
Start an existing stopped container.

docker stop:
Request graceful termination.

docker kill:
Send a signal, SIGKILL by default.

docker rm:
Remove a container.

## Common Stop Flags

docker stop -t 30 web

-t : Specify graceful shutdown timeout

## Attach to Existing Container

docker attach web

Attach to the main container process.

Default detach shortcut:

Ctrl + P followed by Ctrl + Q

## Start and Attach

docker start -ai ubuntu-lab

-a : Attach output
-i : Attach standard input

## Execute Additional Commands

docker exec -it web /bin/bash
docker exec -it web /bin/sh
docker exec web ls /usr/share/nginx/html

docker exec starts an additional process
inside an existing running container.

## Copy Files

docker cp index.html web:/usr/share/nginx/html/
docker cp web:/etc/nginx/nginx.conf ./nginx.conf

## Rename Container

docker rename web portfolio-web

## Environment Variables

docker run -d --name app \
    -e APP_ENV=development \
    myapp

docker run --env-file .env myapp

## Restart Policies

--restart=no
--restart=on-failure
--restart=always
--restart=unless-stopped

Example:

docker run -d --name web \
    --restart unless-stopped nginx

## Resource Limits

docker run -d --name limited-web \
    --memory 256m \
    --cpus 0.5 \
    nginx

## Remove Containers

docker rm web
docker rm -f web

-f : Force removal of a running container

## Important Notes

Stopping a container does not delete its data.

Starting a stopped container retains its
existing writable layer.

Removing a container deletes its writable layer.

Volumes and bind mounts can preserve data
outside the container lifecycle.

docker exec requires a running container.

A container normally stops when its main
process exits.
