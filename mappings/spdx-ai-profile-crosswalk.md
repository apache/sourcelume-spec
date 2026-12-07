# Crosswalk: Sourcelume ↔ SPDX AI Profile

> **Status: draft.** Needs review against the current SPDX 3.0 AI profile release before being
> treated as authoritative.

The SPDX AI Profile extends SPDX 3.0 with AI-specific classes (`ai:AIPackage`,
`ai:DatasetPackage`) and already has strong primitives for license expression, which Sourcelume
should reuse rather than duplicate.

| Sourcelume field | SPDX AI Profile term | Notes |
|---|---|---|
| `identifier` | `spdx:SpdxId` / external identifier on `DatasetPackage` | SPDX favors its own ID scheme; mapping needs a stable rule (e.g. always carry the original DOI as an `ExternalIdentifier`). |
| `license` | `spdx:licenseConcluded` / `spdx:licenseDeclared` | SPDX distinguishes *declared* vs. *concluded* license — Sourcelume's single `license` field is closer to `licenseDeclared` since Sourcelume doesn't adjudicate accuracy. |
| `creator` | `spdx:suppliedBy` / `spdx:originatedBy` | SPDX splits "who supplied this copy" from "who originated the data" as distinct relationships; Sourcelume's `creator` is an array of role-tagged parties (`originator`/`curator`/`distributor`) as of 0.0.1, which maps more directly now but still isn't a 1:1 term match. |
| `custodyChain` | *(no direct equivalent)* | Closest SPDX concept is a `Relationship` between elements, but there's no first-class chain-of-custody event type. |
| `custodyChain[].activity` | `Dataset/dataPreprocessing` / `Dataset/dataCollectionProcess` (free text) | Partial: SPDX 3.0.1 `DatasetPackage` describes preprocessing and collection as strings; Sourcelume adds a closed list of step kinds per custody event. |
| `inLanguage` | *(no direct equivalent)* | SPDX 3.0.1 `DatasetPackage` has no language property. |
| `wasDerivedFrom` | `Relationship` of type `descendantOf` (`from` = the derived dataset, `to` = the input) | Closest match among SPDX 3.0.1 `RelationshipType` values; `ancestorOf` is the inverse. |
| `sourceType` | `Dataset/datasetType` (partial) | SPDX `datasetType` describes the structure of the data (`text`, `audio`, `video`, `structured`, …), not where it was taken from; `audio` and `video` overlap. |
| `complianceMeasures` with `pii-masked` / `pii-removed` | `Dataset/anonymizationMethodUsed` | Partial: SPDX names the anonymisation method as free text; Sourcelume records that a measure was applied. The other measures have no SPDX equivalent. |

## TrainingProvenanceRecord

A `TrainingProvenanceRecord` corresponds to SPDX relationships from an `ai:AIPackage` to the
datasets it was trained on.

| Sourcelume field | SPDX AI Profile term | Notes |
|---|---|---|
| `identifier`, `name`, `version`, `creator` | the `ai:AIPackage` and its `suppliedBy` / `originatedBy` | Same mapping as for datasets, applied to the model. |
| `trainingData[].dataset` | `Relationship` of type `trainedOn` (`from` = the model, `to` = the dataset) | SPDX 3.0.1 `RelationshipType`. |
| `trainingData[].phase` = `evaluation` | `Relationship` of type `testedOn` | The other phases all map to `trainedOn`; SPDX does not distinguish pretraining from fine-tuning. |
| `trainingData[].tokens`, `share` | *(no direct equivalent)* | SPDX relationships carry no quantity. |
| `disclosure` | *(no direct equivalent)* | SPDX can omit a relationship but cannot state that the omission is deliberate. |

## Open questions

- Should `license` split into `licenseDeclared`/`licenseConcluded` in 0.0.2 to match SPDX more
  closely, or is the ambiguity intentional (Sourcelume publishes claims, not adjudications)?
