
---

## `Data-Heatmap.md`
```markdown
# Data Heatmap

The UI visualizes compaction metrics from roller passes.

### Features
- **Heatmap** powered by `leaflet.heat`.
- **Legend** with gradient (blue → green → yellow → red).
- **Parcels table** under map:
  - **Status:** ✅ OK | ⚠️ Watch | ❌ Issue
  - **Action:** recommendations (e.g. "Spot-check low CI areas").

### Filtering
- Filter by status (OK, Warning, Issue).
- Date picker for filtering parcels by **Last Pass** timestamp.
- Counters showing number of parcels per status.

### Export
- Export table to **PDF** (engineer-friendly detailed metrics).
- Print or save.
