# HELPORA — One Platform, Many Solutions

A futuristic, interactive 3D multi-page website for a social-impact platform. Pure HTML, CSS and JavaScript with Three.js loaded from a CDN. There is no build step.

## Pages

Every page has its own URL (hash route), e.g. `https://<you>.github.io/<repo>/#findback`.

| Route | Page |
|---|---|
| `#home` | Home: 3D hero, services, impact stats, announcements |
| `#findback` | FindBack: lost and found reports, image upload, search and filters |
| `#scholarconnect` | ScholarConnect: scholarships, eligibility, documents, deadlines |
| `#cybershield` | CyberShield: cyber and UPI-scam awareness, quiz |
| `#krushimitra` | KrushiMitra: farming guides and government schemes |
| `#lifeready` | LifeReady: first aid, road, fire and disaster safety |
| `#ecoguide` | EcoGuide: recycling, waste, water and climate |
| `#odisha` | Odisha Uncovered: culture and heritage |
| `#community` | Community Help: requests, offers, moderation, admin dashboard |
| `#about` | About and Contact: mission, contact form, feedback |

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole website |
| `logo.webp` | HELPORA logo (transparent). Replace it to rebrand |
| `favicon.png` | Browser tab icon |

Keep all files in the same folder.

## Run locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Upload these files to the root of a repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://<your-username>.github.io/<repo>/`.

## Current limitations

- Accounts, reports, posts, messages and feedback are stored in the visitor's own browser (`localStorage`). There is no server or shared database yet, and passwords are not securely stored. Do not use real passwords.
- The first account registered in a browser becomes the admin of that browser's local data.
- The lost-and-found and community entries that appear at first are samples.
- Scholarship and scheme information is a summary. Always confirm amounts, eligibility and dates on the official portals.

## Roadmap

- Supabase for real authentication, a shared database, image storage and role-based admin.
- Richer 3D scenes and imagery for each service page.
