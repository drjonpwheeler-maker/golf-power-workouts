# Golf Power Workouts

30-minute golf power workouts to increase ball speed. Track exercises, weights, and progress with this installable PWA.

![Golf Power](https://img.shields.io/badge/version-1.0-d4af37?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-d4af37?style=flat-square)

## Features

- **4 distinct workouts** — Rotation Power, Lower Body Blast, Upper Power, Full Chain (30 min each)
- **Exercise tracking** — Check off completed exercises with a visual checklist
- **Weight logging** — Track weights and resistance amounts for each exercise session
- **Progress dashboard** — View completed/remaining exercises and overall statistics
- **Persistent storage** — All data saved to device with localStorage (survives app close)
- **Offline support** — Works completely offline via service worker caching
- **Installable PWA** — Add to home screen on iOS, Android, or desktop
- **Dark golf aesthetic** — Clean, minimal interface optimized for gym use
- **Streak tracking** — Automatic tracking of consecutive workout days

## Installation

### From GitHub Pages (Recommended)

Visit: https://drjonpwheeler-maker.github.io/golf-power-workouts/

Then:
1. **On mobile** — Tap the address bar menu, select "Add to home screen" (or share → Add to home screen on iOS)
2. **On desktop** — Look for install prompt in address bar, or right-click the tab and select "Create shortcut"
3. Open the app from your home screen

### Local Development

```bash
# Clone the repo
git clone https://github.com/drjonpwheeler-maker/golf-power-workouts.git
cd golf-power-workouts

# Serve locally (Python 3)
python -m http.server 8000

# Then visit http://localhost:8000
```

## Workouts

### 1. Rotation Power (Core & rotational velocity)
Trains the deceleration and acceleration of your trunk — where driver swing power originates.

Includes: cable chops, medicine ball slams, pallof press, landmine rotations

### 2. Lower Body Blast (Hip explosiveness & ground force)
Your legs and hips generate 50–60% of clubhead speed. Builds ground force production and explosive hip extension.

Includes: deadlifts, kettlebell swings, jump squats, Bulgarian split squats

### 3. Upper Power (Chest, shoulder & arm speed)
Trains the arms' ability to accelerate through impact. Builds rate of force development.

Includes: explosive bench press, medicine ball chest pass, bent-over rows, plyometric push-ups

### 4. Full Chain (Integrated power transfer)
Complex movements that train your body to sequence power from the ground up — exactly how an efficient golf swing works.

Includes: power cleans, front squat + press, Turkish get-ups, thrusters

## How to Use

1. **Select a workout** — Tap one of the 4 workout tabs
2. **During your session** — Check off each exercise as you complete it, enter weight/resistance amounts
3. **Track progress** — The app shows completed vs. remaining exercises
4. **Mark done** — Tap "Mark done" when the workout is complete to log it for your streak
5. **Reset** — Clear all checkboxes to restart the same workout

Your progress saves automatically.

## Data Storage

All data is stored locally on your device using **localStorage**:
- Exercise progress per workout
- Weight amounts for each exercise
- Completion dates for streak tracking
- No server, no cloud — 100% private

**To export your data:**
Open browser developer tools (F12) → Application → Local Storage → Copy the value for `golfPowerState`

**To reset everything:**
Open browser developer tools → Application → Local Storage → Delete `golfPowerState`, then refresh

## Deployment

### Deploy to your own GitHub Pages

1. Fork this repo to your account
2. Go to Settings → Pages → Source → Deploy from a branch
3. Select `main` branch
4. GitHub Actions will automatically deploy on each push
5. Your app will live at: `https://YOUR-USERNAME.github.io/golf-power-workouts/`

### Update the manifest.json

Edit the `start_url` and `scope` in `manifest.json` to match your deployment URL:

```json
{
  "start_url": "/golf-power-workouts/",
  "scope": "/golf-power-workouts/"
}
```

If deploying at a different path, update these accordingly.

## Browser Support

| Feature | iOS Safari | Chrome | Firefox | Edge |
|---------|-----------|--------|---------|------|
| App installation | ✅ | ✅ | ✅ | ✅ |
| Offline mode | ✅ | ✅ | ✅ | ✅ |
| Data persistence | ✅ | ✅ | ✅ | ✅ |
| Service workers | ✅ | ✅ | ✅ | ✅ |

## Files

```
golf-power-workouts/
├── index.html              # Main app (all code embedded)
├── manifest.json           # PWA metadata
├── service-worker.js       # Offline support & caching
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Actions auto-deploy
└── README.md               # This file
```

## Performance Tips

- **First load**: ~200KB (all data cached after first visit)
- **Cold start**: ~1s (service worker + storage load)
- **Offline**: Fully functional with 0 network requests
- **Storage**: ~50KB localStorage (all 4 workouts + metadata)

## Development Notes

The entire app is contained in `index.html` with:
- Vanilla JavaScript (no build step needed)
- Inline CSS (dark golf course aesthetic)
- Service worker for offline caching
- localStorage for persistence
- No external dependencies

To modify:
1. Edit `index.html` directly
2. Update exercise data in the `workouts` object
3. Push to main → GitHub Actions deploys automatically

## Troubleshooting

**App won't install?**
- Check that you're visiting over HTTPS (required for PWA)
- Wait 5 seconds after first load — install prompt appears after SW activates
- Try opening in a new window/tab

**Data lost after update?**
- Service worker cached old version — hard refresh (Cmd+Shift+R on Mac, Ctrl+Shift+R on Windows)
- Or clear app data in Settings and reinstall

**Exercises not saving?**
- Check browser privacy/incognito mode — localStorage disabled there
- Clear site data: Settings → Apps → Golf Power → Storage → Clear data

**Service worker issues?**
- Chrome DevTools → Application → Service Workers → Check status
- Unregister old workers: Settings → Clear browsing data (check "Cookies and other site data")
- Reinstall the app

## Roadmap

- [ ] Export workout data to CSV
- [ ] Sync across devices (cloud backup)
- [ ] Workout timer/rest countdown
- [ ] Video demonstrations per exercise
- [ ] Custom exercise library

## License

MIT

## Author

Built by Jon Wheeler for golf power training. Part of the golf app suite alongside Vegas, Three-Man Points, The Last Par, and Line Test.

---

**Questions?** File an issue on GitHub or check the original app repository.
