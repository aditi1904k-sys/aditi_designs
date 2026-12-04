# Aditi Kumari — Portfolio

A static website: plain HTML, CSS and JavaScript. No build step, no packages to install.

- `index.html` — the whole site (layout, styles and all animations)
- `img/`, `pitch/`, `hotel/` — images
- `vid/` — videos

All animations (swinging ID badge, wall parallax, autoplaying reels, project pages,
lightbox) are written in plain JavaScript inside `index.html`, so no animation library
is needed. The only outside resource is Google Fonts (Anton, Inter Tight, IBM Plex Mono).

## Deploy on Vercel
1. Upload everything in this folder to a new GitHub repository (keep the folders as they are).
2. On vercel.com: Add New → Project → Import the repository.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Click Deploy.

## Preview on your computer
Open `index.html` in a browser, or run `npx serve .` in this folder.
