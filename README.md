# SLA Donut Chart - Power BI Custom Visual

Animated ECharts donut with pulsing glow on the SLA Met legend dot.
Title auto-updates to last month every refresh.

---

## Prerequisites

1. **Node.js** v16 or v18 — https://nodejs.org
2. **Power BI Desktop** (latest)
3. **pbiviz CLI**:
   ```
   npm install -g powerbi-visuals-tools
   ```
4. **Enable developer visuals** in Power BI Desktop:
   File → Options → Security → Enable custom visual developer mode ✓

---

## Build & Package

```bash
# 1. Install dependencies
cd sla-pie-visual
npm install

# 2. Package into .pbiviz file
pbiviz package
```

This produces:  `dist/SLAPieVisual.pbiviz`

---

## Import into Power BI Desktop

1. In Power BI Desktop → Visualizations pane → **...** (more visuals)
2. Click **Import a visual from a file**
3. Browse to `dist/SLAPieVisual.pbiviz` → Open
4. The visual appears in your pane

---

## Data setup

| Field bucket | What to put |
|---|---|
| **Status** | `SLA Status[Status]` column |
| **Count**  | `[LM Response SLA Count]` measure |

The visual expects exactly two category values: `"SLA Met"` and `"SLA Violations"`.
If your status strings differ, update lines 58–59 in `src/visual.ts`.

---

## What it does

- **ECharts donut** — smooth 900ms entrance animation on every refresh
- **Glow on hover** — blue-green shadow expands when hovering a slice
- **Pulsing dot** — the SLA Met legend dot breathes with a glow effect
- **Dynamic title** — auto shows last month (e.g. "Feb 2026") using JS Date
- **Dispose on refresh** — chart instance destroyed and re-created each update, fixing stale-state issues

---

## Dev mode (live reload)

```bash
pbiviz start
```

Then in Power BI Desktop add the **Developer Visual** tile — it live-reloads on save.
