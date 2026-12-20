# To-Do List & Future Work

This document outlines known limitations, unimplemented features, and potential areas for future development in the `scimapper` library and its sub-modules.

## Refactoring and Project Restructure

*   [X] Rename `sciencemapping` to `scimapper`.
*   [X] Create `scisourcer`, `sciwrangler`, and `sciprocessor` sub-packages.
*   [X] Move data source modules to `scisourcer`.
*   [X] Move utility modules to `sciwrangler`.
*   [X] Move analysis modules to `sciprocessor`.
*   [X] Update `core.py` and all tests.
*   [ ] Update all documentation.

## Documentation and Protocol

*   [ ] Create `CHANGELOG.md`.
*   [ ] Create session log.
*   [ ] Develop and version a protocol for module creation, including an iterative academic review process.

## Research and Development

### `scisourcer` (Data Sourcing)

*   [X] **Common Data Format - `cited_references`:** Parsers for PubMed, WoS, Scopus (conceptual), Dimensions (conceptual), and OpenAlex (conceptual) refined to extract available cited reference identifiers (prioritizing DOIs, then source-specific IDs like PMIDs, EIDs, OpenAlex IDs, Dimensions PIDs, WoS UTs) into `cited_references: Optional[List[str]]`. WoS parser improved to try WoS ID if DOI is not found in CR string. Unit tests for PubMed & WoS pass; others remain blocked by environment issues.
*   [ ] **Exhaustive Research:** Identify and evaluate additional data sources (e.g., Google Scholar, Semantic Scholar, patent databases).
*   [ ] **Robust Error Handling:** Improve error handling for all data sources.
*   [ ] **Configuration Management:** Implement a robust configuration system for API keys.
*   [ ] **Full Text Links/Access:** Explore options for linking to or fetching full text.

### `sciwrangler` (Data Pre-processing)

*   [ ] **Exhaustive Research:** Investigate best practices for data deduplication, citation parsing, and data cleaning.
*   [ ] **Deduplication:** Implement advanced deduplication strategies.
*   [ ] **Parsing:** Enhance parsing of author names, affiliations, and other metadata.
*   [ ] **Data Enrichment:** Improve and expand data enrichment capabilities (e.g., CrossRef, funding data).

### `sciprocessor` (Analysis)

*   [ ] **Exhaustive Research:** Explore advanced bibliometric and scientometric analysis techniques.
*   [ ] **`pybibx` Integration:** Complete the integration with the `pybibx` library (verify API, map fields, test with actual library).
*   [ ] **Gender Analysis:**
    *   [X] Integrated `gender-guesser` library into `GenderAnalyzer` with fallback to placeholder logic.
    *   [X] Added functionality for users to supply a `custom_gender_map` to override/supplement `gender-guesser`. Unit tests updated and pass.
    *   [ ] Expand statistical reporting in `GenderAnalyzer` (e.g., gender by year, by journal, by field).
    *   [ ] Further refine documentation on ethical use and limitations of gender inference.
*   [ ] **Funding Analysis (NLP Enhancement):**
    *   Initial `spaCy` integration for NLP on acknowledgements.
    *   Refine NER, expand grant ID regex patterns, improve funder name normalization, and document NLP approach as secondary to structured extraction and CrossRef enrichment.
*   [ ] **New Analysis Types:** Implement new analysis types (e.g., bibliographic coupling, co-citation analysis, institutional/country collaboration networks, thematic evolution, burst detection, topic modeling).
*   [ ] **Visualization:** Integrate with visualization libraries (`Matplotlib`, `Seaborn`, `Plotly`, or `NetworkX`).

## Documentation & Examples

1.  **More Examples:** Add more complex example workflows, potentially as Jupyter notebooks.
2.  **Complete API Reference:** Generate a full API reference using tools like Sphinx.
3.  **Tutorials:** Write step-by-step tutorials for common use cases.

## Publication and Community

*   [ ] Create example use cases and tutorials.
*   [ ] Write and iteratively review a paper for "Systematic Reviews".
*   [ ] Develop contribution guidelines and community support channels.
