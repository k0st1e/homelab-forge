## Homelab Forge

This forge contains **guides** in the [docs](./docs/HOME.md), and **files** on how services are
setup in my homelab. Currently, the services are setup
with a humble little Raspberry Pi 4.

## Timeline

### 00 The Beginning
A self-hosted setup of **Gitea**, and **Woodpecker**. Gitea acted
as my local forge, and Woodpecker integrated for continuous
integration and continuous delivery for Docker images.

> [!TIP]
> See the [`00-rpi-v1/`](./00-rpi-v1/) directory for related files.
>
> [Docs Page](./docs/00-guide.md).

### 01 The Revision
Gitea, and Woodpecker were replaced by **Forgejo** and
**Forgejo Runner** respectively. This was decided as Gitea
is a for-profit company and using FOSS is important.

Additionally, two (2) new services were introduced. Navidrome for music, and
syncthing for backing-up files from my laptop.

> [!TIP]
> See the [`01-rpi-v2/`](./00-rpi-v2/) directory for related files.
>
> [Docs Page](./docs/01-guide.md).

### 02 The Overhaul

<u>Disclaimer</u>: This is early and work-in-progress research.

Two server computers will work together to achieve the following:

1. A second server will be introduced. I will refer to it as `main`. It will host services 
such as Navidrome, Syncthing, Immich and the Forgejo Runner for CI/CD.
2. The Raspberry Pi will act as the source of truth. It will run lightweight
containing Forgejo along with repositories that describe both the operating system of `main` along
with `main`'s services as Podman Quadlet files.
3. The Forgejo Runner will get new jobs, build the new images (from upstream) and push to the
Raspberry Pi's Forgejo package registry.
4. Now `main` can update to a newer version with all the image-based goodies; atomic updates,
reproducability, stability, and roll-backs.
5. As for the services, they will attach with podman. Quadlets work natively and can attach as
`systemd` units.

> [!TIP]
> See the [`02-image-based/`](./02-image-based/) directory for related files.
> 
> [Docs Page](./docs/02-guide.md) currently contains sketches and general ideas.


