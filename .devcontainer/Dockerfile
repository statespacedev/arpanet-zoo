FROM mcr.microsoft.com/devcontainers/base:bookworm

ENV DEBIAN_FRONTEND=noninteractive

# Packages required by arpanet-zoo (`arpa build`, `arpa install`, `arpa up`,
# `arpa tty`, `arpa web`, `arpa graph`, and all cages including DPS8M/Multics).
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
    curl \
    git \
    graphviz \
    inetutils-telnet \
    iproute2 \
    iputils-ping \
    libpcre2-dev \
    libpng-dev \
    libsdl2-dev \
    libuv1-dev \
    make \
    net-tools \
    patch \
    pkg-config \
    procps \
    python3 \
    rsync \
    tmux \
    unzip \
    xz-utils \
    zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*
