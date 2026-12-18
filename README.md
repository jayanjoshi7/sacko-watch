# Sacko watch 2026

Live tracker for the TOB Fantasy Sacko: Charlie vs Kamal, weeks 15 + 16 combined score.

- **Lineups** come from `lineups.txt`, which you edit by hand.
- **Live stats, game clocks and projections** load in each viewer's browser every 30 seconds (Sleeper + ESPN) and are scored with the TOB charter rules. No Yahoo login or API needed.

## Setup (about 5 minutes, works from a phone browser)

1. On github.com, create a new **public** repository named `sacko-watch`.
2. Add file → Upload files → add `index.html`, `lineups.txt` and `README.md` → Commit changes.
3. Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.
4. After a minute or two the site is at `https://YOUR-GITHUB-USERNAME.github.io/sacko-watch/`. Share that link.

## Keeping lineups right

Open `lineups.txt` in the repo → pencil icon → edit → Commit changes. The site updates within a minute.

- One player per line: `SLOT Player Name` (slots: QB, WR, RB, TE, FLEX, K, DEF, BN). Defense uses the team name: `DEF Texans`.
- Week 16 copies week 15 until you replace `SAME AS 15` with its own list.
- If a player shows **"not found - check spelling"**, fix the name to match Yahoo's spelling.
