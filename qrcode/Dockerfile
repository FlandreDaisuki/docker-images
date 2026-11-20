# syntax=docker/dockerfile:1

ARG ALPINE_VERSION="3.24.4"

FROM alpine:${ALPINE_VERSION}

RUN apk add --no-cache \
  imagemagick \
  libqrencode-tools \
  libwebp \
  zbar

WORKDIR /app

CMD [ "/bin/sh" ]
