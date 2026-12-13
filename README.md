# Flux Windows Updates

This public repository hosts Flux Music for Windows releases. Each release includes the installer and a `latest.json` manifest with the version, installer URL, and SHA-256 checksum.

The installed updater checks `https://github.com/Unai296/flux-windows-updater/releases/latest/download/latest.json` and only installs a newer version after verifying the checksum.