# Skool Video Downloader (Paywall Removed)

A Chrome extension for downloading videos from Skool.com classrooms, community posts, and more. Supports multiple video platforms including Loom, YouTube, Vimeo, Wistia, and native Skool videos.

This is a fork of [serpapps/skool-downloader](https://github.com/serpapps/skool-downloader) with the license/activation paywall removed.

## Features

- Download videos from Skool.com pages
- Supports multiple video platforms:
  - Loom
  - Vimeo
  - YouTube (provides URL for external download)
  - Wistia
  - Native Skool embedded videos
- Download page content as Markdown (.md)
- Quality selection for supported platforms
- Progress tracking with cancel option

## Installation

1. Download or clone this repository
2. Open Chrome and navigate to `chrome://extensions`
3. Enable **Developer mode** (toggle in top right corner)
4. Click **Load unpacked**
5. Select the folder containing these extension files
6. The extension icon will appear in your Chrome toolbar

## How to Use

1. Navigate to a Skool page containing a video
2. Click on the extension icon in the Chrome toolbar
3. The extension will automatically detect videos on the page
4. Click **Download Video** to download the detected video
5. For some platforms, you can select video quality before downloading
6. Use **Download as .md** to save the page content as Markdown

### Supported Page Types

- Classroom lessons
- Community posts
- About pages
- Any Skool page with embedded videos

## Troubleshooting

**Extension shows old activation prompt:**
- Make sure you've completely replaced the old extension files
- In `chrome://extensions`, remove any old versions of the extension
- Reload the extension by clicking the refresh icon

**Video not detected:**
- Make sure the video has started playing (press play first)
- Click the refresh button in the extension popup
- Some videos may require you to be logged into Skool

## Disclaimer

This extension is intended for personal use only. Please respect the terms of service of the platforms you are downloading videos from. Only download content you have legitimate access to.

## Credits

- Original extension by [serpapps](https://github.com/serpapps/skool-downloader)
- Paywall removal by [agxinoia](https://github.com/agxinoia/Skool-Scraper)
