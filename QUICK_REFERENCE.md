# 🎯 ClipGrab GitHub Quick Reference

## One-Time Setup

```bash
# Install Git (if needed)
# Windows: https://git-scm.com
# macOS: brew install git
# Linux: sudo apt install git

# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

## First Push to GitHub

```bash
# 1. Create repo at github.com/new (set to PUBLIC)

# 2. Navigate to your clipgrab-github folder
cd path/to/clipgrab-github

# 3. Initialize and push
git init
git add .
git commit -m "Initial commit: ClipGrab video downloader"
git remote add origin https://github.com/YOUR_USERNAME/clipgrab.git
git branch -M main
git push -u origin main
```

**When prompted for password:** Use a Personal Access Token (not password)
- [Create token](https://github.com/settings/tokens)
- Scopes needed: `repo`

---

## After First Push (Ongoing)

### Make changes, test, then push:

```bash
# Check what changed
git status

# Stage changes (all files)
git add .

# Or stage specific file
git add filename.py

# Commit with message
git commit -m "Fix: description of change"

# Push to GitHub
git push
```

### Create feature branches (optional but recommended):

```bash
# Create new branch
git checkout -b feature/my-new-feature

# Make changes, test, then:
git add .
git commit -m "Add: new feature description"
git push -u origin feature/my-new-feature

# Go back to main
git checkout main
```

---

## What Your Repo Contains ✅

```
clipgrab/
├── README.md              ← Professional documentation
├── LICENSE                ← MIT License
├── CONTRIBUTING.md        ← Guide for contributors
├── requirements.txt       ← Python dependencies (pip install -r)
├── server.py              ← Flask backend
├── run.bat                ← Quick start (Windows)
├── build.bat              ← Build executable (Windows)
├── templates/
│   └── index.html         ← Web UI
└── .gitignore             ← Excludes unnecessary files
```

---

## GitHub Topics (for discoverability)

Add these in repo Settings → Topics:
- `video-downloader`
- `youtube-downloader`
- `python`
- `flask`
- `yt-dlp`

---

## Share Your Project

Once live at `github.com/YOUR_USERNAME/clipgrab`:

- 📋 Add to your portfolio
- 🔗 Share on social media
- 💬 Post on communities: Reddit, Dev.to, ProductHunt
- 📧 Add to resume/LinkedIn

---

## File Structure You're Pushing

**Files created for GitHub:**
- ✅ README.md (improved version)
- ✅ requirements.txt (Flask & yt-dlp)
- ✅ .gitignore (excludes build files, cache, etc.)
- ✅ LICENSE (MIT)
- ✅ CONTRIBUTING.md (contribution guidelines)

**Files you already have:**
- ✅ server.py
- ✅ templates/index.html
- ✅ run.bat
- ✅ build.bat

---

## Troubleshooting

**"fatal: not a git repository"**
```bash
git init
```

**"fatal: could not read Username for 'https://github.com'"**
→ Use Personal Access Token (not password)

**"Permission denied"**
```bash
# Switch to HTTPS
git remote set-url origin https://github.com/YOUR_USERNAME/clipgrab.git
```

---

## Next Steps

1. ✅ Create GitHub account (if needed)
2. ✅ Download `clipgrab-github-ready.zip`
3. ✅ Extract it
4. ✅ Follow GITHUB_SETUP_GUIDE.md
5. ✅ Your repo goes public! 🎉

---

**Questions?** Check GitHub Docs: [docs.github.com](https://docs.github.com)
