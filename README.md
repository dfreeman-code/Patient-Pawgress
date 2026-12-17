# Patient Pawgress — Phase 1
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
