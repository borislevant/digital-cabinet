# YouTube to MP3 Downloader

A clean, modern, and completely static web interface that helps you download YouTube videos/playlists as high-quality MP3 files using your local `yt-dlp` installation.

![YouTube to MP3 interface](https://raw.githubusercontent.com/placeholder/youtube-mp3/main/screenshot.png) <!-- Replace with actual screenshot if you add one -->

## ✨ Features

- Beautiful dark-mode interface
- One-click command generation
- Automatically copies the full `yt-dlp` command to your clipboard
- Works with single videos and playlists
- Embeds thumbnail into the MP3 file
- 100% static — no server or backend required
- Perfect for GitHub Pages

## 🚀 How to Use

1. Open the website
2. Paste any YouTube video or playlist link
3. Click **"Generate MP3 Download Command"**
4. The best-quality command is automatically copied
5. Open your terminal and paste + run the command

### Example command generated:
```bash
yt-dlp -x --audio-format mp3 --audio-quality 0 --embed-thumbnail "https://www.youtube.com/watch?v=..."
```

## 🛠 Requirements

You need `yt-dlp` installed on your computer:

**Install yt-dlp** (recommended):

```bash
# macOS / Linux (via pip)
pip install -U yt-dlp

# or via Homebrew (macOS)
brew install yt-dlp

# Windows
winget install yt-dlp.yt-dlp
```

More installation methods: https://github.com/yt-dlp/yt-dlp#installation

## 📦 Deploy on GitHub Pages (Free Hosting)

### Step-by-step (from your local computer)

1. **Create a new repository on GitHub**
   - Go to https://github.com/new
   - Repository name: `youtube-mp3-downloader` (or any name you like)
   - Set to **Public**
   - **Do NOT** check "Initialize this repository with a README"
   - Click **Create repository**

2. **Prepare files locally**
   ```bash
   mkdir youtube-mp3-downloader
   cd youtube-mp3-downloader
   ```

3. **Add the files**
   - Copy `index.html` and `README.md` into this folder

4. **Initialize Git and push**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: YouTube to MP3 static site"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/youtube-mp3-downloader.git
   git push -u origin main
   ```

5. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click **Settings** → **Pages** (in the left sidebar)
   - Under "Build and deployment":
     - **Source**: Deploy from a branch
     - **Branch**: `main`
     - **Folder**: `/ (root)`
   - Click **Save**

6. Wait 30–60 seconds, then visit:
   ```
   https://YOUR_USERNAME.github.io/youtube-mp3-downloader/
   ```

## 🧰 Development

Just open `index.html` directly in any modern browser. No build step needed.

## 📝 License

MIT — feel free to use and modify.

---

Made with ❤️ for quick YouTube audio downloads.
