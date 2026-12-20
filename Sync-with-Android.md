## Pair your devices

Use the same local network or a VPN that lets your devices reach each other. Keep Anthology running on the computer during sync.

1. On the computer, open **Preferences → Sync** and turn on **Enable Sync**.
2. Choose **Pair Device**.
3. On Android, open **Settings → Sync** and enable sync.
4. Scan the QR code or use **Copy Pairing Code** and paste it on Android.
5. Choose **Sync now** on Android to check the connection.

**Keep the code private.** It works once and expires after five minutes. Never include it in a screenshot or bug report.

## Choose what to share

On the computer, open **Preferences → Sync → Sharing Options**. **Share Playback History** and **Share Playback Progress** are off by default. Enable each option on both devices to share that data.

| Data | When it syncs |
| --- | --- |
| Likes, follows, subscriptions, playlists and their order | Whenever sync is on |
| Recommendation feedback and recent collections | Whenever sync is on |
| Playback history and play counts | With history sharing enabled |
| Resume positions, watched status and resets | With progress sharing enabled |
| Downloads, queues, caches, paths and interface settings | Stay on each device |

The first sync merges existing libraries. Incoming progress takes effect the next time you play an item.

## Check progress

- **Paired Devices** shows when each device last connected and how many updates Android has confirmed during a transfer.
- The last sync time appears when Android reports it.
- Android may delay background work to save battery. Use **Sync now** for an immediate check.

## Fix a connection

| Problem | Try this |
| --- | --- |
| Desktop is unavailable | Open Anthology, unlock the desktop keyring and check that **Enable Sync** says **Ready**. |
| Wrong network | Under **Advanced → Network address**, select the network you share with Android. |
| Address changed | Check **Advanced → Computer address** and update the address on Android. |
| Name doesn’t resolve | Try the computer’s numeric LAN address. Avoid loopback and wildcard addresses. |
| Connection times out | Allow Android local network access. Check guest Wi-Fi isolation and the displayed TCP port on the computer’s firewall. |
| Certificate changed | Confirm the new code on the computer and pair again. |
| Version mismatch | Update both apps and retry. |

## Stop sharing

| Action | Result |
| --- | --- |
| Turn off **Enable Sync** | Stops transfers and keeps the pairing. |
| Choose **Disconnect** on desktop | Revokes that device’s access immediately. |
| Choose **Forget desktop** on Android | Removes the saved connection. If the computer was unreachable, choose **Disconnect** on the computer too. |

Turning off sharing leaves existing copies on the other device. To clear shared history on both devices, clear it while history sharing is enabled and let sync finish before disconnecting. Earlier activity can remain in the local sync journal for recovery.

Keep a separate [backup](https://github.com/anthology-app/desktop/wiki/Settings-and-Local-Data#library-backup). Sync cannot recover changes lost from every device.
