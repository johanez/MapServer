# syntax=docker/dockerfile:1.7
#FROM ubuntu:24.04
# Ubuntu 24.04 gdal version
FROM ghcr.io/osgeo/gdal:ubuntu-small-3.12.2

ARG REPO_URL
ARG APT_REPOSITORY
ARG PYPI_REPOSITORY

ENV DEBIAN_FRONTEND=noninteractive
# Fix for php -v segfault in build.sh
ENV LD_PRELOAD=""

RUN REPOSITORY_BASE="${REPO_URL%/}/" \
    && test -n "${REPO_URL}" \
    && rm -f /etc/apt/sources.list.d/* /etc/apt/sources.list \
    && test -n "${APT_REPOSITORY}" \
    && printf 'deb %s%s noble main restricted universe multiverse\n' "${REPOSITORY_BASE}" "${APT_REPOSITORY}" > /etc/apt/sources.list \
    && printf 'deb %s%s noble-security main restricted universe multiverse\n' "${REPOSITORY_BASE}" "${APT_REPOSITORY}" >> /etc/apt/sources.list \
    && printf 'deb %s%s noble-backports main restricted universe multiverse\n' "${REPOSITORY_BASE}" "${APT_REPOSITORY}" >> /etc/apt/sources.list \
    && printf 'deb %s%s noble-updates main restricted universe multiverse\n' "${REPOSITORY_BASE}" "${APT_REPOSITORY}" >> /etc/apt/sources.list \
    && mkdir -p /etc/apt/auth.conf.d /run/secrets \
    && ln -s /run/secrets/netrc /etc/apt/auth.conf.d/repository.conf

# Disable peer verification only to bootstrap CA certificates; later APT requests verify TLS normally.
RUN --mount=type=cache,target=/var/cache,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    --mount=type=cache,target=/root/.cache \
    --mount=type=secret,id=netrc,target=/run/secrets/netrc,required=true,mode=0600 \
    apt-get -o Acquire::https::Verify-Peer=false update \
    && apt-get -o Acquire::https::Verify-Peer=false install --no-install-recommends --assume-yes ca-certificates

RUN --mount=type=cache,target=/var/cache,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    --mount=type=cache,target=/root/.cache \
    --mount=type=secret,id=netrc,target=/run/secrets/netrc,required=true,mode=0600 \
    apt-get update \
    && apt-get upgrade --assume-yes \
    && apt-get install --no-install-recommends --assume-yes \
        apt-transport-https \
        bison \
        build-essential \
        cmake \
        flex \
        git \
        gnupg \
        curl \
        locales \
        libboost-dev \
        libcairo2-dev \
        libcurl4-gnutls-dev \
        libexempi-dev \
        libfcgi-dev \
        libfreetype6-dev \
        libfribidi-dev \
        libgdal-dev \
        libgeos-dev \
        libgif-dev \
        libharfbuzz-dev \
        libjpeg-dev \
        libpng-dev \
        libpq-dev \
        libproj-dev \
        libprotobuf-c-dev \
        libpcre2-dev \
        libtiff-dev \
        libxml2-dev \
        ninja-build \
        pkg-config \
        protobuf-c-compiler \
        python3 \
        python3-dev \
        python3-pip \
        python3-venv \
        python3-setuptools \
        python3-setuptools-whl \
        python3-pkg-resources \
        software-properties-common \
        sudo \
        swig \
        tzdata \
        wget \
        zlib1g-dev \
    # For start.sh script \
        php8.3-dev \
    # For setup.sh script \
        libgdk-pixbuf2.0-common=2.42.10+dfsg-3ubuntu3.4 \
        libgdk-pixbuf-2.0-0=2.42.10+dfsg-3ubuntu3.4 \
        libgdk-pixbuf2.0-bin=2.42.10+dfsg-3ubuntu3.4 \
        libgdk-pixbuf-2.0-dev=2.42.10+dfsg-3ubuntu3.4



RUN echo "en_US.UTF-8 UTF-8" > /etc/locale.gen \
    && locale-gen \
    && update-locale LANG=en_US.UTF-8

ENV LANG=en_US.UTF-8

RUN REPOSITORY_BASE="${REPO_URL%/}" \
    && test -n "${PYPI_REPOSITORY}" \
    && printf '[global]\nindex-url = %s/api/pypi/%s/simple\n' "${REPOSITORY_BASE}" "${PYPI_REPOSITORY}" \
        > /etc/pip.conf

WORKDIR /workspace
