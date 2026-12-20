For Arch Linux, use the packages on [GitHub Releases](https://github.com/anthology-app/desktop/releases). On other Linux distributions, see the [source build instructions](https://github.com/anthology-app/desktop/blob/main/docs/development.md) or [Flatpak test builds](#flatpak).

## Choose an Arch Linux package

Run `uname -m` to check your architecture.

| Result | Download the file ending in |
| --- | --- |
| `x86_64` | `-x86_64.pkg.tar.zst` |
| `aarch64` | `-aarch64.pkg.tar.zst` |

On Arch Linux ARM, check [Deno availability](#deno-on-arch-linux-arm) first.

## Before upgrading

- If you installed Anthology from a pacman repository, follow that repository’s upgrade instructions.
- If you installed a package from GitHub Releases, install the new package over the existing version. You can keep your library and downloads.
- To back up your library and media, quit Anthology and copy the [application data directory](https://github.com/anthology-app/desktop/wiki/Settings-and-Local-Data#library-and-maintenance) and any custom download folders.

## Install or upgrade

1. Open the [latest release](https://github.com/anthology-app/desktop/releases/latest) and expand **Assets**.
2. Put the matching package and `SHA256SUMS` from that release in an empty folder.
3. Open a terminal in that folder. This command installs the package only if verification succeeds.

   ```sh
   sha256sum --check --ignore-missing SHA256SUMS && sudo pacman -U ./anthology-*-"$(uname -m)".pkg.tar.zst
   ```

4. Open **Anthology** from the application menu. Follow [Getting started](https://github.com/anthology-app/desktop/wiki/Getting-Started) to set up playback.

Release packages are unsigned. The checksum verifies file integrity.

- **If verification fails or no files match**, check that both files came from the same release and that the package matches your architecture.
- **If pacman reports a dependency conflict**, check the named dependency. If your system is out of date, run a full system upgrade with `sudo pacman -Syu` and retry.

## Deno on Arch Linux ARM

Anthology needs Deno 2.x, version 2.9.8 or newer. If your repositories provide it, pacman can install it with Anthology.

Otherwise, use the separate Deno package.

1. Open the [latest release](https://github.com/anthology-app/desktop/releases/latest). Under **Assets**, download and extract `anthology-VERSION.tar.gz`, where `VERSION` is the release number.
2. Review the [Deno recipe](https://github.com/anthology-app/desktop/blob/main/packaging/arch/deno-bin/PKGBUILD).
3. From the extracted source directory, run these commands as a regular user.

   ```sh
   sudo pacman -S --needed base-devel
   (cd packaging/arch/deno-bin && makepkg -si)
   ```

Return to [Install or upgrade](#install-or-upgrade) to install Anthology. Check for Deno updates when upgrading Anthology.

## Uninstall Anthology

```sh
sudo pacman -Rns anthology
```

Removal keeps your library, caches and downloads. **Deleting the data directory also deletes downloads in the default folders.**

## Flatpak

[Flatpak test builds](https://github.com/anthology-app/desktop/blob/main/docs/flatpak.md) are available through GitHub Actions for x86_64 and ARM64. They use separate app data and include yt-dlp. They aren’t published on GitHub Releases or Flathub.
