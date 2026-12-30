# Architecture

## Status

Proposed only; refine after data proof of concept and technology investigation.

## Components

- Web client: accounts, lake/date selection, comparison, saved investigations, sharing, report download.
- API: validate requests, enforce permissions, coordinate analysis, persist metadata/results.
- Satellite adapter: find observations and metadata; distinguish visualization tiles from scientific spectral inputs.
- Analysis module: documented preprocessing, water-area and data-quality calculations.
- Evidence module: apply transparent, versioned rating rules.
- AI module: explain structured results and limitations; label hypotheses.
- Persistence: accounts, investigations, parameters, results, sharing, restore state.
- Report module: PDF with sources, methods, measurements, limitations, and labeled AI text.

## Request flow

Student selects lake and two dates → API checks identity/permissions/input → data adapter finds observations → analysis computes water coverage and valid-pixel/quality factors or returns insufficient data → evidence module classifies with disclosed factors → API saves and returns results → client displays imagery, measures, and limitations → AI explains or PDF exports the structured result.

## Conceptual entities

User; Investigation (owner, area, dates, status); Observation (provider, product, date, resolution, quality); AnalysisResult (method/version, coverage, change, valid pixels, limitations); ShareGrant; RestoreRequest. No application tables exist yet. Keys and retention need review.

## Failure cases

No usable observations: explain insufficiency. Provider/analysis failure: preserve input and allow retry, never show false success. Permission failure: return no private details. PDF failure: retain investigation and offer retry. AI outage: keep measured results available.

## Risks

Pilot lake and data dates are unknown. Verify spectral data access, masks, season comparability, boundary, water threshold, storage, sharing, restore retention, student verification, and hosting. Treat GIBS as visualization unless its data is verified for spectral computation.
