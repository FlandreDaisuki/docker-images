# Docker Images

My utility docker images

- [extract](#extract)
- [gcloud-k9s](#gcloud-k9s)
- [cloudflare-cli](#cloudflare-cli)
- [qrcode](#qrcode)
- [virustotal](#virustotal)
- [bw-cli](#bw-cli)
- [update-github-actions](#update-github-actions)
- [hath](#hath)

## extract

```sh
alias extract='docker run --rm -it \
  -u "$(id -u):$(id -g)" \
  -v "$(pwd):/app" \
  ghcr.io/flandredaisuki/docker-images/extract \
  extract'
```

## gcloud-k9s

follow [official gcloud-cli with docker instruction](https://cloud.google.com/sdk/docs/downloads-docker#installing_a_specified_docker_image) first, then:

```sh
alias k9s='docker run --rm -it \
  -v "$HOME/.ssh:/root/.ssh" \
  -v "$HOME/.config/gcloud:/root/.config/gcloud" \
  -v "$HOME/.kube:/root/.kube" \
  -v "$PWD:/$(basename $PWD)" \
  -w "/$(basename $PWD)" \
  --volumes-from gcloud-config \
  ghcr.io/flandredaisuki/docker-images/gcloud-k9s k9s'
```

## cloudflare-cli

This image uses the official [Cloudflare CLI](https://developers.cloudflare.com/cf/get-started/) and [pnpm base image](https://github.com/pnpm/pnpm/blob/main/docker/README.md). The default user is `user` (UID 1000).

The base image uses Debian slim. The Alpine base cannot run `workerd`, which is required for local Workers development. Use Alpine when `workerd` supports musl.

Git tag `cloudflare-cli-v1.1.0` builds image tags `1.1.0` and `latest` with `cf@1.1.0`. For a file change, the build uses `CF_VERSION` from the Dockerfile.

`cf` can [read credentials from `.env` and `.env.local`](https://developers.cloudflare.com/cf/get-started/#load-credentials-from-a-env-file). Save these values in `.env.local` in the current directory. Keep this file out of version control.

```dotenv
CLOUDFLARE_API_TOKEN=<API_TOKEN>
CLOUDFLARE_ACCOUNT_ID=<ACCOUNT_ID>
```

```sh
chmod 600 .env.local

alias cf='docker run --rm -it \
  -u "$(id -u):$(id -g)" \
  -e HOME=/tmp \
  -v "$(pwd):/app" \
  --mount "type=bind,source=$(pwd)/.env.local,target=/app/.env.local,readonly" \
  ghcr.io/flandredaisuki/docker-images/cloudflare-cli \
  cf'

cf zones list
```

## qrcode

```sh
qrcode-encode() {
  if [ -z "$1" ]; then
    echo "Usage: qrcode-encode <text> [qrencode_options...]" >&2
    echo "Example: qrcode-encode 'hello-world'" >&2
    return 1
  fi

  local text_to_encode="${1}"
  local qrencode_options=("${@:2}")

  if ! grep -q -- '-o' <<< "${qrencode_options[*]}"; then
    qrencode_options+=("-o" "qrcode-$(date +%Y%m%d%H%M%S).png")
  fi

  docker run --rm -it \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/app" \
    ghcr.io/flandredaisuki/docker-images/qrcode \
    qrencode "${qrencode_options[@]}" "${text_to_encode}"
}

qrcode-decode() {
  if [ -z "$1" ]; then
    echo "Usage: qrcode-decode <PATH_TO_QR_IMAGE_FILE>" >&2
    echo "Example: qrcode-decode code.png" >&2
    return 1
  fi

  local image_file="${1}"

  if [ ! -f "${image_file}" ]; then
    echo "Error: Image file **${image_file}** not found." >&2
    return 1
  fi

  docker run --rm -it \
    -u "$(id -u):$(id -g)" \
    -v "$(dirname "${image_file}"):/app" \
    ghcr.io/flandredaisuki/docker-images/qrcode \
    zbarimg -q1 --raw --nodbus "/app/$(basename "${image_file}")"
}
```

## virustotal

The [vt-cli 1.3.1 release](https://github.com/VirusTotal/vt-cli/releases/tag/1.3.1) has no Linux ARM64 binary. This image supports `linux/amd64` only.

```sh
# run once for initialize
docker run --rm -it \
  -u "$(id -u):$(id -g)" \
  -v "$HOME:/home/user" \
  ghcr.io/flandredaisuki/docker-images/virustotal \
  vt init -k "${VT_API_KEY}"
```

```sh
alias vt-scan='docker run --rm -it \
  -u "$(id -u):$(id -g)" \
  -v "$HOME:/home/user:ro" \
  -v "$(pwd):/app:ro" \
  ghcr.io/flandredaisuki/docker-images/virustotal \
  vt-scan'
```

## bw-cli

```sh
docker run --rm -it \
  -u "$(id -u):$(id -g)" \
  -e BW_HOST='https://your-bitwarden-or-vaultwarden.site' \
  -e EMAIL='your@email' \
  -v ./PASSWORD:/tmp/XYZ:ro \
  -v ./backups:/backups \
  ghcr.io/flandredaisuki/docker-images/bw-cli /bin/bash -c '
    bw config server "$BW_HOST"
    export BW_SESSION=$(bw login "$EMAIL" --passwordfile /tmp/XYZ --raw)
    bw export --format json --output /backups/personal_backup.json --session "$BW_SESSION"
    bw lock
  '
```

## update-github-actions

The GitHub CLI reads authentication from `GH_TOKEN`:

```sh
update-github-actions() {
  docker run --rm -it \
    -u "$(id -u):$(id -g)" \
    -e "GH_TOKEN=$(gh auth token)" \
    -v "$(pwd):/app" \
    ghcr.io/flandredaisuki/docker-images/update-github-actions \
    update-github-actions "$@"
}
```

```sh
update-github-actions .github/workflows/example.yml
```

## hath

The build is based on [frosty5689/docker-hath](https://github.com/frosty5689/docker-hath) and replace the deprecated base image `openjdk:8u212-jre-alpine` with `eclipse-temurin:8-jre-alpine`, however `eclipse-temurin:8-jre-alpine` has only an `amd64` build.

```sh
docker run \
  --name hath \
  --user "$(id -u):$(id -g)" \
  -v /path/to/your/hath/cache:/hath/cache \
  -v /path/to/your/hath/data:/hath/data \
  -v /path/to/your/hath/download>:/hath/download \
  -v /path/to/your/hath/log:/hath/log \
  -v /path/to/your/hath/tmp:/hath/tmp \
  -e "HATH_CLIENT_ID=${HATH_CLIENT_ID}" \
  -e "HATH_CLIENT_KEY=${HATH_CLIENT_KEY}" \
  -e "TZ=${TZ}" \
  -p "${HATH_PORT}/tcp" \
  ghcr.io/flandredaisuki/docker-images/hath
```
