## Choose an Arch Linux package

Run `uname -m` to check your architecture.

| Result | Download the file ending in |
| --- | --- |
| `x86_64` | `-x86_64.pkg.tar.zst` |
| `aarch64` | `-aarch64.pkg.tar.zst` |

On Arch Linux ARM, check [Deno availability](#deno-on-arch-linux-arm) first.

## Before upgrading

- **Back up first** if you may downgrade. Quit Anthology and copy the [full application data directory](https://github.com/anthology-app/desktop/wiki/Settings-and-Local-Data#library-and-maintenance).
- If you are switching from the retired Forgejo package feed to GitHub downloads, remove only the `[anthology]` section that points to Forgejo from `/etc/pacman.conf`. Keep your installed app and data. If you use a maintained pacman repository, follow its upgrade instructions instead.

## Install or upgrade

1. Open [GitHub Releases](https://github.com/anthology-app/desktop/releases) and expand **Assets**. If a package is unavailable, you can [build from source](https://github.com/anthology-app/desktop/blob/main/docs/development.md).
2. Put the matching package and `SHA256SUMS` from that release in an empty folder.
3. Open a terminal in that folder and update your system.

   ```sh
   sudo pacman -Syu
   ```

4. Verify the download and install it only if the checksum passes.

   ```sh
   sha256sum --check --ignore-missing SHA256SUMS && sudo pacman -U ./anthology-*-"$(uname -m)".pkg.tar.zst
   ```

5. Open **Anthology** from the application menu. Follow [Getting started](https://github.com/anthology-app/desktop/wiki/Getting-Started) to set up playback.

Repeat these steps for a new release. The checksum verifies file integrity. Release packages are unsigned.

## Deno on Arch Linux ARM

Anthology needs Deno 2.x, version 2.9.8 or newer. If your repositories provide it, pacman can install it with Anthology.

Otherwise, use the separate Deno package.

1. Download and extract `anthology-VERSION.tar.gz` from the same release.
2. Review the [Deno recipe](https://github.com/anthology-app/desktop/blob/main/packaging/arch/deno-bin/PKGBUILD).
3. From the extracted source directory, run these commands as a regular user.

   ```sh
   sudo pacman -Syu --needed base-devel
   (cd packaging/arch/deno-bin && makepkg -si)
   ```

Check for Deno updates when upgrading Anthology.

## Remove or downgrade

```sh
sudo pacman -Rns anthology
```

Removal keeps your library, caches and downloads. **Deleting the data directory also deletes downloads in the default folders.**

| Downgrade | What you need |
| --- | --- |
| Between 0.2.30, 0.2.31 and 0.2.32 | These versions use the same library format |
| 0.2.30 or later to 0.2.29 or earlier | A full data backup from before the 0.2.30 upgrade |
| 0.2.25 or later to 0.2.24 or earlier | A full data backup from before the 0.2.25 upgrade |

Quit Anthology and restore a backup compatible with the older version before opening it.

## Flatpak

[Flatpak test builds](https://github.com/anthology-app/desktop/blob/main/docs/flatpak.md) are available through GitHub Actions for x86_64 and ARM64. They use separate app data and include yt-dlp. They aren’t published on GitHub Releases or Flathub.
