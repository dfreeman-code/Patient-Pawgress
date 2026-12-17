# Patient Pawgress — Phase 2
Better habits. Happier paws. A mobile-first, multi-dog training log.

## Local development
Run `python -m http.server 8000` in this directory and visit http://localhost:8000. Run `node --test app.test.js` for the model tests. No dependencies or build step.

## GitHub Pages
Create an initialized repository, place these files in a feature branch, open a pull request, review the test results and merge only after approval. Enable Pages from Settings > Pages > Deploy from a branch > main / (root). If using a private repository, Pages availability depends on the account plan. After deployment, open the URL on your phone; use the browser's Add to Home Screen or install option where supported.

## Scope
- Add/edit/archive/restore dog profiles, switch active dog.
- Eight quick activity types, timestamped logs, per-dog daily metrics and filtered history.
- Local storage, JSON export, offline shell via service worker after first successful load.
- No personal dog data is included. Enter your dog's name and details on your device.
- No cloud sync, reminder notifications, backup restore, detailed training programs, shared activity logging, or authentication in this phase. Browser data can be removed by the browser or user; export regularly. The success rate is outdoor elimination events divided by all recorded elimination events, not a medical assessment.
- Test with synthetic data. Do not commit real pet or household records to GitHub.

## Phase 2: profiles
Optional weight (lb), dates, training experience, multiple program selections, goals, rewards, health and diet notes, and a local profile picture. JPEG/PNG/WebP uploads under 20 MB are resized to at most 256 pixels on the device; HEIC is not directly accepted. Existing Phase 1 records keep their storage key, IDs and history. Program selections are preferences only; lessons are not implemented yet. Photos are included in JSON exports; browser storage limits still apply. Back up before upgrading and never clear site data to update.

Manual mobile regression: export a backup, reopen an existing profile, save new optional fields, add/replace/remove a photo, cancel an edit, switch dogs, verify prior logs and other profiles, reload, test offline, archive and restore a test dog. Close all app/browser tabs for the site and reopen after the new service worker is installed.
