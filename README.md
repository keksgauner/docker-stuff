# Docker Stuff

"Docker-Stuff" is a project that provides a collection of example files for NGINX configurations and Docker configurations.
Here you can find docker images, docker compose files and nginx configurations. Mostly docker related stuff.

I use these things myself for "private" purposes and may become obsolete when I no longer use them.

You can open a ticket if you have any questions or if something is out of date or an tutorial is needed, how to use and purposes.

---

## Helpful things

### Docker Commands

Essential Docker commands for managing containers: starting, logging, stopping, and executing commands.

```sh
docker compose up -d
docker compose logs -f
docker compose down
docker compose down --volumes --rmi all
```

> [!CAUTION]
> --volumes remove all volumes
> --rmi all remove all images too.

```sh
docker exec -it <container> /bin/bash
docker exec -it <container> /bin/sh

docker compose exec <service> <command>

# For mappings
extra_hosts:
  - "host.docker.internal:host-gateway"
```

---

## Structure

### Docker compose files

Here are docker-compose.yml files to support different applications. The Nginx configurations could be helpful here

Additional docker compose files can be found at [PAPAMICA](https://github.com/PAPAMICA/docker-compose-collection)

### Config

Is not exclusively for docker purposes but exists probably because of the docker compose files purposes.

### CloudNet

> [!NOTE]
> The CloudNet image has moved next to its egg: [keksgauner/eggs/minecraft/cloudnet/image](https://github.com/keksgauner/eggs/tree/master/minecraft/cloudnet/image)
