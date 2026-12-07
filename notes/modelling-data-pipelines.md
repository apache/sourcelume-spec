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

# Modelling a data pipeline with Sourcelume records

**Non-normative.** This guide shows how to describe a multilingual training-data pipeline with the
fields of spec version `0.0.1`. The normative rules are in
[`spec/0.0.1/index.md`](../spec/0.0.1/index.md); where this guide and the spec differ, the spec wins.

## What a reader should be able to answer

A model producer who publishes records for its training data lets anyone answer, for each part of
the training mix:

1. **Which dataset** did it come from, and which datasets was that made from?
2. **Which languages** does it contain, and which language slice was used?
3. **Which processing steps** ran on it: crawl, extraction, translation, filtering,
   deduplication, decontamination?
4. **Under which license**, and which **measures** (robots.txt, opt-out registries, masking of
   personal data) does the producer state were applied?

Sourcelume records these as claims. It does not judge whether a filter was good, whether a measure
was enough, or whether a dataset is lawful to use.

## One record per dataset someone can point at

Write a separate `ProvenanceRecord` for every dataset that is published, trained on, or referenced
by another record. Write a `custodyChain` step, not a record, for an intermediate state nobody
points at.

| Situation | Model it as |
|---|---|
| A filtered subset is published or trained on | Its own record, with `wasDerivedFrom` naming the full dataset. |
| A filter ran inside one pipeline and the intermediate state was never kept | A `filtered` step in the `custodyChain` of the resulting dataset. |
| A model generated or translated the data | The model is the `agent` of a `generated` or `translated` step; the source data is in `wasDerivedFrom`. |
| A model was trained on several datasets | One `TrainingProvenanceRecord` listing each dataset in `trainingData`. |

## Walkthrough

The four illustrative `pipeline-*.jsonld` examples describe one small pipeline. All names and IRIs
are made up.

```text
pipeline-nordic-web-crawl            (da, sv, nb, nn, is; web)
        │ wasDerivedFrom
        ▼
pipeline-nordic-web-crawl-da-filtered (da; annotated → filtered → decontaminated)

english-instructions (no record) ──wasDerivedFrom──▶ pipeline-instructions-da-translated
                                                     (da; synthetic; translated → filtered)

pipeline-example-model-training ──trainingData──▶ crawl [sv, nb slice], da-filtered, instructions
```

### 1. The crawl: languages, source type, measures

[`pipeline-nordic-web-crawl.jsonld`](../examples/pipeline-nordic-web-crawl.jsonld) is a
web crawl in five languages. The fields this guide is about:

```json
"inLanguage": ["da", "sv", "nb", "nn", "is"],
"sourceType": ["web"],
"complianceMeasures": [
  { "measure": "robots-txt" },
  { "measure": "tdm-opt-out", "note": "Pages carrying a machine-readable text-and-data-mining reservation were not collected." },
  { "measure": "opt-out-registry", "reference": "https://example.org/opt-out-registry", "note": "Registry state of 2026-06-30." },
  { "measure": "pii-masked", "note": "E-mail addresses and phone numbers replaced by placeholders." }
],
"custodyChain": [
  { "agent": "https://example.org/", "action": "crawled-nordic-web-pages", "activity": "collected", "startTime": "2013-01-01T00:00:00Z" },
  { "agent": "https://example.org/", "action": "removed-exact-and-near-duplicate-pages", "activity": "deduplicated", "startTime": "2026-07-01T00:00:00Z" },
  { "agent": "https://example.org/", "action": "masked-e-mail-addresses-and-phone-numbers", "activity": "anonymized", "startTime": "2026-07-05T00:00:00Z" },
  { "agent": "https://example.org/", "action": "published-nordic-web-crawl-2026-06", "activity": "published", "startTime": "2026-07-10T00:00:00Z" }
]
```

`action` keeps the producer's own words; `activity` makes the step findable. The `pii-masked`
measure and the `anonymized` step describe the same work from two sides: the measure is the
dataset-level claim, the step says who did it and when.

Use `reference` for anything a reader would want to check against: the opt-out registry, a
blocklist, a published policy. Give the state date in `note` when the referenced list changes
over time.

### 2. A derived subset: `wasDerivedFrom` plus processing steps

[`pipeline-nordic-web-crawl-da-filtered.jsonld`](../examples/pipeline-nordic-web-crawl-da-filtered.jsonld)
is the Danish part of the crawl after quality filtering and decontamination:

```json
"inLanguage": ["da"],
"wasDerivedFrom": ["https://sourcelume.apache.org/records/examples/pipeline-nordic-web-crawl"],
"custodyChain": [
  { "action": "scored-documents-with-quality-classifier-v2", "activity": "annotated", ... },
  { "action": "kept-danish-documents-above-quality-threshold-0.6", "activity": "filtered", ... },
  { "action": "removed-documents-overlapping-public-evaluation-benchmarks", "activity": "decontaminated", ... },
  { "action": "published-danish-filtered-subset", "activity": "published", ... }
]
```

Scoring with a classifier is `annotated` (data is labelled, nothing removed); applying a threshold
is `filtered`. Keeping them apart lets a reader see that a classifier was used and that it decided
what was kept. The classifier's name, version and threshold go into `action`; this version of the
spec has no structured field for them.

**Nothing propagates by itself.** The subset carries no `complianceMeasures`: the measures were
applied to the crawl and are stated there. A reader follows `wasDerivedFrom` one hop to find them.
Restate a measure on the derived record only if the producer of the derived record makes that
claim itself.

### 3. Translated or synthetic data

[`pipeline-instructions-da-translated.jsonld`](../examples/pipeline-instructions-da-translated.jsonld)
was machine-translated from an English instruction set that has no Sourcelume record:

```json
"inLanguage": ["da"],
"sourceType": ["synthetic"],
"wasDerivedFrom": ["https://example.org/datasets/english-instructions"],
"custodyChain": [
  { "agent": "https://example.org/models/translation-model-1", "action": "machine-translated-english-instructions-to-danish", "activity": "translated", ... },
  { "agent": "https://example.org/", "action": "rejected-translations-that-changed-the-meaning", "activity": "filtered", ... },
  ...
]
```

The source dataset is in `wasDerivedFrom` (an opaque IRI is allowed when no record exists). The
translation model is the `agent`. When the model has a `TrainingProvenanceRecord`, use its `id` as
the `agent`; a reader can then follow it to the model's own training data.

Use `generated` instead of `translated` for data a model wrote from prompts or seed data, and
`sourceType: ["synthetic"]` in both cases.

### 4. The training record: language slices and the data mix

[`pipeline-example-model-training.jsonld`](../examples/pipeline-example-model-training.jsonld)
lists what the model was trained on:

```json
"trainingData": [
  { "dataset": ".../pipeline-nordic-web-crawl", "phase": "pretraining", "inLanguage": ["sv", "nb"], "tokens": 60000000000, "share": 0.6 },
  { "dataset": ".../pipeline-nordic-web-crawl-da-filtered", "phase": "pretraining", "tokens": 40000000000, "share": 0.4 },
  { "dataset": ".../pipeline-instructions-da-translated", "phase": "fine-tuning", "tokens": 200000000, "share": 1 }
]
```

`inLanguage` on an entry names the slice drawn from a multilingual dataset; `tokens` and `share`
then refer to that slice. To state a per-language mix from one dataset, list the dataset once per
slice, each entry with its own `inLanguage`, `tokens` and `share`.

## Patterns at a glance

| Pipeline step | Fields |
|---|---|
| Web crawl | `sourceType: ["web"]`, step `collected`, measures `robots-txt`, `tdm-opt-out`, `opt-out-registry` |
| Text from PDFs, office files, books | `sourceType: ["document"]`, step `extracted` |
| Speech or video transcripts | `sourceType: ["audio"]` / `["video"]`, step `transcribed` |
| Quality scoring | step `annotated`; the threshold is a `filtered` step |
| Language, license or opt-out filtering | step `filtered`; for opt-out also the measure |
| Deduplication | step `deduplicated` |
| Masking personal data | step `anonymized`, measure `pii-masked` or `pii-removed` |
| Removing benchmark data | step `decontaminated`; benchmarks the model was tested on go into `trainingData` with `phase: "evaluation"` |
| Machine translation | `wasDerivedFrom` the source, step `translated` with the model as `agent`, `sourceType: ["synthetic"]` |
| Synthetic generation | `wasDerivedFrom` the seed data, step `generated` with the model as `agent`, `sourceType: ["synthetic"]` |
| Combining sources | `wasDerivedFrom` every source, step `aggregated` |
| Tokenized release | step `tokenized`, only if the tokenized form is itself published as a dataset |
| Per-language data mix | one `trainingData` entry per dataset and slice, with `inLanguage`, `tokens`, `share` |

## What this does not cover

- **Quality.** `filtered` says that a filter ran, not that it was good.
- **Verification.** Every field is the producer's claim. Checking it is up to readers, auditors
  and, later, signatures from Sourcelume Attest.
- **Step identity.** Tool, version and parameters of a step are free text in `action`.
- **Model-to-model history.** What happened to a model's weights after training is out of scope
  for `0.0.1`.

## How a registry can use these fields

Non-normative, and not a description of what the reference Registry implements today:

- `inLanguage`, `sourceType`, `custodyChain[].activity` and `complianceMeasures[].measure` are
  closed or well-formed values and suit search facets.
- `wasDerivedFrom` resolves one hop like the other references: the registry reports the current
  state of the named record when the referencing record is read.
- The reverse question, "which datasets were derived from X?", is not answerable from the record
  of X, because records never point forward. A registry needs an index over `wasDerivedFrom` for it.

## Checklist for producers

- [ ] Every dataset someone can point at has its own record.
- [ ] Each derived record names its inputs in `wasDerivedFrom`.
- [ ] Each `custodyChain` step has an `activity` where one fits; `action` keeps the detail.
- [ ] `inLanguage` lists BCP 47 tags; training entries name the slice when only part was used.
- [ ] Measures name what they relied on in `reference`, with a state date in `note` when it changes.
- [ ] Nothing in the record claims more than the producer itself did or can state.
