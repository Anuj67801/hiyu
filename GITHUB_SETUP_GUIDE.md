# 🚀 ClipGrab GitHub Setup Guide

Complete instructions to push your ClipGrab project to GitHub and make it public.

---

## Step 1: Create a GitHub Account (if you don't have one)

1. Go to [github.com](https://github.com)
2. Click **Sign up**
3. Follow the setup wizard
4. Verify your email

---

## Step 2: Create a New Repository on GitHub

1. Go to [github.com/new](https://github.com/new)
2. Fill in:
   - **Repository name:** `clipgrab` (or your preferred name)
   - **Description:** "Fast video downloader for 1000+ websites (YouTube, TikTok, Instagram, etc.)"
   - **Visibility:** Select **Public** ✅
   - **Initialize with:** Leave unchecked (we'll push existing code)
3. Click **Create repository**

You'll see a page with git commands. Keep this open for Step 3.

---

## Step 3: Push Your Code to GitHub (Using Git)

### 3a. Install Git (if you don't have it)

**Windows:**
- Download from [git-scm.com](https://git-scm.com)
- Run the installer, accept defaults

**macOS:**
```bash
brew install git
```

**Linux:**
```bash
sudo apt install git
```

### 3b. Configure Git (First Time Only)

Open terminal/command prompt and run:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Replace with your actual name and GitHub email.

### 3c. Clone or Initialize Your Repository

Navigate to where you want to work, then:

```bash
# Option A: If you have the clipgrab-github folder ready
cd path/to/clipgrab-github

# Initialize git
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: ClipGrab video downloader"

# Add remote repository (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/clipgrab.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

**When prompted for password:**
- Use a **Personal Access Token** instead of your password:
  1. Go to GitHub → Settings → Developer settings → Personal access tokens
  2. Click "Generate new token"
  3. Name it: "clipgrab-push"
  4. Select: `repo` (full control of private repositories)
  5. Click "Generate token"
  6. Copy the token and paste it when prompted
  7. Save the token somewhere safe

---

## Step 4: Verify Your Repository

1. Go to [github.com/YOUR_USERNAME/clipgrab](https://github.com/YOUR_USERNAME/clipgrab)
2. You should see:
   - ✅ All your files
   - ✅ README.md displayed nicely
   - ✅ "Public" badge

---

## Step 5: Add a GitHub Workflow (Optional - for Auto-Builds)

This step is optional but cool — it automatically tests your code on each push.

Create a file: `.github/workflows/test.yml`

```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.9'
      - run: pip install -r requirements.txt
      - run: python -m py_compile server.py
```

Then:
```bash
git add .github/workflows/test.yml
git commit -m "Add GitHub Actions workflow"
git push
```

---

## Step 6: Make Your Repository More Discoverable

### Add Topics
1. Go to your repo page
2. Click **⚙️ Settings** → scroll down to **Topics**
3. Add: `video-downloader`, `youtube-downloader`, `flask`, `python`, `yt-dlp`

### Add a Description
1. Click the **Edit** button next to your repo name
2. Add: "Fast video downloader supporting 1000+ sites (YouTube, TikTok, Instagram, Twitter/X, etc.)"

### Add Badges to README
Your README already has badges! They show:
- Python version required
- Flask dependency
- MIT License
- Active status

---

## Step 7: Share Your Project

Once published, you can share:
- Direct link: `https://github.com/YOUR_USERNAME/clipgrab`
- In your portfolio/resume
- On social media
- In dev communities (Reddit, DeviantArt, etc.)

---

## Useful Commands Going Forward

```bash
# Check status
git status

# See changes
git diff

# Add specific file
git add filename.py

# Commit changes
git commit -m "Fix: description of what changed"

# Push to GitHub
git push

# Pull latest changes (if others contribute)
git pull

# Create a new branch for features
git checkout -b feature/new-feature-name
git push -u origin feature/new-feature-name
```

---

## Troubleshooting

### "fatal: not a git repository"
```bash
git init
```

### "fatal: pathspec 'origin' does not match any file(s) known to git"
Your remote wasn't added. Run:
```bash
git remote add origin https://github.com/YOUR_USERNAME/clipgrab.git
```

### "Permission denied (publickey)"
Use HTTPS instead of SSH:
```bash
git remote set-url origin https://github.com/YOUR_USERNAME/clipgrab.git
```

### "Authentication failed for HTTPS"
Use a **Personal Access Token** instead of password (see Step 3c).

---

## What's in Your GitHub-Ready Folder

✅ `README.md` — Professional documentation  
✅ `requirements.txt` — Python dependencies  
✅ `LICENSE` — MIT License  
✅ `.gitignore` — Excludes unnecessary files  
✅ `CONTRIBUTING.md` — Contribution guidelines  
✅ `server.py` — Main Flask app  
✅ `run.bat` / `build.bat` — Windows convenience scripts  
✅ `templates/` — Web UI  

---

## Next Steps After Going Public

1. **Get feedback** — Ask users to test and report issues
2. **Add releases** — Create GitHub Releases with version tags
3. **Track issues** — Use GitHub Issues for bug reports
4. **Accept contributions** — Review pull requests
5. **Update regularly** — Keep dependencies fresh

---

## Example: Your Repo Will Look Like This

```
clipgrab
├── 📄 README.md (with badges)
├── 📄 LICENSE
├── 📄 CONTRIBUTING.md
├── 📄 requirements.txt
├── 📄 server.py
├── 📄 run.bat
├── 📄 build.bat
├── 📁 templates/
│   └── index.html
└── 📁 .github/
    └── 📁 workflows/
        └── test.yml (optional)
```

---

## Questions?

- GitHub Docs: [docs.github.com](https://docs.github.com)
- Git Tutorial: [git-scm.com/book](https://git-scm.com/book)
- Personal Access Token Help: [github.com/settings/tokens](https://github.com/settings/tokens)

---

**You've got this! 🎉 Your project will be live and accessible to the whole world.**
