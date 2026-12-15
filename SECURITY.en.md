### Security Policy & Institutional Access (SECURITY.en.md)
*[日本語版 (SECURITY.ja.md)](./SECURITY.ja.md)*

**Document ID** : DEEP-SONAR-SEC  
**Scope** : Public Specification & Foundry Core Access Boundary  
**Engineering Note** : AI-Assisted Structural Engineering  

---

#### 1. Supported Versions (Public Reference Specification)
Only the latest major release of the public **DEEP-SONAR Protocol** specification (`v1.x`) is actively maintained for schema validation and parser compatibility[cite: 10].

| Version | Status | Scope |
| :--- | :--- | :--- |
| `v1.0.x` | **Active** | Public Reference Specification ($w = 1.0$)[cite: 10] |
| `< v1.0` | Unsupported | Experimental Pre-RFC Drafts[cite: 10] |

---

#### 2. Public / Foundry Core Separation & Anti-Gaming Boundary
To protect the integrity of asymmetric discovery and prevent synthetic score spoofing (SEO spam, keyword stuffing, and LLM-mimicry whitepapers), the protocol enforces a strict operational boundary[cite: 10]:

* **Public (This Repository / MIT License)** : Contains the public pipeline architecture, reference equations ($w_a = 1.0, w_b = 1.0$), forward-referential integrity checks, and standardized Discovery Catalog JSON schemas[cite: 10].
* **Foundry Core (** **[Foundry Core / Proprietary Calibration]** **)** : Maintains dynamic feature weighting matrices, adaptive counter-patch thresholds against adversarial LLM generation, directed developer-graph tracing (**Active Sonar Ping**), and real-time discovery feeds[cite: 10].

**Important Note on Vulnerability Reports** :  
Submissions demonstrating how to artificially inflate Ore Score under static Public reference weights ($w = 1.0$) are expected by design and do not constitute security vulnerabilities, as production filtering relies on Foundry Core calibration[cite: 10].

---

#### 3. Reporting Specification & Parser Vulnerabilities
If you identify a critical flaw in the Public specification—such as:
* Regular expression catastrophic backtracking (ReDoS) in Stage 2 ontology parsers[cite: 10],
* Serialization bypasses or injection vectors in the Discovery Catalog JSON schema[cite: 10], or
* Privacy leaks in the Non-Social Structural Review output protocol[cite: 10]—

please report it privately rather than opening a public GitHub Issue[cite: 10].

##### Contact & Encryption
* **Security & Institutional Desk** : `KhasziaAja@proton.me`[cite: 14]
* **PGP Fingerprint** : `da07beeda1999007eacba185884145234142ce3c`[cite: 14]
* **PGP Public Key** : [public_key.asc](./public_key.asc)

Include a minimal reproducible payload or formal proof. Validated architectural patches will be credited in the changelog unless anonymity is requested[cite: 10].

---

#### 4. Institutional & R&D Access (Foundry Core Engine)
Full-resolution discovery feeds, real-time indexing APIs, custom domain-axiom calibration (`REAL` vs. `FICTION` profiles), and directed Active Sonar Ping capabilities are maintained outside this public repository[cite: 10].

Access to Foundry Core interfaces is restricted to verified institutional partners, including:
* Deep-tech venture capital funds and technical due-diligence teams[cite: 10],
* Corporate R&D scouting divisions and patent intelligence units[cite: 10], and
* Academic research laboratories and public science foundations[cite: 10].

*(Note: Automated inquiries, anonymous requests, and mass-scraping solicitations are filtered out.)*[cite: 10]

To request institutional verification or custom intelligence feed integration, transmit an encrypted inquiry via the PGP key above specifying:
1. Institutional affiliation and verifiable domain credentials[cite: 10],
2. Target technical domains or IPC/arXiv classification boundaries[cite: 10], and
3. Intended operational scope (e.g., R&D landscape mapping, prior-art discovery, or due diligence)[cite: 10].

---

#### 5. Safe Harbor for Isolated Architects
If you are an independent systems architect whose repository was indexed by a DEEP-SONAR node and wish to:
* Request immediate redaction or embargo extension of your `artifact_id` from public Public snapshots[cite: 10], or
* Submit an encrypted, private repository hash for zero-knowledge structural deserialization[cite: 10]—

contact the address in Section 3 with cryptographic proof of repository ownership (e.g., a signed commit hash or SSH signature). All redaction requests from verified authors are executed unconditionally[cite: 10].