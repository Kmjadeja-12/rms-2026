# RMS 2026 – Three-Day Regional Mentoring Session on Innovation

Official single-page event information website for the **Three-Day Regional Mentoring Session on Innovation for Teachers & Students of Schools**, hosted at **Saurashtra University, Rajkot** (`21–23 December 2026`) by **SUSEC – Saurashtra University Startup and Entrepreneurship Council**.

## Project Structure

```text
rms/
├── index.html
├── assets/
│   ├── event-banner.png
│   ├── aicte-logo.png
│   ├── innovation-cell-logo.png
│   ├── ncert-logo.png
│   ├── dosel-logo.png
│   ├── school-innovation-council-logo.png
│   ├── wadhwani-foundation-logo.png
│   ├── saurashtra-university-logo.png
│   ├── susec-logo.png
│   ├── susec-logo-footer.png
│   ├── rms-guide-qr-card.png
│   └── expert-photos/
│       ├── gauri-gandha-madan.jpg
│       ├── rahul-pandey.png
│       └── .gitkeep
└── README.md
```

## Features

- **Zero dependencies:** Pure HTML5, CSS3, and Vanilla JavaScript inside a single `index.html` file.
- **GitHub Pages ready:** Uses relative paths (`assets/...`) and requires no build step, backend, or database.
- **Official Schedule & Branding:** Extracts the exact banner, partner logos, and three-day schedule from `Schedule - RMS.pdf`.
- **Interactive Day Tabs & No-JS Fallback:** Switch between Day 1 (21 Dec), Day 2 (22 Dec), and Day 3 (23 Dec) without page reloads; all three days remain readable when JavaScript is disabled.
- **Verified Expert Profiles:** Populated from `Rahul Introductory Profile.pdf` and `Gauri Profile .pdf`, plus an editable placeholder card for additional experts.
- **Campus Location Guide:** Editable `CAMPUS_LOCATIONS` configuration in `index.html` with Google Maps **Get Directions** buttons.

## How to Update Verified Details Before Publishing

### 1. Expert Photographs & Additional Mentors
1. Save expert photos inside `assets/expert-photos/` (for example `rahul-pandey.jpg` and `gauri-gandha-madan.jpg`).
2. Update the `EXPERTS_DATA` array inside `<script>` in `index.html` to confirm photo filenames, edit/remove the `[Additional Expert / Mentor]` placeholder card, or add new experts.

### 2. Campus GPS Coordinates
1. Open `index.html` and locate `CAMPUS_LOCATIONS` inside `<script>`.
2. Fill in the `coordinates` string (e.g., `'22.2901, 70.7423'`) or direct `mapsUrl` for:
   - Event Venue (verified Google Maps link included)
   - Incubation Centre (verified Google Maps link included)
   - University Hostel (verified Google Maps link included)
   - Food/Lunch (Guest House) (verified Google Maps link included)

### 3. Official Website & Social Links
1. Locate the `Official Information` list inside `<footer id="contact">` in `index.html`.
2. Add verified SUSEC / Saurashtra University website or social media links if needed.

## Deploying on GitHub Pages

1. Push the repository contents (`index.html`, `assets/`, and `README.md`) to your GitHub repository.
2. Open **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Your site will be live at `https://<username>.github.io/<repository>/`.
