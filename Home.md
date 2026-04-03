# kd-gat-paper

MyST paper: **"Adaptive Fusion of Graph-Based Ensembles for Automotive IDS"**. Two build targets from the same source tree.

## Build Targets

| Target | Config | Deployed to | What |
|--------|--------|-------------|------|
| **Paper** | `myst.yml` | [GitHub Pages](https://frenken-lab.github.io/kd-gat-paper/) (TMLR Distill + figures) | TMLR submission |
| **Candidacy** | `myst.candidacy.yml` | [rob.curve.space](https://rob.curve.space) | Superset report (all paper content + candidacy extensions) |

## Quick Commands

```bash
make figures        # Build interactive figures → _build/figures/*.html
make tables         # Build markdown tables from CSV + spec.yaml
make site           # MyST build (depends on figures + tables)
make dev            # MyST live reload
make tmlr           # TMLR Beyond PDF submission export
make all            # data → figures → tables → site
```

## Architecture

```
Content (MyST .md)
  ├── Interactive figures (Svelte + SveltePlot)
  │     └── spec.yaml → buildFromSpec → flatten → SveltePlot marks
  ├── Tables (CSV + spec.yaml → markdown via build.py)
  └── References (BibTeX)
      ↓
  myst build → _build/site/
      ↓
  GitHub Pages (paper)  |  curvenote deploy (candidacy)
```

### Data Pipeline

```
KD-GAT eval artifacts
  → export_paper_data.py → ESS → validate (schemas.yaml)
  → data/csv/ + interactive figures
  → myst build → deploy
```

### Interactive Figures

All architecture diagrams are **spec-driven YAML** — see **[[Diagram Authoring Guide]]** for how to write, edit, and build them. Data-driven figures (attention, CKA, fusion, etc.) import `data.json` directly.

| Figure | Type | Source |
|--------|------|--------|
| architecture | spec-driven | `spec.yaml` → `buildFromSpec` |
| gat | spec-driven | `spec.yaml` → `buildFromSpec` |
| kd-gat | spec-driven | `spec.yaml` → `buildFromSpec` |
| kd-vgae | spec-driven | `spec.yaml` → `buildFromSpec` |
| vgae | spec-driven | `spec.yaml` → `buildFromSpec` |
| gat-layer | composition | primitives in `App.svelte` (pre-spec, uses `hstack` + `connectContainers`) |
| graph-base | composition | primitives in `App.svelte` |
| attention | data-driven | `data.json` → SveltePlot |
| cka | data-driven | `data.json` → SveltePlot |
| fusion | data-driven | `data.json` → SveltePlot |
| reconstruction | data-driven | `data.json` → SveltePlot |
| umap | data-driven | `data.json` → SveltePlot |

### Tech Stack

| Layer | Tool |
|-------|------|
| Paper authoring | MyST Markdown |
| Interactive figures | SveltePlot 0.12 (grammar-of-graphics) + graphology |
| Diagram composition | `interactive/src/lib/diagram/` — spec parser, pipeline, bridge, etc. |
| Build | Vite 6 + vite-plugin-singlefile (each figure → self-contained HTML) |
| Tables | `data/tables/spec.yaml` + `data/tables/build.py` |
| Validation | `data/schemas.yaml` |
| TMLR export | `export/tmlr/build.py` (AST serializer) |
| CI/CD | GitHub Actions |

## Wiki Pages

- **[[Diagram Authoring Guide]]** — How to write spec-driven diagrams (YAML reference, layout tree, colors, tuning)
