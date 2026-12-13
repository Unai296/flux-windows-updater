# Flux Music Windows updates

This public repository hosts Windows installers and the `latest.json` release manifest, including the installer SHA-256 checksum.

## Publishing

Run `publish-update.bat` in the developer project. It increments the patch version, builds the installer, creates the manifest, and publishes both files as the latest GitHub Release.

## Existing installations

Flux Music 1.0.3 and newer check for a release when launched and ask before downloading and installing it. A PC that is off or offline receives the prompt the next time Flux Music starts. Older installations need a one-time manual update to 1.0.3 or newer because they do not contain the startup checker.