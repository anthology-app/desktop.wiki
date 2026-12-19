Open **Preferences** from the main menu.

[Playback](#playback) · [Network](#network) · [Downloads](#downloads) · [Caches](#caches) · [Backup](#library-backup) · [Privacy](#privacy-and-history)

## Playback

| Setting | Default | What it does |
| --- | --- | --- |
| General → Video previews on hover | On | Shows silent previews without recording a play. |
| General → Close to tray | Off | Keeps playback running if your desktop has a tray. |
| Hardware decoding | On | Uses supported graphics hardware. Turn it off if video stutters. |
| Playback memory | On | Remembers the last item and queues separately. |
| Songs to preload | 1 | Choose 0–5. Zero stops preloading. |
| Normalize music volume | Off | Evens out song volume, including downloads. |

Restored queues wait for you to start playback. Set **Autoplay** separately in the Video and Music queues.

## Network

1. Under **Network → Proxy mode**, select system settings, direct connection or a custom HTTP proxy.
2. For a custom proxy, enter `http://host:port`. Optional credentials go in the desktop keyring.
3. Choose **Apply**. Restart active downloads to use the new route.
4. Choose **Test connection** to send a test request to YouTube.

HTTPS proxy addresses, SOCKS and automatic proxy scripts are unsupported. [Android sync](https://github.com/anthology-app/desktop/wiki/Sync-with-Android) uses your local network or VPN.

## Downloads

Open **Storage** to verify files, change download folders or choose a video quality limit. The default video cap is 1080p.

| Media | Default Arch folder |
| --- | --- |
| Music | `~/.local/share/anthology/downloads/music` |
| Video | `~/.local/share/anthology/downloads/videos` |

Changing folders copies and verifies managed files before retiring originals. An interrupted move may leave an extra copy.

## Caches

| Storage setting | Default | Range |
| --- | --- | --- |
| Maximum cached songs | 250 | 0–10,000 |
| Maximum cached images | 256 | 0–10,000 |
| Metadata cache entries | 512 | 128–8,192 |

- **Stop new music caching** by switching off **Cache music while playing**. Complete cached songs stay playable.
- **Free disk space** with **Clear music cache** or **Clear artwork cache**. Your downloads stay intact.
- **Disable persistent caching** for songs or images by setting the corresponding limit to zero.

Older unused items go first. Disk limits can reduce how many fit. Use [Downloads](https://github.com/anthology-app/desktop/wiki/Downloads) for files you want to keep.

## Library backup

1. Open **Storage → Back up or restore library**.
2. Export your playlists, follows, likes and portable preferences to a JSON file.
3. Select **Include playback history** if you also want history and resume positions. It starts off.

**Back up media files separately.** The export excludes downloads, caches, credentials and device-specific paths.

To restore, select the JSON file and restart Anthology to apply imported preferences. Restore adds missing records and preserves existing ones. The file limit is 16 MiB.

## Search

- Video and Music each keep up to 50 submitted searches on this device.
- **Your Library** searches stay local.
- **Live search suggestions** starts off. Turning it on sends partial queries to YouTube after two characters and a short pause.

## Privacy and history

| Under Privacy | Effect |
| --- | --- |
| **Pause Playback History** | Stops new plays and progress updates. Keeps existing records. |
| **Pause Search History** | Stops saving new searches. |
| **Clear search history** | Clears recent queries in both modes. |
| **Clear Playback History** | Removes plays, positions and queue progress from library views. |
| **Reset recommendations** | Clears feedback and cached suggestions. Keeps your library and history. |

**Before clearing playback history**, remember that paired devices also clear shared copies at the next sync. Earlier activity may remain in the local recovery journal.

## Optional community services

All start off under **Privacy → Community services**.

| Service | What you get | What it sends |
| --- | --- | --- |
| SponsorBlock | Skips sponsors and selected categories | Partial video hash to `sponsor.ajay.app` |
| DeArrow titles | Alternative titles | Partial video hash to `sponsor.ajay.app` |
| DeArrow thumbnails | Selected video frames | Video ID and time to `dearrow-thumb.ajay.app` |
| Return YouTube Dislike | Estimated dislikes | Video ID to `returnyoutubedislikeapi.com` |

DeArrow changes only the display. Hover over a replacement title for the original. Turn the options off to restore the original titles and images.

## Library and maintenance

| Data | Usual location |
| --- | --- |
| Arch library and default downloads | `~/.local/share/anthology/` |
| Arch music and artwork caches | `~/.cache/anthology/` |
| Flatpak test profile | `~/.var/app/com.vysp3r.Anthology/` |

**Before a downgrade**, quit Anthology and copy the full application data directory and any custom download folders. A portable JSON backup alone is insufficient.

See [installation and downgrades](https://github.com/anthology-app/desktop/wiki/Installation#remove-or-downgrade).
