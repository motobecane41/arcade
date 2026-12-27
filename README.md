# Harbour Arcade

Harbour Arcade is a game launcher for 64-bit ARM devices running Sailfish OS.
Browse games, install individual RPMs and adjust touch controls across compatible games.

The first public release of the launcher is in preparation.

## Using Arcade

The [user guide](docs/USAGE.md) explains how to install games, add a GitHub
repository, adjust controls and manage updates.

## Game catalog

The launcher checks [catalog.json](catalog.json) at startup and keeps the last
valid copy for offline use. You can browse the public catalog without a GitHub
account. Downloading a game may require access to its repository.

Each entry identifies a release, its RPM and the expected SHA-256 checksum.
Games and their data remain subject to their respective licenses.
