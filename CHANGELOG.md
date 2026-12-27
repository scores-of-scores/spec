# Changelog

## Unreleased

- Add a MeloPresto example of music-system translation, tuning and timbre to the editorial practice guide. Existing profiles and format assessments are unchanged.

## 2026-12-05

This revision broadens the framework to define documentary, critical and other musical editorial projects. No release tag, DOI or external project adoption is implied.

- **Two main profiles.** Add source-documentary transcription in MusicXML 4.0 and a comprehensive critical edition in MEI 5.1. Their aims, evidence, interventions, uncertainty, defaults and recovery commitments are explicit.
- **Comparisons and literature.** Add diplomatic, genetic and performing comparisons; retain the earlier SoS and OpenScore-inspired profiles as clearly attributed draft comparisons. Add `references.bib`, a source-to-profile account and light paper revisions. Distinguish the limited-correction comparison from the broader editorial practice reported for the 2023 OpenScore quartet corpus.
- **Core policy.** Add positive obligations for source assessment, critical readings, contextual evidence, apparatus, genetic states and performance layers. Add bounded fidelity reporting, uncertainty handling and clef/transposition equivalence. Preserve earlier rules as distinct alternatives rather than silently changing their meaning.
- **Format commitments.** Profiles declare feature treatment, native or associated representation, conditions, fallback and recovery. Qualified and unverified capability no longer silently becomes unconditional support. The four-format inventory can be extended without changing a schema enum or reader sorting code.
- **Reusable project definitions.** Add adoption instructions and a project-manifest planning template. A project profile can be added without modifying the paper fixtures; primary comparisons are selected by profile role. The local SoS Notes remain explicitly local.
- **Validation and publishing.** Validate bibliography references, profile identities, declared format routes and conditions, adopted dependencies and conflicts, and confirmation-basis coverage. Export complete profiles in `build/profiles.json`; regenerate tables, references and standalone readers. Mechanical checks remain distinct from empirical musical validation.
- **Versioning and migration.** Principles and Notes use `2026-12-05`; the format evidence retains its existing `2026-11` research version. Profiles pin their governing registry. Update local reporting and clef Notes to the new bounded rules.

### Repairs retained from the earlier review

- Make the existing in-place clear-error exception explicit and require its record to document both conditions of the test.
- Distinguish brackets printed in a source from those added by a transcriber; keep the local SoS grouping evidence within the source.
- Allow additional profiles, reject unknown fixture profiles and strengths for proposed rules, and clarify what the build actually validates.

## 2026-11

Baseline release, consolidating the Principles, the format comparison and the paper into one structure.

- **Layers.** Core (`core/`), formats (`formats/`), profiles (`profiles/`) and local notes (`notes/`), one build, one ID namespace.
- **Formats.** The comparison dataset is now YAML (one file per category), with IDs `fmt.<slug>`, a `subset` field (was `profile`), computed `tested`, and fixtures in place of the test plan. New features: `fmt.fingering`, `fmt.stem-direction`, `fmt.time-signature-symbol`. Five fixtures are the paper's worked examples.
- **Core.** New domain `correct` (`correct.error-test`, `correct.in-place`, `correct.layer`, `correct.record`). New rules `declare.observations` and `read.ambiguous-marks`. Rules link to format features through `format_features`. Mark category treatment is derived from the formats data. `read.record-source-marks` states where the printed mark is kept.
- **Wording.** "Ask a reviewer", "flag" and "evident" are replaced by observations and the clear-error test. `workflow.ask-reviewer` is now `workflow.unclear-cases`, `workflow.report-transfer` is merged into `workflow.red-text`, and `editorial.comparing-sources` is now `editorial.collation`. The Notes' "not yet covered" list is "Outside this version".
- **Profiles.** `sos-2026-11` names its format, dialect and accepted extension. `openscore-2026-11` is a draft from OpenScore's published statements.
- **Build.** `requires` is now checked against strengths in every profile; accepted extensions are checked against the formats data; fixtures' expected treatments are checked against the derivation.
