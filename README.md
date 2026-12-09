# Perl 5.26.3

[![Build on push](https://img.shields.io/github/actions/workflow/status/Mossuru777/perl-5.26.3/build-image.yml?branch=main&event=push&label=build%20on%20push)](https://github.com/Mossuru777/perl-5.26.3/actions/workflows/build-image.yml)
[![Debian 13 trixie](https://img.shields.io/badge/Debian-13%20trixie-A81D33?logo=debian)](https://www.debian.org/releases/trixie/)
[![Docker Hub last updated](https://img.shields.io/docker/last-updated/mossuru777/perl?logo=docker)](https://hub.docker.com/r/mossuru777/perl/tags)

This repository preserves Perl 5.26.3, the final release in the 5.26 series, in a Docker image based on Debian 13 (trixie). It includes App::cpanminus 1.7049.

## Use the image

Each successful publish updates both `5.26.3-trixie` and `5.26.3-latest` to point to the same image. Check [Docker Hub tags](https://hub.docker.com/r/mossuru777/perl/tags) for availability.

```sh
docker pull mossuru777/perl:5.26.3-trixie
docker run --rm mossuru777/perl:5.26.3-trixie perl -v
```

The workflow builds for `linux/amd64`, `linux/386`, `linux/arm64`, `linux/arm/v7`, `linux/ppc64le`, and `linux/s390x`.

## Build locally

Run these commands from the repository root.

```sh
docker build -t perl:5.26.3-trixie ./5.026.003-main-trixie
docker run --rm perl:5.26.3-trixie perl -v
```

## Automated builds

[Build perl](https://github.com/Mossuru777/perl-5.26.3/actions/workflows/build-image.yml) runs when the Dockerfile, Perl patches, or build workflow change on `main`. It checks the Debian base image daily at 03:23 JST and rebuilds when its digest changes. To build on demand, select **Run workflow** and choose `main`.

Forked from [Perl/docker-perl at r20210127.0](https://github.com/Perl/docker-perl/tree/r20210127.0/5.026.003-main-buster).
