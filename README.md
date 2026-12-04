# mappletech-games (`games.mapple.tech`)

Single static-hosting repository for all MappleTech Web games.

## Path-Wise Layout
- `/` (`index.html`, `games.json`) — Portal with browser-persisted **★ Home Favorites** (`localStorage`).
- `/land-classics/` — Auto-deployed by `MappleTechLandClassics/.github/workflows/deploy-web.yml`.
- `/<next-game>/` — Each future game/suite repo pushes only to its own subfolder.

## Initial Push to GitHub
```bash
cd /Volumes/Ssd/Games/mappletech-games
git init -b main
git add -A
git commit -m "chore: initial games.mapple.tech portal"
git remote add origin git@github.com:apps-mappletech/games.git
git push -u origin main
```
