### Open Engineering & Research Issues (ISSUES.en.md)
*[日本語版 (ISSUES.ja.md)](./ISSUES.ja.md)*

**Document ID** : DEEP-SONAR-ISSUES  
**Scope** : Public Tier 1 Specification (MIT License)  
**Contribution Policy** : Pull requests addressing formal proofs, parsers, or benchmark suites are welcomed. Do not submit proprietary weight-tuning heuristics.  

This document outlines twelve open engineering, natural language processing, and distributed systems challenges (**Issue #01 – #12**) designed to extend the **DEEP-SONAR Protocol** across global codebases and preprint repositories[cite: 13].

> **Validation gap (not yet an Issue):** Issues #01–#12 are extension/implementation tasks. None of them yet defines an evaluation protocol for the core discovery claim — a ground-truth definition of an "overlooked foundational architecture," a labeled benchmark (including AI-slop negatives), precision/recall or ranking metrics, a popularity-metric baseline, a temporal test (would the pipeline have surfaced the artifact before its stars grew?), or failure criteria. Until such a protocol exists and is run, the pipeline's effectiveness claims remain [Hypothesis] / [Needs empirical validation], SRI remains a keyword-density proxy [Defined as a formula], and Iso remains [Not implemented] (Issue #08). Adding that evaluation protocol is a maintainer decision; this note only records the gap.

---

#### Layer A: Distributed Crawling & Ingestion Parsers

##### Issue #01: Distributed GitHub Search API Pagination Beyond the 1,000-Result Ceiling
* **Problem** : Standard GitHub Search API queries cap results at 1,000 items per query, creating blind spots in high-volume historical timeframes[cite: 13].
* **Objective** [Not implemented]: Specify a deterministic time-slicing and byte-range partitioning algorithm (combined with public BigQuery dataset reconciliation) intended to achieve zero-gap traversal of low-star (Stars < 5) repositories without triggering rate-limit bans[cite: 13]. Zero-gap coverage is the goal to be demonstrated, not a current guarantee.

##### Issue #02: Academic Preprint XML/LaTeX Structural Parser (GROBID / TeX Integration)
* **Problem** : Preprint servers (e.g., arXiv, bioRxiv, Zenodo) store high-rigor drafts in raw LaTeX tarballs or JATS XML rather than Markdown[cite: 13].
* **Objective** : Build a unified AST (Abstract Syntax Tree) adapter that normalizes LaTeX `\newcommand`, `\begin{definition}`, and `\begin{theorem}` environments into the Stage 2 `S_def` and `S_graph` evaluation pipeline[cite: 13].

##### Issue #03: Patent Disclosure Claim-Tree Extractor (IPC/CPC Ontology Mapping)
* **Problem** : Patent specifications encode rigorous boundary conditions in dense legal syntax ("characterized in that...") that bypass standard Markdown regexes[cite: 13].
* **Objective** : Implement a claim-dependency parser compatible with USPTO/JPO/EPO bulk XML feeds to extract formal system invariants and map domain distances using International Patent Classification (IPC) trees[cite: 13].

---

#### Layer B: Syntactic Topology & Anti-AI Slop Auditing

##### Issue #04: Cross-File Forward-Referential Integrity Resolution
* **Problem** : In multi-file repositories, an ontology or state variable declared in `SPEC.md` may be implemented in `src/core.rs` or `model.py` rather than later in the same Markdown file[cite: 13].
* **Objective** : Extend the Stage 2 Term Dependency Graph (`G_topo`) to track symbol bindings across Markdown, LaTeX, and source code ASTs (via Tree-sitter) within the same repository[cite: 13].

##### Issue #05: Multilingual Definition & Invariant Regex Expansion
* **Problem** : Current Tier 1 regex patterns primarily cover English and Japanese formal declarations[cite: 13].
* **Objective** : Contribute high-precision syntactic boundary patterns for German, Russian, French, and Mandarin technical prose without increasing false-positive rates on conversational text[cite: 13].

##### Issue #06: Semantic Perplexity & Coherence Drift Detector (Delusion / Noise Pruning)
* **Problem** : Certain non-functional texts mimic formal structure (dense equations and diagrams) while exhibiting broken anaphora resolution or sudden causal jumps[cite: 13].
* **Objective** : Define a lightweight, language-agnostic coherence metric (e.g., local perplexity spikes across causal connectives) to prune structurally disconnected artifacts in Stage 1/2 without relying on heavy LLM inference[cite: 13].

---

#### Layer C: Semantic Rigor & Cross-Domain Isomorphism

##### Issue #07: Multilingual Adversarial & Constraint Lexicon Clusters (Set $A$)
* **Problem** : Accurate computation of the Skeptical Rigor Index ($\text{SRI}$) requires domain-neutral vocabularies representing failure modes, thermodynamic dissipation, and game-theoretic equilibrium[cite: 13].
* **Objective** : Standardize open-source, peer-reviewed seed lexicons (Set $A$ and Noise Set $E$) across major engineering languages under the uniform Tier 1 reference weight ($w = 1.0$)[cite: 13].

##### Issue #08: Topological Data Analysis (TDA) for Domain Isomorphism ($\text{Iso}$) [Not implemented]
* **Problem** : Keyword co-occurrence alone cannot distinguish superficial metaphor from genuine structural isomorphism between two disparate fields (e.g., percolation theory mapped onto credit networks)[cite: 13].
* **Objective** : Formalize a persistent-homology or graph-edit-distance metric over extracted state-transition diagrams (`mermaid`, `dot`) to quantify structural equivalence across unrelated ontology branches[cite: 13].

##### Issue #09: Domain Axiom Profile Switching (REAL vs. FICTION Benchmarks)
* **Problem** : Applying physical conservation laws (Stage 1.4) discards internally consistent speculative systems engineering or hard sci-fi worldbuilding specifications[cite: 13].
* **Objective** : Define an explicit profile toggle in the Stage 1/2 configuration schema allowing users to substitute physical constant anchors with author-declared internal axioms (`A_axiom`) while preserving strict contradiction checks[cite: 13].

---

#### Layer D: Privacy, Verification & Non-Social Protocol

##### Issue #10: Cryptographic Attestation of Discovery Timestamp (Prior Art Proof)
* **Problem** : When an isolated architect's repository is discovered, establishing an immutable, third-party verifiable timestamp of the artifact's state protects the author against subsequent IP appropriation[cite: 13].
* **Objective** : Specify a lightweight Merkle-root anchoring wrapper allowing Tier 1 indexers to commit artifact hashes to public timestamping oracles without exposing repository contents[cite: 13].

##### Issue #11: Zero-Knowledge Self-Audit CLI for Stealth Architects
* **Problem** : Authors developing sensitive architectures in private repositories may wish to verify their artifact's structural rigor (`G_topo` and Tier 1 `SRI`) locally without uploading source code to external servers[cite: 13].
* **Objective** : Build an offline, single-binary CLI tool (`deep-sonar-audit`) that runs the Tier 1 pipeline locally and optionally emits a zero-knowledge proof of score threshold attainment[cite: 13].

##### Issue #12: Multilingual Templates for Non-Social Structural Reviews
* **Problem** : Automated structural reconstruction reports (`DEEP-SONAR-02`) require strict linguistic neutrality to avoid triggering defensive deletion by isolated authors[cite: 13].
* **Objective** : Provide validated, culturally calibrated review templates in English, Japanese, German, and Russian that strictly enforce zero-praise, zero-solicitation invariants[cite: 13].