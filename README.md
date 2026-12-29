# Satu Hari Records — Website

Starter website for **satuharirecords.my.id**.

## Structure
- `index.html` — Home
- `artists.html` — Artists
- `releases.html` — Releases
- `about.html` — About the label
- `studio.html` — Satu Hari Studio
- `news.html` — Journal
- `contact.html` — Contact
- `assets/css/style.css` — Global styling
- `assets/js/main.js` — Mobile navigation and contact form

## Preview locally
Open `index.html` in a browser. For a local server, run:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish with Cloudflare Pages
1. Create a GitHub repository, e.g. `satu-hari-records`.
2. Upload all files and folders in this project to the repository root.
3. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
4. Select the repository.
5. Framework preset: **None**.
6. Build command: leave empty.
7. Build output directory: `/` (or the repository root, depending on the dashboard prompt).
8. Deploy, then add `satuharirecords.my.id` under **Custom domains**.
9. Follow Cloudflare's DNS instructions for the domain.

## Before public launch
- Replace the designed portrait placeholders with approved artist photography.
- Confirm artist biographies and label description with the artists.
- Confirm release dates and metadata before announcing releases.
- Add official social media links when available.
- Consider adding a privacy policy if analytics, mailing lists, or data collection are introduced.

## Notes
The contact form uses `mailto:` and does not store submissions. It opens the visitor's default email application.
