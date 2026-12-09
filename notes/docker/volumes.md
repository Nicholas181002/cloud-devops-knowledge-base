# Docker Volumes and Persistent Storage

## Purpose

Preserve application data outside the
container's writable layer.

Useful for databases, configuration files,
website content and application data.

## Storage Types

Named Volume:
Storage managed by Docker.

Bind Mount:
Mount a specific host file or directory
inside a container.

Anonymous Volume:
Docker-managed volume without a manually
assigned name.

Tmpfs Mount:
Temporary storage in host memory on Linux.

## Common Commands

docker volume ls
docker volume create
docker volume inspect
docker volume rm
docker volume prune

## Create Named Volume

docker volume create app-data

## Mount Named Volume

docker run -d --name web \
    -v app-data:/usr/share/nginx/html \
    nginx

Syntax:

-v VOLUME_NAME:CONTAINER_PATH

## Mount Using --mount

docker run -d --name web \
    --mount type=volume,source=app-data,target=/usr/share/nginx/html \
    nginx

## Bind Mount

docker run -d --name web \
    -p 8080:80 \
    -v "$(pwd)/website:/usr/share/nginx/html" \
    nginx

Syntax:

-v HOST_PATH:CONTAINER_PATH

## Read-Only Mount

docker run -d --name web \
    -v "$(pwd)/website:/usr/share/nginx/html:ro" \
    nginx

ro : Read-only
rw : Read-write

## Database Example

docker volume create postgres-data

docker run -d --name database \
    --env-file postgres.env \
    -v postgres-data:/var/lib/postgresql/data \
    postgres:16

The postgres.env file must contain
the required database configuration.

Do not commit this file to GitHub.

## Inspect Volume

docker volume inspect postgres-data

## Remove Volume

docker volume rm postgres-data

## Remove Unused Volumes

docker volume prune

Review the confirmation carefully.

## Backup Volume Example

docker run --rm \
    -v app-data:/data:ro \
    -v "$(pwd)":/backup \
    alpine tar -czf /backup/app-data.tar.gz -C /data .

This creates a compressed backup archive.

For live databases, use database-specific
backup tools or a consistent snapshot.

## Important Notes

Stopping a container preserves its writable layer.

Removing a container deletes its writable layer.

Named volumes normally survive container removal.

Bind mounts reference actual host files.

Docker images do not automatically contain
data stored in mounted volumes.

Removing volumes can permanently destroy data.

Back up important volumes regularly.
