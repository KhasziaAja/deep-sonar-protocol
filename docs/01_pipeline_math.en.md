### 01. Three-Stage Pipeline & Reference Mathematical Model
*[日本語版 (01_pipeline_math.ja.md)](./01_pipeline_math.ja.md)*

**Document ID** : DEEP-SONAR-01  
**Scope** : Public Specification (MIT License)  
**Engineering Note** : AI-Assisted Structural Engineering  

This document defines the sequential filtering architecture, rule-based exclusion criteria, syntactic topology audits, and reference scoring equations of the **DEEP-SONAR Protocol**[cite: 11]. Status note: several criteria do not yet have published thresholds or a specified judge (Sections 2.3–2.4), the Stage 2 gate threshold $\theta_{\text{ref}}$ has no published value (Section 3.3), and the Stage 3 isomorphism term Iso/$\Phi_b$ has no computable public definition (Section 4.2), so the pipeline as written is not fully deterministic or computable [Not implemented], and its discovery effectiveness has not been empirically validated [Needs empirical validation]. See [../ISSUES.en.md](../ISSUES.en.md) Issues #04, #06, #07, and #08.

---

#### 1. Pipeline Funnel & Computational Architecture
With the aim of evaluating hundreds of millions of public repositories and preprint archives without prohibitive compute overhead, DEEP-SONAR is specified to process candidates through three sequential stages of increasing analytical depth[cite: 11] [Hypothesis]. The corpus size and pass/extraction rates below are design targets, not measured results [Needs empirical validation].

```text
[Raw Corpus: Public Git Repositories / Preprint Archives] (~10^8 artifacts)
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STAGE 1: Coarse Filtering (Metadata & Entropy Pruning)                  │
│  ├─ 1.1 Social Contamination Filter (Star / Fork Ceiling)               │
│  ├─ 1.2 Commit Cliff Exclusion (With Long-Form Spec Bypass)             │
│  ├─ 1.3 Boilerplate & Compression Entropy Check                         │
│  └─ 1.4 Non-Physical / Perpetual-Motion Axiom Rejection                 │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Pass Rate: ~0.01% – 5% (Domain-dependent)
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STAGE 2: Syntactic & Topology Audit (Structural Existence Proof)        │
│  ├─ 2.1 Diagram & Formal Math Density (S_graph)                         │
│  ├─ 2.2 Explicit Variable & Ontology Declaration (S_def)                │
│  └─ 2.3 Forward-Referential Integrity Audit (Anti-AI Slop Gate)         │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Pass Rate: ~1% of Stage 1
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STAGE 3: Semantic & Rigor Scoring (Adversarial & Isomorphic Mapping)    │
│  ├─ 3.1 Skeptical Rigor Index (SRI)                                     │
│  ├─ 3.2 Cross-Domain Structural Isomorphism (Iso)                       │
│  └─ 3.3 Ore Score Aggregation & Ranking                                 │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Final Extraction: < 0.01% overall
                                ▼
         [Output: Discovery Catalog JSON & Non-Social Review]
```

---

#### 2. Stage 1: Coarse Filtering (Hard Exclusions)
Artifacts failing any condition in Stage 1 are immediately discarded (Drop) prior to deep parsing[cite: 11].

##### 2.1 Social Contamination Exclusion
Repositories already indexed by mainstream developer trends or sustained by social network effects are excluded[cite: 11]:
$$\text{Exclude if } (\text{Stars} \ge 5) \lor (\text{Forks} \ge 2)$$

##### 2.2 Commit Cliff Exclusion (Abandonment Fingerprint)
Amateur practice repositories typically exhibit a vertical burst of initial commits followed by permanent inactivity[cite: 11]. Let $T_{\text{first}}$ be the initial commit timestamp, $T_{\text{last}}$ the latest commit timestamp, and $T_{\text{now}}$ the evaluation timestamp[cite: 11]:
$$\text{CommitCliff}(i) \iff (T_{\text{last}} - T_{\text{first}} < 14\text{ days}) \land (T_{\text{now}} - T_{\text{last}} > 180\text{ days})$$

* **Architectural Fossil Bypass** : If $\text{CommitCliff}(i)$ evaluates to true, the repository is rescued and bypassed directly to Stage 2 if its total natural-language technical documentation (`.md`, `.tex`, `.txt`) exceeds $50{,}000$ characters (`N_total_chars > 50000`), preserving complete theoretical specifications whose implementation was halted[cite: 11].

##### 2.3 Boilerplate & Compression Entropy Check
* **Generated Artifact Ratio** : Exclude if lockfiles, vendored dependencies, or auto-generated configurations (`package-lock.json`, `node_modules`, `yarn.lock`, etc.) exceed $85\%$ of total repository byte size[cite: 11].
* **Hollow Heading Ratio** : Exclude if Markdown heading lines (`#`, `##`) disproportionately outnumber substantive paragraph text (e.g., empty templates filled with TODO placeholders)[cite: 11].
* **Gzip Compression Anomaly** : Exclude text corpora exhibiting extreme compression ratios—either excessively high (repetitive copy-paste logs) or near-zero (unstructured random noise)[cite: 11].

##### 2.4 Non-Physical Axiom Exclusion (REAL Profile Default)
Under the default physical-engineering profile, documents asserting non-physical or perpetual-motion premises (e.g., free energy, over-unity devices, vibrational healing) without treating them as targets of falsification or mathematical refutation are immediately rejected[cite: 11].

---

#### 3. Stage 2: Syntactic & Topology Audit
Stage 2 is intended to check whether a document encodes formal state transitions and mathematical boundaries rather than unstructured prose[cite: 11] [Hypothesis]. Its accuracy at doing so is unvalidated [Needs empirical validation].

##### 3.1 Structural Diagram & Formal Math Density ($S_{\text{graph}}$)
Let $N_{\text{diagram}}$ be the count of formal diagram blocks (`mermaid`, `plantuml`, `dot`), $N_{\text{math}}$ be the count of inline or display $\LaTeX$ blocks (`$...$`, `$$...$$`), and $N_{\text{chars}}$ be the total character count[cite: 11]:
$$S_{\text{graph}}(i) = \min\left(1.0,\; \frac{0.3 \cdot N_{\text{diagram}} + 0.1 \cdot N_{\text{math}}}{\log_{10}(N_{\text{chars}} + 1)}\right)$$

##### 3.2 Explicit Variable & Ontology Declaration ($S_{\text{def}}$)
The parser detects formal boundary declarations that bind abstract terms to deterministic rules using multilingual regular expressions[cite: 11]:
* English patterns: `/(We|I)\s+define\s+([A-Za-z0-9_-]+)\s+as/i`, `/Let\s+([A-Za-z0-9_-]+)\s+be/i`[cite: 11]
* Japanese patterns: `/(本稿|本書|本仕様)において[「『]?(.+?)[」』]?を(.+?)と(定義する|規定する)/`[cite: 11]

##### 3.3 Forward-Referential Integrity Audit (Anti-AI Slop Gate)
Large Language Models frequently generate synthetic whitepapers ("AI Slop") containing decorative $\LaTeX$ equations and buzzword definitions that are never subsequently utilized[cite: 11]. To flag this failure mode, Stage 2 constructs a **Term Dependency Graph**[cite: 11]. Whether the resulting gate actually separates such material from genuine specifications, and at what error rates, still needs a labeled benchmark [Needs empirical validation]; cross-file resolution is open ([../ISSUES.en.md](../ISSUES.en.md) Issue #04) and coherence-drift detection is not yet defined (Issue #06):
1. Extract all custom tokens $\tau \in \mathcal{T}_{\text{decl}}$ declared in Section 3.2[cite: 11].
2. Measure the downstream invocation frequency $f_{\text{arg}}(\tau)$ where $\tau$ appears as an active variable, state transition condition, or function argument in subsequent sections[cite: 11].
3. Compute the Forward-Referential Integrity gate $G_{\text{topo}}(i) \in \{0, 1\}$[cite: 11]:
$$G_{\text{topo}}(i) = \mathbb{I}\left( S_{\text{graph}}(i) > 0 \;\land\; \frac{1}{|\mathcal{T}_{\text{decl}}|} \sum_{\tau \in \mathcal{T}_{\text{decl}}} \mathbb{I}(f_{\text{arg}}(\tau) \ge 2) \ge \theta_{\text{ref}} \right)$$

*(Note: In Public public implementations, $\theta_{\text{ref}}$ is described as a static baseline, but no value is published, so $G_{\text{topo}}$ cannot yet be reproduced from the public specification [Not implemented]; adaptive threshold calibration resides in Foundry Core. The zero-declared-terms case ($|\mathcal{T}_{\text{decl}}| = 0$) also needs an explicit rule.)*[cite: 11]

---

#### 4. Stage 3: Semantic & Rigor Scoring

##### 4.1 Skeptical Rigor Index ($\text{SRI}$)
The motivating hypothesis is that genuine systems architectures dedicate substantial specification surface to failure modes, adversarial actors, thermodynamic dissipation, and resource exhaustion[cite: 11] [Hypothesis]. As defined below, SRI is a lexicon keyword-density proxy [Defined]; it does not by itself distinguish substantive constraint design from keyword stuffing (including LLM-generated text dense in the same vocabulary), and no precision/recall evaluation against human labels or popularity baselines is published yet [Needs empirical validation]. Lexicon standardization is open ([../ISSUES.en.md](../ISSUES.en.md) Issue #07). Let $N$ be total document tokens, $A$ be the **Adversarial & Constraint Lexicon** (e.g., `adversarial`, `byzantine`, `bottleneck`, `dissipation`, `invariant`, `fail-safe`, `zero-trust`), and $E$ be the **Normative / Emotional Noise Lexicon** (e.g., `empathy`, `harmony`, `empower`, `mindfulness`)[cite: 11]:
$$\text{SRI}(i) = \frac{\sum_{a \in A} w_a \cdot \text{Count}(a, i)}{N} \cdot \exp\left( -\gamma \cdot \frac{\sum_{e \in E} w_e \cdot \text{Count}(e, i)}{N} \right)$$

> **Scale note (unresolved):** As written, $\text{SRI}(i)$ is a token fraction: if the terms in $A$ are counted as distinct token occurrences, then $\sum_{a \in A} \text{Count}(a, i) \le N$ and, since the exponential factor is at most $1$, $\text{SRI}(i) \le 1$ under the Public reference weights. A value such as `sri_score: 3.42` in the catalog example (see [02_schema_protocol.en.md](./02_schema_protocol.en.md) Section 1.2) therefore does not match this definition unless a different scale (for example, occurrences per 100 tokens, i.e. an explicit $\times 100$ factor) is intended. That scale decision is **not** made here; until it is, example `sri_score` values above $1$ must not be read as outputs of the formula above.

##### 4.2 Cross-Domain Structural Isomorphism ($\text{Iso}$)
The motivating hypothesis is that breakthrough architectures frequently map invariant mathematical topologies from one domain onto an unrelated problem space (e.g., applying non-equilibrium thermodynamics to demographic economics, or percolation theory to network credit)[cite: 11] [Hypothesis]. Let $B$ represent the set of orthogonal domain-mapping clusters detected across document sections[cite: 11]. Neither the construction of $B$ nor a computation for $\Phi_b(i)$ below is defined in the public specification, so Iso is not yet computable [Not implemented]; formalizing it is [../ISSUES.en.md](../ISSUES.en.md) Issue #08:
$$\text{Iso}(i) = \sum_{b \in B} w_b \cdot \Phi_b(i)$$
where $\Phi_b(i)$ is intended to measure topological alignment between distinct domain ontologies within repository $i$[cite: 11] [Hypothesis] [Not implemented]. Until $\Phi_b$ and $B$ are operationally defined, any numeric Iso value is an assertion, not an output of this specification.

##### 4.3 Ore Score Aggregation & Public Boundary
Combining all stages, the composite **Ore Score** $S_i$ is defined as a formula [Defined] as follows[cite: 11]. As a computable, reproducible score it remains [Not implemented] until Iso/$\Phi_b$, $P_{\text{dup}}$, and $G_{\text{topo}}$ (including the $\theta_{\text{ref}}$ value) all have public operational definitions, and its ranking validity remains [Needs empirical validation]:
$$S_i = G_{\text{topo}}(i) \cdot \text{SRI}(i) \cdot \text{Iso}(i) \cdot \ln\left(1 + M_{\text{span}}(i)\right) \cdot (1 - P_{\text{dup}}(i))$$

* $M_{\text{span}}(i)$ : Active development lifespan in months ($T_{\text{last}} - T_{\text{first}}$), rewarding sustained solitary iteration[cite: 11].
* $P_{\text{dup}}(i) \in [0, 1]$ : N-gram/embedding overlap penalty against existing indexed web corpora to filter derivative summaries[cite: 11].

This is the sole definition of $S_i$; the README states the same formula. Recomputing $S_i$ requires all five inputs: $G_{\text{topo}}(i)$, $\text{SRI}(i)$, $\text{Iso}(i)$, $M_{\text{span}}(i)$, and $P_{\text{dup}}(i)$.

> **Worked check / reproducibility gap:** With the catalog example values $\text{SRI} = 3.42$, $\text{Iso} = 0.85$, and $M_{\text{span}} = 26.5$ months, and assuming $G_{\text{topo}} = 1$:
> $$3.42 \times 0.85 \times \ln(1 + 26.5) = 3.42 \times 0.85 \times 3.314\ldots \approx 9.634$$
> so $S_i \approx 9.634 \times (1 - P_{\text{dup}})$. The example's `ore_score: 0.874` would therefore imply $1 - P_{\text{dup}} \approx 0.0907$, i.e. $P_{\text{dup}} \approx 0.909$. Neither $G_{\text{topo}}$ nor $P_{\text{dup}}$ is recorded in the current Discovery Catalog schema, so the example value **cannot be reproduced from the recorded fields**, and no replacement value is asserted here. Recording both inputs in the schema (and resolving the SRI scale note in Section 4.1) is required before example `ore_score` values can be made verifiable.

**Public vs. Foundry Core Calibration Boundary** :  
In this public Public reference specification, all lexicon and topology weights are uniformly initialized to **$w_a = 1.0, w_e = 1.0, w_b = 1.0$**, and decay constant **$\gamma = 1.0$**[cite: 11]. Production feature weights $(w_a, w_b)$, dynamic LLM-mimicry counter-patch thresholds, and domain-switching profiles (`REAL` vs. `FICTION` axiom anchors) are maintained exclusively within `[Foundry Core / Proprietary Calibration]`[cite: 11].