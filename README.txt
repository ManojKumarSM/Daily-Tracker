DAILY TRACKER DASHBOARD - PWA (Installable App)
=================================================

This folder contains a fully installable web app (PWA).
Once hosted online (free, ~5 minutes via GitHub Pages),
you can install it on Android like a real app (icon,
app drawer, full screen, offline support).

FOLDER CONTENTS:
- index.html       (the app)
- manifest.json    (app metadata - name, icons, colors)
- sw.js            (offline support / service worker)
- icons/           (app icons)

====================================================
HOW TO HOST FOR FREE USING GITHUB PAGES (5 minutes)
====================================================

1. Go to https://github.com and create a free account
   (if you don't have one).

2. Click the "+" icon (top right) -> "New repository".
   - Repository name: daily-tracker
   - Set it to "Public"
   - Click "Create repository"

3. On the new repo page, click "uploading an existing file"
   (link in the middle of the page).

4. Drag and drop ALL the files/folders from this package
   (index.html, manifest.json, sw.js, and the icons folder)
   into the upload box.

5. Click "Commit changes" (green button at bottom).

6. Go to repo "Settings" tab -> "Pages" (left sidebar).

7. Under "Branch", select "main" and folder "/ (root)",
   then click "Save".

8. Wait ~1 minute. Refresh the page - you'll see a link like:
   https://yourusername.github.io/daily-tracker/

9. Open that link on your Android phone in Chrome.

10. Chrome will show an "Install app" banner, or tap the
    "menu (3 dots)" -> "Install app" / "Add to Home screen".

11. Done! You now have a real app icon on your home screen
    and app drawer, just like WhatsApp/Instagram.

Your tasks are saved locally on your device (offline),
so they stay private and persist between sessions.
