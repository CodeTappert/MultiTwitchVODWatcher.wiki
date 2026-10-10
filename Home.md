# MultiTwitchVODWatcher — Usage

Play several Twitch VODs at once and keep them in sync. This page is a quick walkthrough.

> New here? Grab a build from the [Releases page](https://github.com/CodeTappert/MultiTwitchVODWatcher/releases), or see the [README](https://github.com/CodeTappert/MultiTwitchVODWatcher#readme) to build from source.

## 1. What you need

- The app (from [Releases](https://github.com/CodeTappert/MultiTwitchVODWatcher/releases)) or `npm start` from source. **Released builds bundle yt-dlp.**
- For **downloads** you also need [ffmpeg](https://ffmpeg.org) (yt-dlp merges video + audio with it). If it's missing the app shows a hint with a download link — put ffmpeg on your `PATH`, or drop it into the app's `bin/` folder.

## 2. Getting the VODs in

**a) `+ From URL` — let the app download them**

1. Click `+ From URL`.
2. Paste one or more Twitch VOD URLs, one per line.
3. Pick a **Quality** and a download folder, then **Download**.
4. Finished videos are added to the player automatically. Already-downloaded URLs are **skipped** (and non-master videos start muted).

**b) `+ Add VODs` — use files you already have**

1. Click `+ Add VODs` and select one or more video files.

**c) `Library` — reuse something you already downloaded**

1. Click `Library` to list your downloaded VODs (with thumbnails).
2. **Add** loads one into the player; **Delete** removes the file from disk.

## 3. Master + alignment

- The **first** video is the **master**. Offsets are relative to it.
- The others are **auto-aligned by their stream start time** (from the URL metadata), so they line up by real-world time.
- **Reorder / change master**: drag a tile's `⠿` handle onto another to reorder — drop one at the front to make it the master. (You can also hover → **Make master**.)

## 4. Playing

- **Play/Pause**: the button, `Space`, or your keyboard's **media key**.
- **Jump ±10s**: the `⏪ 10s` / `10s ⏩` buttons, `←` / `→`, or media next/previous.
- **Scrub**: drag the timeline at the bottom.
- **Speed**: pick `0.25×`–`4×` in the play bar — the videos stay in sync at any rate.
- **Resync**: `⟲ Resync` re-aligns every stream to the current position.
- **Fullscreen**: the `⛶` button (just videos + play bar). `Esc` or `F` toggles.

## 5. Per-VOD controls (hover a video)

Hover any video to reveal:

- a `⠿` **drag handle** (reorder / make master), **Remove**.
- **Audio**: mute + volume slider.
- **Sync**: the offset (`-1`, `-0.1`, type a value, `+0.1`, `+1`) and **Resync** for that one stream.

If the audio sounds like an echo, mute all but one — use the `🔊 All` toggle in the top bar, or per-video volume.

## 6. Timeline ruler

Click the `▾` button next to the timeline to expand a per-VOD ruler. Each bar shows a VOD's span on the shared timeline; the master is highlighted. Hover a bar for its offset, length, and real start time. The timeline always spans from the earliest start to the latest end, regardless of which VOD is the master.

## 7. Sessions & updates

- **Sessions are saved automatically** — VOD list, offsets, resume position, download folder, and language. Backups live in your user-data folder (`session.json.bak` + a `backups/` folder). In portable builds they sit next to the executable.
- **Export / Import** (`Export` / `Import` buttons) writes or loads a session as a JSON file — handy for sharing a setup.
- **yt-dlp** can update itself with the **Update yt-dlp** button in the URL panel. The app also has one-click **auto-update** for installed Windows/Linux builds.

## 8. Troubleshooting

- **"File not found"**: the file was moved/renamed. Click **Locate file…** — the offset and position are preserved.
- **yt-dlp not found**: released builds bundle it; for source builds install it, or drop `yt-dlp.exe` into a `bin/` folder next to the app.
- **Download needs ffmpeg**: install ffmpeg on your `PATH` (or in `bin/`), or pick a lower quality (480p/720p) that downloads as a single file.
- **Not perfectly aligned**: offsets come from stream metadata, which can differ slightly from when a streamer started their in-game timer. Open a tile's hover controls and nudge the **Sync** value.
- **App doesn't auto-update**: only installed Windows (NSIS) and Linux AppImage builds do; the portable `.exe` and unsigned macOS builds don't.
