# Pill Tracker — Android home-screen app (PWA)

A self-contained medication tracker that counts down your supply automatically
and sends a daily refill reminder when something runs low. Your data is saved
on your phone and survives closing the app and restarting.

## What's in here
- `index.html` — the whole app
- `manifest.json` — makes it installable
- `sw.js` — offline support + notifications
- `icon-192.png`, `icon-512.png` — app icons

## Put it on your phone (one-time, ~5 minutes)

A PWA must be served over HTTPS — you can't just open the file. Hosting is free.

### Easiest: Netlify Drop
1. On a computer, go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. You'll get a URL like `https://something.netlify.app`.
4. Open that URL in **Chrome on your Android phone**.
5. Tap the **⋮ menu → "Add to Home screen"** (or "Install app").
6. Open it from the new home-screen icon.
7. Tap **"Turn on notifications"** inside the app and allow when prompted.

(Vercel, GitHub Pages, or Cloudflare Pages work the same way if you prefer.)

## How it works
- Enter a medication, tabs per day (decimals like 1.5 are fine), and tabs left today.
- Each day that fully passes, the remaining count drops by one day's dose.
- The list is ordered by who runs out soonest, with a projected run-out date.
- Edit the amount anytime, or use +30 / +60 (single or bulk) when you refill —
  this re-anchors the count to today.
- Set the reminder threshold (default: alert when ≤ 5 days left). Once a day,
  if anything is at or below it, you get a notification.

## Notes
- Data lives in this browser on this phone. Don't use "clear site data" or it resets.
- Android may delay notifications in deep battery-saver/Doze mode; for a once-a-day
  nudge this is normally fine, but it's not to-the-minute precise.
- To update the app later, re-drop an edited folder (the version number in `sw.js`
  controls cache refresh — bump `pill-tracker-v1` to `-v2` after changes).
