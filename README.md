# Media Downloader

Download videos and music from YouTube, X, Instagram, TikTok and more than 1,000 other sites, right from Firefox.
The work is done by [yt-dlp](https://github.com/yt-dlp/yt-dlp) on your own computer: no website in between, no ads, no account.

**[Download for Firefox](https://github.com/hashgesh-alt/md-tools/releases/latest/download/media-downloader.xpi)** · version 1.6.3 · Windows

<p>
<img src="screenshots/popup-download.png" width="260" alt="Choosing the quality of a video">
<img src="screenshots/popup-queue.png" width="260" alt="Download queue with progress">
<img src="screenshots/popup-settings.png" width="260" alt="Settings">
</p>

## Where is the download button?
| Page | Button |
|---|---|
| YouTube video | In the row under the video, left of **Like** |
| YouTube Shorts | In the column right of the video, above **Like** |
| X (Twitter) | Under the post, in the reply / repost / like row |
| Instagram | Next to Like / Comment / Share under the post (or at the top left of the video) |
| TikTok and other sites | Move the mouse over the video: the button appears at its top left |
| Any page | The toolbar icon, or right-click > *Download video* / *Download as MP3* |

## Install (2 minutes)
1. Open the download link above in **Firefox** (desktop, version 140 or newer).
   Click the downloaded file in Firefox's download list, then click **Add**.
2. A setup page opens and saves a small setup file. Click **Run setup**.
   If Windows says "Windows protected your PC", click **More info**, then **Run anyway**.
   A window shows the progress; it takes a few minutes.
3. When the page says **Ready**, open a video page and press the download button.

Firefox keeps the add-on up to date by itself, and the download engine updates itself every 2 days.

## What it can do
- **Video** in the quality you choose: Best, 8K, 4K, 2K, 1080p, 720p, 480p. MP4 that plays everywhere (or a higher frame rate if you prefer).
- **Audio only**: MP3 (320 kbps), M4A, FLAC or WAV, with cover art.
- **Dubbed videos**: picks the Turkish, English, German, Spanish, French, Arabic or Russian audio track when the video has one.
- **Trim**: download only a part, for example from 0:30 to 1:45.
- **Playlists**: the whole list or only the videos you tick.
- **Batch**: paste many links, one per line.
- **Subtitles** (SRT, or embedded in the video), **thumbnails**, and the **images** on a page (Images tab).
- **Cut sponsor segments** on YouTube.
- **Queue** with real percentage, speed and time left; up to 5 downloads at the same time; speed limit.
- Files go to your normal **Downloads** folder and show in Firefox's download list, or to a folder you choose.
- **Right-click** a page or link: *Download video* / *Download as MP3*. Shortcuts: **Alt+Shift+V** video, **Alt+Shift+M** MP3.

## Supported sites
**Download button right on the page**

| Site | What you can download |
|---|---|
| YouTube | Videos, Shorts, playlists, music, up to 8K, MP3, subtitles |
| X (Twitter) | Videos and GIFs in posts |
| Instagram | Reels and videos; photos with the Images tab |
| TikTok | Videos |
| Facebook, Vimeo, Reddit, Twitch, Dailymotion | Videos (button over the video) |

**With the toolbar icon or right-click**: every site that yt-dlp supports, more than 1,000, for example SoundCloud, Bandcamp, Bilibili, Pinterest, news sites and many TV channel sites ([full list](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md)).

**Private or age-limited videos**: choose *Try with my login*. Your login is sent only to that site and only for that download.

**Not supported**: services with DRM copy protection such as Netflix, Disney+, Prime Video, Spotify and Apple Music.

## What is installed on your computer
Everything is in one folder, `%LOCALAPPDATA%\MediaDownloader`. No administrator rights, nothing in Program Files, nothing starts with Windows.

| Part | From | Why |
|---|---|---|
| Python 3.12 (portable) | python.org | Runs the engine. Does not touch another Python. |
| yt-dlp | pypi.org | The downloader |
| ffmpeg | pypi.org | Joins video and audio, makes MP3s, trims |
| Deno | github.com/denoland | Needed by YouTube for some videos |
| A small bridge + one registry entry per browser | this add-on | Lets the browser talk to the engine |

Every part is checked against its official checksum before it is used. The add-on sends no data anywhere.

**Remove**: remove the add-on in `about:addons`, then delete the folder above.

## Questions
- **Chrome or Edge?** The engine works with them, but this download is for Firefox. Chrome only installs add-ons from its store.
- **Mac or Linux?** Not yet, the setup is for Windows.
- **Antivirus warning?** The setup is a plain script that is not code-signed, so Windows and some antivirus programs ask once. Do not turn your protection off; choose *Run anyway* or *Allow*.

## What's new in 1.6.3
- Instagram: the download button now sits next to Like / Comment / Share under the post, and is always visible.
- Instagram: if that row is not found (for example when logged out), the button stays at the top left of the video without hovering.

---
Use it only for content you have the right to download.
