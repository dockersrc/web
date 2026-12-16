# TODO

- `pkmgr install` exits 0 when a pacman transaction fails, so an image can build with packages missing
- `.env.scripts` says template `alpine` and pull URL `casjaysdev/alpine`, but `Dockerfile` uses `linuxserver/webtop:arch-i3`; regenerating could rebase the image
- arm64 builds still log intermittent TLS name errors from `de3.mirror.archlinuxarm.org` and rely on the `ca.us` fallback; cause unknown
