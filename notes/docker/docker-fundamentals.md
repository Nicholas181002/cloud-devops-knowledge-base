# Docker Fundamentals

## Purpose

Docker packages applications together with their
dependencies into portable container images.

Containers provide isolated application environments
while sharing the host operating system kernel.

## Important Components

Docker Engine:
The technology responsible for building and
running containers.

Docker Daemon (dockerd):
Background service that manages Docker resources.

Docker CLI:
Command-line interface used to communicate
with Docker Engine.

Docker Image:
A read-only template containing application
code, dependencies and configuration.

Docker Container:
An instance of an image with its own runtime
environment and writable container layer.

Dockerfile:
A text file containing instructions to build
a Docker image.

Docker Registry:
A service that stores and distributes images.

Docker Hub:
A popular public and private image registry.

Docker Compose:
A tool for defining and managing multi-container
applications using YAML.

## Docker Architecture

Dockerfile
    |
Docker Build
    |
Docker Image
    |
Docker Run
    |
Docker Container

## Common Commands

docker --version
docker version
docker info
docker --help
docker run --help

## Docker Service Management

sudo systemctl status docker
sudo systemctl start docker
sudo systemctl stop docker
sudo systemctl restart docker
sudo systemctl enable docker
sudo systemctl enable --now docker

## Test Docker Installation

docker run hello-world

## Containers vs Virtual Machines

Virtual Machine:

- Has its own guest operating system.
- Runs through a hypervisor.
- Generally requires more resources.
- Provides machine-level isolation.

Container:

- Shares the host kernel.
- Generally starts faster.
- Generally uses fewer resources.
- Packages application dependencies.

## Docker vs Git

Git tracks source code and file changes.

Docker packages applications into runnable
environments.

GitHub stores Git repositories.

Docker Hub stores Docker images.

Both can be used together in DevOps workflows.

## Important Notes

- One image can create multiple containers.
- Containers can run independently.
- Containers are not complete virtual machines.
- Docker does not automatically preserve all data
  when a container is removed.
- Docker images can be transferred between
  compatible environments.
- Host architecture and operating system
  compatibility must be considered.
