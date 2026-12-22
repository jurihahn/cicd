# Small build image for the component pipelines (cicd/cicd): PHP, Composer, Node, node-minify. No browsers, no Docker CLI.
# Node, npm, Composer and node-minify in the versions of jurihahn/cicd:v4.1.0; PHP 8.4 from Debian. linux/amd64 and linux/arm64.
FROM node:26.13.1-trixie-slim@sha256:abe7e5a82b61a8ef67b315b85497c9e65173387ccf2f4a029248184b8e020be5

LABEL maintainer="Juri Hahn <docker@hahn21.de>"

ENV DEBIAN_FRONTEND=noninteractive COMPOSER_ALLOW_SUPERUSER=1 CI=1 npm_config_loglevel=warn

RUN apt-get update \
 && apt-get upgrade -y \
 && apt-get install -y --no-install-recommends \
      ca-certificates curl git openssl unzip zip \
      php-cli php-curl php-mbstring php-xml php-zip php-xdebug \
 && rm -rf /var/lib/apt/lists/*

ADD --chmod=755 --checksum=sha256:04f8b003da4e3a2459056591fbfebd02b4dc3e5adeb158616b90cf55a65113ec https://getcomposer.org/download/2.11.3/composer.phar /usr/local/bin/composer

# The versions of today's image (package-lock.json is a copy of its /cicd/package-lock.json).
COPY package.json package-lock.json /cicd/
RUN cd /cicd && npm ci --ignore-scripts --no-audit --no-fund && npm cache clean --force && chmod 777 /cicd

CMD ["bash"]
