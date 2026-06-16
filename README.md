# Titanic, Engineering Failures Decoded #2

An interactive dashboard, a rendered animation, and a LinkedIn carousel on why the Titanic really sank. The iceberg gets the blame, but the hull steel turned brittle in the freezing water and that is what let a small breach become a catastrophe.

Part of my Engineering Failures, Decoded series, where I take one famous disaster at a time and tell it as a materials and mechanical engineer. Tacoma Narrows came first. The Comet is next.

**The hero is a rendered MP4 animation** (`Titanic_Brittle_Fracture.mp4`), built with Remotion: two steel bars in the same freezing water take the same blow, modern steel bends ductile, Titanic steel snaps brittle, then a Charpy curve explains why.

**Live dashboard:** _(deploy `index.html` to Netlify/GitHub Pages)_

---

## What's inside

| File | What it is |
|------|-----------|
| `Titanic_Brittle_Fracture.mp4` | The hero animation, square 1080x1080, also postable on its own |
| `animation/` | The Remotion project (React/TSX) that renders the MP4. `npm install` then `npm run render` |
| `index.html` | Interactive Chart.js dashboard, 4 tabs: The Failure (video), The Steel (Charpy + transition temps), Myth vs Data, What Changed |
| `fetch_data.py` | Reproducible Python pipeline that compiles the cited figures into `data/*.csv` |
| `data/*.csv` | Tidy datasets (composition, Charpy curve, transition temps, Mn:S ratio, damage, timeline, casualties) |
| `carousel/index.html` | 9-slide LinkedIn carousel (1080x1080) |
| `Titanic_Failure_Carousel.pdf` | Exported carousel, ready to upload |
| `linkedin-post.txt` | Post caption, with the LinkedIn document title and GitHub slug at the top |

## Reproduce

```bash
python fetch_data.py                 # writes data/*.csv
cd animation && npm install && npm run render   # renders the MP4
```

The dashboard embeds the same numbers in JS so it runs from `file://` with no server.

## What the data shows

- The Titanic's hull steel had a **ductile-to-brittle transition temperature of +32 C** (longitudinal, at 20 J). The sea that night was **-2 C**, so the steel was deep into its brittle range. Modern ASTM A36 transitions near **-27 C** and would still have been ductile.
- At -2 C the Titanic steel absorbs about **5 joules** of impact energy; modern steel about **91 joules**, roughly **20x tougher**.
- The cause was chemistry: a **manganese-to-sulfur ratio of 6.8 to 1** (high sulfur and phosphorus), versus about 14.9 to 1 for modern steel.
- The **300 ft gash is a myth**. Naval analysis puts the total hull opening near **1.2 square metres** across 6 forward compartments. Brittle steel and popped wrought-iron rivets sprang the seams.
- The honest verdict: the plate was probably the **best plain-carbon ship steel available in 1911**. Fracture toughness and the brittle transition were not understood yet. The lesson was learned again with the WWII Liberty ships, which founded modern fracture mechanics.

## Sources

Felkins, Leighly and Jankovic, "The RMS Titanic: Did a Metallurgical Failure Cause a Night to Remember?", JOM 50(1) 1998 (composition, Charpy, transition temperatures) · McCarty and Foecke, "What Really Sank the Titanic" (rivets) · Hackett and Bedford naval-architecture analysis (hull opening area) · US and British inquiry records (timeline, casualties).

Charpy curves are representative S-curves anchored to the published transition temperatures. Figures rounded and attributed.

---

*Built by Ibtisam Ahmed Khan · June 2026 · [linkedin.com/in/ibtisam-ahmed-khan](https://linkedin.com/in/ibtisam-ahmed-khan)*
