# StageAccess

Accessible venue planning tool for ADAPT Theatre Group. Upload a floor plan, trace the performance room, and drag true-to-scale wheelchair models to plan seating arrangements.

## Features

- Upload a floor plan image and trace the performance room boundary
- Calibrate real-world scale from one measurement (width or height)
- Place 3 wheelchair types + standard chairs, all to correct scale
- Draw multiple stage zones, move and delete them
- Toggle floor plan background on/off
- Double-click or R to rotate any seat; Del to delete

## Wheelchair dimensions (from ADAPT data)

| Type | Width | Depth |
|---|---|---|
| Oversized | 66.4 cm | 99.1 cm |
| Manual | 72.4 cm | 92.7 cm |
| Motorized | 62.0 cm | 101.6 cm |
| Standard chair | 44.5 cm | 81.3 cm |

## Deploy

**Vercel (recommended — one command):**
```bash
npx vercel --prod
```

**GitHub Pages:**
1. Push to GitHub
2. Go to repo Settings → Pages → Source: `main` branch, `/public` folder
3. Done — no build step needed

**Any static host:**
Upload the `public/` folder. It's a single HTML file with no dependencies except the Tabler icons CDN.

## Local development

```bash
npx serve public -p 3000
# open http://localhost:3000
```

## Architecture

Pure vanilla JS + Canvas 2D. No framework, no build step, no backend.

Key concepts:
- **Two coordinate spaces:** world (meters) ↔ screen (pixels), via `w2s`/`s2w` and `pxPerM`
- **Calibration:** a third temporary space maps the full image to the canvas for tracing (`calibImgScale`). The traced box is stored in image-native pixels (`croppedRegion`), then used as a `drawImage` source crop in the room view
- **All objects stored in world coordinates** — survive resize/zoom without recalculation

## Project structure

```
stageaccess/
├── public/
│   └── index.html      # Entire app — HTML + CSS + JS
├── package.json
├── vercel.json
├── .gitignore
└── README.md
```

## Roadmap (V1)

- [ ] PNG / PDF export of current layout
- [ ] Save & share layout via URL (state encoded in hash)
- [ ] Claude Vision API for automatic room outline detection
- [ ] ADA clearance warnings (flag aisles < 0.9 m)
- [ ] 3D isometric view toggle
