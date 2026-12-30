# Requirements

## Problem

**Confirmed direction:** Help school and college students use environmental information about urban lakes in study, coursework, research, and theses. The first task is comparing water area for one Bengaluru lake across two dates and showing evidence quality.

**Needs validation:** Current student workflows, tools, frequency, impact, and exact research tasks are unknown. Validate with students before treating them as facts.

## Roles

- **Student:** registers, investigates, saves work, and may share with signed-in users.
- **Administrator:** the project owner during the pilot; reviews restore requests.

Student-status verification is undecided.

## Functional requirements

- **F01 Account access (Must):** A school/college student can create an account and sign in. Verification method is open. Acceptance: signed-in students can investigate; signed-out users are asked to sign in.
- **F02 Select pilot (Must):** Select the configured Bengaluru lake and two observation dates. Acceptance: both dates and the lake are shown; unavailable data is explained and no complete comparison is claimed.
- **F03 Compare water area (Must):** Calculate and show water coverage on both dates and the change, using suitable spectral observations. Acceptance: values include source and method; insufficient data produces no fabricated value.
- **F04 Show evidence quality (Must):** Show available source, dates, resolution, cloud coverage, valid-pixel share, missing data, and a documented quality classification. Numeric classification rules are open.
- **F05 Save and revisit (Must):** A student can save and reopen an investigation. Acceptance: saved parameters/results return or a recalculation need is stated.
- **F06 Privacy and sharing (Must):** Private by default; optional sharing with signed-in users. Exact sharing controls are open.
- **F07 AI explanation (Must):** Answer from actual analysis results, distinguish measurements from hypotheses, state uncertainty, and never invent observations/statistics.
- **F08 Research outputs (Must):** Download a PDF and use the maps/charts. Report includes location, sources, dates, methods, results, limitations, and labels AI text.
- **F09 Remove and restore (Should):** Remove from normal account view; restoration requires admin approval. Request flow, retention, and permanent deletion are open.
- **F10 Ground photos/notes (Won't for v1):** Deferred to a later version.

## Quality and constraints

- Trace every measurement to source observations, dates, method, and limitations.
- Separate measured observations, calculated indicators, hypotheses, and missing evidence. High data quality does not prove cause or thesis.
- Enforce privacy on the server.
- Pilot has limited users; concurrency, data volume, and response targets are open.
- No current hosting/data-services budget; prefer free or low-cost options.
- Define accessibility/mobile targets before implementation.
- Provider errors and incomplete analysis must be clear, not plausible-looking results.

## Open questions

Pilot lake/boundary; student verification; satellite product/bands/cloud mask/seasonality/water threshold; evidence-rating cutoffs; sharing controls; restore and retention rules; hosting, workload, accessibility, performance targets.
