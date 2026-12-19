## Arch Linux packages

Run `uname -m` and download the matching package and `SHA256SUMS` from the same [GitHub release](https://github.com/anthology-app/desktop/releases).

| System | Package suffix |
| --- | --- |
| Arch Linux or CachyOS on Intel or AMD | `-x86_64.pkg.tar.zst` |
| Arch Linux ARM on 64-bit ARM | `-aarch64.pkg.tar.zst` |

If a package is unavailable, [build from source](https://github.com/anthology-app/desktop/blob/main/docs/development.md).

### Deno on Arch Linux ARM

Anthology needs Deno 2.9.8 or newer in the 2.x series. If your repositories provide it, pacman can install it with Anthology. Otherwise, download the matching `anthology-VERSION.tar.gz` source archive from the release and extract it. Install `base-devel`, then run the following from the extracted source directory as a regular user. Review the [Deno recipe](https://github.com/anthology-app/desktop/blob/main/packaging/arch/deno-bin/PKGBUILD) before building.

```bash
sudo pacman -Syu --needed base-devel
(cd packaging/arch/deno-bin && makepkg -si)
```

This installs the upstream runtime as a separate system package. Check for runtime updates when upgrading Anthology.

### Install or upgrade

If you previously used the dedicated pacman repository, remove its `[anthology]` section from `/etc/pacman.conf`. Leave your installed app and local data in place.

Use a fresh directory containing only those two downloads. Update the system and verify the checksum before installing. Stop if verification fails.

```bash
sudo pacman -Syu
sha256sum --check --ignore-missing SHA256SUMS && sudo pacman -U ./anthology-*-"$(uname -m)".pkg.tar.zst
```

Repeat these steps for each new release. Pacman installs system dependencies. The checksum checks file integrity and does not provide a package signature.

Anthology 0.2.25 upgrades the desktop library on first launch and preserves saved data and existing Android pairing. Returning to Anthology 0.2.24 or earlier requires restoring a full application-data backup made before upgrading. Quit Anthology before backing up or restoring the data directory. For backup details, see [Settings and local data](https://github.com/anthology-app/desktop/wiki/Settings-and-Local-Data#library-and-maintenance).

Launch Anthology from your application menu or run:

```bash
anthology
```

The welcome screen offers **Set Up Playback** to download yt-dlp from GitHub. Choose **Do This Later** to let Anthology set it up when playback or a download first needs it. The app updates yt-dlp in the background. [Native packaging](https://github.com/anthology-app/desktop/blob/main/docs/packaging.md)

## Flatpak

Flatpak builds are for testing on x86_64 and ARM64. They include yt-dlp and use separate app data. They are not published on GitHub Releases or Flathub. See the [developer build instructions](https://github.com/anthology-app/desktop/blob/main/docs/flatpak.md).

## Build from source

A development build requires Vala, Meson, Ninja, GTK4, libadwaita, libmpv, Python, and the pinned helper dependencies. Follow the [development guide](https://github.com/anthology-app/desktop/blob/main/docs/development.md) for dependency versions, setup, and local launch commands.

## Removal and local data

`sudo pacman -Rns anthology` removes the app while preserving your library, caches, and downloaded media. For optional manual cleanup, quit Anthology and review the application data and cache directories listed in [Settings and local data](https://github.com/anthology-app/desktop/wiki/Settings-and-Local-Data). The default downloads live inside the application data directory; deleting that directory also deletes those files. Back up anything you want to keep. Downloads in custom folders outside it remain.

## Downgrading from Desktop 0.2.30

Desktop 0.2.30 upgrades the local library and preserves existing Android pairing. If you may return to Desktop 0.2.29 or earlier, quit Anthology and back up its application data before upgrading. Restore that backup before opening the older version.
