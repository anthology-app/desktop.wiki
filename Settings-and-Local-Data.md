Open **Preferences** from the main menu.

[Playback](#playback) · [Network](#network) · [Downloads](#downloads) · [Caches](#caches) · [Backup](#library-backup) · [Privacy](#privacy-and-history) · [Community services](#optional-community-services) · [MCP](#local-mcp-server)

## Playback

| Setting | Default | What it does |
| --- | --- | --- |
| General → Video Previews | On | Shows silent previews on hover or keyboard focus without recording a play. |
| General → Close to Tray | Off | Keeps playback running if your desktop has a tray. |
| Hardware Decoding | On | Uses supported graphics hardware. Turn it off if video stutters. |
| Remember Last Played Items | On | Restores the last video and song with their positions. |
| Remember Queues | On | Keeps video and music queues between sessions. |
| Songs to preload | 1 | Choose 0–5. Zero stops preloading. |
| Normalize Music Volume | Off | Evens out song volume, including downloads. |

In **0.2.33**, open **Playback Statistics** to see the active decoder, resolution, buffering and dropped frames. Anthology tries direct GPU decoding on supported systems and can fall back to copy-based or software decoding.

Restored queues wait for you to start playback. Set **Autoplay** separately in the Video and Music queues.

## Network

1. Under **Network → Proxy mode**, select system settings, direct connection or a custom HTTP proxy.
2. For a custom proxy, enter `http://host:port`. If required, turn on **Proxy Authentication** and enter your username and password separately. Anthology stores credentials in the desktop keyring.
3. Choose **Apply**. Restart active downloads to use the new route.
4. Choose **Test Connection** to send a test request to YouTube.

HTTPS proxy addresses, SOCKS and automatic proxy scripts are unsupported. [Android sync](https://github.com/anthology-app/desktop/wiki/Sync-with-Android) uses your local network or VPN.

## Downloads

Open **Storage → Downloads** to change folders or set **Maximum video quality** for downloads. The default is 1080p. Choose **Verify Downloaded Files** to check for missing or changed files.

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
| Maximum cached browsing items | 512 | 128–8,192 |

- **Stop new music caching** by switching off **Cache Music While Playing**. Complete cached songs stay playable.
- **Free disk space** with **Clear Music Cache** or **Clear Image Cache**. Your downloads stay intact.
- **Clear Browsing Cache** removes cached suggestions and subscription feeds. It keeps your library, history, downloads and recommendation feedback.
- Set **Maximum cached songs** to zero to turn off song caching. Set **Maximum cached images** to zero to keep new images in memory only. Downloads and cached songs keep their artwork.

Older unused items go first. Disk limits can reduce how many fit. Use [Downloads](https://github.com/anthology-app/desktop/wiki/Downloads) for files you want to keep.

## Library backup

1. Open **Storage → Library Backup → Back Up or Restore**.
2. Turn on **Include Playback History** if you want to include history and resume positions. It starts off.
3. Choose **Export Backup** and save the JSON file. It includes playlists, follows, likes and portable preferences.

**Back up media files separately.** The export excludes downloads, caches, credentials and device-specific paths.

To import a backup, choose **Restore Backup**, select the JSON file and confirm **Restore**. Anthology adds missing records and keeps existing playlists, preferences and positions. Restart Anthology to apply imported preferences. The file limit is 16 MiB.

## Search

- Video and Music each keep up to 50 submitted searches on this device.
- **Your Library** searches stay local.
- Under **Privacy → Search**, **Live YouTube Suggestions** is off by default. Turning it on sends partial queries to YouTube after two characters and a short pause.

## Privacy and history

| Under Privacy | Effect |
| --- | --- |
| **Pause Playback History** | Stops recording new plays and progress. Keeps existing records. |
| **Pause Search History** | Stops saving new searches. |
| **Clear Search History** | Clears recent queries in both modes. |
| **Clear Playback History** | Removes plays, positions and queue progress from library views. |
| **Reset Recommendations** | Clears feedback and cached suggestions. Keeps your library and history. |

If both devices share playback history, clearing it also clears shared copies at the next [sync](https://github.com/anthology-app/desktop/wiki/Sync-with-Android). The local recovery journal retains earlier activity even when sync is off.

## Optional community services

All start off under **Privacy → Community Services**.

| Service | What you get | What it sends |
| --- | --- | --- |
| SponsorBlock | Skips sponsors and selected categories | Partial video hash to `sponsor.ajay.app` |
| DeArrow Titles | Alternative titles | Partial video hash to `sponsor.ajay.app` |
| DeArrow Thumbnails | Selected video frames | Video ID and time to `dearrow-thumb.ajay.app` |
| Return YouTube Dislike | Estimated dislikes | Video ID to `returnyoutubedislikeapi.com` |

In **0.2.33**, SponsorBlock marks segments on the timeline. Choose automatic skipping, a prompt or neither for each category. You can undo a skip or jump to a highlight.

DeArrow changes only the display. In **0.2.33**, choose **Show Original Metadata** in a video’s menu to temporarily restore its title and thumbnail. Hover over a replacement title for the original. Turn the options off to restore the original titles and images.

## Local MCP server

The MCP server is off by default. While enabled, any process running under your desktop account can connect. Clients may send results to their AI provider.

In **0.2.33**, access starts at **Read Only**, including when upgrading from 0.2.32 with the server enabled. Clients can read playback, queues and playlists and look up public media. Choose **Playback Control** to allow playback and queue changes, **Custom** to grant individual permissions for playback, library edits, downloads and history, or **Full Access** to allow all four. Changing permissions disconnects all clients. Reconnect to use the new permissions.

In **0.2.32**, enabling the server also allows history access, playback control, playlist edits and download management.

1. Open **Preferences → Privacy → MCP Server** and turn on **Enable MCP Server**.
2. Choose **Copy Connection Command** and paste it into your client’s local stdio server setup.
3. Keep Anthology open while you use the client. Turn off **Enable MCP Server** to disconnect clients immediately.

## Library and maintenance

| Data | Usual location |
| --- | --- |
| Arch library and default downloads | `~/.local/share/anthology/` |
| Arch sync recovery checkpoint | `~/.local/state/anthology/` |
| Arch music and artwork caches | `~/.cache/anthology/` |
| Flatpak test profile | `~/.var/app/com.vysp3r.Anthology/` |

To back up your library and media, quit Anthology and copy the application data directory and any custom download folders. A [library export](#library-backup) excludes downloaded media.
