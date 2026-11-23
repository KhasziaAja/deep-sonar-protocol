### Contributing to DEEP-SONAR Protocol

Thank you for your interest in contributing to the **DEEP-SONAR Protocol** (Public Tier 1 Reference Specification). This document outlines the scope of accepted contributions, boundary rules, and submission standards.

---

#### 1. Scope of Contributions (Tier 1 Boundary)
To maintain the integrity of asymmetric discovery and prevent adversarial score spoofing, this repository strictly governs the **Public Tier 1 Reference Specification** (`w = 1.0`).

##### Welcomed Contributions
We actively welcome Pull Requests and RFC proposals targeting the open engineering challenges defined in [ISSUES.en.md](./ISSUES.en.md) / [ISSUES.ja.md](./ISSUES.ja.md), including:
* **Ingestion & Parsers**: Distributed pagination algorithms, LaTeX/JATS XML AST adapters, and patent claim-tree extractors (Issues #01–#03).
* **Syntactic & Topology Auditing**: Cross-file symbol resolution, multilingual boundary regexes, and lightweight coherence/perplexity drift metrics (Issues #04–#06).
* **Lexicons & Isomorphism**: Peer-reviewed constraint lexicon clusters (Set $A$), topological data analysis (TDA) metrics over state-transition graphs, and axiom profile schemas (Issues #07–#09).
* **Verification & Non-Social Protocol**: Cryptographic timestamp attestation wrappers, offline zero-knowledge self-audit CLIs, and culturally calibrated Non-Social Review templates (Issues #10–#12).

##### Out-of-Scope Submissions
* **Proprietary Calibration & Weight Tuning**: Do not submit pull requests proposing tuned feature weight matrices ($w_a, w_b$), adaptive LLM counter-patch thresholds, or real-time discovery feeds. Those components belong exclusively to Tier 2 (`[Foundry Core / Proprietary Calibration]`).
* **Unredacted Live Artifacts**: Never include unredacted repository identifiers (`artifact_id`) or personal metadata of isolated architects in test suites or benchmark fixtures. Use sanitized synthetic payloads conforming to [schemas/discovery-catalog-v1.0.json](./schemas/discovery-catalog-v1.0.json).

---

#### 2. Non-Social Review Invariant in Documentation & Templates
Any contribution modifying templates, test fixtures, or review generators must strictly adhere to the **Non-Social Structural Review** constraints defined in [docs/02_schema_protocol.en.md](./docs/02_schema_protocol.en.md):
* **Zero Praise / Zero Solicitation**: Evaluative adjectives, promotional phrasing, and commercial outreach language are strictly prohibited.
* **Neutral Structuralism**: Maintain objective, RFC-grade technical prose.

---

#### 3. Pull Request & Validation Checklist
Before submitting a Pull Request, please verify the following:
1. **Schema Compliance**: Any additions or modifications to JSON fixtures validate cleanly against `schemas/discovery-catalog-v1.0.json` (JSON Schema Draft 2020-12).
2. **Bilingual Parity**: Core specification updates should maintain terminology alignment across English and Japanese documentation (`README`, `docs/`, `ISSUES`, `SECURITY`).
3. **No Secret Leakage**: Ensure no local `.env`, private keys, or live feed dumps are staged in your commit history.
4. **License Agreement**: By submitting a contribution, you agree that your work will be licensed under the repository's [MIT License](./LICENSE).

---

#### 4. Security & Privacy Escalations
If your contribution addresses a parser vulnerability (e.g., ReDoS) or privacy leak, do not open a public PR or Issue. Follow the encrypted disclosure procedure in [SECURITY.en.md](./SECURITY.en.md).