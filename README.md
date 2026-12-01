# Tiny Robot Coffee Buddy Art Jam

Entry for the make.fun bounty
`u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f` ($2, top 5 paid).

## The picture

A tiny round robot buddy — cream-white body with copper accents, a
knitted caramel scarf, a glowing antenna bulb, rosy blush cheeks —
holding a steaming cup of coffee with both little hands, eyes closed
in a happy smile, against a warm bokeh background. Drawn to read as a
cozy indie-game icon at small size: bold readable silhouette, tidy
edges, warm palette.

## How it runs

`main.py` (Python 3, standard library only, no network) validates the
pre-rendered picture in `assets/entry.png` (1024x1024 PNG, 339,427
bytes, under the 1 MiB cap) and copies it byte-for-byte to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`).
Deterministic: two runs write identical bytes.

## Files

- `main.py` — entrypoint
- `assets/entry.png` — the picture
- `LICENSE` — MIT
- `.makefun/owner.json` — payout wallet claim file
