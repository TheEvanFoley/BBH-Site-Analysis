# BBH Site Analysis

Manual-assisted video analysis for Big Buck Hunter Reloaded sites, treks, and variants.

## Purpose

This project exists to turn recorded gameplay into useful site intelligence that a hunter can review before playing:

- possible site versions
- mirrored layouts
- likely buck entry paths
- anticipatory shot windows
- high-value scoring notes

The tool should work with either:

- arcade footage recorded manually
- PC gameplay captures from the home/video-game version

## Scope

This project is intentionally separate from the qualification tracker. It is the analysis layer that can later feed structured site knowledge back into the companion app.

## Early Deliverables

1. Define the site/variant data model.
2. Build a lightweight video review workflow.
3. Support manual tagging of buck appearances and shot windows.
4. Export reusable structured data for future app integration.

## Suggested First Questions

- What metadata is needed for a useful site guide?
- What level of manual tagging is acceptable before automation is worth it?
- What differences, if any, exist between arcade footage and PC gameplay footage?

## Directory Notes

- `docs/`: design notes, schemas, experiments
- `data/`: structured analysis outputs
- `captures/`: local sample footage or references
- `exports/`: generated summaries and handoff files
