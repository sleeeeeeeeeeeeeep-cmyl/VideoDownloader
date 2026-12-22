# Video Downloader

[![Checks](https://github.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/actions/workflows/ci.yml/badge.svg)](https://github.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/sleeeeeeeeeeeeeep-cmyl/VideoDownloader)](https://github.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/releases/latest)

A free app for **Windows and Linux** that puts a **Download** button under YouTube videos and saves them to your
computer or your phone.
No ads, no account, no server: everything runs on your own computer, using the open-source
[yt-dlp](https://github.com/yt-dlp/yt-dlp) to do the downloading.

## Quick install

These lines **install** Video Downloader, and if you already have it (any version), they **update** it.

**Windows 10 or 11:**

1. Copy this line. It's one long line: use the copy button at its right-hand end so you get all of it.

   ```text
   powershell -c "[Net.ServicePointManager]::SecurityProtocol=3072;irm https://raw.githubusercontent.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/main/get.ps1|iex"
   ```

2. Hold the **Windows key** (the one with the Windows logo) and press **R**. A small box called **Run** opens in the
   bottom-left corner of the screen.
3. Click in the box, press **Ctrl+V** to paste the line, and press **Enter**.
4. A black window opens and shows each step. When it says **All done!**, Video Downloader opens by itself and the window
   closes after a few seconds. On a first install, the setup guide also opens in your browser.

**Linux:** open a terminal (on most systems: **Ctrl+Alt+T**), paste this line (**Ctrl+Shift+V**) and press **Enter**:

```sh
curl -fsSL https://raw.githubusercontent.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/main/install.sh | sh
```

Both download the newest release from this page, check it against its published SHA-256 checksums, and install it for
your account only (no administrator password).

**Then add the Download button** (once): install [Tampermonkey](https://www.tampermonkey.net) in your browser, open
[**install the button**](https://raw.githubusercontent.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/main/VideoDownloader.user.js)
and click **Install** on the page Tampermonkey shows. If Tampermonkey is already there, setup opens that page for you.
In Chrome, Edge, Brave and Opera, also switch on **Allow User Scripts** once:
[Add the Download button](#add-the-download-button-to-youtube) shows exactly where.

**To update later**, type this into the Run box (Windows key + R) on Windows, or into a terminal on Linux:

```text
video-downloader update
```

It works from version 4.7 on. On older versions, use the Quick install line above instead: it updates them too.
See [Updates](#updates).

Prefer to download a file instead? See [Install](#install) below.

## Contents

- [What it does](#what-it-does)
- [Install](#install)
- [Linux](#linux)
- [Add the Download button to YouTube](#add-the-download-button-to-youtube)
- [Downloading](#downloading)
- [Download types](#download-types)
- [Where your files go](#where-your-files-go)
- [Getting videos onto your phone](#getting-videos-onto-your-phone)
- [Age-restricted and members-only videos](#age-restricted-and-members-only-videos)
- [Your watch history, sorted by length](#your-watch-history-sorted-by-length)
- [Settings](#settings)
- [The Help menu](#the-help-menu)
- [Updates](#updates)
- [Troubleshooting](#troubleshooting)
- [Privacy and security](#privacy-and-security)
- [What runs on your PC (and why antivirus might warn)](#what-runs-on-your-pc-and-why-antivirus-might-warn)
- [Advanced: text version, command line and links](#advanced-text-version-command-line-and-links)
- [Uninstall](#uninstall)
- [For developers](#for-developers)
- [Please use responsibly](#please-use-responsibly)

## What it does

- **A Download button on YouTube**: on videos, Shorts, live streams and YouTube Music. One click downloads; a small
  menu next to it offers every type of download.
- **Eight download types**: Video, Phone, Best quality, Editor-friendly, Audio only, Clip (just part of a video),
  Whole playlist and Shrink. See [Download types](#download-types).
- **YouTube and most other video sites**: Instagram, TikTok, X, Vimeo, Twitch, Reddit, Facebook and
  [over a thousand more](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md). See [Other sites](#other-sites).
- **Paste a whole list of links at once**, one per line or separated by spaces.
- **Knows what you already have**: asks before downloading a video you already downloaded, and never adds the same
  video to the queue twice.
- **A queue that never loses anything**: click as many videos as you like. They download one after another, survive a
  restart, and wait patiently when the internet drops, then carry on by themselves.
- **Pause and resume**: half-finished downloads continue where they stopped.
- **Straight to your phone**: Phone downloads are made to play on every iPhone and Android, and can go into iCloud
  Drive, OneDrive or Google Drive so they appear on your phone.
- **Your watch history, sorted by length** (Windows): read your recent history from YouTube or import your whole
  history from Google Takeout, then sort, search and download from it.
- **Keeps itself working**: YouTube changes often, so the parts that talk to it (yt-dlp and Deno) update themselves
  every week, and Video Downloader itself updates in one click.
- **Private by design**: no tracking, your optional YouTube sign-in is encrypted, and nothing about you leaves your PC.
  See [Privacy and security](#privacy-and-security).

## Install

This section is for Windows. On Linux, see [Linux](#linux).

**You need** Windows 10 (version 1809 or newer) or Windows 11. No administrator rights are needed: everything is
installed for your Windows account only.

**The quickest way** is the one line in [Quick install](#quick-install). It does steps 1 to 3 below for you
(download, check, run Setup), and Windows doesn't show the "Windows protected your PC" warning because no downloaded
program is opened. To do it by hand instead:

1. Open the [latest release](https://github.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/releases/latest). Scroll down to
   **Assets** (click it if the list is folded away) and click **`VideoDownloader-x.y.zip`**, where `x.y` is the version
   number, for example `VideoDownloader-4.7.zip`. Don't take the "Source code" files or
   `VideoDownloader-extension-x.y.zip`.
2. Open your **Downloads** folder, right-click the ZIP and choose **Extract All...**, then **Extract**. (On Windows 11
   it may be under **Show more options**.) Setup can't run from inside a ZIP.
3. In the folder that opens, open **VideoDownloader** and double-click **`Setup.cmd`** (it may show as just `Setup`).
   - If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. This appears for any
     program that isn't code-signed or from the Microsoft Store.
4. Setup takes a minute or two. It:
   - installs the free helper programs [yt-dlp](https://github.com/yt-dlp/yt-dlp) (downloads),
     [FFmpeg](https://ffmpeg.org) (joins video and sound, converts) and [Deno](https://deno.com) (needed by YouTube)
     with Windows' own package manager, winget, if you don't already have them;
   - adds **Video Downloader** to your Start menu and desktop;
   - connects the browser button, and lists the app in **Settings > Apps** so it can be removed like any other program.
   - adds the `video-downloader` command (see [The video-downloader command](#the-video-downloader-command)) and a
     **Update Video Downloader** shortcut to the Start menu.
5. When it finishes, the setup guide opens. It walks you through adding the Download button (next section). If
   Tampermonkey is already in your default browser, the button's install page opens too: just click **Install**.

> [!TIP]
> **Check your download (optional).** Every release includes `SHA256SUMS.txt`. Open PowerShell (Start menu, type
> `powershell`, press Enter), then run these two lines, using your version number instead of `4.7`:
>
> ```powershell
> cd $HOME\Downloads
> Get-FileHash .\VideoDownloader-4.7.zip
> ```
>
> Compare the long code under **Hash** with the line for that file in `SHA256SUMS.txt` (capital or small letters don't
> matter). If they match, your file is exactly the one GitHub built from this repository.

**"winget was not found"?** Open the Microsoft Store, search for **App Installer**, install or update it, then run
Setup again.

## Linux

The Linux version does the same downloading as the Windows one, with its own window, and the same YouTube Download
button works with it. It runs on any current distribution (Ubuntu, Debian, Mint, Pop!_OS, Fedora, Arch, openSUSE,
ChromeOS's Linux, and others) and installs for your account only, so it never asks for your password.

**You need** Python 3.8 or newer (every current distribution has it) and, for the window, Tk.

### Install on Linux

The quickest way is the one line in [Quick install](#quick-install):

```sh
curl -fsSL https://raw.githubusercontent.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/main/install.sh | sh
```

It downloads the newest Linux release and checks it against the release's SHA-256 checksums before running anything
from it. (If your system has no `curl`, install it, for example `sudo apt install curl`.)

To do it by hand instead, download **`VideoDownloader-linux-x.y.tar.gz`** (`x.y` is the version number) from **Assets**
on the [latest release](https://github.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/releases/latest), then in a terminal
(using your version number instead of `4.7`):

```sh
cd ~/Downloads
tar -xzf VideoDownloader-linux-4.7.tar.gz
cd VideoDownloader-linux-4.7
sh install.sh
```

Setup:

- installs [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [Deno](https://deno.com) into
  `~/.local/lib/video-downloader/bin`, plus [FFmpeg](https://ffmpeg.org) if your system doesn't have it, each checked
  against the checksum its makers publish;
- adds **Video Downloader** to your applications menu and the `video-downloader` command to `~/.local/bin` (if a new
  terminal says `command not found`, log out and back in once: some systems only add `~/.local/bin` to the PATH
  then);
- registers `ytdl://` links, so the YouTube button can hand downloads to the app;
- if Tampermonkey is already in your default browser, opens the button's install page (click **Install**).

If setup says Tk is missing, install it and you're done:

| Distribution | Command |
| --- | --- |
| Ubuntu, Debian, Mint, Pop!_OS | `sudo apt install python3-tk` |
| Fedora | `sudo dnf install python3-tkinter` |
| Arch, Manjaro | `sudo pacman -S tk` |
| openSUSE | `sudo zypper install python3-tk` |

Then add the Download button exactly as on Windows: see
[Add the Download button to YouTube](#add-the-download-button-to-youtube). The first time you click it, your browser
asks whether to open **Video Downloader link**: allow it, and tick "always" so it doesn't ask again.

### Using it on Linux

The window works like the Windows one: paste links, pick a type, watch progress, pause and resume, remove downloads,
double-click a finished one to show it in your file manager, or a failed one to see why it failed. **Settings** has the
same tabs, and **Help** has the guide, "Check for updates now", "Check my connection" (DNS, secure connections, ping,
Wi-Fi and a speed test), the data folder and this page.

Or use the terminal:

```sh
video-downloader                                   # open the window
video-downloader https://youtu.be/...              # download as Video
video-downloader --type audio LINK [LINK...]       # also: phone, best, edit, playlist, shrink
video-downloader --again LINK                      # download it again, even if you already have it
video-downloader --resume                          # continue paused or waiting downloads
video-downloader update                            # update Video Downloader, yt-dlp and Deno
video-downloader reinstall                         # install the newest version again (repairs it)
video-downloader --update-now                      # update only yt-dlp and Deno
video-downloader --connection-check                # write and open a connection report
video-downloader --uninstall                       # remove it (asks about your settings and history)
video-downloader --help                            # everything it can do
```

Replace `LINK` with the video's address, for example `https://www.youtube.com/watch?v=dQw4w9WgXcQ`.

In the terminal, **Ctrl+C pauses**: nothing is lost, and `--resume` (or Resume in the window) carries on.

| | Windows | Linux |
| --- | --- | --- |
| Videos, phone, audio folders | `Downloads\Videos`, `\Phone`, `\Audio` | `~/Downloads/Videos`, `/Phone`, `/Audio` |
| Settings, history, logs | `%LOCALAPPDATA%\VideoDownloader` | `~/.local/share/video-downloader` (only your account can open it) |
| YouTube sign-in | Firefox, or an encrypted cookies.txt | Firefox, Chrome, Chromium, Brave, Edge, Opera or Vivaldi, or a cookies.txt readable only by you |
| Watch history sorted by length | Yes | Not yet |
| Notifications | Windows notifications | Your desktop's notifications (`notify-send`) |
| Updates | `video-downloader update`, or one click in the app; yt-dlp and Deno also weekly by themselves | The same |

Every download type, setting and troubleshooting tip below applies to Linux too, apart from the Windows-specific
paths and the watch history.

## Add the Download button to YouTube

The button is a small script that runs on YouTube pages. There are two ways to add it.

### Option 1: Tampermonkey (recommended, updates itself)

1. Install the free [Tampermonkey](https://www.tampermonkey.net) extension for your browser (Chrome, Edge, Firefox,
   Brave, Opera or Opera GX): open tampermonkey.net in that browser, click **Download** (or **Get from Store**), then
   **Add to Chrome** / **Get** / **Add to Firefox** on the store page.
2. **Chrome, Edge, Brave and Opera only:** switch on **Allow User Scripts**. Without it the browser silently refuses
   to run the button.
   - Click the jigsaw-piece **Extensions** icon to the right of the address bar. Next to **Tampermonkey**, click the
     three dots (**⋮** in Chrome and Brave, **⋯** in Edge) and choose **Manage extension**. (Opera: type
     `opera://extensions` into the address bar and click **Details** under Tampermonkey.)
   - On the page that opens, turn on **Allow User Scripts**. If there is no such switch (older browser versions),
     turn on **Developer mode** at the top right of the extensions page instead.
3. Open
   [**VideoDownloader.user.js**](https://raw.githubusercontent.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/main/VideoDownloader.user.js)
   in the same browser. Tampermonkey shows its own install page: click **Install**.
4. Open any YouTube video (press **F5** to refresh it if it was already open). The first time you click **Download**,
   the browser asks whether to open **Video Downloader** (Chrome and Edge: "Open Video Downloader?"; Firefox: "Choose
   an application"). Tick the box that says **Always allow** (or **Always use**) and click the **Open** button (Chrome:
   **Open Video Downloader**; Firefox: **Open link**).

Installed this way, Tampermonkey updates the button by itself whenever a new version is published here.

If the install link only shows the script as text instead of Tampermonkey's install page: click the Tampermonkey
icon (under the jigsaw-piece icon in Chrome and Edge), choose **Create a new script**, press **Ctrl+A** to select
everything in the editor, press **Ctrl+V** to paste the button script, then **Ctrl+S** to save. On Windows, Setup
already put the script on your clipboard; otherwise copy it from the
[same link](https://raw.githubusercontent.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/main/VideoDownloader.user.js)
(**Ctrl+A**, **Ctrl+C**). The setup guide shows these steps with pictures: on Windows it's
`%LOCALAPPDATA%\Programs\VideoDownloader\Guide.html` (paste that into the Run box), or **Help > Open the guide** in
the Video Downloader window.

### Option 2: browser extension (no Tampermonkey)

Every release also has `VideoDownloader-extension-x.y.zip`: the same button as a browser extension that asks for no
permissions at all. It isn't in any add-on store yet, so it's installed by hand:

- **Chrome, Edge, Brave, Opera:** right-click the ZIP and choose **Extract All...** (Linux: **Extract Here**). Type
  `chrome://extensions` into the address bar (Edge: `edge://extensions`, Brave: `brave://extensions`, Opera:
  `opera://extensions`), turn on **Developer mode**, click **Load unpacked** and pick the extracted folder (the one
  that contains `manifest.json`). Keep that folder: the browser loads the button from it.
- **Firefox:** type `about:debugging#/runtime/this-firefox` into the address bar, click **Load Temporary Add-on...**
  and pick the ZIP file itself. Firefox removes temporary add-ons when it restarts, so you have to repeat this after
  every restart; Tampermonkey (Option 1) doesn't have that problem.

Use one or the other, not both, or you'll see two buttons.

### What the button can and can't do

- It runs only on `www.youtube.com` and `music.youtube.com`, never inside frames.
- It needs no special permissions (`@grant none`), makes no network requests of its own, and never reads your YouTube
  account or cookies.
- The only thing it passes on is a `ytdl://` link holding the download type and the 11-character video ID (plus start
  and end seconds for clips), and only to the Video Downloader app on your own PC.
- It remembers your last download type in your browser's local storage. Nothing else is stored.

## Downloading

### From YouTube

- Click **Download** to download with the type that has the **✓**.
- Click the small **▾** next to it to pick another type. The type you pick gets the ✓ and becomes the default.
- **Clip part of this video...** opens two time boxes (start and end, like `1:30` and `2:05`). **Now** fills in the
  current playback time.
- Shortcuts: **Shift+D** downloads with your ✓ type, **Shift+C** opens the clip panel.
- The same menu opens the Video Downloader window or its settings.
- The button sits next to Like and Share. If YouTube has no room there, it moves under the title, or floats in the
  bottom-right corner (as it always does on Shorts). A floating button hides while a video is full screen.

When you click, the Video Downloader window opens to show the progress. When everything finished fine it closes
itself after a few seconds; click anywhere in it to keep it open. (Both can be turned off in Settings.)

### From the Video Downloader window

Open **Video Downloader** from the Start menu.

1. Paste one or more links into the box at the top: one link, or a whole list (one per line, or separated by
   spaces). The label above the box counts them. Links from YouTube and [most other video sites](#other-sites) work,
   and Google or YouTube redirect links are unwrapped automatically. If you copied links before opening the window,
   they're already filled in.
2. Pick a type and click **Download**.

**Already downloaded?** If you already downloaded a video and the file is still there, Video Downloader asks first:
**Yes** shows the file, **No** downloads it again (replacing that file), **Cancel** does nothing. With several links,
**Yes** skips the ones you have and downloads the rest. The same happens with the YouTube button and the text
version. It recognises the same video however the link is written (`youtu.be`, `watch?v=`, Shorts, share links with
`?si=`). Video, Best quality and Editor-friendly count as the same file (they save the same name in Videos); Phone,
Audio only and Shrink are separate. Clips and Whole playlist are never asked about (a playlist skips what you have by
itself). It goes by the list of finished downloads, so on Windows, after **Clear finished** or **Erase my download
history**, it starts afresh.

A video that is already waiting or downloading in the same type isn't added a second time (for example when the
YouTube button was clicked twice).

The window shows:

- **Now downloading**: title, progress bar, speed and time left, and a **Pause** / **Resume** button.
- **The list**: what's downloading, what's waiting, and what finished (newest first).
  - Double-click a **finished** item to show the file in Explorer.
  - Double-click a **red (failed)** item to see why it failed and what to do.
  - **Remove** takes a waiting download out of the queue, stops the current one, or hides a finished one.
  - **Clear finished** empties the finished part of the list (your files are not touched).
- **Open videos folder**, **Watch history**, **Help** and **Settings** buttons.

### The queue, pausing and dropped connections

- Downloads run one at a time in a background process, so closing the window doesn't stop them.
- **Pause** stops the current download; the half-done file is kept. **Resume** continues from where it stopped.
- If the internet drops, YouTube temporarily blocks your connection, or your network interferes with secure
  connections, nothing is lost: the download goes back into the queue and is retried automatically after 1, 2, 5, 10
  and then every 15 minutes (every 30 minutes while YouTube is blocking). Press **Resume** to try straight away.
- After a restart, waiting downloads continue as soon as you open the window (unless you had pressed Pause).

### Other sites

Video Downloader uses [yt-dlp](https://github.com/yt-dlp/yt-dlp), which works with YouTube and
[over a thousand other sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md): Instagram, TikTok,
X (Twitter), Vimeo, Twitch, Reddit, Facebook, Dailymotion, SoundCloud, Bilibili and many more. Paste the link of the
post or video into the window and download it like a YouTube video. (The Download button is only on YouTube.)

- Some sites only show a video to signed-in people (often Instagram, and age-restricted TikTok or X posts). The
  download then fails with "This site only shows it to signed-in people". To let Video Downloader use your browser
  sign-in for those sites, switch on **Settings > Network > Also use it for other sites that ask for a sign-in**. It's
  easiest with **Where your sign-in comes from: Firefox**: just stay signed in to the site there. (A cookies.txt file
  only works for a site if it holds that site's cookies.) yt-dlp only ever sends a site its own cookies.
- Phone, Audio only and Shrink work on other sites too. Whole playlist works where the site has playlists.
- If a site stops working, run `video-downloader update`: yt-dlp fixes sites all the time.

## Download types

| Type | What you get | Saved to |
| --- | --- | --- |
| **Video** | Good quality in a small file: up to 1080p, AV1 preferred, MP4. Best for watching on a PC. | Videos folder |
| **Phone** | H.264 video + AAC sound in an MP4 that starts playing instantly on every iPhone and Android and in every messaging app. Up to 720p. Videos in other formats are converted. | Phone folder |
| **Best quality** | The highest quality available, up to 4K/8K. Big files. | Videos folder |
| **Editor-friendly** | H.264 MP4 up to 1080p that opens in any editor (Premiere, DaVinci Resolve, CapCut, iMovie...). | Videos folder |
| **Audio only** | Just the sound, with cover art. M4A by default (no quality loss); MP3, Opus, FLAC or WAV in Settings. | Audio folder |
| **Clip** | Only the part between the two times you choose. File names end in `(clip 1m30s-2m05s)`. | Videos folder |
| **Whole playlist** | Every video in a playlist, numbered (`001 - Title`), in a folder named after the playlist. Videos you already downloaded are skipped, so running it again only fetches new ones. | Videos folder |
| **Shrink** | Downloads, then re-encodes to a much smaller file (AV1 if your FFmpeg supports it, otherwise H.265). Slow, but great for saving space. Saved as `Title (small).mp4`. | Videos folder |

**Clip** is in the button's menu; **Whole playlist** and **Shrink** are in the window (paste a playlist link and choose
Whole playlist).

**If a download fails** with an unknown error, Video Downloader updates yt-dlp and tries once more by itself. If a
YouTube video needs a sign-in, it retries with your saved sign-in (if you set one up). Double-click the red line for the
reason; the common ones are explained in [Troubleshooting](#troubleshooting).

## Where your files go

| Folder | Default | Change it in |
| --- | --- | --- |
| Videos | `Videos` inside your Downloads folder | Settings > Video |
| Phone | `iCloud Drive\Phone Videos` if iCloud for Windows is installed, otherwise `Phone` inside Downloads | Settings > Phone |
| Audio | `Audio` inside your Downloads folder | Settings > Audio |

"Your Downloads folder" is wherever Windows keeps it, including when you moved it to another drive or into OneDrive.

File names default to `Title [video id].mp4`. Settings > General offers `Title.mp4`, `Channel - Title.mp4` and
`2026-01-31 - Title.mp4` (upload date). Characters Windows doesn't allow in file names are replaced, and very long
titles are shortened.

## Getting videos onto your phone

Use the **Phone** type: the file is made to play everywhere. Then:

- **iPhone with iCloud for Windows:** Phone downloads go into `iCloud Drive\Phone Videos` automatically. On the iPhone,
  open the **Files** app, then **iCloud Drive**, then **Phone Videos**. To put one in your Photos, open it, tap Share,
  then **Save Video**.
- **OneDrive or Google Drive:** in Settings > Phone, choose a folder inside your OneDrive or Google Drive folder, then
  open that app on your phone.
- **Cable:** connect the phone and copy the files from the Phone folder.

Settings > Phone lets you pick 480p (smallest), 720p (recommended) or 1080p (sharpest), and limit the frame rate to
30 fps for smaller files.

## Age-restricted and members-only videos

YouTube only shows these to signed-in accounts, so Video Downloader needs your YouTube sign-in for them. It's only used
when a video won't download without it (you can change that in Settings > Network), and only ever sent to YouTube (unless you switch on [sign-in for other sites](#other-sites)).

### If you use Firefox (easiest)

Stay signed in to YouTube in Firefox. In Video Downloader, open **Settings > Network** and set
**Where your sign-in comes from** to **Firefox**. Nothing to export. (Chrome and the browsers built on it encrypt their
sign-ins so that other programs can't read them, so for those use the steps below.)

### Any other browser: a cookies.txt file

1. Install **Get cookies.txt LOCALLY** (free and open-source) from your browser's extension store.
2. Allow it in private windows: on the extension's **Manage extension** page (see step 2 of
   [Option 1](#option-1-tampermonkey-recommended-updates-itself)), turn on **Allow in Incognito** (Edge: **Allow in
   InPrivate**).
3. Open a **private / incognito window** (**Ctrl+Shift+N**; Firefox: **Ctrl+Shift+P**), sign in to youtube.com there,
   click the extension's icon and click **Export**. A file named something like `www.youtube.com_cookies.txt` is saved
   to your Downloads folder.
4. **Close the private window without signing out.** (If you export from your normal window, YouTube quietly replaces
   the sign-in as soon as you keep browsing there, and the file stops working.)
5. Rename the file to exactly `cookies.txt`. (Windows hides the `.txt` ending by default: if you can see it, the name
   must be `cookies.txt`; if you can't, the name must be `cookies`. Don't end up with `cookies.txt.txt`.)
6. Move it into the data folder: in the Video Downloader window, click **Help > Open the data folder** and drag the
   file into the folder that opens. (Windows: `%LOCALAPPDATA%\VideoDownloader`; Linux:
   `~/.local/share/video-downloader`.)
7. In **Settings > Network**, check that **Where your sign-in comes from** says **A cookies.txt file**.
8. Close the Video Downloader window and open it again.

When it starts, Video Downloader **encrypts the file and deletes the plain copy** (Windows; on Linux the file is made
readable by your account only). The encryption (Windows
DPAPI) is tied to your Windows account, so a copy of it is useless on any other PC or account. To stop using your
sign-in, delete `cookies.dpapi` from that folder. If YouTube signs you out or the sign-in stops working, export a fresh
one the same way.

> [!WARNING]
> A cookies.txt file works like the password to your Google account. Never send it to anyone, and don't leave a copy in
> your Downloads folder.

## Your watch history, sorted by length

Windows only. Click **Watch history** in the window to see what you've watched, with every video's length, so you can
find the long ones (or the Shorts) and download them.

- **Get from YouTube** reads your most recent history (up to about 5,000 videos) straight from YouTube. This needs your
  [YouTube sign-in](#age-restricted-and-members-only-videos).
- **Import Google Takeout file...** loads your whole history, going back years, with no sign-in needed:
  1. Go to [takeout.google.com](https://takeout.google.com) and click **Deselect all**.
  2. Tick **YouTube and YouTube Music**, click **All YouTube data included**, click **Deselect all** again and tick only
     **history**. (Optional: under Multiple formats, set History to JSON. HTML works too.)
  3. Click **Next step**, then **Create export**. Google emails you a link, usually within minutes.
  4. Download the .zip and pick it in **Import Google Takeout file...** (no need to unzip it).
- **Find missing lengths** looks up lengths that aren't known yet. Takeout files have no lengths (and newer ones have no
  links either, so those videos are first searched for by title and channel). A few thousand videos take roughly
  10 to 30 minutes. You can close the window meanwhile; **Stop** pauses it.

In the list:

- Click a column to sort by it (Length is sorted longest first). **Search** filters by title or channel, and **Show**
  narrows it to videos longer than 10 minutes, 1 hour or 3 hours, Shorts, or videos without a length yet.
- Double-click a video to open it on YouTube. Select several (Ctrl or Shift) and click **Download** to queue them with
  the type you choose.
- **Save as CSV...** exports the current view for Excel or Google Sheets.
- **Clear list...** only empties Video Downloader's copy. It never touches your history on YouTube.

The length shown is the whole video's length, not how long you watched (YouTube doesn't share that). Removed videos
show "-". Your history is stored only on your PC, in `watch-history.tsv` in the data folder.

## Settings

Open **Settings** in the window (or from the button's menu). Changes apply to the next download.

### General

| Setting | Default | What it does |
| --- | --- | --- |
| Default download type | Video | The type picked when the window opens (the button remembers its own) |
| File names | Title [id] | `Title [id]`, `Title`, `Channel - Title` or `Upload date - Title` |
| Show this window when a download starts | On | Opens the window when you click Download on YouTube |
| ...and close it when all went well | On | Closes it again a few seconds after everything finished without errors |
| Notification when done | On | A Windows notification when downloads finish or fail |
| Show file in Explorer when done | Off | Opens the folder with the new file selected |
| Auto-update yt-dlp | Weekly | Weekly, monthly or never (also updates Deno) |
| Tell me about new versions | On | Checks GitHub once a day for a newer Video Downloader |
| Forget finished downloads after | Never | 1, 7, 30 or 90 days: older entries leave the list and the logs by themselves |

### Video

| Setting | Default | What it does |
| --- | --- | --- |
| Save videos to | Downloads\Videos | Folder for Video, Best, Editor, Clip, Playlist and Shrink |
| Video / clip / playlist quality | 1080p | 480p, 720p, 1080p, 1440p or 4K |
| Best quality limit | No limit | No limit (up to 8K), 4K or 1440p |
| Editor-friendly quality | 1080p | 720p or 1080p (YouTube's H.264 stops at 1080p) |
| Preferred video format | AV1 | AV1 (smallest), VP9, or H.264 (plays on anything, bigger) |
| Frame rate | Same as the video | Or up to 60 / up to 30 fps |
| File type | MP4 | MP4 (works everywhere) or MKV |
| Add chapters | On | Keeps the video's chapters |
| Add thumbnail as cover | Off | Embeds the thumbnail as the file's cover picture |

### Phone

| Setting | Default | What it does |
| --- | --- | --- |
| Save phone videos to | iCloud Drive\Phone Videos or Downloads\Phone | See [Getting videos onto your phone](#getting-videos-onto-your-phone) |
| Phone quality | 720p | 480p, 720p or 1080p |
| Phone frame rate | Same as the video | Or up to 30 fps (smaller) |

### Audio

| Setting | Default | What it does |
| --- | --- | --- |
| Save audio to | Downloads\Audio | Folder for Audio only |
| Audio format | M4A | M4A (no quality loss), MP3, Opus, FLAC or WAV |
| MP3 / Opus quality | Best | Best, 256, 192 or 128 kbps |
| Add cover art | On | Embeds the thumbnail as album art (not for WAV) |

### Extras

| Setting | Default | What it does |
| --- | --- | --- |
| Subtitles | None | Inside the video, or a separate .srt file |
| Subtitle languages | English | English or all languages |
| Include auto-generated subtitles | Off | Adds YouTube's automatic captions |
| Sponsor segments | Leave alone | Mark them as chapters, or cut out sponsor, self-promotion and "like and subscribe" segments ([SponsorBlock](https://sponsor.ajay.app)) |
| Exact clip start/end | On | Frame-exact clips (slower); off cuts at the nearest keyframe |
| Shrink mode | Balanced | Smallest file, balanced, or better quality |
| Playlists get their own folder | On | A folder per playlist |

### Network

| Setting | Default | What it does |
| --- | --- | --- |
| Parallel download pieces | 4 | 1 (gentlest), 4 or 8 (fastest) |
| Speed limit | No limit | 10, 5, 2 or 1 MB/s |
| Use your YouTube sign-in | Only when a video needs it | Or always, or never |
| Where your sign-in comes from | A cookies.txt file | Or Firefox |
| Also use it for other sites that ask for a sign-in | Off | Your sign-in is only used for YouTube unless this is on. See [Other sites](#other-sites) |

**Reset to defaults** in the Settings window puts everything back. Settings are stored in `settings.json` in the
data folder.

## The Help menu

Click **Help** in the window:

| Item | What it does |
| --- | --- |
| Open the guide | The illustrated setup and how-to guide |
| Check for updates now (yt-dlp and Deno) | Updates the parts that talk to YouTube; a notification says when it's done |
| Check my connection (makes a report) | About two minutes: Wi-Fi signal, band and driver, adapter settings, nearby channel crowding, ping times, a 25 MB speed test from Cloudflare, and whether secure connections to YouTube are being intercepted. The report opens in Notepad. |
| Erase my download history | Deletes the list of finished downloads, all logs, connection reports and the playlist memory in one go (asks first; your files, settings, sign-in and waiting downloads are kept) |
| Open the data folder | Settings, logs, your encrypted sign-in and watch history |
| Project page, new versions, report a problem | This page |

## Updates

Every way of updating keeps your settings, waiting downloads, history and saved sign-in, and never touches your
downloaded files.

### One command, for every version

| You have | Windows | Linux |
| --- | --- | --- |
| **4.7 or newer** | Press **Windows key + R**, type `video-downloader update`, press **Enter**. Or Start menu > **Update Video Downloader**. Or type it in Command Prompt, PowerShell or Windows Terminal. | Type `video-downloader update` in a terminal |
| **Any older version** (4.0 to 4.6.2) | The Windows line from [Quick install](#quick-install) | The Linux line from [Quick install](#quick-install) |

What it does, step by step:

1. Asks GitHub which release is the newest.
2. If yours is older, it downloads the new one, checks it against the release's SHA-256 checksums, closes the Video
   Downloader window if it's open, installs the new version over the old one and opens the window again.
3. Updates yt-dlp and Deno too.
4. If you already have the newest version, it only does step 3 and tells you everything is up to date.

The command always runs the newest update steps from this repository (`get.ps1` on Windows, `install.sh` on Linux)
rather than ones stored on your computer, so **the same command keeps working for every future version**.

Something broken? `video-downloader reinstall` installs the newest version again even if you already have it.

> [!NOTE]
> On Windows, the command works in windows opened **after** the install. If a Command Prompt or PowerShell window says
> `'video-downloader' is not recognized`, close it and open a new one. The Run box and the Start menu shortcut work
> straight away.

### Other ways

- **In the app:** when a new version is out, a blue **"Version x.y is out - update"** link appears at the top right of
  the window. Click it and choose **Yes** (or **No** to read what's new first). **Settings > Update now** does the
  same whenever you like. The version you have is shown next to that button and in the bottom-right corner of the
  main window (click it to see what's new).
- **yt-dlp and Deno** (the parts that talk to YouTube): updated every week by themselves (Settings > General), and
  whenever a download fails in a way that an update might fix. **Help > Check for updates now** does it straight away.
- **The YouTube button:** Tampermonkey updates it by itself if you installed it from the link above. (The browser
  extension in Option 2 doesn't: load the new ZIP the same way.)
- **By hand:** download the new release and run `Setup.cmd` (Windows) or `sh install.sh` (Linux) as in
  [Install](#install). It updates the existing installation.

## Troubleshooting

**There's no Download button on YouTube.**
Refresh the page. Check that Tampermonkey shows the script as enabled (Tampermonkey icon, Dashboard). In Chrome, Edge,
Brave and Opera, check that **Allow User Scripts** (or Developer mode) is on. On long videos, look under the title or
in the bottom-right corner. Still nothing? Try the [browser extension](#option-2-browser-extension-no-tampermonkey).

**I click Download but nothing happens.**
The browser may have blocked the "Open Video Downloader?" question: look for a small crossed-out icon at the right end
of the address bar, click it and allow it. If that doesn't help, run `video-downloader reinstall` (Run box or
terminal; on versions before 4.7, the [Quick install](#quick-install) line), which reconnects the button. You can
always paste the link into the window instead.

**A download failed.**
Double-click the red line. Common reasons:

| Message | What it means and what to do |
| --- | --- |
| The video is private, removed or not available | Nothing to fix: the video is gone or private. |
| It is age-restricted | Set up your [YouTube sign-in](#age-restricted-and-members-only-videos). |
| It is members-only | It needs the sign-in of an account that is a member of the channel. |
| This site only shows it to signed-in people | Instagram, TikTok, X and others: see [Other sites](#other-sites). |
| YouTube Restricted Mode is switched on | Your network, a parental filter or a school/work account hides the video. The app can't change that. |
| Try again later | Usually YouTube changed something. Run `video-downloader update` (or click **Help > Check for updates now**), then try again. |

**"Waiting for the internet", or "YouTube (or the site) is blocking downloads for a while".**
Your downloads are safe in the queue and retry by themselves. Turn off any VPN and check your Wi-Fi. YouTube's block
usually lifts within an hour.

**"Your network is blocking secure connections".**
Something between your PC and the internet (a router or ISP filter, parental controls, a work or school network, or
security software that scans encrypted traffic) is answering secure connections with its own certificate instead of
YouTube's. Video Downloader refuses to send anything over such a connection. Your downloads wait in the queue and
continue on a normal connection. **Help > Check my connection** shows where the certificate comes from.

**Downloads are slow.**
Usually it's the connection: VPNs, a busy network, or YouTube limiting speed. Try Settings > Network >
Parallel download pieces: 8, and run **Help > Check my connection**.

**"The settings window couldn't open: Access to the path ... is denied".**
This was a bug in version 4.2. Update (see [Updates](#updates)): version 4.4 and newer repair it automatically the
first time they start.

**`'video-downloader' is not recognized` (Windows) or `command not found` (Linux).**
Windows: close the Command Prompt or PowerShell window and open a new one, or use the Run box (Windows key + R). If it
still isn't found you have a version older than 4.7: update with the [Quick install](#quick-install) line once.
Linux: log out and back in once, or run it as `~/.local/bin/video-downloader`.

**Where are the logs?**
**Help > Open the data folder**: `history.log` (every download), `runner.log` (recent downloads in detail) and
`error.log`. Logs are trimmed automatically and connection reports are deleted after 30 days.

**Still stuck?** [Open an issue](https://github.com/sleeeeeeeeeeeeeep-cmyl/VideoDownloader/issues/new/choose) with
your Windows or Linux version, your Video Downloader version (`video-downloader version`, or the bottom-right corner of
the window) and the error message. Never paste your cookies.txt.

## Privacy and security

- **Nothing about you is sent anywhere.** The app only talks to the video site you download from, to winget (to update
  its helpers) and to GitHub: once a day for the newest version number (turn it off in Settings > General), and when
  you click update. No analytics, no accounts.
- **Your optional YouTube sign-in is encrypted** with Windows DPAPI, tied to your Windows account, and only used for
  YouTube addresses, unless you switch on *Also use it for other sites* (then yt-dlp still only sends each site its own
  cookies). yt-dlp gets a short-lived copy in a private folder that is deleted straight after. With the
  Firefox option, yt-dlp reads the sign-in from Firefox only when needed and nothing is saved.
- **Links from web pages can't do anything unexpected.** `ytdl://` links only ever carry a download type and a YouTube
  video ID; anything else is refused and logged.
- **yt-dlp runs with `--ignore-config --no-plugin-dirs`**, so settings files or plugins planted elsewhere on the PC
  can't change what it does.
- **The data folder is private** to your account: on Windows only your account (and Windows itself) can open it; on
  Linux it is `chmod 700` and everything the app makes, downloads included, is readable by your account only.
- **You decide how long the history stays.** *Clear finished* removes finished downloads from the list and from the
  log that names them. *Help > Erase my download history* deletes the list, every log, the connection reports and the
  playlist memory at once. *Settings > General > Forget finished downloads after* does it automatically after 1, 7, 30
  or 90 days. No log stores the links you click on YouTube, and notifications never show the video's name (they
  appear on the lock screen).
- **Half-done downloads are private too**: each one keeps its pieces in its own folder inside the data folder, deleted
  when it finishes or when you remove it.
- **Logs are kept short**, and connection reports (which describe your network, never the names of your neighbours'
  Wi-Fi) are deleted after 30 days.
- **A hand-edited settings file can't change what runs**: every choice must be one of the listed ones and every
  folder a full path, otherwise the default is used.
- **Pause and Stop only ever stop Video Downloader's own programs**, even if an old process number has been reused.
- **"Update now" only installs this repository's official releases**, and only after checking the download against the
  release's SHA-256 checksums (on Linux also: https only, and archives with unsafe paths are refused).

What it can't protect against: anyone who can sign in to your account, or an administrator of the computer, can see
your files and the app's folder, and anything already running as you could too. Use a password on your account, and
delete downloaded files like any other files when you don't want them any more.

Found a security problem? Please report it privately, as described in [SECURITY.md](SECURITY.md).

## What runs on your PC (and why antivirus might warn)

Video Downloader is a PowerShell script you can read in Notepad, not a compiled program. To stay out of your way it
starts PowerShell **hidden**, like this:

```text
conhost.exe --headless powershell.exe -NoProfile -ExecutionPolicy Bypass -File VideoDownloader.ps1 ...
```

It does that for the window, for downloads running in the background, and when a `ytdl://` link arrives from the
browser. `-ExecutionPolicy Bypass` only means Windows runs this one script file without asking about script policy; it
doesn't turn off any protection.

Some malware starts PowerShell the same way, so a few antivirus programs may be suspicious of it, and SmartScreen warns
because the app isn't code-signed. Everything it runs is in this repository. Every release is built by GitHub from
these files after the automatic checks pass, and the checksums let you confirm your download is that build.

**What it installs or changes** (all for your Windows account only):

| Where | What |
| --- | --- |
| `%LOCALAPPDATA%\Programs\VideoDownloader` | The app |
| `%LOCALAPPDATA%\VideoDownloader` | Your settings, queue, download history, logs, watch history and encrypted sign-in |
| Start menu and desktop | Video Downloader shortcuts, and Start menu > Update Video Downloader |
| `%LOCALAPPDATA%\Programs\VideoDownloader\bin` added to your PATH | The `video-downloader` command (your account's PATH only) |
| `HKEY_CURRENT_USER\Software\Classes\ytdl` | The `ytdl://` link handler the button uses |
| Settings > Apps | The uninstall entry |
| winget | yt-dlp, FFmpeg and Deno, if you didn't have them |

## Advanced: text version, command line and links

### The video-downloader command

Type these into the Run box (Windows key + R), Command Prompt, PowerShell or Windows Terminal. On Linux, type them
into a terminal (Linux also downloads from the terminal: see [Using it on Linux](#using-it-on-linux)).

| Command | What it does |
| --- | --- |
| `video-downloader` | Open the Video Downloader window |
| `video-downloader update` | Update Video Downloader, yt-dlp and Deno to the newest versions (see [Updates](#updates)) |
| `video-downloader reinstall` | Install the newest version again, even if you already have it (repairs a broken install) |
| `video-downloader version` | Show which version you have |
| `video-downloader settings` | Open the settings window (Windows) |
| `video-downloader history` | Open your watch history (Windows) |
| `video-downloader menu` | The text version, below (Windows) |
| `video-downloader uninstall` | Remove Video Downloader (Windows; on Linux: `video-downloader --uninstall`) |
| `video-downloader help` | List these |

`--update`, `-update` and `/update` work too, the same for the others.

**Text version.** For people who prefer typing, open Command Prompt (Start menu, type `cmd`, press Enter) and run
`video-downloader menu`. On versions before 4.7:

```text
powershell -ExecutionPolicy Bypass -File "%LOCALAPPDATA%\Programs\VideoDownloader\VideoDownloader.ps1" -Menu
```

Paste links, then pick a letter: **V** video, **P** phone, **4** best, **E** editor, **A** audio, **C** clip,
**L** playlist, **S** shrink, **T** settings, **U** update, **O** open the Videos folder.

**Command-line switches** of `VideoDownloader.ps1` (what the `video-downloader` command runs):

| Switch | What it does |
| --- | --- |
| (none) or `-App` | The window |
| `-Menu` | The text version |
| `-Settings` | The settings window |
| `-History` | The watch history window |
| `-UpdateNow` | Update yt-dlp and Deno |
| `-ConnectionCheck` | Check the connection and open the report |
| `-NetCheck` | Only the secure-connection part of that check |
| `-Uri "ytdl://..."` | Handle a link from the button (see below) |

**Links the button sends** (anything else is refused):

| Link | What it does |
| --- | --- |
| `ytdl://video/<id>` (also `phone`, `best`, `edit`, `audio`) | Queue that type of download for the YouTube video `<id>` |
| `ytdl://clip/<id>/<start>-<end>` | Queue a clip; start and end are whole seconds |
| `ytdl://app`, `ytdl://settings`, `ytdl://history` | Open the window, settings or watch history |

## Uninstall

**Windows:** open **Settings > Apps > Installed apps** (Windows 10: **Settings > Apps > Apps & features**), find
**Video Downloader**, click **⋯** (or the app itself) and choose **Uninstall**. Or type `video-downloader uninstall`
into the Run box. It asks whether to also delete your settings, history, waiting downloads and saved sign-in, or keep
them for a future reinstall. Your downloaded videos are never touched.

**Linux:** run `video-downloader --uninstall` in a terminal (add `--delete-data` to also delete your settings and
history without being asked).

Two things are left for you to remove if you like: the Download button (Tampermonkey's dashboard, or the extension),
and the helper programs yt-dlp, FFmpeg and Deno (in Settings > Apps; other programs may use them).

## For developers

### Files

| File | What it is |
| --- | --- |
| `Setup.cmd` | Double-click to install; runs `Install.ps1` |
| `VideoDownloader.ps1` | The whole app: window, background downloader, settings, watch history, updates (PowerShell 5.1 + Windows Forms) |
| `Install.ps1`, `Uninstall.ps1` | Installer and uninstaller |
| `VideoDownloader.user.js` | The YouTube button (Tampermonkey userscript, also the extension's content script) |
| `Guide.html` | The setup guide; the installer fills in the button script and version |
| `extension-manifest.json`, `extension-icon.png` | The button as a browser extension |
| `Tests.ps1` | Automatic checks (run by GitHub on Windows for every upload) |
| `Build-Release.ps1` | Builds the release ZIPs and SHA-256 checksums |
| `get.ps1` | The Windows one-line install and update: downloads the newest release, checks its SHA-256 and runs its Setup (or, if you already have the newest, updates yt-dlp and Deno) |
| `video-downloader.cmd` | The Windows `video-downloader` command; `update` runs the newest `get.ps1` from this repository |
| `video-downloader.py` | The whole Linux app: window (Tk), background downloader, settings, updates, installer (Python 3.8+, standard library only) |
| `install.sh` | Linux setup and update: runs `video-downloader.py --install`, or downloads and checks the newest release first; `video-downloader update` runs the newest copy from this repository |
| `README-linux.txt`, `video-downloader.png` | The Linux download's quick guide and icon |
| `tests_linux.py`, `ruff.toml` | The Linux checks (run by GitHub on Ubuntu for every upload) |
| `build-linux-release.py` | Builds `VideoDownloader-linux-x.y.tar.gz` and adds it to the checksums |
| `.github/` | The GitHub Actions workflow and the issue forms |

### Checks

`Tests.ps1` runs on Windows PowerShell 5.1 (what most users have) for every upload. It checks that:

- every script parses, is plain ASCII, and has **no PSScriptAnalyzer findings at all** (errors, warnings or
  information);
- the version numbers agree and the changelog covers this version;
- the release ZIPs build, hold every file Setup needs, and use `/` in their paths (so they unzip properly on Mac and
  Linux too);
- the button only runs on YouTube, asks for no permissions and makes no network requests;
- the app's logic works: the download-link checks, YouTube address matching, argument quoting, version comparison,
  clip times and watch-history matching;
- on Windows, the privacy and security features work: sign-in encryption, the private data folder (including the 4.2
  repair), refusing tampered `ytdl://` links, and the installer's guide.

Run them yourself with `powershell -ExecutionPolicy Bypass -File Tests.ps1`.

`tests_linux.py` runs on Ubuntu with Python 3.8 (the oldest supported) and with the system Python, after `ruff`,
`vermin` (nothing newer than Python 3.8 is used) and `shellcheck`. Without downloading anything (a stand-in for yt-dlp
writes small files), it checks the `ytdl://` link checks, the options given to yt-dlp for every type and setting,
failure detection and the signed-in retry, pausing and waiting for the internet, the Phone conversion to H.264/AAC,
installing and uninstalling, refusing unsafe archives and wrong checksums in "Update now", and that the window opens.
Run them with `python3 tests_linux.py` (use `xvfb-run -a python3 tests_linux.py` to include the window).

After every release, GitHub also **installs it for real** on fresh Windows and Linux machines: once with the Quick
install lines exactly as they appear at the top of this README, and once by installing the release before it and
running `video-downloader update`. It then checks the installed version, the `video-downloader` command, the
shortcuts or menu entry, the `ytdl://` link the button uses, and (for the update) that the data folder was kept. To
run this again at any time: **Actions** > **Checks and release files** > **Run workflow**.

### Making a new version

1. Change the version number in four places, which must match: `$AppVersion` in `VideoDownloader.ps1`,
   `APP_VERSION` in `video-downloader.py`, `@version` in `VideoDownloader.user.js` and `"version"` in
   `extension-manifest.json`. Add a `## x.y` section to the top of `CHANGELOG.md`.
2. Upload the changed files: on the repository's main page click **Add file > Upload files**, drag the files in and
   click **Commit changes**. Files that live in a folder (such as `.github/workflows/ci.yml`) must be uploaded from
   inside that folder: open the folder on GitHub first, then **Add file > Upload files**.
3. Open the **Actions** tab and wait for the newest run to finish (a few minutes). A green tick means every check
   passed; a red X means something is broken: click it to see which check failed, and don't publish a release yet.
4. Click **Releases** (right-hand side of the main page) > **Draft a new release** > **Choose a tag**, type the version
   number exactly as in step 1 (for example `4.7`, without a `v`), click **Create new tag**, give it a title, and click
   **Publish release**. Don't attach any files: within a few minutes GitHub builds `VideoDownloader-x.y.zip`,
   `VideoDownloader-linux-x.y.tar.gz`, the extension ZIP and `SHA256SUMS.txt` and attaches them (watch the
   **Actions** tab). From then on, the Quick install lines, `video-downloader update` and "Update now" all install the
   new version.
5. Keep watching the **Actions** tab for a few more minutes: the **Windows install / update** and **Linux install /
   update** jobs install the new release the way people will. All green means it installs and updates correctly. A
   red X means it doesn't: click it to see which step failed. Then edit the release and tick **Set as a
   pre-release**, so installs and updates go back to the version before it, fix the problem, and publish the fix as
   a new version (for example 4.7.2).

## Please use responsibly

Only download videos you have the right to save: your own uploads, Creative Commons or public-domain content, or where
the creator allows it. Downloading may be against YouTube's Terms of Service, and you are responsible for how you use
this tool. This project isn't affiliated with YouTube or Google.

## Credits and license

Built on [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [FFmpeg](https://ffmpeg.org) and
[Deno](https://deno.com), with [SponsorBlock](https://sponsor.ajay.app) data for sponsor segments.
Licensed under the [MIT License](LICENSE).
