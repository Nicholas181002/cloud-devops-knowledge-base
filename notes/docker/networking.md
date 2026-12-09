# Docker Networking

## Purpose

Allow containers to communicate with each
other, the host and external networks.

## Common Network Drivers

bridge:
Default network driver for standalone containers.

host:
Share the host network namespace on Linux.

none:
Disable normal container networking.

overlay:
Connect containers across Docker Swarm hosts.

macvlan:
Provide containers with their own MAC addresses
on a physical network.

## Common Commands

docker network ls
docker network create
docker network inspect
docker network connect
docker network disconnect
docker network rm
docker network prune

## Common Flags

--driver : Specify network driver
--subnet : Specify network address range
--gateway : Specify network gateway
--network : Connect container to network
--ip : Assign container IP address

## Create Custom Network

docker network create homelab-network

docker network create \
    --driver bridge \
    --subnet 172.20.0.0/24 \
    homelab-network

These are alternative creation examples.

## Connect Containers

docker run -d --name web \
    --network homelab-network nginx

docker network connect homelab-network app

docker network disconnect homelab-network app

## Container Name Resolution

Containers on the same user-defined bridge
network can normally communicate using
container names.

Example:

http://web:80

## Port Mapping

Syntax:

-p HOST_PORT:CONTAINER_PORT

Example:

docker run -d -p 8080:80 nginx

Host port: 8080
Container port: 80

Access through:

http://localhost:8080

## Multiple Ports

docker run -d \
    -p 8080:80 \
    -p 8443:443 \
    nginx

The application must actually listen on
the corresponding container ports.

## Bind to Localhost Only

docker run -d \
    -p 127.0.0.1:8080:80 \
    nginx

Restricts normal published-port access
to the Docker host.

## Bind to Specific Host IP

docker run -d \
    -p 192.168.56.101:8080:80 \
    nginx

The specified IP must belong to the host.

## Inspect Networks

docker network inspect bridge
docker network inspect homelab-network

## External Access

Published ports allow access through
the Docker host, subject to networking
and firewall configuration.

Public internet access may require:

- Router port forwarding
- Firewall configuration
- Reverse proxy
- DNS configuration
- HTTPS certificates
- Cloudflare Tunnel or another secure tunnel

## Important Notes

EXPOSE documents a container port.

-p publishes a port on the host.

Publishing a port does not automatically
make an application secure.

Published ports may be accessible from
external networks by default.

Docker networking rules can interact
unexpectedly with host firewall rules.

Avoid exposing database ports publicly.

Use custom networks for related containers.
