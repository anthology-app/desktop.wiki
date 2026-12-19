## First launch

On the Arch package’s welcome screen, choose **Set Up Playback** to get yt-dlp or **Do This Later** to set it up when playback or a download first needs it. You can cancel setup and retry if it fails. To revisit the guide, open **Help → Take the Tour**. Anthology checks for reviewed yt-dlp updates in the background after use.

## Watching and listening

1. Choose **Video** or **Music** from navigation, open **Search** in the header or press Ctrl+F, enter a query, and press Enter. New profiles show a labeled sidebar. Use the sidebar button or F9 to hide or show the full sidebar. If you previously used compact icons, the sidebar starts hidden. In narrow windows, the navigation button opens the full-page navigation view. Use the category selector on the results page to search for videos, songs, artists, albums, channels, or playlists as available.
2. Open a video to watch immediately, or a song to listen while staying on the current page. Albums, playlists, channels, and artists open their contents.
3. Use a card's menu to add it to the queue, like it, save it to a playlist, download it, share it, or view its details. Open the same actions by right-clicking, touching and holding, or pressing Shift+F10/Menu while media is focused. In a Browse row with several cards, move focus to the card you want before using the shortcut. You can also open the focused download row’s actions with Shift+F10 or Menu. Text fields, selectable text, and links retain their usual context menus. Choose **Cancel** in the full player to stop a video or song that is opening. Selecting another song or video takes priority over the pending request.
4. While browsing, songs use the bottom player bar and videos use a floating player at the bottom right. The floating player has play/pause, seeking, volume, expand, and close controls. Closing it stops playback. Right-click or touch and hold the video surface to open its actions. With the surface focused, you can also press Shift+F10 or Menu. Use its expand control or Ctrl+P to return to the video watch page without losing your position. Expand the music bar for its cover view. Use Back to return to the same page and scroll position. The music player exposes **Like** and **Add to playlist** directly. **Song options** groups radio, details, link copying, playback speed, and retry. In narrow music mini-players, open **More Song Options** for Up Next, Shuffle, Repeat, and volume. Ctrl+J opens **Up Next** beside the content on wide windows and on its own page on narrow windows. Short windows use smaller artwork, and Ctrl+F returns to provider search. Narrow video windows place elapsed and total time beside a full-width timeline above the transport controls. In the full video player, use a mouse click to pause or resume, or double-click for fullscreen. Double-clicking the floating video player returns to the watch page. On touchscreens, tap to reveal controls, double-tap the left or right third to seek backward or forward ten seconds, and double-tap the center for fullscreen. Repeating a side gesture adds another ten seconds. Seeking and muting show brief feedback that respects reduced motion. Loading status appears inside the player.
5. An ordinary video click starts a fresh watch session. Use **Add to queue** to append a video without interrupting playback, **Play next** to put it first, or play a playlist to keep its order. The watch page shows an explicit **Queue** or playlist above **Suggestions**, with a limited height, its own scrollbar, and the current position. Select a row to play it; drag upcoming videos into order or use their menus to move or remove them. In stacked layouts, the queue and **Up Next** follow the video details and **Comments**. Ctrl+J opens the Music queue. Both compact players offer a current-item menu for sharing, likes, playlist saves, downloads, and creator navigation when available; songs also offer Start radio. Both queues show the actual upcoming order, including shuffle and repeat-all cycles. Large queues remain responsive and playback state changes retain keyboard focus.

For videos, **Up next** shows one recommendation separately from your chosen queue. Up next and Suggestions use matching headings and responsive thumbnail sizes, while the queue uses compact rectangular thumbnails with duration badges. When queued videos leave no recommendation to preview, the empty Up next section is hidden and Autoplay remains available in the queue header. Explicit queued videos play first even when Autoplay is off. Once the queue finishes, enabled Autoplay shows a five-second countdown with **Play now** and **Cancel**; Escape also cancels it. Disabling Autoplay prevents recommended videos from starting.

In **Preferences**, choose whether to remember the last video/song and whether to keep queues between sessions. Both options start enabled. Turning either off leaves current playback running. Autoplay is off by default in both sections. Explicit queue entries take precedence over suggestions, and restoring a queue does not start playback automatically. Video cards show a Watched badge on the thumbnail and an inset progress bar only for unfinished videos, plus views and publication time when supplied by YouTube. Their menus let you mark a video watched or unwatched, or reset its progress. A manual status change on the currently playing video lasts until you start a new playback session. Mixed results group videos, music, playlists, and creators separately. Livestreams play at the live edge and do not save resume positions.

Open **Chapters** in the video details when chapters are available. Scroll the chapter strip horizontally and select a chapter with the mouse or keyboard to jump to its timestamp. Use the player settings to turn available subtitles on or off.

## Search and Help

The **Search** button opens the field over the current page. Press Escape to dismiss it before submitting. On the results page, edit the submitted query or change its category. Use Back to return to the previous page. Choose **Your Library** from the scope selector to search likes, history, playlist names and entries, and downloads on this device. Open search to choose a recent query, or type to match liked items and saved playlist titles before submitting a provider search. Suggestions support keyboard navigation, and recent queries have individual removal controls. Optional live YouTube suggestions can be enabled in **Preferences → Privacy → Search**; they are off by default. See [Search settings](https://github.com/anthology-app/desktop/wiki/Settings-and-Local-Data#search) for privacy and clearing controls.

**Try Again** repeats the failed request on searches, public collections, and watch suggestions. If the provider supplies a retry time, Anthology shows when another attempt is available.

Open **Help** in the main menu or press F1 for guidance on playback setup, search, downloads, privacy, Android sync, MCP clients, and shortcuts.

## Opening YouTube links

With the YouTube scope selected, paste a public YouTube link into the search field and press Enter. Videos and songs start playback; playlists, channels, artists, and albums open their contents. Supported links include `youtube.com/watch`, `youtu.be`, YouTube Music links, and channel handles. Recognized Shorts and unsupported pages show a clear error.

You can also pass a link on the command line:

```bash
anthology 'https://www.youtube.com/watch?v=dQw4w9WgXcQ&t=30s'
```

Links sent while Anthology is opening wait for the library and player. A second invocation forwards links to the running application. An explicit timestamp overrides the saved resume position; a link without one resumes normally.

The installed desktop entry advertises HTTP/HTTPS support for an explicit **Open With → Anthology** choice where your desktop offers it. Your default browser continues handling ordinary browser links; installing Anthology does not change browser associations.

See [Playback](https://github.com/anthology-app/desktop/wiki/Playback) for queues and subtitles or [Desktop controls](https://github.com/anthology-app/desktop/wiki/Desktop-Controls) for the shortcut list.
