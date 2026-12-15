## What's New in Khua Player 0.9.1 (Build 16)

### ⬆️ Merged Upstream Khua Player 0.7.0 – 0.9.0
- **Native Dolby Vision Playback**: Improved Dolby Vision RPU processing, thumbnails, orientation handling, faster video opening, and Motion+ compatibility.
- **Blu-ray PGS Subtitles**: Added support for external `.sup` files and embedded PGS tracks in MKV and M2TS videos.
- **External Subtitle Autoload Switch**: Added a Subtitles menu toggle to turn automatic loading of external subtitles on or off.
- **Sync & Reliability Improvements**: Better audio/video sync when seeking, changing speed, or opening TS/AVI/MKV/MPEG/RMVB files, plus fixes for UTF-16/ASS subtitles.
- **Enhanced AI Caption Controls**: Audio-language selection, retry on transient read failures, and wait/stop controls when switching videos.

### 🌐 Open URL Network Video Streaming (Fork Enhancements)
- **Direct Network Playback**: Stream `http://`, `https://`, `rtmp://`, and `rtsp://` URLs via `⌘ + U` or **File -> Open Network URL...** with native libavformat network I/O and reconnect handling.
- **AI Subtitles for Network Streams**: On-device speech transcription and translation for online videos with resilient reader reopen support.
- **Sandboxed Subtitle Caching**: Automatic SHA-256 canonical URL fingerprinting (stripping volatile CDN tokens) under `~/Library/Caches/.../Captions/`, with instant cache reuse on reopen and LRU/age pruning.
- **Export Subtitles**: Save active subtitles to local `.srt` files via **Subtitles -> Export Subtitle...**.
- **Background Completion Notifications & Partial Saving**: macOS Notification Center alerts (`UNUserNotificationCenter`) when background transcription finishes, window close confirmation prompts, and `*.part.srt` draft preservation on cancellation or exit.

### 🌍 Localization
- Fully localized across all **17 supported languages** (410 keys x 17 locales).

---

### Assets
- `Khua-0.9.1.dmg`: macOS Disk Image (drag-and-drop installer)
- `Khua-0.9.1.zip`: Standalone application zip archive
