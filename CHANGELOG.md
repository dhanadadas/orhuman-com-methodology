
# Changelog

All notable changes to the Orhuman algorithm methodology and architecture are documented in this file.

## [1.0.0] - 2026-03-14
### Added
- **Open Source:** The methodology has been officially published as an open-source project on GitHub.
- **Authorship Spectrum (Axis):** Complete deprecation of the binary "Human vs. AI" classification. Introduced a 4-state matrix: *Human-Authored, Editorial, AI-Generated, and Hybrid*.

## [0.9.0] - 2026-03-10
### Changed
- **The Encyclopedia Paradox (Fact-Checking):** Resolved the fundamental issue of false positives in formal genres (legal texts, technical documentation). Introduced a search database verification phase. Now, highly factual, "dry" text free of fluff that is verified against public sources receives the status of "Editorial Document" rather than being flagged as "AI-Generated."

## [0.8.0] - 2026-02-28
### Added
- **Group [R] Red Flags:** Isolated critical generation markers that override other indicators (e.g., R1. LLM Vernacular / Verbal Tics and R3. Task Verbalization / Prompt Bleed).
- **Group [F] Falsification (Evasion Tactics):** The algorithm can now detect attempts to bypass the detector via prompt engineering. Added markers F3 (Artificial Typos) and F2 (Stylistic Centaur / Frankenstein Phrasing).

## [0.7.0] - 2026-02-19
### Added
- **Group [I] Injection (Splicing):** Introduced analysis of hybrid texts. The algorithm can now detect "seams" where a human has inserted a paragraph of personal experience into an AI-generated framework (markers I2. Emotional Disconnect and I3. Syntactic Shift).

## [0.6.0] - 2026-02-08
### Changed
- **Typography Penalization:** Reduced the weight of Group [P] (Typography). Perfect "smart quotes" and em dashes are no longer strict evidence of AI generation, as they frequently result from a human using typography tools or writing assistants (e.g., Grammarly, Hemingway).
### Added
- **Group [T] Translation (Stop-Filter):** Added markers for detecting machine translation and literal translation artifacts (translationese). The algorithm no longer flags translated foreign press releases as "hallucinated AI generation."

## [0.5.0] - 2026-01-26
### Added
- **Focus Shift (Group H):** Realized the fundamental need to look not just for AI, but for *the human*. Introduced H (Human) markers: H6. Non-functional details (ontological noise) and H4. Omission of obvious context. This drastically reduced False Positives in human-authored long-form content.

## [0.1.0] - 2026-01-14
### Initialized
- **Initial Detection Matrix Structure:** Established the base clusters: [S] Structure, [L] Language, [M] Mentality (Cognition), and [E] Emotions.
- Formulated the core detection principle: *"A machine generates frictionless text with a perfect rhythm and a flat emotional temperature."*
