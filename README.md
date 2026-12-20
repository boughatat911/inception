*This project has been created as part of the 42 curriculum by nbougrin.*

# Inception

A small web infrastructure with Docker Compose: NGINX, WordPress and MariaDB, each in its own container built from a custom Dockerfile.

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![NGINX](https://img.shields.io/badge/NGINX-009639?logo=nginx&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?logo=mariadb&logoColor=white) ![1337](https://img.shields.io/badge/1337-42%20Network-000000?logo=42&logoColor=white)

## Architecture

```mermaid
flowchart LR
    B[Browser] -- HTTPS 443 --> N[NGINX]
    N -- FastCGI 9000 --> W[WordPress + PHP-FPM]
    W --> M[(MariaDB)]
    W --- V1[(wp_data volume)]
    N --- V1
    M --- V2[(db_data volume)]
```

## Features

- One service per container, all based on Debian Bookworm
- NGINX is the only published port, with TLS 1.2 and 1.3 and a self-signed certificate
- Passwords are passed as Docker secrets, other settings as environment variables
- A dedicated network and two named volumes for persistent data
- WordPress is installed and its two users are created on first start

## Project structure

```
Makefile
srcs/
  docker-compose.yml
  .env.example
  requirements/
    mariadb/    Dockerfile, my.cnf, init script
    nginx/      Dockerfile, nginx.conf, init script
    wordpress/  Dockerfile, init script
USER_DOC.md     how to use the services
DEV_DOC.md      how to work on the project
```

## Setup

Requires Docker with Compose, and Make.

1. Copy `srcs/.env.example` to `srcs/.env` and fill in every value.
2. Create a `secrets/` directory at the root with these files, one password in each:
   `db_root_password`, `mysql_password`, `wp_admin_password`, `wp_user_password`.
3. In `srcs/docker-compose.yml`, set the two volume `device` paths to your own `$HOME/data/mariadb` and `$HOME/data/wordpress`.
4. Map the domain in `DOMAIN_NAME` to `127.0.0.1` in your hosts file.
5. Start the stack and open `https://<DOMAIN_NAME>`.

```bash
make
```

| Command | Effect |
| --- | --- |
| `make down` | stop the containers |
| `make clean` | stop and remove the volumes |
| `make fclean` | also prune Docker (all unused images) and delete `$HOME/data` |

## Design notes

- **Containers, not virtual machines:** containers share the host kernel, so they start faster and use less memory.
- **Secrets, not environment variables, for passwords:** secrets are mounted as files and do not appear in the container's environment settings.
- **Bridge network, not host network:** services reach each other by name and stay isolated from the host.

## AI use

AI was used to explain Docker concepts, review shell scripts and improve the documentation. All Dockerfiles, configuration files and scripts were written, tested and reviewed before being included.

## Author

[Naoufal Bougrine](https://github.com/boughatat911) ([nbougrin](https://profile.intra.42.fr/users/nbougrin))
