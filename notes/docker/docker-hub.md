# Docker Hub and Container Registries

## Purpose

Store, distribute and share Docker images.

Docker Hub allows images to be downloaded
and deployed on compatible Docker hosts.

## Common Commands

docker login
docker logout
docker search
docker pull
docker push
docker tag

## Search Images

docker search nginx
docker search ubuntu
docker search --limit 5 nginx

--limit : Limit search results
--filter : Filter search results

## Login

docker login

Use appropriate Docker Hub credentials
or a personal access token.

## Login with Username

docker login -u username

-u : Specify username

## Login Using Standard Input

printf '%s' "$DOCKER_TOKEN" | \
    docker login -u username --password-stdin

--password-stdin : Read password or token
from standard input.

## Build Image

docker build -t portfolio:1.0 .

## Tag Image

docker tag portfolio:1.0 username/portfolio:1.0

## Push Image

docker push username/portfolio:1.0

## Pull Image

docker pull username/portfolio:1.0

## Run Downloaded Image

docker run -d \
    --name portfolio \
    -p 8080:5000 \
    username/portfolio:1.0

## Image Naming Convention

REGISTRY/NAMESPACE/IMAGE:TAG

Example:

docker.io/username/portfolio:1.0

## Public vs Private Repositories

Public:
Other users can download the image.

Private:
Authentication and permission are required.

## GitHub vs Docker Hub

GitHub stores:

- Source code
- Dockerfiles
- Configuration files
- Documentation
- Version history

Docker Hub stores:

- Built Docker images
- Image tags
- Application dependencies
- Image layers

## Migration Workflow

1. Build application image.
2. Tag image.
3. Push image to registry.
4. Install Docker on destination server.
5. Pull image.
6. Configure networks and storage.
7. Run container.
8. Restore persistent data if required.

## Other Registries

Azure Container Registry (ACR)
Amazon Elastic Container Registry (ECR)
GitHub Container Registry (GHCR)
Google Artifact Registry

## Important Notes

Never share registry access tokens.

Avoid including secrets in Docker images.

Use version tags for predictable deployments.

Docker Hub does not automatically migrate
volumes or databases.

Only push images intended for distribution.

Documentation-only repositories do not
require Docker images.
