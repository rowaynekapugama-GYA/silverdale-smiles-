# Silverdale Smiles — Pre-Opening Landing Page

Family dental practice landing page with waitlist signup. Opening late 2026.

## Deploy
- **GitHub Pages:** Settings → Pages → deploy from `main` branch root. `index.html` is the entry point.
- Single self-contained file — no build step, no dependencies (Google Fonts loaded via CDN).

## Waitlist form
The form currently logs submissions to the browser console. Wire the `handleWaitlist()` function in `index.html` to your CRM webhook (e.g. SmileOx / GoHighLevel) before launch.

## Images
Practice photos are hot-linked from S3. If those URLs are temporary, download them into an `/images` folder and update the two `<img src>` paths.
