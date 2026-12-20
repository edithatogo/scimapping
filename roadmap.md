# scimapper Library Roadmap

This document outlines the strategic roadmap for the development of the `scimapper` Python library and its conceptual sub-modules: `scisourcer`, `sciwrangler`, and `sciprocessor`.

## Project Vision

To create a modular, comprehensive, user-friendly, and extensible Python ecosystem for conducting bibliometric analysis and science mapping. This modularity will allow researchers to use the entire `scimapper` library for end-to-end workflows or to incorporate individual components (`scisourcer`, `sciwrangler`, `sciprocessor`) into other projects.

## Key Development Phases

### Phase 1: Refactoring and Project Restructure (In Progress)

*   **Goal:** Refactor the existing `sciencemapping` library into the new `scimapper` project structure with three distinct sub-modules.
*   **Key Deliverables:**
    *   [X] Rename the project to `scimapper`.
    *   [X] Create the `scisourcer` sub-package for data sourcing.
    *   [X] Create the `sciwrangler` sub-package for data parsing and pre-processing.
    *   [X] Create the `sciprocessor` sub-package for bibliometric analysis.
    *   [X] Update the `core.py` module and all tests to reflect the new structure.
    *   [ ] Update all documentation to reflect the new structure and vision.
    *   [ ] Investigate EndNote parsing.
*   **Status:** In Progress.

### Phase 2: Documentation, Protocol, and Research (Next)

*   **Goal:** Establish a robust documentation and development protocol, and conduct exhaustive research for each module.
*   **Key Deliverables:**
    *   [ ] Create and maintain a `CHANGELOG.md` and a session log.
    *   [ ] Develop a detailed protocol for the creation, review, and improvement of each module, following an academic review cycle.
    *   [ ] Conduct exhaustive research to identify additional data sources for `scisourcer`.
    *   [ ] Research best practices for data pre-processing, deduplication, and parsing for `sciwrangler`.
    *   [ ] Research advanced bibliometric and scientometric analysis techniques for `sciprocessor`.
    *   [P] **Full `pybibx` Integration:** (Currently conceptual)
        *   [P] Refine `PybibxAnalyzer` with concrete (mocked) `pybibx` API calls and data transformations. - *Done conceptually*
        *   [_] Actual `pybibx` library testing, installation, and direct integration (environment permitting).
    *   [P] **Robust Funding Data:**
        *   [P] Enhance `FundingAnalyzer` with NLP (`spaCy`) for extracting from acknowledgements. - *Initial NLP version done*
        *   [P] **CrossRef Integration for Funding Data Enrichment.**
            *   [X] Initial enrichment service implemented.
            *   [X] Refined to merge data into common `funding_entries` field.
        *   [P] Enhance data source parsers for better structured funding data extraction. - *Initial pass completed; further refinement & testing needed.*
    *   [X] **Gender Analysis Module:**
        *   [X] Conceptual `GenderAnalyzer` with placeholder logic.
        *   [X] Integrated `gender-guesser`.
    *   [X] Refine common data format:
        *   [X] Defined and implemented `funding_entries` in parsers (initial pass and refinements).
        *   [X] Defined and implemented `cited_references` in parsers (initial pass and refinements, including DOI/WoS ID prioritization in WoS).
    *   [P] Expand unit test coverage and address existing test execution blockers if environment allows. - *Ongoing, some tests still blocked.*
*   **Status:** In Progress. Key data structures (`funding_entries`, `cited_references`) defined and parsers iteratively refined. Conceptual `pybibx` and initial Gender/Funding analyzers are in place. CrossRef enrichment added.

### Phase 3: Advanced Analysis, Visualization, and Usability

*   **Goal:** Implement advanced features, visualization, and improve usability.
*   **Key Deliverables (Examples):**
    *   [ ] Implement advanced analysis types (e.g., bibliographic coupling, co-citation analysis, topic modeling).
    *   [ ] Integrate with visualization libraries (e.g., `Matplotlib`, `Plotly`, `NetworkX`).
    *   [ ] Add data export functions (e.g., CSV, Excel, JSON, GEXF).
    *   [ ] Develop comprehensive API documentation and tutorials.
*   **Status:** Planned.

### Phase 4: Publication and Community Engagement

*   **Goal:** Prepare for publication and foster a community around the `scimapper` ecosystem.
*   **Key Deliverables:**
    *   [ ] Create example use cases and tutorials.
    *   [ ] Write a paper for submission to the journal "Systematic Reviews".
    *   [ ] Go through an iterative internal review process for the paper.
    *   [ ] Establish clear contribution guidelines and community support channels.
*   **Status:** Planned.

---
**Legend:**
*   [X] Complete
*   [ ] To Do / Planned
---

This roadmap is a living document and will be updated as the project progresses and priorities evolve.
