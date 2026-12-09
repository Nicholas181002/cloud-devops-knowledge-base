0# Docker Images

## Purpose

A Docker image is a read-only template used
to create containers.

Images contain application code, libraries,
dependencies and runtime configuration.

## Common Commands

docker images
docker image ls
docker pull
docker build
docker tag
docker rmi
docker image inspect
docker image history
docker image save
docker image load

## Download Images

docker pull ubuntu
docker pull ubuntu:24.04
docker pull nginx
docker pull python:3.12-slim

## List Images

docker images
docker images -a
docker images -q
docker images --digests

-a : Include intermediate images
-q : Display image IDs only
--digests : Display image digests

## Build Images

docker build -t myapp:1.0 .
docker build -t portfolio:latest .
docker build --no-cache -t portfolio:1.0 .
docker build -f Dockerfile.dev -t myapp:dev .

## Common Build Flags

-t : Assign image name and tag
-f : Specify Dockerfile location
--no-cache : Build without cached layers
--pull : Attempt to pull newer base images
--build-arg : Pass build-time variables
--platform : Specify target platform

The dot represents the current directory
as the build context.

## Image Tags

ubuntu:24.04
nginx:latest
portfolio:1.0

Format:

image_name:tag

Tags identify image versions or variants.

The latest tag does not necessarily mean
the newest available version.

## Rename or Tag Images

docker tag portfolio:latest portfolio:1.0
docker tag portfolio:1.0 username/portfolio:1.0

Tagging creates another reference to an image.

## Inspect Images

docker image inspect nginx
docker image history nginx

## Remove Images

docker rmi nginx
docker image rm nginx
docker rmi portfolio:1.0

-f : Force removal

Normally remove dependent containers before
deleting an image they reference.

## Export Images

docker save -o portfolio.tar portfolio:1.0

-o : Specify output file

## Import Saved Images

docker load -i portfolio.tar

-i : Specify input file

## Image Layers

Docker images consist of reusable layers.

Docker can reuse cached layers during builds,
reducing build time and storage duplication.

## Important Notes

- Images are templates, not running processes.
- One image can create multiple containers.
- Removing a container does not remove its image.
- Prefer specific version tags for deployments.
- Avoid storing secrets inside images.
- Rebuild images when application code changes.

