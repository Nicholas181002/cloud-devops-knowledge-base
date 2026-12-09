0# Dockerfile

## Purpose

A Dockerfile contains instructions for building
a Docker image.

It describes the base image, dependencies,
application files and startup command.

## Common Instructions

FROM : Specify base image
RUN : Execute commands during image build
COPY : Copy files into the image
ADD : Copy files with additional capabilities
WORKDIR : Set working directory
ENV : Set environment variable
ARG : Define build-time variable
EXPOSE : Document application port
CMD : Define default startup command
ENTRYPOINT : Define main executable
USER : Specify runtime user
LABEL : Add image metadata
HEALTHCHECK : Define container health test
VOLUME : Declare a volume mount point

## Basic Dockerfile

FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

## Python Flask Dockerfile

FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]

## Explanation

FROM:
Use an existing image as the foundation.

WORKDIR:
Set the working directory inside the image.

COPY:
Transfer files from the build context.

RUN:
Install dependencies during the build.

EXPOSE:
Document the port used by the application.

CMD:
Specify the default command when a
container starts.

## Build and Run

docker build -t flask-portfolio:1.0 .

docker run -d \
    --name portfolio \
    -p 8080:5000 \
    flask-portfolio:1.0

## Flask Networking Requirement

The Flask application must listen on
0.0.0.0 inside the container.

Example:

app.run(host="0.0.0.0", port=5000)

The Flask development server is intended
for development, not production.

## RUN vs CMD

RUN executes during image construction.

CMD executes when the container starts.

## CMD vs ENTRYPOINT

CMD provides the default command or arguments.

ENTRYPOINT defines the main executable.

Example:

ENTRYPOINT ["python"]
CMD ["app.py"]

## ARG vs ENV

ARG is primarily available during image build.

ENV persists as an environment variable
in the resulting image.

Example:

ARG APP_VERSION=1.0
ENV APP_ENV=production

Neither should be used to store build secrets.

## Dockerignore

Create a .dockerignore file to exclude
unnecessary files from the build context.

Example:

.git
.venv
__pycache__
*.pyc
.env
*.log

## Build Cache

Docker can reuse unchanged build layers.

Copy dependency files before application
source code to improve cache efficiency.

## Multi-Stage Builds

Use multiple FROM instructions to separate
build dependencies from runtime dependencies.

This can reduce final image size.

## Important Notes

- Dockerfile normally has no file extension.
- Each application can have its own Dockerfile.
- EXPOSE does not publish a host port.
- Use docker run -p to publish ports.
- Avoid copying passwords and private keys.
- Rebuild the image after modifying source code.
- Prefer smaller and trusted base images.
- Use a non-root runtime user where possible.

