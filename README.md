# GeoSpace

GeoSpace is a student-focused environmental investigation platform for comparing satellite observations of urban lakes. Version 1 focuses on how the water area of one Bengaluru lake changes between two observation dates, with visible data-quality details.

## Problem and purpose

Students need environmental information they can understand and use in coursework, research, and theses. The tools and workflow they currently use are unknown and must be validated with students. GeoSpace should help students support or challenge research claims; satellite measurements alone do not prove a thesis or establish causes.

## Version 1 scope

- Require an account; intended users are school and college students. Student-status verification is undecided.
- Start with one Bengaluru lake (not selected yet) and compare two observation dates.
- Show before-and-after imagery, calculated water coverage, and available source, date, resolution, cloud, and valid-pixel details.
- Let students save and revisit investigations. Keep them private by default; allow sharing with other signed-in users.
- Include an AI assistant grounded in actual analysis, with uncertainty and hypotheses clearly labeled.
- Provide PDF reports plus reusable maps and charts.
- Let students remove investigations from their normal view; restoration requires admin approval. Retention and restore workflow are open.
- Defer student-uploaded photos and field notes.

## Proposed technology

Next.js/React, Python/FastAPI, PostgreSQL/PostGIS, and Rasterio/NumPy/GeoPandas are proposals, not final decisions. NASA GIBS is proposed for visualization; spectral data such as Sentinel-2 must be evaluated for scientific calculations. See [technology investigation](docs/TECH_STACK.md).

## Status

This folder contains planning documents only. No application feature, scientific calculation, or end-to-end workflow is complete. The next milestone is a data proof of concept for two suitable observations of the pilot lake.

## Documents

See [requirements](docs/REQUIREMENTS.md), [architecture](docs/ARCHITECTURE.md), [technology](docs/TECH_STACK.md), [best practices](docs/BEST_PRACTICES.md), [roadmap](docs/ROADMAP.md), [decisions](docs/DECISIONS.md), [progress](docs/PROGRESS.md), [AI context](AI_CONTEXT.md), and [agent instructions](AGENTS.md).

There are no application setup or run commands yet.
