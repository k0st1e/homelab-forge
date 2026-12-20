## Prerequisites

- A [docker-compose.yml](./docker-compose.yml) file in the Pi.
- The [Feishin client](https://flathub.org/en/apps/org.jeffvli.feishin) for my laptop and [Amperfy client](https://apps.apple.com/gr/app/amperfy-music/id1530145038) for the iPhone.
- `ND_AUTOIMPORTPLAYLISTS: “false”` in the compose file is set to `false` because I don't like auto importing `m3u` files.
- A `.navidrome` directory has the app's data.
- The `/mnt/ssd/Music Collection` is the music collection.

## Dashboard

- Navidrome serves a web application we can access.

<figure>
  <img src="./screenshots/01-dashboard.png" width="1000">
  <figcaption>Figure 1. Navidrome Dashboard - Users Tab.</figcaption>
</figure>

## Scrobbling

- Scrobbling to ListenBrainz means that we have a key that we are using and we provide ListenBrainz our listening activity.
- Scrobbling is rather helpful as it offers analytics, and recommendations based on our music listening habits.

<figure>
  <img src="./screenshots/02-scrobbling.png" width="1000">
  <figcaption>Figure 2. Navidrome Dashboard - Scrobbling Tab.</figcaption>
</figure>

## Scrobbling Key from ListenBrainz

- Using the token from ListenBrainz paired with scrobbling in Navidrome.

<figure>
  <img src="./screenshots/05-listenbrainz.png" width="1000">
  <figcaption>Figure 3. ListenBrainz User Settings Tab.</figcaption>
</figure>

## Feishin Client

### Managing Servers

- We can manage the servers we connect to from our clients.

<figure>
  <img src="./screenshots/03-feishin-server.png" width="1000">
  <figcaption>Figure 4. `Manage servers` option.</figcaption>
</figure>

### Managing Servers Details

- An example of connecting to a server.

<figure>
  <img src="./screenshots/04-feishin-server-details.png" width="1000">
  <figcaption>Figure 5. Adding a server.</figcaption>
</figure>
