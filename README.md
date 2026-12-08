# Meridian: The Launch Year

A single-player supply-chain ethics simulation for graduate courses. The player takes one of six roles at Meridian Systems, a fictional US tech company, through four quarters before a major launch. The computer plays the other five roles.

All companies and people in the game are fictional. Each quarter is based on real events from 2024–2026, documented with sources in the built-in research library. Research is current as of December 6, 2026.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The whole game: pages, styles, game logic and research content |
| `.github/workflows/pages.yml` | Publishes the game to GitHub Pages on every push to `main` |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |
| `assets/` | Empty, for licensed photos you may add later |

There is no build step. The game loads fonts (Google Fonts), icons (Tabler, via jsDelivr), and map libraries (d3, topojson, Datamaps world data) from public CDNs, so it needs an internet connection.

## Run it locally

Open `index.html` in a browser. For the most reliable result, use the VS Code **Live Server** extension: right-click `index.html` → **Open with Live Server**.

## Deploy to GitHub Pages from VS Code

1. Open this folder in VS Code (**File → Open Folder**).
2. Open **Source Control** (Ctrl/Cmd+Shift+G) → **Publish to GitHub**. Choose a public repository (GitHub Pages on private repositories needs a paid plan).
3. On github.com, open the repository → **Settings → Pages**. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. Go to the **Actions** tab. The "Deploy to GitHub Pages" workflow runs on each push to `main` (run it manually the first time if needed). When it finishes, the site is at `https://<your-username>.github.io/<repository-name>/`.

If your default branch is not `main`, change `branches: [main]` in `.github/workflows/pages.yml`.

Alternative without Actions: **Settings → Pages → Deploy from a branch → main / (root)**.

## Editing content

Everything is in `index.html`, in clearly labeled data blocks inside the main script:

- `ROLES`: the six roles, private goals and portraits
- `NEWS`: each quarter's newspaper front page and document
- `MAPS`: routes, stops and tiers for each quarter's map
- `EV`: evidence cards found through Nyota queries
- `MSG`: Talk messages and who receives them (`to`)
- `DEC`: decision cards (three options per role per quarter) and their effects
- `RS`: the research library pages, with sources

Indicator keys in effects: `c` cash ($M), `l` launch readiness, `g` legal exposure, `w` worker wellbeing, `r` reputation.

## Adding photos

The newspaper uses drawn illustrations. To use licensed photos, place them in `assets/` and replace the `ill(...)` call in `renderNews()` with an `<img src="assets/your-photo.jpg" alt="...">`. Keep the credit line in the caption (for example, "Photo: MONUSCO / Sylvain Liechti, CC BY-SA 2.0").

## Notes

- Nyota Risk Intelligence is fictional, modeled on real risk-intelligence platforms such as Sayari.
- The worker testimony in Q4 is a fictional composite, labeled as such in the game.
- Downloads are not used; the debrief offers a **Copy scorecard** button instead.
- Theme choice (light/dark) is remembered in the browser's local storage.
