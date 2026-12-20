### 02. 発掘カタログ標準JSONスキーマと非社交的構造復元レビュー仕様
*[English Version (02_schema_protocol.en.md)](./02_schema_protocol.en.md)*

> **用語対応:** スキーマ識別子 `calibration_tier` および `TIER_1_REFERENCE` 等の列挙値は互換性のため維持し、`TIER_1_REFERENCE` は Foundry Core 校正に対する Public 参照校正（$w = 1.0$）を指す。「Tier」は経済的アクセス／ライセンス階層の専用語とする。


**ドキュメントID** : DEEP-SONAR-02  
**適用範囲** : Public 仕様（MIT License）  
**設計補助** : AI-Assisted Structural Engineering  

本書は、**DEEP-SONAR Protocol（深層構造探査・非対称技術発掘プロトコル）**によって候補として浮上した成果物の標準出力データ規格（**Discovery Catalog JSON**）[定義済み]および、孤立型システムアーキテクトへの接触時の摩擦を抑えることを意図した**非社交的構造復元レビュー（Non-Social Structural Review）**プロトコルを定義するものである[cite: 12] [仮説]。そのレビュー形式が実際に防御的反応を避けられるかは未検証である[要実証]（[../ISSUES.ja.md](../ISSUES.ja.md) Issue #12参照）。

---

#### 1. 発掘カタログ標準 JSON スキーマ (v1.0)
下流の R&D インテリジェンス・フィード、学術プレプリント索引システム、および技術デューデリジェンス基盤が抽出データを統一的に取り込めるよう、Stage 3 を通過したすべての候補は以下の構造化 JSON レコードへシリアライズされる[cite: 12]。レコード形式は[定義済み]だが、そこに記録されるスコアは記録フィールドからはまだ再現できない（[01_pipeline_math.ja.md](./01_pipeline_math.ja.md) 第4.3節の再現性注記参照）ため、「決定論的」をスコアにまで適用して読んではならない[未実装]。

##### 1.1 スキーマ定義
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
      "description": "対象アーティファクトの正規識別子またはリポジトリパス"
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
      "description": "参照重み（w=1.0）またはプロプライエタリ重みのどちらが適用されたかを示す区分"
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
      "description": "対象が内包する数理モデルまたは制御トポロジーの客観的・非宣伝的要約"
    }
  }
}
```

##### 1.2 サニタイズ済み参照ペイロード例（Public）
以下は TIER_1_REFERENCE（ $w_a = 1.0, w_b = 1.0$ ）の下で生成されたサニタイズ済みカタログエントリの例である[cite: 12]。Foundry Core 経由で配信される実運用フィードでは、独自キャリブレーション重みが適用され、時限的な公開遅延（エンバーゴ）が設定される[cite: 12]。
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
      "definition_snippet": "本稿では、制度的情報処理帯域と外部規制エントロピーの間に生じる構造的摩擦を Cognitive-Impedance-Mismatch として定義する。",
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
  "structural_hypothesis": "人口動態の縮小現象を、閉鎖された制度ネットワーク内における熱力学的エントロピー散逸と通信インピーダンス不整合として定式化した分散台帳仕様草案。"
}
```

> **例示値は記録された形では再現できない:** `ore_score: 0.874` は上記フィールドからは再計算できない。[01_pipeline_math.ja.md](./01_pipeline_math.ja.md) 第4.3節の Ore Score 式では $3.42 \times 0.85 \times \ln(1 + 26.5) \approx 9.634$ となるため、$G_{\text{topo}} = 1$ と仮定すれば $0.874$ は $P_{\text{dup}} \approx 0.909$ を含意する。$G_{\text{topo}}$ も $P_{\text{dup}}$ も本スキーマのフィールドではなく、`sri_score: 3.42` も同文書第4.1節で定義されるトークン比率の尺度を超えている。スキーマに不足入力が記録され、SRI の尺度が決定されるまでは、このペイロード（および `examples/sample_catalog_entry.json` の同一値）は形状の例示としてのみ扱い、検証済みのスコア計算として扱ってはならない。


##### 1.3 スコアリング束縛と閾値開示（第4弾(A)）[Defined format] [Not implemented registry]

スキーマv1.1は全カタログ項目に `scoring_binding`（語彙表版＋ハッシュ、スコアラー・コード版ハッシュ、コーパス・スナップショット・ハッシュ）と `component_scores`（SRI／同型性／Gの内訳開示）を必須とし、スコアをそれを生んだ正確なスコアラーとコーパスへ束縛する。ゲート閾値の公開可否は**ここでは決定しない**。`threshold_disclosure` が項目ごとに選択を記録し、帰結は次の通り: `published`（公開層の参照重み1.0という現行方針と整合）は順位付けを再計算可能にする。同型性計算が定義されれば [Publicly reproducible]。`bound_non_public` は `calibration_binding` エンベロープを必須とし、順位付けの格付けは [Bound but non-public]、すなわち第三者は順位付けを再現できず、提示ではその旨を明記しなければならない。旧v1.0項目は束縛を持たず、スコアリング同一性は [Unverified]。

---

#### 2. 非社交的構造復元レビュー（Non-Social Structural Review）プロトコル

##### 2.1 コンタクト・ボトルネック（敵対的社交拒絶）
[仮説] 高 SRI・極低露出（Stars <= 5）で複数年にわたり単身でコミットを継続する設計者の一部は、商業的営業・社交的ネットワーキング・無遠慮な賞賛に対して否定的に反応し、場合によってはリポジトリを削除する可能性がある、という仮説を置く。本仕様にはその出典・標本・測定は示されておらず、これは以下の接触形式の動機となる未検証の前提であって、確立した実証的知見ではない。

##### 2.2 報酬としての「高解像度デシリアライズ」
[仮説] 本プロトコルは、そうした設計者が感情的な称賛や金銭的な値踏みよりも、**高解像度な構造的デシリアライズ（復元）**――自身がコードと文書にエンコードした状態遷移機械、境界条件、および敵対的前提が外部観測者によって歪みなく再展開されたという客観的事実――を評価する可能性があると仮定する。これは未検証であり、個人の選好は一様ではないため決めつけてはならない。

##### 2.3 必須レビュー出力フォーマット
リポジトリの Issue、Pull Request、または暗号メールを通じて初回接触を行う際、DEEP-SONAR Protocol を実装するシステムは、2.4節の同意・頻度・停止条件に従ったうえで、商業的・評価的・社交的修飾を剥ぎ取り、以下の **4部構成・構造復元レポート** を出力すべきである。
```text
======================================================================
[DEEP-SONAR STRUCTURAL RECONSTRUCTION REPORT]
Target Artifact : <artifact_id>
Protocol Ref    : DEEP-SONAR-02 (Non-Social Review Spec)
======================================================================

1. SYSTEM TOPOLOGY RECONSTRUCTION
   - Core State Transition: <入力から不変条件を経て出力へ至る形式的写像>
   - Boundary Exclusions  : <意図的に切り捨てられた変数・前提条件の特定>

2. INFERRED ADVERSARIAL AXIOMS
   - Threat Model         : <想定されている敵対的参加者または最悪破綻シナリオ>
   - Dissipation Mechanism: <攻撃コスト・エントロピー・損失を吸収・排熱する機構>

3. MECHANISTIC STRENGTHS (NON-EVALUATIVE)
   - <特定のモジュール・数式が局所的破綻の全体波及を防いでいる工学的機序>

4. DETECTED STRUCTURAL BLIND SPOTS / OPEN BOUNDARIES
   - <現行仕様において未定義のまま残されている極限条件・スケーリング境界>
======================================================================
```

##### 2.4 運用上の制約条件
* **賞賛語・勧誘語の禁止** : 自動および半自動のレビュー出力において、「素晴らしい（impressive）」「革新的（revolutionary）」「事業機会（opportunity）」「投資（investment）」等の情緒的・商業的語彙の使用を禁止する[cite: 12]。
* **同意・頻度・停止条件** : 接触は著者がその目的で公開している経路のみを用いること。著者／リポジトリあたり未承諾の初回接触は最大1回までとし、返信がなければ追送しないこと。拒否、オプトアウト、ブロック、削除の兆候があれば即時かつ恒久的に停止すること。レート制限、ブロック、プラットフォーム規約を回避しないこと。これらは実装者向けの運用規約であり、著者の行動に関する主張ではない。
* **公開カタログのエンバーゴ規定** : サイレント・アーキテクトを無秩序なスクレイピングから保護し、非対称探査の優位性を維持するため、公開される Public カタログのスナップショットではリアルタイムのリポジトリ識別子を伏せるか、[Foundry Core / Proprietary Calibration] が管理する遅延公開ウィンドウを適用する[cite: 12]。