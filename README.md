## Homelab Forge

The forge contains **guides** in the [docs](./docs/HOME.md), and **files** for each
past but also current setup in my homelab.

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

- Services wise, Quadlets work natively and can attach as `systemd` units.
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

> [!TIP]
> See the [`02-image-based/`](./02-image-based/) WIP.
> 
> [Docs Page](./docs/02-guide.md) WIP.

---

### 01 The Revision
Gitea, and Woodpecker were replaced by **Forgejo** and
**Forgejo Runner** respectively. This was decided as Gitea
is a for-profit company and using FOSS is important.

Additionally, two (2) new services were introduced. Navidrome for music, and
syncthing for backing-up files.

> [!TIP]
> See the [`01-rpi-v2/`](./00-rpi-v2/) directory for related files.
>
> [Docs Page](./docs/01-guide.md).

---

### 00 The Beginning
A self-hosted setup of **Gitea**, and **Woodpecker**. Gitea acted
as my local forge, and Woodpecker integrated for continuous
integration and continuous delivery for Docker images.

> [!TIP]
> See the [`00-rpi-v1/`](./00-rpi-v1/) directory for related files.
>
> [Docs Page](./docs/00-guide.md).
