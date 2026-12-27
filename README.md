# Africa Forest Landscape Restoration (FLR) Toolkit

A small, auditable research prototype for recording and screening landscape restoration observations in African contexts. This project is maintained by the `greenangelkofi` GitHub account and motivated by forest landscape restoration research in South Africa.

## Getting started

1. Download or clone this repository.
2. Open `index.html` in a modern browser (no server, account, dependencies, or API keys required).
3. Select **Load fictional data** or download the CSV template and import your own observations.
4. Review data quality, implementation barriers and follow-up flags. Export the screening CSV or a structured Markdown research brief.

Your data remains in the browser. Avoid entering confidential or personally identifiable data. Do not upload research or field records to this public repository.

## Data model

| Field | Format | Interpretation |
| --- | --- | --- |
| site, country | non-empty text | Site identifier (prefer pseudonym) and country |
| area_ha | positive number | Reported area in hectares |
| degradation | integer 0–5 or blank | Assessed ecological degradation; 5 = severe |
| funding_gap | integer 0–5 or blank | Financial barriers; 5 = severe |
| governance_gap | integer 0–5 or blank | Institutional/governance barriers; 5 = severe |
| community_readiness | integer 0–5 or blank | Community readiness; 5 = high |
| notes | optional text | Context and provenance, without sensitive identifiers |

The illustrative barrier index is the arithmetic mean of funding gap, governance gap and inverted readiness, only when all three are available. Evidence coverage is the percentage of five numeric fields with valid values. Missing and invalid observations are flagged, not silently imputed. No model or method has been field-validated. The tool cannot determine ecological suitability, land tenure, consent, biodiversity impacts or restoration priorities.

## Responsible AI roadmap

Version 0.1 uses transparent rules rather than machine learning. Its export is designed for human-reviewed, AI-assisted research workflows. Potential future contributions include geospatial data interoperability, documented and validated indicator frameworks, multilingual data collection, reproducibility tests and responsible AI evaluation. Any AI integration should make uncertainty explicit, preserve source provenance and enable human review.

## Development status

This initial prototype was developed with AI assistance and is awaiting practitioner feedback and field validation. There is no claimed adoption or measured impact yet.

## Contributing

Open an issue for a reproducible bug, accessibility improvement, documentation update, or proposed indicator change. Include synthetic test data and describe the expected behaviour. Do not publish participant data or locations requiring protection. For scientific methods, give evidence and limitations and seek feedback from relevant practitioners.

## License

GPL-3.0. See LICENSE.
