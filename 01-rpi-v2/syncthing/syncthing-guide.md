## Prerequisites

- A [docker-compose.yml](./docker-compose.yml) file in the Pi.

- [Syncthing Tray](https://flathub.org/en/apps/io.github.martchus.syncthingtray) on the Laptop.

## Dashboards

<figure>
  <img src="./screenshots/01-syncthing-dashboards.png" width="1000">
  <figcaption>Figure 1. Left: Laptop - Right: Raspberry Pi</figcaption>
</figure>

## Directories Explanation

- Three (3) important conditions. Files are mirrored to the Pi. Trashed versioned at 14 days. Some excluding rules. 
- It is one way. Laptop files → (mirrored to) → Raspberry Pi. Not the other way around.
- It is possible in syncthing to do both ways, but I just want backups from the laptop.

```
Laptop folder is tracked
	If new file is added on laptop folder
		mirror it to the raspberry pi
		
	If tracked file deleted on laptop
		In the raspberry, move the file to the trash for 14 days
			>=14 days old, delete it
		
	If an excluded file / directory is added on laptop
		do nothing
```

## Folder Paths

<figure>
  <img src="./screenshots/02-folder-paths.png" width="1000">
  <figcaption>Figure 2. Left: Laptop – Right: Pi. Note the folder paths.</figcaption>
</figure>

## Trash Can File Versioning

<figure>
  <img src="./screenshots/03-trash-can-versioning.png" width="1000">
  <figcaption>Figure 3. Left: Laptop – Right: Pi. Note the “Trash Can File Versioning” on the Pi side.</figcaption>
</figure>

## Ignore Patterns

<figure>
  <img src="./screenshots/04-ignore-patterns.png" width="1000">
  <figcaption>Figure 4. Left: Laptop – Right: Pi. Note the “ignore patterns” at the Laptop side.</figcaption>
</figure>
