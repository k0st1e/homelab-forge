## Homelab Forge

The forge contains guides and files for each past but also current setup of my homelab.

> [!NOTE]
> Current self-hosted services and their guides.
>
> | Setup Guide | File (`.yaml`) |
> |-------|------|
> | [Syncthing Guide](./01-rpi-v2/syncthing/syncthing-guide.md) | [docker-compose.yml](./01-rpi-v2/syncthing/docker-compose.yml) |
> | [Navidrome Guide](./01-rpi-v2/navidrome/navidrome-guide.md) | [docker-compose.yml](./01-rpi-v2/navidrome/docker-compose.yml) |
> | [Forgejo Guide](./01-rpi-v2/forgejo/forgejo-guide.md) | [Forge yml](./01-rpi-v2/forgejo/forge/docker-compose.yml) - [Runner yml](./01-rpi-v2/forgejo/runner/docker-compose.yml) |

## Timeline

### 02 The Overhaul

<u>Disclaimer</u>: Currently WIP.

Two server computers will work together to achieve the following:

- A second server will be introduced. It will host services 
such as Navidrome, Syncthing, Immich and Forgejo Runner for CI/CD.
- The Raspberry Pi will act as the source of truth. It will run lightweight,
containing Forgejo along with repositories that describe the operating system of the mini server along
with services defined as Podman Quadlets.

<figure>
  <img src="./02-image-based/research/image-based-approach.png" width="500">
  <figcaption>Figure 1. Image-based approach.</figcaption>
</figure>

- Services wise, they are defined as Podman Quadlet files and run as systemd units.
- The base-image will be described in a Containerfile and the Quadlets will be copied.

<figure>
  <img src="./02-image-based/research/container-file-quadlets.png" width="500">
  <figcaption>Figure 2. Containerfile and Quadlets.</figcaption>
</figure>

- The mini server can update to a newer version with all the image-based goodies; atomic updates,
reproducibility, stability, and roll-backs.

<figure>
  <img src="./02-image-based/research/pipeline-flow.png" width="500">
  <figcaption>Figure 3. Pipeline flow.</figcaption>
</figure>

<br>

> [!NOTE]
> Visit the docs page for additional information on how the image-based approach and Quadlets work.
>
> [Docs Page](./02-image-based/02-outline.md) WIP - Empty.

---

### 01 Raspberry Pi Setup
Gitea, and Woodpecker were replaced by **Forgejo** and
**Forgejo Runner** respectively. This was decided as Gitea
is a for-profit company and using FOSS is important.

Currently self-hosted services include [Navidrome](https://www.navidrome.org/) for music, [Syncthing](https://syncthing.net/) for back-up purposes, 
and [Forgejo](https://forgejo.org/)/[Forgejo Runner](https://forgejo.org/docs/v17.0/admin/actions/)
for my local forge and CI/CD.

<br>

> [!NOTE]
> Visit the docs page for additional information on how the services are configured.
>
> [Docs Page](./01-rpi-v2/01-outline.md).
