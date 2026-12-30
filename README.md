# Snapfold Website (Best Production Setup)

A flagship, fast, zero-dependency static landing page for **Snapfold** (`com.pravinjjn.snapfold`) — pre-configured for **GitHub Pages** free hosting.

## Highlights
- **Interactive 4-Screen Phone Preview** — Home (tap to switch active folder), 3-column Grid, Slide Viewer (with bookmark demo), and Settings (with live **floating bubble opacity slider** & format toggles)
- **Instant EN / Hinglish Language Toggle** — saved automatically in `localStorage`
- **Light & Dark Mode** — follows system preference + manual toggle
- **Snapfold vs Default Gallery Comparison Table**
- **Complete Production Kit** — `privacy.html`, `404.html`, `manifest.webmanifest`, `robots.txt`, `sitemap.xml`, `.nojekyll`, JSON-LD SEO schema, and `.github/workflows/deploy-pages.yml`

## Deploy Free on GitHub Pages (Recommended)
1. Create a public GitHub repository named `Snapfold-Website` under `pravindoradas`.
2. Upload all files/folders from this directory (including `.nojekyll` and `.github/workflows/deploy-pages.yml`).
3. Open **Settings → Pages → Build and deployment**.
4. Choose **GitHub Actions** (uses `deploy-pages.yml`) *or* **Deploy from a branch → `main` / `(root)`**.
5. Your live HTTPS URL will be:
   `https://pravindoradas.github.io/Snapfold-Website/`

## Update Your Download Link
In `index.html`, search for `Download Latest Release` and replace the `href` with your Google Play Store link or GitHub Releases APK link.

## Optional: Custom Domain
1. Add a `CNAME` file containing your domain (e.g., `snapfold.in`).
2. Add your DNS `A` / `CNAME` records pointing to GitHub Pages.
3. Enable **Enforce HTTPS** in GitHub Pages Settings.
