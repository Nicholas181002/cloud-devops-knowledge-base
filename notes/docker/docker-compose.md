# Docker Compose

## Purpose

Define and manage multiple related containers
using a single YAML configuration file.

Useful for applications consisting of:

- Frontend
- Backend
- Database
- Reverse proxy
- Monitoring services

## Configuration File

compose.yaml

Other supported filenames include:

compose.yml
docker-compose.yml

## Common Commands

docker compose up
docker compose down
docker compose ps
docker compose start
docker compose stop
docker compose restart
docker compose logs
docker compose build
docker compose pull
docker compose exec
docker compose config

## Common Flags

-d : Detached mode
-f : Specify Compose configuration file
--build : Build images before starting
--force-recreate : Recreate containers
--remove-orphans : Remove undefined services
-v : Remove volumes when used with down
--scale : Specify service replica count
--no-cache : Disable cache when building

## Basic Compose Example

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    restart: unless-stopped

## Start Application

docker compose up -d

## Stop Application

docker compose stop

## Start Existing Containers

docker compose start

## Remove Application Containers

docker compose down

## Rebuild Application

docker compose up -d --build

## View Services

docker compose ps

## View Logs

docker compose logs
docker compose logs -f
docker compose logs --tail 50 web

## Execute Commands

docker compose exec web sh

## Multi-Container Example

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    restart: unless-stopped

  database:
    image: postgres:16
    env_file:
      - postgres.env
    volumes:
      - db-data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  db-data:

This example starts a web server and database.

It does not automatically configure Nginx
to communicate with PostgreSQL.

## Common YAML Fields

services : Define application containers
image : Specify Docker image
build : Specify image build context
ports : Publish container ports
volumes : Configure persistent storage
environment : Set environment variables
env_file : Load environment variables
networks : Configure networks
depends_on : Define startup dependencies
restart : Configure restart policy
healthcheck : Define health checks

## Build from Dockerfile

services:
  portfolio:
    build: .
    ports:
      - "8080:5000"
    restart: unless-stopped

## Validate Configuration

docker compose config
docker compose config --quiet

## Use Custom Configuration

docker compose -f compose.dev.yaml up -d

## Scale Services

docker compose up -d --scale worker=3

This creates three worker containers.

Avoid fixed conflicting host port mappings
when scaling multiple replicas.

## Remove Containers and Volumes

docker compose down -v

WARNING:

This can permanently delete application data.

## Important Notes

Docker Compose manages related containers
on a Docker host.

Compose automatically creates a default
network for its services.

Services can communicate using service names.

depends_on does not automatically guarantee
application readiness.

Use health checks where readiness matters.

YAML indentation is important.

Docker Compose is not a replacement for
multi-node Kubernetes orchestration.
0
