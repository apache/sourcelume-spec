# Changelog
 
All notable changes to the Apache Sourcelume specification will be
documented in this file.
 
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org) as
described in `VERSIONING.md`.
 
## [Unreleased]
 
### Changed

- A `custodyChain` agent may be the `id` of any Sourcelume record, including a
  `TrainingProvenanceRecord`, no longer only of a `ProvenanceRecord`. Data that validated before
  still does; the schemas are unchanged.
- New section "One IRI, one record": an IRI denotes exactly one record, of one type, for its whole
  life; references resolve across record types, and a Registry reports the referenced record's
  current state when the referencing record is read (one hop, status only).
- Namespace moved to the stable `https://sourcelume.apache.org/ns#`. The context URL stays
  versioned (`/context/0.0.1/`).
- The JSON Schema accepts only the canonical context IRI as `@context`. Inline context objects
  and other IRIs are rejected.
- `tools/validate.py` resolves the canonical context from the bundled copy instead of fetching it.

### Added

- Optional `inLanguage` on `ProvenanceRecord`: the natural languages of the dataset's content as
  BCP 47 tags, mapped to `schema:inLanguage` as in Croissant. Optional `inLanguage` on
  `trainingData` entries names the language slice a model drew from a multilingual dataset.
- Optional `wasDerivedFrom` on `ProvenanceRecord`: the datasets a dataset was made from (filtered,
  translated, generated from, transcribed), by IRI, mapped to `prov:wasDerivedFrom`. Which data went
  in; who did the work stays in `custodyChain`.
- Optional `activity` on `custodyChain` entries: the kind of step from a closed list (`collected`,
  `extracted`, `transcribed`, `translated`, `generated`, `annotated`, `filtered`, `deduplicated`,
  `decontaminated`, `anonymized`, `converted`, `aggregated`, `tokenized`, `transferred`,
  `published`, `other`). `action` stays required free text.
- Optional `sourceType` on `ProvenanceRecord`: where the content was taken from (`web`, `document`,
  `audio`, `video`, `code`, `synthetic`, `human-authored`, `other`).
- Optional `complianceMeasures` on `ProvenanceRecord`: measures the producer states were applied
  (`robots-txt`, `tdm-opt-out`, `opt-out-registry`, `blocklist`, `pii-masked`, `pii-removed`,
  `other`), each with an optional `reference` IRI and `note`. A claim, not a compliance verdict.
- SHACL shapes for custody events (`activity`) and compliance measures.
- Illustrative example set for a multilingual pipeline (`pipeline-*.jsonld`): a web crawl, a
  filtered and decontaminated subset derived from it, a translated instruction set, and a training
  record drawing a language slice.
- Non-normative guide `notes/modelling-data-pipelines.md`.

All additions are optional; records that validated before still validate.

- Optional `id` on `creator` entries (both record types): an IRI or DID identifying the
  party itself, so an attestation can match a signer to the party asserting the record. Maps to
  `@id` in the existing context — no new terms.
- Optional `distribution` on both record types: the files a record's claim covers, each entry
  naming one file by `contentUrl` and carrying its SHA-256 checksum in `sha256` — so a signature
  can be bound to exact artifacts. Mirrors the per-`FileObject` `sha256` of Croissant's
  `distribution`; `md5` is deliberately not offered. Mapped to `schema:distribution`,
  `schema:contentUrl` and `schema:sha256` — no new Sourcelume terms.
- `TrainingProvenanceRecord`: a model producer's claim of which datasets a model was trained
  on, referencing dataset records by IRI (`trainingData[].dataset`), with optional `phase`,
  `tokens` and `share` per entry and a `disclosure` statement (`complete`, `partial`,
  `undisclosed`). It has its own JSON Schema (`sourcelume-training.schema.json`); the SHACL
  shapes and the context cover both record types. `ProvenanceRecord` is unchanged.
- Example records: the 12 DFM Mímir v1 dataset records, a `TrainingProvenanceRecord` for
  DFM Mímir v1 referencing them, and an `undisclosed` example.
- `tools/validate.py` picks the schema by the record's `type`.
- Optional `contentCreatedEnd`: end of the period in which a dataset's content was created.
  `contentCreated` stays the start of the period, so existing records remain valid. The SHACL
  shapes reject an end earlier than the start.
- Added intended usage for custodyChain in spec.
- Unit tests for the validation tooling (`tests/test_validate.py`), covering
  successful validation of minimal valid ProvenanceRecords and proper rejection
  of incomplete records that fail JSON Schema validation.
- `ProvenanceRecord` as the schema's `type` discriminator, with a documented minimal
  viable field set covering dataset identity, license, creators, origin, and custody chain.
- `creator`: array of one or more role-tagged parties (`schema:Organization` /
  `schema:Person`), with an optional `role` (`originator`, `curator`, `distributor`) to
  distinguish who produced the underlying data from who curated or redistributed it.
- `custodyChain`: ordered array of custody events (`agent`, `action`, `startTime`),
  so a multi-hop dataset's provenance can be represented without dropping earlier hops.
- License nuance fields: `licenseScope`, `licenseNote`, `licenseCategory` (enum), and
  `licenseHistory`, covering jurisdiction-scoped licenses, IRI-misleading edge cases,
  at-a-glance license categorization, and historical license changes.
- Two interim license IRI conventions, documented in `spec/0.0.1/index.md`: the CC
  Public Domain Mark for copyright-expiration/public-domain claims, and a
  Sourcelume-native `agreement-supplied` IRI for bilaterally-agreed data that cannot
  be redistributed publicly. Both are flagged as placeholders pending dev-list input,
  not settled conventions.
- `mappings/` crosswalks to Croissant, the SPDX AI Profile, and OTDI.
- SHACL shapes (`schema/0.0.1/sourcelume.shacl.ttl`) covering all fields above.
- Add maven resources plugin for API jar construction. 
- Initial content for context, schema, and specification. Initial tooling for validation.
- Initial project scaffold: repository structure, development setup, pom.mxl, pyproject.toml, 
  (`SETUP.md`), and versioning policy (`VERSIONING.md`).

 
### Changed

- JSON-LD context now grounds terms in established external vocabularies (`dct:`,
  `schema.org`, `spdx:`, `xsd:`) rather than a private namespace alone, so the spec
  interoperates with DPI/OTDI/Croissant/SPDX rather than reinventing them. Only
  genuinely Sourcelume-native terms remain under `sl:`.
- Schema `title`/`description` updated to describe the `ProvenanceRecord` shape
  specifically, replacing the earlier generic placeholder text.
- `spec/0.0.1/index.md` rewritten from a skeleton with `[fill in: ...]` markers to a
  complete field-by-field description of the current shape, including a "Non-goals
  for 0.0.1" section (no signature block, no adjudication fields, no usage/audit
  metadata) so this version's scope limits are explicit rather than implicit.

### Fixed

- `tools/validate.py` now enables JSON Schema format assertions
  (`Draft202012Validator.FORMAT_CHECKER`) and depends on `jsonschema[format]`.
  Without this, `format: uri` constraints (e.g. on `license`) are treated as
  annotation-only under JSON Schema 2020-12 and silently do not reject invalid data.

### Notes

- This update generalizes findings from stress-testing the previous skeleton
  against a real, published dataset's provenance information. Only the fixes found
  to be broadly applicable were carried forward; the usage/audit-metadata scope
  question and the two interim license conventions above remain open items for
  dev@ discussion rather than settled decisions.
