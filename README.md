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

## Local research, GIS and optional AI pipeline (v0.2)

The [live browser toolkit](https://greenangelkofi.github.io/africa-flr-ai-toolkit/) remains a dependency-free screening interface. The separate `research_pipeline.py` runs locally using Python 3.10+ and does not require external packages.

```bash
# Verify deterministic processing and the mocked AI interface
python research_pipeline.py --self-test

# Produce reports with fictional example data
python research_pipeline.py --demo --output example_results

# Process your own CSV locally (use a new output directory)
python research_pipeline.py --input observations.csv --output private_results

# Export only supplied coordinate pairs, with explicit approval
python research_pipeline.py --demo --geojson --confirm-coordinate-export --output gis_example
```

The output contains `screening.json` (structured observations, method, input SHA-256 and quality flags) and `screening.md` (research brief with source fingerprint and review checklist). For optional GIS export, add `latitude,longitude` columns in decimal degrees using WGS84. Add both columns together; individual pairs may be blank. Invalid pairs are flagged and omitted from `sites.geojson`. It contains only supplied point coordinates, not inferred locations, mapped site boundaries or actual verified sites. The fictional example points are illustrative. Exact coordinates are included only if the explicit export confirmation flag is provided.

### Optional locally hosted AI

The AI feature uses the [Ollama chat API](https://docs.ollama.com/api/chat) at the fixed loopback endpoint `127.0.0.1:11434`. Install and run Ollama independently and select a **locally downloaded, non-cloud model**. The toolkit does not install software, download models or call a paid cloud API.

```bash
# Replace YOUR_LOCAL_MODEL with the name of your locally installed model
python research_pipeline.py --demo --model YOUR_LOCAL_MODEL --output ai_example
```

This creates an additional `ai_review.md`, explicitly labelled as AI-generated and requiring verification. Input sent to the local service excludes original site names, countries, notes and coordinates; generated record IDs and numerical observations remain. A local service could be configured to forward requests elsewhere, so confirm your Ollama setup is genuinely local. Do not use restricted or confidential data without permission. The feature does not automatically publish or act on AI responses. If local AI fails, the deterministic reports are retained.

Six automated tests cover demonstration results, malformed input, duplicates, missing values, invalid coordinates, redaction, report generation and a mocked AI response. Real model performance and scientific validity have not been evaluated.

### Scientific validation before operational use

1. Define rating rubrics jointly with local practitioners and communities, including provenance and measurement dates.
2. Assess inter-rater reliability against independently repeated observations and triangulate with field measurements.
3. Compare equal weighting against plausible alternatives and document uncertainty and sensitivity.
4. Review consent, tenure, accessibility and data protection. Never publish participant records or precise sensitive site locations.
5. Have qualified ecological and socio-economic specialists review any conclusions before translating them into action.

GeoJSON format reference: [IETF RFC 7946](https://www.rfc-editor.org/rfc/rfc7946).

## Responsible AI roadmap

The browser tool uses transparent rules rather than machine learning. Version 0.2 adds a separate local analysis pipeline and an opt-in AI drafting interface; these are not validated scientific models. Future contributions include more geospatial interoperability, validated indicator frameworks, multilingual data collection and responsible AI evaluation. Any AI integration should make uncertainty explicit, preserve source provenance and enable human review.

## Development status

This initial prototype was developed with AI assistance and is awaiting practitioner feedback and field validation. There is no claimed adoption or measured impact yet.

## Contributing

Open an issue for a reproducible bug, accessibility improvement, documentation update, or proposed indicator change. Include synthetic test data and describe the expected behaviour. Do not publish participant data or locations requiring protection. For scientific methods, give evidence and limitations and seek feedback from relevant practitioners.

## License

GPL-3.0. See LICENSE.
