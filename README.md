# Habit Tracker — PWA Setup Guide

## What's in this folder

```
habit-tracker-pwa/
├── index.html       ← The app
├── manifest.json    ← Makes it installable as an app
├── sw.js            ← Service worker (offline support)
├── icons/           ← App icons at all required sizes
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png
│   ├── icon-384.png
│   └── icon-512.png
└── README.md        ← This file
```

---

## How to install on Android (from your phone)

PWAs must be served over HTTPS — they can't be installed directly from a local file.
The easiest free option is to host it on GitHub Pages in about 5 minutes.

### Step 1 — Upload to GitHub Pages (free hosting)

1. Go to https://github.com and sign up / log in
2. Click **New repository** (top right "+")
3. Name it anything, e.g. `habit-tracker` — set it to **Public**
4. Click **Create repository**
5. On the next screen, click **uploading an existing file**
6. Drag in ALL files from this folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - The entire `icons/` folder
7. Click **Commit changes**
8. Go to **Settings → Pages** in your repo
9. Under "Branch", select `main` and click **Save**
10. After ~60 seconds, your app will be live at:
    `https://YOUR-USERNAME.github.io/habit-tracker/`

### Step 2 — Install on your Android phone

1. Open Chrome on your Android phone
2. Go to your GitHub Pages URL (e.g. `https://your-username.github.io/habit-tracker/`)
3. The app will show an **"Install"** banner — tap it
   - Or tap the Chrome menu (⋮) → **"Add to Home screen"**
4. Tap **Install** on the prompt
5. The app icon will appear on your home screen — tap it to launch fullscreen!

---

## Keeping your data in sync across devices

Since this uses browser localStorage (not a cloud database), data stays on each device.
Use the **Export / Import** buttons inside the app to move data between devices:

1. On device A: tap **↓ Export** → saves a `.json` file
2. Transfer the file to device B (AirDrop, email, Google Drive, etc.)
3. On device B: tap **↑ Import** → select the file → data merges in

---

## Want to publish on the Google Play Store later?

When you're ready, the cleanest path is:
1. Keep your GitHub Pages site running (that's your "backend")
2. Use **Bubblewrap** (Google's official tool) or **PWABuilder** (https://www.pwabuilder.com)
   to wrap the PWA into a signed APK
3. Submit to Play Store via Google Play Console ($25 one-time fee)

PWABuilder is the easiest — you just paste your URL and it generates the APK for you.

---

## Testing locally (optional, for desktop)

If you want to test it on your computer before uploading:

```bash
# Python 3
python3 -m http.server 8000
# Then open http://localhost:8000 in Chrome
```

Note: the install prompt won't appear on localhost, but everything else works.
