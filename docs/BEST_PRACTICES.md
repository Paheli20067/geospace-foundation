# Best Practices

## Evidence

- Keep source/product/date/resolution/method/version with each result.
- Separate visualization imagery from spectral calculation inputs.
- Show clouds, valid-pixel share, missing observations, and limitations.
- Separate observation, calculation, hypothesis, and unsupported claim.
- Do not infer cause or call a satellite comparison proof of a thesis.
- Return insufficient-data status instead of fabricated or decorative values.
- Version thresholds, masks, seasonal rules, and quality ratings.

## Application

- Separate data retrieval, raster processing, evidence assessment, AI, and report modules.
- Validate inputs and enforce ownership/sharing on the server.
- Provide clear loading, empty, partial, success, and failure states.
- Store source identifiers, parameters, and method version for reproducibility.
- Keep investigations private by default; define retention and permanent deletion.

## AI and security

- Ground AI in structured results and limitations; label hypotheses and uncertainty.
- Keep measured results available if AI is unavailable.
- Keep secrets in environment variables; do not log credentials or private research.
- Use least privilege and test owner/shared-user/admin access.
- Treat future uploads as submitted evidence, not automatic proof of authenticity.

## Development

- Prefer explainable, maintainable dependencies.
- Verify setup instructions before documenting them as working.
- Test calculations against checked cases and record limits.
- Update requirements, decisions, roadmap, and progress when evidence changes.
- Report actual checks and untested behavior.
