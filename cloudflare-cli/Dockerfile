# syntax=docker/dockerfile:1

ARG PNPM_VERSION="12.29.0"

FROM ghcr.io/pnpm/pnpm:${PNPM_VERSION}

ARG NODE_VERSION="26.15.0"
ARG CF_VERSION="1.1.0"

RUN groupadd -g 1000 user \
 && useradd -m -u 1000 -g user -s /bin/sh user \
 && chown -R user:user /pnpm /app

USER 1000:1000

RUN pnpm runtime set node "${NODE_VERSION}" --global \
 && pnpm add --global --allow-build=workerd "cf@${CF_VERSION}" \
 && pnpm store prune \
 && test "$(cf --version)" = "${CF_VERSION}"

WORKDIR /app

CMD [ "cf" ]
