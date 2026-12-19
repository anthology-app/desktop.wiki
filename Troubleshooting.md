## Search or playback fails

1. Check your connection and try another public video or song.
2. Open **Preferences → General → Troubleshooting**. Check the Video and Music helper rows.
3. Under **Public Playback Check**, choose **Run Check**. It plays a short public sample silently. Choose **Cancel** to stop.
4. Fix the reported issue and choose **Retry Playback**.

The helper checks run offline. The public sample contacts YouTube and may download yt-dlp on first use with the Arch package.

| Result | Next step |
| --- | --- |
| Missing dependency | Update the app and restart it. For a source build, check the [required versions](https://github.com/anthology-app/desktop/blob/main/docs/development.md). |
| yt-dlp setup fails | Check access to GitHub and your [proxy settings](https://github.com/anthology-app/desktop/wiki/Settings-and-Local-Data#network). |
| Only one item fails | It may be private, removed, region-restricted or require an account. |
| Audio or video output error | Check the selected audio device and graphics support. |

## Video and desktop controls

| Symptom | Try this |
| --- | --- |
| Video stutters | Disable **Preferences → Playback → Hardware decoding** and retry. |
| Picture disappears after resizing | Update to 0.2.5 or later. |
| Subtitles unavailable | Try another video. Caption availability can differ from playback availability. |
| Cannot seek | Check whether the stream is live. |
| Closing the window quits | Enable **Close to tray** and check that your desktop has a working tray host. |
| An old build reports a non-C locale | Update the app. As a temporary workaround, run `LC_ALL=C.UTF-8 anthology`. |

## Downloads and library

| Symptom | Try this |
| --- | --- |
| A download fails | Check free space and folder permissions, then choose **Retry Download**. |
| A song is missing offline | Only complete songs appear in **Cached Songs**. Use [Downloads](https://github.com/anthology-app/desktop/wiki/Downloads) to keep a copy. |
| A playlist refresh fails | Keep the saved copy and retry when connected. |
| Subscriptions look unchanged | A successful refresh stays current for 30 minutes. |
| Older uploads stop loading | Choose **Load older uploads**. Automatic loading requires unfiltered **Recent first**. |
| An older version cannot open the library | See [downgrade and backup instructions](https://github.com/anthology-app/desktop/wiki/Installation#remove-or-downgrade). |
| Android won’t connect | Follow the [sync checklist](https://github.com/anthology-app/desktop/wiki/Sync-with-Android#fix-a-connection). |

## Report a problem

[Open an issue](https://github.com/anthology-app/desktop/issues) with your app version, the steps to reproduce the problem and the diagnostic message.

**Leave out private URLs, credentials, pairing codes and personal library data.**
