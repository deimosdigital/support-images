FROM ghcr.io/catthehacker/ubuntu:act-24.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    g++ \
    libc6-dev \
    && rm -rf /var/lib/apt/lists/*
