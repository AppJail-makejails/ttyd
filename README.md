# ttyd

ttyd is a simple command-line tool for sharing terminal over the web.

tsl0922.github.io/ttyd

<img src="https://raw.githubusercontent.com/tsl0922/ttyd/main/screenshot.gif" width="30%" height="auto" alt="ttyd logo">

## How to use this Makejail

```console
$ appjail oci run -Pd \
    -o overwrite=force \
    -o virtualnet=":<random> default" \
    -o nat \
    ghcr.io/appjail-makejails/ttyd ttyd
```

### Arguments (stage: build)

* `ttyd_from` (default: `ghcr.io/appjail-makejails/ttyd`): Location of OCI image. See also [OCI Configuration](#oci-configuration).
* `ttyd_tag` (default: `latest`): OCI image tag. See also [OCI Configuration](#oci-configuration).

### Environment (OCI image)

* `TTYD_PASSWORD` (optional): Password for the web terminal login
* `TTYD_USERNAME` (default: `admin`): User name for the web terminal login

## OCI Configuration

```yaml
build:
  variants:
    - tag: 15.1
      containerfile: Containerfile
      aliases: ["latest"]
      default: true
      args:
        FREEBSD_RELEASE: "15.1"
        NO_PKGCLEAN: "1"
      cache_dirs: ["pkgcache0:/var/cache/pkg"]
```
