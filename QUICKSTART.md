# Quick Start — Deploy in 2 Minutes

## Step 1: Create a New GitHub Repo

1. Go to https://github.com/new
2. Name it: `golf-power-workouts`
3. Make it **public**
4. Click "Create repository"

## Step 2: Initialize and Push

```bash
# On your machine
cd ~/path/to/golf-power-workouts

# Initialize git
git init
git add .
git commit -m "Initial commit: Golf Power Workouts PWA"

# Add GitHub remote (replace YOUR-USERNAME)
git remote add origin https://github.com/YOUR-USERNAME/golf-power-workouts.git
git branch -M main

# Push to GitHub
git push -u origin main
```

## Step 3: Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** (top right)
3. Scroll left sidebar → **Pages**
4. Under "Build and deployment":
   - Source: Select "GitHub Actions"
   - (Deploy workflow should auto-run)
5. Wait 1-2 minutes for deployment

## Step 4: Access Your App

Once deployed, your app lives at:
```
https://YOUR-USERNAME.github.io/golf-power-workouts/
```

Visit the URL and you'll see the install prompt. Tap it to add to your home screen.

## That's It! 🎉

Your app is now:
- ✅ Live on the web
- ✅ Installable to home screen
- ✅ Works offline
- ✅ Auto-deploys on `git push`

## Future Updates

Just edit files locally, commit, and push:

```bash
# Make changes to index.html, manifest.json, etc.
git add .
git commit -m "Update: Add new exercise"
git push

# GitHub Actions automatically redeploys in ~30 seconds
```

## Verify Deployment

Check that your workflow ran:
1. Go to your repo → **Actions** tab
2. You should see "Deploy to GitHub Pages" with a green checkmark
3. Click it to see deployment logs

## Troubleshooting

**Pages not showing?**
- Wait 2 minutes (first deploy takes a bit)
- Try incognito window to bypass browser cache
- Check Actions tab for any failed workflows

**App won't install?**
- Must be HTTPS (GitHub Pages provides this automatically ✓)
- Hard refresh: Cmd+Shift+R (Mac) or Ctrl+Shift+R (Windows)
- Check browser console (F12) for errors

**Want to update the repo name or URL?**
- Edit `manifest.json` lines:
  ```json
  "start_url": "/NEW-REPO-NAME/",
  "scope": "/NEW-REPO-NAME/"
  ```
- Commit and push

---

**Questions?** Check `README.md` for full documentation.
