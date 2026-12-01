# PC Parts Library · Build Configurator

**English** | [简体中文](README.md)

> **Can't deploy?** Send this repository to DeepSeek and say *"deploy this to GitHub Pages for me"* — it will walk you through the whole thing, no git knowledge required.

A single-file, offline, Chinese-language parts library and build configurator.
RMB launch price, current reference price, price change, and real-time compatibility filtering.

![Build view](docs/build.png)

## What it solves

When writing a PC build list, the annoying parts are **remembering prices** and **checking compatibility**: does this CPU fit that board, does the board take DDR4 or DDR5, will a 360 radiator fit the case, is the PSU enough.

This page combines a parts library you can maintain yourself with a build sheet that refuses obviously wrong combinations.

## Features

- **95 parts** across 9 categories: CPU, GPU, motherboard, RAM, SSD, PSU, cooler, case, fans
- **RMB pricing**: launch price (China MSRP), current reference price, and change rate (red = up, green = down, sortable)
- **Build sheet**: 9 slots, live totals for current and launch price, overall build price change
- **Compatibility checks**: socket, memory type, cooler height, GPU length, case form factor, PSU wattage
- **Filtered pickers**: incompatible parts are greyed out with a reason (e.g. "CPU is AM4, this board is AM5") and cannot be picked
- **Auto-prune**: changing one part removes now-conflicting picks and tells you what was removed
- **Structured specs**: parts you add yourself take part in checks once you fill in socket / memory type / size fields; missing fields are flagged as "incomplete"
- **8 themes**: paper, graphite, midnight, dark, mint, warm paper, sakura, high contrast
- **Fully local**: data lives in `localStorage`, nothing is uploaded; CSV export included

![Library view](docs/library.png)

## Quick start

### Open locally

Download and **double-click `index.html`**. No install, no build step.

### Deploy to GitHub Pages

1. Create a repository and push these files (`index.html` must be at the repo root)
2. Open **Settings → Pages**
3. Set **Source** to `Deploy from a branch`, Branch `main`, folder `/ (root)`, then save
4. Wait 1–2 minutes, then open `https://<username>.github.io/<repo>/`

Command line:

```bash
cd 配电脑
git init
git add .
git commit -m "feat: parts library"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

> Stuck on git or Pages? Send the repo to DeepSeek and ask it to deploy for you.

## Compatibility rules

| Check | Basis | Result |
|---|---|---|
| CPU ↔ motherboard | Socket (AM4 / AM5 / LGA1700 / LGA1851) | Mismatch = red, greyed in picker |
| Motherboard ↔ RAM | Board memory type (DDR4 / DDR5) | Mismatch = red |
| AM4 / AM5 platform | AM4 = DDR4 only, AM5 = DDR5 only | RAM picker filtered by platform |
| Cooler ↔ CPU | Cooler socket support list | Unsupported = greyed out |
| Cooler ↔ case | Cooler height vs case clearance | Too tall = red |
| GPU ↔ case | GPU length vs case limit | Too long = red |
| Motherboard ↔ case | Form factor (mATX / ATX / ITX) | Won't fit = red |
| PSU ↔ build | Peak ≈ CPU TDP + GPU TDP + 100 W | Underpowered = red; < 30% headroom = warning |

## Adding your own parts

Click **"＋ Add part"**; the form shows structured fields per category:

| Category | Required fields |
|---|---|
| CPU | Socket, TDP |
| Motherboard | Form factor, socket, memory type |
| RAM | Memory type |
| GPU | Length, TDP |
| Cooler | Supported sockets, height (tick 360 radiator for AIO) |
| Case | Supported form factors, GPU length limit, cooler height limit |
| PSU | Wattage |

You can also paste a spec string like `mATX · B850 · AM5 · DDR5` and press **"Parse structured fields"**.

Missing fields are never silently ignored: the table shows an "incomplete" badge and the build sheet lists which checks were skipped.

## Data notes

- **Launch price**: China MSRP; a few values are approximations derived from public data
- **Current price**: a 2026-12 reference, **not live data**; click any row to update it
- **Change rate** = (current − launch) / launch
- Data lives in your browser; clearing site data removes it. Export CSV to keep a copy.

## Project layout

```
.
├─ index.html      # everything: data, UI, logic
├─ docs/           # README screenshots and reward QR
├─ README.md       # Chinese
├─ README.en.md    # English
└─ LICENSE
```

## Known limitations

- Prices are not scraped live; verify before quoting them in a video
- Hardware compatibility only — no performance/FPS estimates
- Does not check M.2 slot count, VRM phases, RAM QVL, or GPU slot thickness
- Single file + localStorage, no multi-device sync

## Roadmap

- [ ] Full backup export/import (JSON)
- [ ] Bulk price updates
- [ ] Side-by-side build comparison
- [ ] Export a narration script for videos

## Contributing

- Wrong price or missing model? Open an issue with a store screenshot and the date
- Data lives in the `SEED` array in `index.html`; edit and refresh (or edit rows in the UI and export CSV)
- New compatibility rules: edit `compatWith()` and `evaluateBuild()`; fields are declared in `FIELD_DEFS`

## Support

If this saved you some time, you can buy me a coffee ☕

<img src="docs/reward.png" width="240" alt="Reward QR code">

> Replace `docs/reward.png` with your own QR code.

## License

[MIT](LICENSE)
