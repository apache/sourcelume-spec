<!--
Licensed to the Apache Software Foundation (ASF) under one or more
contributor license agreements.  See the NOTICE file distributed with
this work for additional information regarding copyright ownership.
The ASF licenses this file to You under the Apache License, Version 2.0
(the "License"); you may not use this file except in compliance with
the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Apache Sourcelume Provenance Records — 0.0.1

## Status

Draft. Describes the two record types defined by schema/context version `0.0.1`:

- `ProvenanceRecord`: the minimal viable shape for a checkable claim about one dataset's identity,
  one or more role-tagged creators, its license, its origin, and an ordered custody chain —
  optionally with its languages, the datasets it was derived from, where its content was taken
  from, and the compliance measures its producer states were applied.
- `TrainingProvenanceRecord`: a model producer's claim of which datasets a model was trained on,
  referencing dataset records by IRI. See [TrainingProvenanceRecord](#trainingprovenancerecord).

It intentionally leaves out cryptographic attestation, which is planned for later, once Sourcelume
Attest exists.

## Purpose

A `ProvenanceRecord` is a structured, machine-readable claim of the form: *this dataset, with
this identity, was produced/curated/distributed by these parties, is licensed under these terms,
came from this origin, and passed through this chain of custody.* Sourcelume does not verify the
claim's accuracy — it gives the claim a consistent shape so it *can* be verified by someone else.

## JSON-LD context

Records reference the context with the canonical IRI
`https://sourcelume.apache.org/context/0.0.1/sourcelume.jsonld` and no other `@context` value.
The context is published at that address by the release process and is not modified after release. Its namespace is the
stable `https://sourcelume.apache.org/ns#`, so term IRIs stay the same across versions. Inline
`@context` objects and other context IRIs are rejected.

## Fields

| Field | Required | Type | Description |
|---|---|---|---|
| `id` | yes | IRI | Identifier for this provenance record itself (not necessarily the dataset). |
| `type` | yes | `"ProvenanceRecord"` | Fixed type discriminator. |
| `identifier` | yes | string (IRI or DOI) | Identifier for the dataset being described. |
| `name` | yes | string | Human-readable dataset name. |
| `version` | no | string | Dataset version, if versioned. |
| `license` | yes | IRI | License under which the dataset is claimed to be distributed (e.g. an SPDX license URL). See [License IRI conventions](#license-iri-conventions) below for public-domain and agreement-supplied cases. |
| `licenseScope` | no | string | Jurisdiction or scope in which the claimed `license` applies, for cases where a license (especially a public-domain claim) is jurisdiction-scoped rather than global. For example: `US` for US judicial-work-product public domain, or a longer clause for a copyright-expiration public-domain claim whose term depends on jurisdiction. Omit for licenses that apply globally (e.g. CC0, MIT). |
| `licenseNote` | no | string | Free-text qualifier for the claimed `license` IRI, for cases where the IRI alone is materially misleading. The classic case is a `license` IRI that reflects a processing artifact rather than an intended selection (e.g. a code subset that filters to a copyleft license by a bug, so the license IRI reads copyleft even though the intent was permissively-licensed code). Omit when the IRI faithfully represents the licensing situation. |
| `licenseCategory` | no | enum | Category of the claimed `license`, so its licensing *model* is checkable at a glance rather than only by reading the IRI. Values: `open-source` (standard permissive OSS, e.g. Apache 2.0, MIT), `open-data` (standard permissive data license, e.g. ODC-By, CC0), `public-domain` (CC Public Domain Mark or equivalent), `agreement-supplied` (data shared under a bilateral agreement whose terms do not permit public sharing), `use-restricted` (open IP grants but with use-based restrictions), `risk-based` (tiered access by risk band), `other`. Omit when the IRI is a well-known standard license whose category is obvious. |
| `licenseHistory` | no | array (min 1) | Prior licenses the dataset was distributed under, earliest first, when the dataset's own dataset-level license changed over time. The current license remains in the `license` field; this array records the superseded ones. Each entry: `iri` (prior license IRI) and `effectiveDate` (xsd:dateTime). Omit for datasets whose license has been stable since release. |
| `creator` | yes | array (min 1) | One or more parties involved in producing this dataset — each a `schema:Organization` or `schema:Person` with a `name`, an optional `role` (`originator`, `curator`, or `distributor`) to distinguish who made the underlying data from who aggregated or redistributed it, and an optional `id` identifying the party itself (see [Identifying a creator](#identifying-a-creator) below). Omit `role` for a single, undifferentiated creator. |
| `created` | yes | xsd:dateTime | When this provenance record was authored (record metadata, not content provenance). Distinct from `added` and `contentCreated` below. |
| `added` | yes | xsd:dateTime | When the dataset was added to the collection being described (e.g. when a source was incorporated into an aggregator corpus). Mirrors the `added` field commonly found in dataset datasheets. |
| `contentCreated` | yes | xsd:dateTime | When the dataset's underlying documents/content were originally created (e.g. the historical date of the texts). Mirrors the `created` field commonly found in dataset datasheets. For content created over a period this is the start of the period; see `contentCreatedEnd`. |
| `contentCreatedEnd` | no | xsd:dateTime | End of the period in which the underlying content was created. Omit for content created at a single point in time. Must not be earlier than `contentCreated`. |
| `origin` | yes | string | Free-text description of where the dataset's underlying data came from. |
| `custodyChain` | yes | array (min 1) | Ordered chain of custody events, earliest first. Each entry: `agent` (IRI), `action` (string, e.g. `"collected"`, `"ingested"`, `"transformed"`), `startTime` (xsd:dateTime), and optionally `activity`, the kind of step from a closed list. A single-hop dataset has exactly one entry. See [Kinds of processing steps](#kinds-of-processing-steps). |
| `distribution` | no | array (min 1) | The files this record's claim covers — each entry names one file by `contentUrl` (IRI) and carries its SHA-256 checksum as `sha256` (64 hex characters). See [Naming the files a claim covers](#naming-the-files-a-claim-covers) below. |
| `inLanguage` | no | array (min 1) of BCP 47 tags | The natural languages of the dataset's content. See [Languages](#languages). |
| `wasDerivedFrom` | no | array (min 1) of IRIs | The datasets this dataset was derived from. See [Derived datasets](#derived-datasets). |
| `sourceType` | no | array (min 1) of enum | Where the content was taken from: `web`, `document`, `audio`, `video`, `code`, `synthetic`, `human-authored`, `other`. See [Source types](#source-types). |
| `complianceMeasures` | no | array (min 1) | Measures the producer states were applied, each with a `measure` (enum), an optional `reference` (IRI) and an optional `note`. See [Compliance measures are claims](#compliance-measures-are-claims). |

### `custodyChain` entries as a graph, not a nested tree

Each `custodyChain` entry's `agent` is an IRI. That IRI may point to either:

- an opaque external identifier with no corresponding Sourcelume record (e.g. a
  organization's homepage, a DOI, a repository URL), or
- the `id` of another Sourcelume record: a `ProvenanceRecord`, or a
  `TrainingProvenanceRecord` when the agent is a model that processed the data
  (for example, one that rewrote it).

When `agent` refers to another Sourcelume record, that upstream record's own
provenance is **not** nested or embedded inside the current record. A consumer
who wants to trace further back resolves `agent` as a reference — for example,
via the Registry's query API — to a separately-signed record of its own.

This is a deliberate choice, not an omission: `custodyChain` is not recursive,
and implementations should not expect (or produce) a custody event containing
an embedded sub-chain. Provenance beyond one hop is represented as a **graph of
linked, independently-signed records**, not as nesting within one record. This
matters for three reasons:

1. **Signing.** A record is signed as one unit. Embedding an upstream record's
   data inside a custody event would leave it unclear whose signature covers
   that embedded content — the embedding party's, or the original asserting
   party's. A reference by `id` avoids this ambiguity: each record is signed
   once, by whoever actually asserts it.
2. **Immutability.** Records are treated as append-only once signed. If an
   upstream record is later corrected, a reference by `id` means downstream
   consumers see the correction automatically; an embedded copy would not.
3. **Consistency with how the reference Registry stores records.** Provenance
   as a graph of linked entities, rather than nested documents, is the native
   shape for graph-backed storage — the schema and the storage model agree on
   what the data looks like.

Producers who want a self-contained document for a specific purpose (for
example, an offline audit bundle) may still choose to inline the referenced
node's full data using standard JSON-LD node inlining, rather than a bare
`@id` reference. This is a serialization choice available to any JSON-LD
consumer already, and does not require any change to this schema.

### Identifying a creator

A `creator` entry may carry an optional `id`: an IRI that names the party itself — for example the
party's homepage, an organizational identifier, or a DID such as `did:web:example.com`. Because the
context maps `id` to `@id`, a creator entry with `id` becomes an identified node in JSON-LD terms.

The `id` identifies *who* the creator is — not a Sourcelume record — and does not imply a record
exists for that party. Its purpose is attestation: a signature can then be matched to the party
asserting the record, rather than to a display `name`. Omit `id` when the party has no usable
identifier; a record may also be signed by a party not listed as a creator, in which case the
signature carries the signer's identity instead.

### One IRI, one record

An IRI denotes exactly one record, of one type, for the whole life of that record. The `id` names
the record, not the thing the record describes: an `agent` that is the `id` of a
`TrainingProvenanceRecord` refers to that record, not to the model itself.

References between records (`custodyChain[].agent`, `wasDerivedFrom[]`, `trainingData[].dataset`) are by IRI alone
and resolve across record types. A Registry reports the current state of the record a reference
names when the referencing record is read: one hop, status only, nothing stored in either record.

### Naming the files a claim covers

Both record types may carry an optional `distribution` list: the files the record's claim describes.
Each entry names one file by `contentUrl` and carries its SHA-256 checksum in `sha256`. This exists
for attestation: a signature over a record shows *who* made the claim, and `distribution` fixes
*which files* the claim is about — a signature that covers only a name and version binds nothing
concrete.

The field mirrors the per-`FileObject` `sha256` of Croissant's `distribution` (see
[`mappings/croissant-crosswalk.md`](../../mappings/croissant-crosswalk.md)), so records stay aligned
with the existing crosswalk. Only `sha256` is defined; weaker algorithms such as `md5` are
deliberately not offered. For a `ProvenanceRecord` the entries describe dataset files; for a
`TrainingProvenanceRecord`, the model's artifacts (weights, checkpoints). Omit `distribution` when
the record's subject has no downloadable files, or when listing them is not useful.

### Languages

`inLanguage` lists the natural languages of a dataset's content as BCP 47 language tags (`da`,
`de-AT`, `zh-Hant`). It maps to `schema:inLanguage`, the property Croissant uses for the same
purpose. Use `zxx` for content with no linguistic content (for example a source-code-only dataset)
and `mul` when the languages are too many to list. Validation checks the shape of a tag, not that
it is registered.

A `TrainingProvenanceRecord` may name a language slice per `trainingData` entry, for a model
trained on only some languages of a multilingual dataset; see
[TrainingProvenanceRecord](#trainingprovenancerecord).

### Derived datasets

`wasDerivedFrom` lists the datasets this dataset was made from: a filtered subset, a translation,
synthetic data generated from a corpus, a transcription. Each entry is an IRI, normally the `id` of
another `ProvenanceRecord`; any other dataset IRI is allowed when no record exists. It maps to
`prov:wasDerivedFrom`, which PROV-O defines as the transformation of one entity into another and
which Croissant uses for dataset-level provenance.

`wasDerivedFrom` and `custodyChain` answer different questions:

- `wasDerivedFrom` says **which data went in**: the input datasets.
- `custodyChain` says **who did what, when**: the agents and steps. A model that translated or
  generated the data is an `agent`, and may be the `id` of a `TrainingProvenanceRecord`.

A synthetic instruction set generated from a corpus therefore names the corpus in `wasDerivedFrom`
and the generating model as the `agent` of a `generated` step. The rules for references apply
unchanged: one hop, by IRI alone, nothing embedded, and the input dataset's record never points
forward to the datasets derived from it. A record does not list its own `id`.

### Kinds of processing steps

`action` stays required free text: it says in the producer's words what happened. `activity` adds
the kind of step from a closed list, so a consumer can find every translation, filter or
decontamination step without parsing `action`. Omit `activity` when no single kind fits.

| `activity` | The step |
|---|---|
| `collected` | Gathered the data from its source: a crawl, a download, a donation. |
| `extracted` | Extracted text from documents such as PDFs, office files or HTML. |
| `transcribed` | Produced text from audio or video. |
| `translated` | Translated from another language, by people or a model. |
| `generated` | Produced data with a model (synthetic data). |
| `annotated` | Added labels, scores or judgements without removing data, e.g. a quality classifier. |
| `filtered` | Removed items by a selection rule: quality, language, license, opt-out. |
| `deduplicated` | Removed duplicates. |
| `decontaminated` | Removed evaluation data, so a model trained on the result is not tested on what it has seen. |
| `anonymized` | Masked, pseudonymised or removed personal data. |
| `converted` | Changed the format, not the content. |
| `aggregated` | Combined several sources into one dataset. |
| `tokenized` | Converted the data into model tokens. |
| `transferred` | Handed the data to another party, e.g. under an agreement. |
| `published` | Made the data available. |
| `other` | None of these; `action` says what. |

The list names kinds of steps, not their quality: `filtered` says that a filter ran, not that it
was a good one. Which tool, version or parameters a step used is not modelled in this version;
`action` may say it in words.

### Source types

`sourceType` says at a glance where a dataset's content was taken from: `web` (crawled or scraped),
`document` (PDFs, office files, books), `audio`, `video`, `code` (source-code repositories),
`synthetic` (generated by a model), `human-authored` (written for the dataset, such as instructions
or annotations), or `other`. List every type that applies. It complements the free-text `origin`,
which stays required and carries the detail.

### Compliance measures are claims

`complianceMeasures` lists measures the producer states were applied to the dataset. Each entry
has a `measure`, an optional `reference` (the registry, list, policy or tool relied on) and an
optional `note`:

| `measure` | The producer states that |
|---|---|
| `robots-txt` | robots.txt directives in force at collection time were respected. |
| `tdm-opt-out` | machine-readable reservations of rights for text and data mining were honoured. |
| `opt-out-registry` | content listed in an opt-out registry was excluded; `reference` names the registry. |
| `blocklist` | content on a blocklist was excluded; `reference` names the list. |
| `pii-masked` | personal data was masked or pseudonymised. |
| `pii-removed` | items containing personal data were removed. |
| `other` | another measure was applied; `note` says which. |

An entry is a claim that a measure was applied, in the same way `license` is a claim about terms.
It is not a statement that the dataset complies with any law, and Sourcelume does not check it.
Where a measure was a processing step, the matching `custodyChain` entry (for example an
`anonymized` or `filtered` step) says who applied it and when.

### New terms

`inLanguage` and `wasDerivedFrom` reuse `schema:inLanguage` and `prov:wasDerivedFrom`, and
`reference` reuses `dct:references`. `activity`, `sourceType`, `complianceMeasures` and `measure`
are Sourcelume terms, because no established vocabulary offers a closed list of these kinds:
PROV-O models an activity as a node rather than a kind, and SPDX 3 `datasetType` describes the
structure of the data (text, audio, tabular), not where it was taken from.

## TrainingProvenanceRecord

A `ProvenanceRecord` says where a dataset came from. It says nothing about which models were
trained on it, and it should not: that is a claim by the model's producer, not by the dataset's.
A `TrainingProvenanceRecord` is that second claim: *this model was trained on these datasets*. It
is the training-data inventory of a model, a bill of materials, and it is asserted by whoever
produced the model.

The record describes the model, using the same terms `ProvenanceRecord` uses for a dataset
(`identifier`, `name`, `version`, `creator`). The datasets are not described again. Each entry of
`trainingData` refers to a dataset by IRI, normally the `id` of a `ProvenanceRecord`, so that the
dataset's own provenance and license claims are found by following the reference, in the same
way as an `agent` in a `custodyChain` (see above). A dataset record never points back to the
models trained on it.

| Field | Required | Type | Description |
|---|---|---|---|
| `id` | yes | IRI | Identifier for this record itself. |
| `type` | yes | `"TrainingProvenanceRecord"` | Fixed type discriminator. |
| `identifier` | yes | string (IRI or DOI) | Identifier for the model being described. |
| `name` | yes | string | Human-readable model name. |
| `version` | no | string | Model version or checkpoint, if versioned. |
| `creator` | yes | array (min 1) | The party or parties that produced the model and make this claim. Same shape as in `ProvenanceRecord`. |
| `created` | yes | xsd:dateTime | When this record was authored (record metadata, not a training date). |
| `disclosure` | yes | enum | How much of the training data the producer discloses: `complete` (every training dataset is listed), `partial` (only some are listed), or `undisclosed` (the producer does not disclose it). This is the producer's own statement. |
| `trainingData` | yes, unless `disclosure` is `undisclosed` | array (min 1) | The datasets the model was trained on, in no particular order. Entries are described below. |
| `note` | no | string | Free-text qualifier, e.g. where the full list is published or whether `tokens` are per epoch or in total. |
| `distribution` | no | array (min 1) | The files this record's claim covers — for a model, its artifacts such as weights or checkpoints. Same shape as in `ProvenanceRecord`; see [Naming the files a claim covers](#naming-the-files-a-claim-covers). |

Each `trainingData` entry:

| Field | Required | Type | Description |
|---|---|---|---|
| `dataset` | yes | IRI | The dataset. Normally the `id` of a `ProvenanceRecord`; any other dataset IRI is allowed when no record exists. |
| `phase` | no | enum | Training phase in which the dataset was used: `pretraining`, `fine-tuning` (instruction, SFT and retrieval-grounding stages), `alignment`, or `evaluation` (held-out sets the model was tested on). Omit when the producer does not distinguish phases. |
| `tokens` | no | integer ≥ 0 | Number of tokens drawn from the dataset. |
| `share` | no | number, 0 to 1 | Fraction of the phase's training tokens that came from this dataset. Shares are not required to add up to 1, because a record may list only some of the datasets. |
| `inLanguage` | no | array (min 1) of BCP 47 tags | The language slice drawn from the dataset, when only some of a multilingual dataset's languages were used. `tokens` and `share` then refer to that slice. Omit when the whole dataset was used. |

### Resolving the references

The schema checks that `dataset` is an IRI, not that a record exists behind it. Whether a
referenced record exists, and what state the registry holds it in, is looked up when the
`TrainingProvenanceRecord` is read; it is not stored in the record or on the dataset record. A
model record therefore never carries an "approved" or "verified" flag, in line with the
non-goals below.

### Example

[`examples/dfm-mimir-v1-training.jsonld`](../../examples/dfm-mimir-v1-training.jsonld) describes
DFM Mímir v1 from Table 10 of its technical report. It references the 12 dataset records
among the `dfm-mimir-*.jsonld` examples and is marked `partial`, because the report lists 161 datasets and
only these 12 have a record. [`examples/acme-undisclosed-model.jsonld`](../../examples/acme-undisclosed-model.jsonld)
shows the `undisclosed` case, which needs no `trainingData`.

The illustrative `pipeline-*.jsonld` examples show a multilingual pipeline end to end: a web crawl
with languages, source type and compliance measures
([`pipeline-nordic-web-crawl.jsonld`](../../examples/pipeline-nordic-web-crawl.jsonld)), a filtered
and decontaminated subset derived from it, a machine-translated instruction set, and
[`pipeline-example-model-training.jsonld`](../../examples/pipeline-example-model-training.jsonld),
which draws only a language slice from the crawl.

## License IRI conventions

Two interim conventions for cases SPDX has no direct term. Both are best-effort placeholders
pending a more precise term if/when the dev list takes it up.

(a) **Public domain by copyright expiration.** Use the CC Public Domain Mark IRI,
`https://creativecommons.org/publicdomain/mark/1.0/`. Pair with `licenseScope` when the PD
status is jurisdiction-scoped (e.g. judicial-work-product public domain in a specific country,
or works whose copyright-expiration term depends on jurisdiction) rather than a worldwide claim.

(b) **Agreement-supplied data.** For data shared under a bilateral agreement whose terms do
not permit public sharing (e.g. a data donation gated by a usage agreement), use
`https://sourcelume.apache.org/ns#agreement-supplied`.

## Non-goals for 0.0.1

- **No signature block.** Cryptographic signing is Sourcelume Attest's responsibility; this
  version defines the record's shape, not how it gets signed.
- **No adjudication fields.** There is no field for "verified: true/false" — Sourcelume publishes
  claims, and verification is a downstream concern for registries/auditors, not the record itself.
  `complianceMeasures` and `activity` follow the same rule: they record what the producer states
  was done, not whether it was done well or whether the result is lawful.
- **No audit metadata.** `ProvenanceRecord` stays dataset-centric, and `TrainingProvenanceRecord`
  only says which datasets a model was trained on. Results of auditing a model against its data
  (e.g. a memorisation audit) are a further, later record type.
- **No weight-level lineage.** `TrainingProvenanceRecord` does not describe what happened to a
  model's weights after training (merging, quantisation, editing). It names the training data,
  not the history of the artifact.

## See also

- [`context/0.0.1/sourcelume.jsonld`](../../context/0.0.1/sourcelume.jsonld) — the JSON-LD context.
- [`schema/0.0.1/sourcelume.schema.json`](../../schema/0.0.1/sourcelume.schema.json) — structural validation of a `ProvenanceRecord`.
- [`schema/0.0.1/sourcelume-training.schema.json`](../../schema/0.0.1/sourcelume-training.schema.json) — structural validation of a `TrainingProvenanceRecord`.
- [`schema/0.0.1/sourcelume.shacl.ttl`](../../schema/0.0.1/sourcelume.shacl.ttl) — RDF-level validation of both record types.
- `mappings/` — crosswalks to Croissant, the SPDX AI Profile, and OTDI (draft).
