# Docker Security

## Purpose

Reduce security risks when building,
deploying and managing containers.

## Principle of Least Privilege

Only provide containers with permissions
and resources required for their tasks.

## Run as Non-Root User

docker run --user 1000:1000 myapp

-u : Specify runtime user and group

Dockerfile example:

RUN groupadd -r appgroup && \
    useradd -r -g appgroup appuser

USER appuser

This example assumes the base image
provides groupadd and useradd.

Application files must have appropriate
permissions for the selected user.

## Read-Only Container Filesystem

docker run --read-only myapp

--read-only : Prevent normal writes to
the container root filesystem.

Applications may require writable volumes
or temporary directories.

## Prevent Privilege Escalation

docker run \
    --security-opt no-new-privileges:true \
    myapp

## Linux Capabilities

--cap-drop : Remove capabilities
--cap-add : Add specific capabilities

Example:

docker run --cap-drop ALL myapp

Only add capabilities required by the app.

## Resource Limits

docker run \
    --memory 512m \
    --cpus 1 \
    --pids-limit 100 \
    myapp

## Environment Variables

docker run --env-file .env myapp

Keep .env files out of Git repositories.

Example .gitignore:

.env
*.pem
*.key

Environment variables are not a complete
secret-management solution.

Privileged users may inspect them.

## Network Security

Avoid publishing unnecessary ports.

Bind local services to localhost:

docker run -d \
    -p 127.0.0.1:8080:80 \
    nginx

Use reverse proxies and HTTPS for
public-facing applications.

## Image Security

- Use trusted base images.
- Keep images and dependencies updated.
- Scan images for vulnerabilities.
- Avoid unnecessary packages.
- Avoid embedding passwords and tokens.
- Prefer specific image versions.

## Docker Socket

/var/run/docker.sock

Access to the Docker socket can provide
extensive control over the Docker host.

Do not mount it into untrusted containers.

## Docker Group

sudo usermod -aG docker "$USER"

Allows Docker commands without sudo
in typical rootful Docker installations.

WARNING:

Membership in the Docker group effectively
provides root-level privileges.

## Privileged Containers

--privileged

Grants extensive host-level capabilities.

Avoid unless there is a specific,
understood requirement.

## Rootless Docker

Runs Docker daemon and containers
without normal root privileges.

Can reduce certain host security risks.

## Important Notes

Containers provide isolation but are not
a complete security boundary.

Never expose the Docker daemon publicly
without appropriate security controls.

Use secure secret-management systems
for production applications.

Back up persistent application data.
