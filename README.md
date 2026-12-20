# ⚡ YouTube Downloader v2.4 — Full Engine (yt-dlp + FFmpeg + Deno)

A powerful Google Colab notebook to download YouTube **video & audio** with modern codec pipelines, anti-rate-limit protection, and production-grade security.  
Built with [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org/), and [Deno](https://deno.com/) (JS runtime for YouTube challenges).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Hanzet22/YouTube-Downloader/blob/main/New_Download.ipynb)

---

## ✨ Features (v2.4)

### 🎬 Video Pipeline
- ✅ **Resolution presets**: 360p → 8K (4320p) with FPS preference (30/60/any)
- ✅ **Codec routes**: Remux (copy, instant), H.264+AAC (compat MP4), ProRes 422 HQ, DNxHR HQ (editing .mov)
- ✅ **Format engine**: Auto-select best AV1/VP9/HDR streams with `format_sort`
- ✅ **Container support**: MKV, MP4, WebM, MOV (auto-merge video+audio)
- ✅ **Multi-audio tracks**: Merge all language tracks into single MKV (experimental)
- ✅ **Live from start**: Download live streams from the beginning (DVR)

### 🎵 Audio Pipeline
- ✅ **Realistic codecs**: Opus (copy-path, zero loss), M4A/AAC, MP3, Vorbis (OGG), FLAC, ALAC, WAV
- ✅ **Bitrate control**: 128/192/256/320 kbps + VBR-best for MP3
- ✅ **Copy-path optimization**: Opus→Opus, AAC→M4A = stream copy (instant, no re-encode)
- ✅ **Honest lossless warning**: FLAC/WAV from lossy source = fake lossless (noted in UI)

### 🛡️ Anti-Rate-Limit & Resilience
- ✅ **Deno JS runtime auto-install**: YouTube now requires external JS runtime for extraction (min 2.3.0)
- ✅ **Anti-429 subtitle protection**: `sleep_interval_subtitles` + auto-fallback (subtitle fail ≠ download abort)
- ✅ **Subtitle modes**: Off / Manual-only / Auto (with configurable delay 0–60s)
- ✅ **Concurrent fragments**: Parallel download (1–16 threads) for speed boost
- ✅ **Retry logic**: 10 retries for HTTP/fragments/extractor errors
- ✅ **Impersonate Chrome**: TLS fingerprint via curl_cffi (not just UA spoofing)

### 🧩 Post-Processing
- ✅ **SponsorBlock**: Mark or remove sponsor/selfpromo/intro/outro segments
- ✅ **Chapters & metadata**: Embed title, uploader, date, chapters automatically
- ✅ **Cover art**: Embed thumbnail as cover (JPG conversion, AtomicParsley for MP4/M4A)
- ✅ **Subtitles**: Download + embed ID/EN (manual + auto), SRT conversion
- ✅ **Split chapters**: Optional per-chapter file output

### 📦 Batch & Archive
- ✅ **Playlist/Channel/URL list**: Batch download with range filter (e.g., `1-20`)
- ✅ **Download archive**: Anti-duplicate tracking (`archive.txt`)
- ✅ **Sleep intervals**: Polite delays between downloads (avoid IP ban)

### 💾 Output & Persistence
- ✅ **Google Drive integration**: Save directly to `/content/drive/MyDrive/YouTube` (survives runtime disconnect)
- ✅ **Disk space check**: Estimate size before download, abort if insufficient
- ✅ **Browser download**: Optional auto-download for files <1.5GB
- ✅ **Filename sanitization**: Truncate to 150 bytes, include video ID for uniqueness

### 🔐 Security & Privacy
- ✅ **Cookie handling**: Upload via `files.upload()` or paste via `getpass` (no echo to output)
- ✅ **File permissions**: `chmod 600` on cookies.txt (owner-read only)
- ✅ **Secure cleanup**: Overwrite with zeros + delete on cleanup cell
- ✅ **No server transmission**: Cookies never leave your Colab runtime
- ✅ **Output scrubbing**: Clear all outputs before sharing notebook

---

## 🧠 Why Deno? (EJS — External JS Scripts)

Since late 2025, yt-dlp requires an **external JavaScript runtime** to solve YouTube's JS challenges. Without it, extraction is deprecated and **some formats may be missing**.

- **Deno** (recommended, default): Min version 2.3.0, auto-installed in Setup cell
- **Node** (alternative): Min version 22.0.0, manual activation via `--js-runtimes node`
- **Solver scripts**: `yt-dlp-ejs` package (included with `yt-dlp[default]`)

📖 Details: [yt-dlp EJS Wiki](https://github.com/yt-dlp/yt-dlp/wiki/EJS)

---

## 🚀 How to Use

1. **Open in Colab**: Click the badge above or [this link](https://colab.research.google.com/github/Hanzet22/YouTube-Downloader/blob/main/New_Download.ipynb)
2. **Run cells in order**:
   - **Cell 1 (Setup)**: Install dependencies + Deno + check capabilities
   - **Cell 2 (Engine)**: Load helpers, security, base options
   - **Cell 3 (Builders)**: Pipeline logic (remux/transcode/runner)
   - **Cell 4 (Cookies)**: Upload `cookies.txt` or paste header (optional but recommended)
   - **Cell 5 (Analyze)**: Paste URL, choose output (Local/Drive), view info card + format table
   - **Cell 6/7/8**: Choose **Video** / **Audio** / **Batch** download
   - **Cell 9 (POT)**: Optional PO Token provider (advanced, default OFF)
   - **Cell 10 (Cleanup)**: Delete cookies + archive before closing
3. **Download**: Files appear in `/content/yt/downloads/` or Google Drive

---

## ⚠️ Important Notes

### Cookies & Authentication
- **Provide your own `cookies.txt`** for age-gated, members-only, or premium-bitrate videos
- Export via browser extension (e.g., "Get cookies.txt LOCALLY") in **incognito mode**, close window **without logging out**
- Cookies are **never uploaded** to any server — stored only in your Colab runtime (`/content/.secrets/cookies.txt`)
- **Never share your cookies publicly** or commit them to Git

### Rate Limiting (429 Too Many Requests)
- Colab uses shared IPs → YouTube timedtext API often rate-limits subtitle downloads
- **Fixes**: Increase `jeda_sub` (30–60s), use 1 language (`id` only), or set `subs_mode=off`
- **Auto-fallback**: If subtitle download fails with 429, video still downloads without subs (non-fatal)

### Performance
- **Remux** (default): Stream copy, instant, quality 1:1, HDR preserved
- **Transcode** (H.264/ProRes/DNxHR): CPU-bound on Colab (2 vCPU), slow for 4K/8K, HDR lost in H.264
- **Editing codecs** (ProRes/DNxHR): Files 10–50× larger than source, check disk space first

### Fake Lossless Warning
- YouTube audio source is **lossy** (~160kbps Opus max)
- Converting to FLAC/WAV/ALAC = **fake lossless** (file size increases, quality unchanged)
- Recommended: Use **Opus** (copy-path) or **MP3 320kbps** for best efficiency

---

## 📌 Disclaimer

This project is for **personal archiving and educational purposes only**.  
Please respect copyright, creator rights, and YouTube's Terms of Service.  
The author is not responsible for misuse of this tool.

---

## 🗣️ Support & Bug Report

If you encounter bugs or errors, please report them via email:  
📩 **farhanzet4@gmail.com**

➡️ Include:
- Error message (full traceback)
- Console output (especially `🔧 Remuxer kwarg: ...` and `🧠 JS runtime: ...` lines)
- yt-dlp version (`yt-dlp --version`)
- (Optional) Screenshot for clarity

---

## 🔒 Security Reminder

- ✅ **Original repository**: [Hanzet22/YouTube-Downloader](https://github.com/Hanzet22/YouTube-Downloader)
- ❌ **Imitations**: Do not trust forks or clones asking for cookies/tokens/accounts
- 🚫 **Creator will never ask** for your private data (cookies, tokens, passwords, accounts)
- 📂 **All data stays local**: Cookies, downloads, and archives remain in your Colab runtime only
- 🧹 **Always run Cleanup cell** before disconnecting or sharing notebook
- 🚫 **Never commit outputs**: Use `Runtime → Clear all outputs` before saving/sharing

---

## 📂 Versions

| Version | Description | Link |
|---------|-------------|------|
| **v2.4 (Full)** | Advanced engine: Deno, anti-429, video/audio/batch, SponsorBlock, Drive output, impersonate | [New_Download.ipynb](https://colab.research.google.com/github/Hanzet22/YouTube-Downloader/blob/main/New_Download.ipynb) |
| **v1 (Legacy)** | Original simple version (deprecated, kept for reference) | [download.ipynb (legacy)](https://github.com/Hanzet22/YouTube-Downloader/blob/main/download.ipynb) |
| **Simple** | Easier UI, fewer options (minimalist) | [YouTube-Downloader-simple](https://github.com/Hanzet22/YouTube-Downloader-simple) |

---

## 🔄 Changelog (v1 → v2.4)

### Fixed
- ❌ `url.split("?")[0]` stripped video ID → ✅ Proper URL cleaner (keep `v`, `list`, `t`)
- ❌ `FFmpegVideoConvertorPP` kwarg mismatch (`preferedcodec` vs `preferedformat`) → ✅ Auto-detect via `inspect.signature`
- ❌ `input()` echoed cookies to output → ✅ `files.upload()` / `getpass` (no echo)
- ❌ `sys.exit(1)` in notebook → ✅ Forms + error mapping (no SystemExit)
- ❌ Zombie `timed_input` threads → ✅ Colab forms (no threading)
- ❌ Fake container list (`.r3d`, `.arw`, `.braw`, `.dsd`, `.midi`) → ✅ Menu from real FFmpeg encoders

### Added
- ➕ Deno JS runtime auto-install (YouTube EJS requirement)
- ➕ Anti-429 subtitle protection + auto-fallback
- ➕ Video pipeline: Remux / H.264 / ProRes / DNxHR routes
- ➕ Format engine: Resolution/FPS/HDR/AV1 sorting
- ➕ Audio copy-path optimization (Opus/M4A instant)
- ➕ SponsorBlock mark/remove
- ➕ Chapters, metadata, cover art embedding
- ➕ Batch mode with archive anti-duplicate
- ➕ Google Drive output integration
- ➕ Disk space estimation + check
- ➕ Impersonate Chrome (TLS fingerprint via curl_cffi)
- ➕ Multi-audio track merging
- ➕ Live-from-start DVR support
- ➕ Concurrent fragment downloads
- ➕ Cookie security: chmod 600, overwrite-delete cleanup

### Removed
- ➖ Custom UA override (breaks YouTube extractor; replaced by impersonate)
- ➖ Dead code (duplicate `write_cookie_file`, unused imports)
- ➖ Misleading timeout prompts (20s claim with `timeout=None`)

---

## 🛠️ Tech Stack

- **Python 3.10+** (Colab runtime)
- **yt-dlp** (latest, with `[default,curl-cffi]` extras)
- **FFmpeg** (Ubuntu package, dynamic encoder detection)
- **Deno 2.3+** (JS runtime for YouTube challenges)
- **AtomicParsley** (MP4/M4A thumbnail embedding)
- **curl_cffi** (TLS impersonation)
- **pandas** (format table display)
- **IPython.display** (info card, HTML, clear_output)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) file for details.

---

Made with ❤️ by [Hanzet22](https://github.com/Hanzet22)  
Last updated: December 2026 (v2.4)
