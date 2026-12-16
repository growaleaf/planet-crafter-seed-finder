# Planet Crafter Seed and Food Finder

A static, single-page tool for Planet Crafter players: which flower or tree
seed gives the most oxygen, and where to find it.

## Data

54 items parsed from `source.html` (Bloxodes Planet Crafter wiki, "Seeds,
Crops and Food" page, fetched 2026-12-16, HTTP 200):

- Flower Seeds: 13
- Tree Seeds: 19
- Crop Seeds: 6
- Animal Food: 3
- Food: 13

Fields parsed by label: `name`, `category`, `blurb`, `content`, `worlds`,
`effect`, `howToGet`, `unlock`. `oxygenPct` is derived only when `effect`
matches the exact pattern `+N% oxygen`; everything else (including Food's
"Restores N health" effects) is left unsorted. Missing or `-` fields are
`null`, never invented.

Single source; verify in game before relying on any number.

This is an unofficial fan tool, not affiliated with the Planet Crafter
developers. No game assets or logos are used.

## Files

- `index.html` / `data.js` — the product, served as static files.
- `test.js` — known-answer tests (`node test.js`).
- `../parse.py` and `../parsed.json` — the parser that produced `data.js`,
  kept outside `product/` for audit.

## Running

```
cd product
node test.js
python3 -m http.server 8000   # then open http://127.0.0.1:8000/
```
