UNIVERSITY GRADE CALCULATOR — GITHUB PAGES INSTALLATION

FILES
- index.html: application structure
- style.css: black/orange mobile interface
- script.js: calculator, grades, exam target and local course storage
- manifest.webmanifest: installable PWA metadata
- service-worker.js: offline caching
- icon.svg, icon-192.png, icon-512.png: app icons

PUBLISH WITH GITHUB PAGES
1. Create or sign in to a GitHub account.
2. Create a NEW PUBLIC repository, e.g. university-grade-calculator.
3. Upload the CONTENTS of this folder to the repository root. Do not upload only the ZIP.
4. Open repository Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Choose branch main and folder /(root), then Save.
7. Wait for publishing and open the Pages URL shown there. It will look like:
   https://YOUR-USERNAME.github.io/university-grade-calculator/

INSTALL ON ANDROID
1. Open the published URL in Google Chrome while connected to the internet.
2. Wait for the page to load. Chrome may show an Install app prompt.
3. If it does not, tap Chrome menu (⋮) > Install app or Add to Home screen.
4. Confirm. Launch the app from the new home-screen icon.
5. Keep it online for the first launch so the service worker can cache the files.

TEST OFFLINE
1. Open the installed app once online and allow it to finish loading.
2. Close it, enable Airplane mode, then reopen it from the app icon.
3. Try the calculator, grade calculations, exam target and saved courses.

NOTES
- GitHub Pages is public: anyone with the site URL can view the app.
- Saved course results remain in local browser storage on that device/browser. They are not synced to GitHub or other devices.
- Offline use requires the initial online visit and successful service-worker caching.
- If you update the app, the service worker cache version may need to be incremented in service-worker.js.
- This app uses the specified assessment weights: Test 1 20%, Test 2 20%, exam 60%.
- The app does not assume an official distinction threshold; choose a target in Exam target.
