### 02. Standardized Discovery Catalog Schema & Non-Social Review Protocol
*[日本語版 (02_schema_protocol.ja.md)](./02_schema_protocol.ja.md)*

> **Terminology correspondence:** The schema identifier `calibration_tier` and enum values such as `TIER_1_REFERENCE` are kept unchanged for compatibility; `TIER_1_REFERENCE` denotes the Public reference calibration ($w = 1.0$), as opposed to Foundry Core calibration. "Tier" is reserved for economic access / license tiers.


**Document ID** : DEEP-SONAR-02  
**Scope** : Public Specification (MIT License)  
**Engineering Note** : AI-Assisted Structural Engineering  

This document defines the standardized output data schema (**Discovery Catalog JSON**) [Defined] for candidate artifacts surfaced by the **DEEP-SONAR Protocol**, along with the **Non-Social Structural Review** protocol intended to reduce friction when engaging isolated systems architects[cite: 8] [Hypothesis]. Whether the review format actually avoids defensive reactions is unvalidated [Needs empirical validation] (see [../ISSUES.en.md](../ISSUES.en.md) Issue #12).

---

#### 1. Discovery Catalog JSON Schema (v1.0)
To allow downstream R&D intelligence feeds, academic preprint indexers, and venture due-diligence pipelines to ingest extracted artifacts uniformly, every candidate passing Stage 3 is serialized into a structured JSON record[cite: 8]. The record format is [Defined], but the score it carries is not yet reproducible from the recorded fields (see the reproducibility note in [01_pipeline_math.en.md](./01_pipeline_math.en.md) Section 4.3), so "deterministic" should not be read as applying to the score [Not implemented].

##### 1.1 Schema Specification
```json
{
  "$schema": "[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)",
  "$id": "[https://deep-sonar.org/schemas/discovery-catalog-v1.1.json](https://deep-sonar.org/schemas/discovery-catalog-v1.1.json)",
  "title": "DEEP-SONAR Discovery Catalog Entry",
  "type": "object",
  "required": [
    "schema_version",
    "artifact_id",
    "source_platform",
    "detected_at",
    "calibration_tier",
    "ore_score",
    "metrics",
    "declared_ontologies",
    "domain_intersection",
    "structural_hypothesis",
    "scoring_binding",
    "component_scores"
  ],
  "properties": {
    "schema_version": {
      "type": "string",
      "const": "1.1.0"
    },
    "artifact_id": {
      "type": "string",
      "description": "Canonical identifier or repository path of the target artifact."
    },
    "source_platform": {
      "type": "string",
      "enum": ["git_repository", "preprint_archive", "patent_disclosure", "other"]
    },
    "detected_at": {
      "type": "string",
      "format": "date-time"
    },
    "calibration_tier": {
      "type": "string",
      "enum": ["TIER_1_REFERENCE", "TIER_2_PROPRIETARY"],
      "description": "Indicates whether reference weights (w=1.0) or proprietary calibration weights were applied."
    },
    "ore_score": {
      "type": "number",
      "minimum": 0.0
    },
    "metrics": {
      "type": "object",
      "required": ["stars", "forks", "total_chars", "sri_score", "isomorphism_score", "lifespan_months"],
      "properties": {
        "stars": { "type": "integer", "minimum": 0 },
        "forks": { "type": "integer", "minimum": 0 },
        "total_chars": { "type": "integer", "minimum": 1 },
        "sri_score": { "type": "number", "minimum": 0.0 },
        "isomorphism_score": { "type": "number", "minimum": 0.0 },
        "lifespan_months": { "type": "number", "minimum": 0.0 },
        "forward_ref_ratio": { "type": "number", "minimum": 0.0, "maximum": 1.0 }
      }
    },
    "declared_ontologies": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["term", "definition_snippet", "downstream_invocations"],
        "properties": {
          "term": { "type": "string" },
          "definition_snippet": { "type": "string" },
          "downstream_invocations": { "type": "integer", "minimum": 1 }
        }
      }
    },
    "domain_intersection": {
      "type": "array",
      "minItems": 2,
      "items": { "type": "string" }
    },
    "structural_diagrams_found": {
      "type": "array",
      "items": { "type": "string" }
    },
    "scoring_binding": {
      "type": "object",
      "description": "Scoring binding (batch 4 (A)). Binds this entry to the exact vocabulary, scorer code, and corpus snapshot behind the score. threshold_disclosure records the undecided choice: published thresholds with component disclosure make ranking [Publicly reproducible]; bound-but-non-public thresholds grade ranking [Bound but non-public] and third parties cannot reproduce the ranking.",
      "required": ["vocabulary_version", "vocabulary_hash", "scorer_code_version", "scorer_code_hash", "corpus_snapshot_hash", "threshold_disclosure"],
      "additionalProperties": false,
      "properties": {
        "vocabulary_version": { "type": "string", "minLength": 1 },
        "vocabulary_hash": { "type": "string", "minLength": 1 },
        "scorer_code_version": { "type": "string", "minLength": 1 },
        "scorer_code_hash": { "type": "string", "minLength": 1 },
        "corpus_snapshot_hash": { "type": "string", "minLength": 1 },
        "threshold_disclosure": { "type": "string", "enum": ["published", "bound_non_public"] },
        "calibration_binding": { "type": "object", "description": "Required when threshold_disclosure is bound_non_public: the batch 4 (A) calibration_binding envelope (canonical policy in the profile repository; salted commitment, bare hashes of low-entropy values prohibited)." }
      }
    },
    "component_scores": {
      "type": "object",
      "description": "Component score disclosure (SRI / isomorphism / G) so the aggregate can be recomputed from disclosed components under the bound scorer version.",
      "required": ["sri", "isomorphism", "g"],
      "properties": {
        "sri": { "type": "number", "minimum": 0.0 },
        "isomorphism": { "type": "number", "minimum": 0.0 },
        "g": { "type": "number" }
      }
    },
    "structural_hypothesis": {
      "type": "string",
      "description": "Objective, non-promotional synthesis of the artifact's underlying mathematical or control topology."
    }
  }
}
```

##### 1.2 Sanitized Reference Payload Example (Public)
The following example demonstrates a sanitized catalog entry generated under `TIER_1_REFERENCE` ($w_a = 1.0, w_b = 1.0$)[cite: 8]. Production feeds distributed via Foundry Core utilize proprietary calibration weights and apply temporal embargo windows[cite: 8].
```json
{
  "schema_version": "1.1.0",
  "artifact_id": "silent-architect/thermo-demographic-ledger",
  "source_platform": "git_repository",
  "detected_at": "2026-11-11T16:07:00Z",
  "calibration_tier": "TIER_1_REFERENCE",
  "ore_score": 0.874,
  "metrics": {
    "stars": 0,
    "forks": 0,
    "total_chars": 384500,
    "sri_score": 3.42,
    "isomorphism_score": 0.85,
    "lifespan_months": 26.5,
    "forward_ref_ratio": 0.91
  },
  "declared_ontologies": [
    {
      "term": "Cognitive-Impedance-Mismatch",
      "definition_snippet": "We define Cognitive-Impedance-Mismatch as the structural friction between institutional processing bandwidth and external regulatory entropy.",
      "downstream_invocations": 14
    }
  ],
  "domain_intersection": [
    "Macroeconomics / Demographics",
    "Non-Equilibrium Thermodynamics"
  ],
  "structural_diagrams_found": [
    "mermaid",
    "latex"
  ],
  "scoring_binding": {
    "vocabulary_version": "vocab-example-v1",
    "vocabulary_hash": "sha256:1111111111111111111111111111111111111111111111111111111111111111",
    "scorer_code_version": "scorer-example-v1",
    "scorer_code_hash": "sha256:2222222222222222222222222222222222222222222222222222222222222222",
    "corpus_snapshot_hash": "sha256:3333333333333333333333333333333333333333333333333333333333333333",
    "threshold_disclosure": "published"
  },
  "component_scores": { "sri": 3.42, "isomorphism": 0.85, "g": 1.0 },
  "structural_hypothesis": "Formulates demographic contraction as thermodynamic entropy dissipation and communication impedance mismatch within a closed institutional network."
}
```

> **Example values are not reproducible as recorded:** `ore_score: 0.874` cannot be recomputed from the fields above. Under the Ore Score formula in [01_pipeline_math.en.md](./01_pipeline_math.en.md) Section 4.3, $3.42 \times 0.85 \times \ln(1 + 26.5) \approx 9.634$, so $0.874$ would imply $P_{\text{dup}} \approx 0.909$ assuming $G_{\text{topo}} = 1$; neither $G_{\text{topo}}$ nor $P_{\text{dup}}$ is a field in this schema, and `sri_score: 3.42` also exceeds the token-fraction scale defined in Section 4.1 of that document. Treat this payload (and the identical values in `examples/sample_catalog_entry.json`) as a shape illustration only, not as a verified score computation, until the schema records the missing inputs and the SRI scale is decided.

##### 1.3 Scoring Binding & Threshold Disclosure (batch 4 (A)) [Defined format] [Not implemented registry]

Schema v1.1 requires `scoring_binding` (vocabulary version + hash, scorer code version + hash, corpus snapshot hash) and `component_scores` (SRI / isomorphism / G disclosure) on every catalog entry, so a score is bound to the exact scorer and corpus that produced it. Whether gate thresholds are published is **not decided here**; `threshold_disclosure` records the choice per entry, with these consequences: `published` (consistent with the public-layer reference weights of 1.0) makes ranking recomputable — [Publicly reproducible] once the isomorphism computation is defined; `bound_non_public` requires a `calibration_binding` envelope and grades ranking [Bound but non-public], meaning third parties cannot reproduce the ranking and presentations MUST say so. Legacy v1.0 entries carry no binding; their scoring identity is [Unverified].

---

#### 2. Non-Social Structural Review Protocol

##### 2.1 The Contact Bottleneck (Adversarial Social Rejection)
[Hypothesis] It is hypothesized — without a cited empirical source, sample, or measurement in this specification — that some authors of high-SRI, low-visibility repositories (`Stars <= 5`) with multi-year commit spans may react negatively to commercial outreach, social networking, and unsolicited praise, in some cases possibly by deleting the repository. This behavioral profile is an unverified assumption motivating the contact format below, not an established empirical finding.

##### 2.2 Deserialization as Validation
[Hypothesis] The protocol assumes, without empirical validation, that such authors may value **high-resolution structural deserialization**—objective confirmation that an external observer has accurately reconstructed the formal state machine, boundary constraints, and adversarial assumptions encoded in their work—over emotional validation or financial valuation. Individual preferences vary and must not be presumed.

##### 2.3 Mandatory Review Output Specification
When initiating contact (via repository Issue, Pull Request, or cryptographic mail), systems implementing the DEEP-SONAR Protocol should strip commercial, evaluative, or social framing and emit a **4-Part Structural Reconstruction Report**, subject to the consent, frequency, and stop conditions in Section 2.4:
```text
======================================================================
[DEEP-SONAR STRUCTURAL RECONSTRUCTION REPORT]
Target Artifact : <artifact_id>
Protocol Ref    : DEEP-SONAR-02 (Non-Social Review Spec)
======================================================================

1. SYSTEM TOPOLOGY RECONSTRUCTION
   - Core State Transition: <Formal - Inputs mapping of> Invariants -> Outputs>
   - Boundary Exclusions  : <Explicitly assumptions discarded or variables>

2. INFERRED ADVERSARIAL AXIOMS
   - Threat Model         : <Identified actor adversarial loss or scenario worst-case>
   - Dissipation Mechanism: <How absorbed attack by cost, entropy, is loss or system the>

3. MECHANISTIC STRENGTHS (NON-EVALUATIVE)
   - <Specific cascading equation failure from globally local module or preventing>

4. DETECTED STRUCTURAL BLIND SPOTS / OPEN BOUNDARIES
   - <Edge boundary case, condition, current in left limit or scaling specification unaddressed>
======================================================================
```

##### 2.4 Operational Constraints
* **Zero Praise / Zero Solicitation** : Words such as *impressive*, *revolutionary*, *opportunity*, or *investment* are prohibited in automated or semi-automated review outputs[cite: 8].
* **Consent, frequency, and stop conditions** : Contact only through channels the author has made public for that purpose; at most one unsolicited initial contact per author/repository; no follow-up without a reply; stop immediately and permanently on any refusal, opt-out, block, or deletion signal; never circumvent rate limits, blocks, or platform rules. These are operational rules for implementers, not claims about author behavior.
* **Public Catalog Embargo** : To protect silent architects from premature scraping and preserve asymmetric discovery value, public Public catalog snapshots omit real-time repository identifiers or enforce a delayed publication window governed by `[Foundry Core / Proprietary Calibration]`[cite: 8].