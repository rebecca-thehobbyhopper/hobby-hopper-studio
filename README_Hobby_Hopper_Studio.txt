THE HOBBY HOPPER STUDIO — V1

WHAT'S INCLUDED
- index.html: the app
- manifest.webmanifest: Android install metadata
- sw.js: basic offline shell caching

IMPORTANT PRIVACY NOTE
The app package intentionally does NOT contain your private Notes/articles archive.
Keep The_Hobby_Hopper_Starter_Archive.json separate. Do NOT upload that JSON file to a public hosting service or repository.

FIRST USE
1. Put the app files on a free HTTPS static host (we can do this together from your phone).
2. Open the hosted app in Chrome on Android.
3. Tap Restore in the workspace toolbar and choose The_Hobby_Hopper_Starter_Archive.json.
4. Your archive is imported into IndexedDB on this phone. Future edits are saved locally.
5. Use Backup regularly to export an up-to-date JSON copy somewhere safe.

CURRENT V1 FEATURES
- Preserves Gemini's original dashboard layout and existing analytics sections.
- Stores Notes, articles, idea bank and reminders in IndexedDB on this device.
- Add Notes and articles.
- Import .txt and .html files into content fields.
- OCR for screenshots using Tesseract.js (requires internet access to load the OCR library; processing happens in the browser).
- Add Note statistics and article statistics snapshots.
- Schedules 1-day, 1-month and 6-month article-stat check items.
- Backup and restore the Notes/articles/ideas/reminders database as JSON.

LIMITATIONS TO KNOW
- Substack URLs are saved as links; the app does not fetch/read private or cross-origin Substack pages automatically because browser CORS/login restrictions prevent reliable direct access.
- DOCX/XLSX parsing is not included in this first version. Use TXT/HTML or paste text for now.
- The reminder list is checked when you open the app. It does NOT yet send reliable Android notifications while Chrome is closed.
- Your database is local to this browser installation. Clearing Chrome site data can erase it; keep backups.
- The app shell uses free CDN resources for Tailwind, Chart.js, fonts and OCR. First load and OCR require internet access.

COST
No paid API, database or subscription is used. Free static hosting is sufficient. The app itself stores user data on-device.
