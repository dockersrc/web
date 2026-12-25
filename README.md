## 👋 Welcome to web 🚀

Arch Linux XFCE desktop image built on linuxserver/webtop.

## Image details

- Base image: `linuxserver/webtop:arch-i3`
- Image: `casjaysdev/web:latest`
- Entrypoint: `/init` (from the base image), stop signal `SIGRTMIN+3`
- Healthcheck: `/usr/local/bin/entrypoint.sh healthcheck`
- Ports: the `Dockerfile` declares none. The final stage is `FROM scratch`,
  so image metadata from the base (such as `EXPOSE`) is not inherited.
  For the desktop service itself see the
  [linuxserver/webtop documentation](https://docs.linuxserver.io/images/docker-webtop/).
- Desktop packages: XFCE and its goodies, Thunar, Mousepad, Ristretto,
  Parole, Evince, Firefox, fonts, `base-devel`, `git`, `sudo`
  (full list: `ENV_PACKAGES` in `.env.scripts`)
- `pkmgr update|install|remove|clean` wraps `pacman`

## Install my system scripts

```shell
 sudo bash -c "$(curl -q -LSsf "https://github.com/systemmgr/installer/raw/main/install.sh")"
 sudo systemmgr --config && sudo systemmgr install scripts
```

## Automatic install/update

```shell
dockermgr update os web
```

## Install and run container

```shell
mkdir -p "/var/lib/srv/root/docker/casjaysdev/web/latest"
git clone "https://github.com/dockermgr/web" "$HOME/.local/share/CasjaysDev/dockermgr/web"
cp -Rfva "$HOME/.local/share/CasjaysDev/dockermgr/web/rootfs/." "/var/lib/srv/root/docker/casjaysdev/web/latest/"
docker run -d \
--restart always \
--privileged \
--name casjaysdev-web-latest \
--hostname web \
-e TZ=${TIMEZONE:-America/New_York} \
-v "/var/lib/srv/root/docker/casjaysdev/web/latest/data:/data:z" \
-v "/var/lib/srv/root/docker/casjaysdev/web/latest/config:/config:z" \
casjaysdev/web:latest
```

## via docker-compose

```yaml
services:
  web:
    image: casjaysdev/web
    container_name: casjaysdev-web-latest
    hostname: web
    privileged: true
    environment:
      - TZ=America/New_York
    volumes:
      - "/var/lib/srv/root/docker/casjaysdev/web/latest/data:/data:z"
      - "/var/lib/srv/root/docker/casjaysdev/web/latest/config:/config:z"
    restart: always
```

## Environment variables

The container starts `/init`, so `entrypoint.sh` does not run at start.
It does run for every healthcheck, and when you call it with
`docker exec`. Those runs can rewrite `/etc/timezone`, `/etc/hosts` and
`/etc/resolv.conf`. Variables of the base image are described in its own
documentation.

| Variable | Default | Meaning |
|---|---|---|
| `TZ` | `America/New_York` | time zone |
| `CUSTOM_DNS` | empty | `yes` keeps your `/etc/resolv.conf` |
| `HEALTH_ENABLED` | `yes` | other values skip the healthcheck |
| `ENV_WEB_SERVER_PORTS` | empty | ports that must be listening |
| `BACKUP_DIR` | `/data/backups` | where `backup` writes |
| `BACKUP_MAX_DAYS` | `7` | days passed to `backup` |
| `DEBUGGER` | empty | `on` traces the scripts |
| `DEBUGGER_OPTIONS` | empty | extra `set` flags |

Files in `/config/env/*.sh` are read by `entrypoint.sh` and override the
values above.

`PUID` and `PGID` accept a number, used as `SERVICE_UID` and
`SERVICE_GID`, or a name, used as `SERVICE_USER` and `SERVICE_GROUP`.

### Set by the image

`TZ` and `TIMEZONE` (`America/New_York`), `LANG` (`en_US.UTF-8`),
`TERM` (`xterm-256color`), `SHELL` (`/bin/bash`), `USER` (`root`),
`PATH`, `ENV`, `CONTAINER_NAME` (`web`), `HOSTNAME`,
`DISTRO_VERSION` (`latest`), `WWW_ROOT_DIR`, `PHP_SERVER`,
`PHP_VERSION`, `NODE_VERSION`, `NODE_MANAGER`, and the empty `PORT` and
`ENV_PORTS`.

## Get source files

```shell
dockermgr download src os web
```

## Build container

```shell
git clone "https://github.com/dockersrc/web" "$HOME/Projects/github/dockersrc/web"
cd "$HOME/Projects/github/dockersrc/web" && buildx all
```

The `PACMAN_ARM_MIRRORS` build argument lists the Arch Linux ARM mirrors
tried first on aarch64. Set it empty to keep the base image mirror list.

## Authors

🤖 casjay: [Github](https://github.com/casjay) 🤖
⛵ casjaysdev: [Github](https://github.com/dockersrc) [Docker](https://hub.docker.com/u/casjaysdev) ⛵
