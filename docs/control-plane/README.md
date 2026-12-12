# J-SIX Hub（構想）

**Author**: H.Sekita | **状態**: 構想段階（本ディレクトリの構想・設計はすべて仮説であり、実装・実証されたものではない。別リポジトリの PoC の実装状況は「[関係するリポジトリ](#関係するリポジトリ)」を参照）。統制の方式を中央実行型から**提出・照合型**に改めることを [ADR-0010](adr/0010-submission-and-verification.md) で提案中

J-SIX Hub は、J-SIX を大規模・複数チーム・複数ベンダーの案件に適用するための構想である。旧称は J-SIX Control Plane。
J-SIX 本体は、個人〜小規模チームが Claude Code Plugin として使う前提で設計されている。大規模案件では次の問題が起きると考えている。

- 開発者ごとに環境（CC・Plugin・CLAUDE.md・テンプレートの版数）がばらつく
- Skill の実行タイミングや Phase の順序が個人の判断に委ねられている
- 承認・レビュー・ゲート判定・証跡が各自の PC とリポジトリに散在し、横断的に見えない

## 一文定義

提出・照合型（[ADR-0010](adr/0010-submission-and-verification.md) で提案中）:

> 各組織が提出した成果物・検査結果・承認・来歴を、プロセス側の宣言に基づいて照合し、統制点ごとの判定と記録によって、複数チーム・複数ベンダーにまたがるプロセス適合性の説明と逸脱回収を支援する開発基盤の構想。

### 中央実行型の構想（ADR-0005）での一文定義

> J-SIX の工程と AI エージェントの実行を管理し、対象・版・証拠に基づくプロセス適合性の判断と、複数チーム・複数ベンダーにまたがる逸脱回収を支援する開発基盤の構想。

## 提出・照合型（ADR-0010 で提案中）

Hub は AI を実行せず、マージもしない。各組織は自分の環境（開発者のローカル、チームの CI、または任意の中央実行器）で作業し、成果物・検査結果・承認・来歴を提出する。Hub は、プロセス側の宣言（Hub-readiness HR-1〜12）に基づいてそれを照合し、3つの統制点（①取込、②工程遷移、③節目報告）で判定と記録を行う。中央実行は任意の強化機能（F18）とする。

```
[プロセス定義（型）・Program 定義・案件プロファイル]  ← プロセス側が宣言（HR-1〜12）
        │ 版を固定して取込
        ▼
[J-SIX Hub：照合と記録]
  ①取込の判定（required status check）／②工程遷移の記録／③節目報告（説明責任パック）
        ▲ 提出（成果物・検査結果・承認・来歴）
        │
[各組織の作業環境：ローカル・CI・任意の中央実行器（F18）]
        │
        ▼
[Git：正本]  ホスティングがマージする
```

詳細は [governance-concept.md](governance-concept.md) にまとめている。ADR-0010 が承認されるまでは、下記の中央実行型の構想（ADR-0005）が置換されたことを意味しない。

## 中央実行型の構想（ADR-0005）の3層構成

```
[J-SIX Hub：Control Plane]
  工程状態・ゲート・承認・証跡・Interface Contract・メトリクス
        │ タスク投入（Spec・CLAUDE.md・契約を添えて）
        ▼
[Execution Plane]
  タスクごとにコンテナ生成 → CC + J-SIX Plugin → TDD → 品質ゲート → PR → 破棄
        │
        ▼
[Git：正本]
  Spec / ADR / コード / テスト / 逆生成設計書
```

この図は複数主体への将来構想であり、現行の[リプレイ型サンプル](https://github.com/SeckeyJP/j-six-hub)は AI を起動しない。単一 PC 上で Hub がローカル CLI を投入する限定的 PoC は[ADR-0009](adr/0009-local-cli-execution-poc.md)に分ける。PoC は合成タスクに限った一部の機能を実装しているが（下記「関係するリポジトリ」）、実 CLI の接続は未実装で、中央実行の強制力を実証していない。

構想の詳細（課題、状態モデルとスイムレーン図、関連研究とポジショニング、仮説と評価計画、課題と制約）は [concept.md](concept.md) にまとめている。

## 決定事項と ADR

| # | 決定 | 記録 |
|---|---|---|
| D1 | 正本は Git。Hub は Git から再構築できる読み取りモデルだけを持つ | [ADR-0001](adr/0001-git-as-source-of-truth.md) |
| D2 | 差別化軸はプロセス適合性の統制（アクセス統制ではない） | [ADR-0002](adr/0002-process-conformance-as-differentiator.md) |
| D3 | J-SIX は Hub に依存しない。依存は Hub → J-SIX の一方向。Hub が所有する語彙は節目テンプレート・共通状態モデル・HR 宣言スキーマの3種に限り、J-SIX の定義を変更しない（第4項。[ADR-0010](adr/0010-submission-and-verification.md) とともに提案中） | [ADR-0003](adr/0003-dependency-direction-and-process-as-data.md) |
| D4 | プロセス定義をデータ化して J-SIX に置く（`process/jsix-process.yaml`） | [ADR-0003](adr/0003-dependency-direction-and-process-as-data.md) |
| D5 | サンプル環境は実行記録を再生するリプレイ型 | [ADR-0004](adr/0004-replay-sample-environment.md) |
| D6 | 逸脱の扱い（Phase 逆戻り、ゲート例外承認、エスカレーション、ローカル退避、Interface Contract 違反）を状態モデルに明示する | [concept.md §4.3](concept.md#43-逸脱と回収)、[`process/jsix-process.yaml`](../../process/jsix-process.yaml) の `deviations` |
| D7 | 将来構想の基本は CC ネイティブであり、モデル非依存性はプロセス定義の記述レベルで主張する。単一 PC の中央実行型 PoC に限り、run ごとに Codex CLI または Claude Code CLI の一方を選ぶ最小 adapter を認める。自動振分け・モデル間討論はしない。[ADR-0010](adr/0010-submission-and-verification.md) で変更を提案中（承認時は、CC ネイティブ実装を F18 でのみ再検討する） | [ADR-0009](adr/0009-local-cli-execution-poc.md)（PoC の限定例外） |
| D8 | 将来構想は中央実行を基本とし、ローカル CC への退避路を残す。ローカルの成果物は必ずゲートを再通過する。単一 PC 上の Hub 管理下 CLI 実行は退避ではなく中央実行の PoC 変種。[ADR-0010](adr/0010-submission-and-verification.md) で置換を提案中（承認時に D10 で置換する） | [ADR-0005](adr/0005-central-execution-with-local-fallback.md)、[ADR-0009](adr/0009-local-cli-execution-poc.md) |
| D9 | Hub 自体を J-SIX で開発し、その記録をケーススタディにする | 本表のみ。開発は [j-six-hub](https://github.com/SeckeyJP/j-six-hub) リポジトリで行う |
| D10 | （提案中）統制は提出・照合型とする。Hub は AI を実行せずマージもせず、提出された成果物・検査結果・承認・来歴を3つの統制点で照合・記録する。中央実行は任意の F18 とする | [ADR-0010](adr/0010-submission-and-verification.md)、[governance-concept.md](governance-concept.md) |

## 実行基盤の試作前に満たす条件（著者提案）

提出・照合型（D10、提案中）では、Hub の機能を段階導入（最小構成 → 境界構成 → 全構成）とし、各段の前提条件と保証範囲を [構想 §6.3](governance-concept.md#63-必須の前提条件非機能と段階導入) に置く。以下は中央実行型の構想（D8）での条件であり、提出・照合型での扱いは [構想 §8](governance-concept.md#8-中央実行型の構想との対応維持変更降格) に示す。

- [ADR-0006](adr/0006-trust-boundaries-and-policy.md)：主体別の権限、必須検査、方針変更と緊急失効
- [ADR-0007](adr/0007-execution-recovery.md)：実行要求の先行記録、結果不明時の照合と取消し
- [構想 §5.2](concept.md#52-interface-contract)：共通運営主体、証拠の開示範囲、利用者登録の責任

D2 は独自の認証基盤を作らないという位置付けであり、既存の認証・権限・Git 保護への依存はある。
これらの ADR は未実装の設計案であり、既存のリプレイが強制する機能ではない。

## 関係するリポジトリ

| リポジトリ | 置くもの |
|---|---|
| `SeckeyJP/j-six`（本リポジトリ） | 構想文書・ADR（本ディレクトリ）、プロセス定義 [`process/`](../../process/) |
| `SeckeyJP/j-six-hub` | リプレイ型サンプル Web アプリ（https://seckeyjp.github.io/j-six-hub/ ）、リプレイ用イベントデータ（MIT）。単一 PC の中央実行 PoC（`scripts/poc/` の実装とテスト、`docs/specs/` の要求・設計 Spec） |

`j-six-hub` のローカル中央実行 PoC（[ADR-0009](adr/0009-local-cli-execution-poc.md)）は、公開リプレイとは別の仕様である。同リポジトリの [README](https://github.com/SeckeyJP/j-six-hub/blob/d983a333e327d7535da946538cad23a86ef2c641/README.md)（2026-12-09 確認）によれば、固定 process・非公開 Git 台帳・成果物照合と、Phase 0〜6 の合成案件 dry run を行う localhost 開発者画面／中央監視／書込 API を実装している。P4 の候補生成は固定 fake adapter で、実 Codex／Claude Code CLI の接続は未実装、中央実行の強制力は実証していない。同 README は提出・照合型を提案中の構想として説明し、PoC は F18 を試すもので、その継続・縮小・中止は未決としている。公開リプレイの画面の説明は中央実行型の時期（2026-09）のままである。D10（提案中）では、この PoC を F18 の検証として位置づける。公開 Pages のリプレイが実行器に変わったことを意味しない。提出・照合型の Hub は未実装である。

## 判定条件の具体化

[実行・判定契約](execution-contract.md)、[証跡署名の設計候補](adr/0008-evidence-envelope.md)、[合成判定シナリオ](decision-scenarios.md)を追加した。いずれも中央実行型の構想（D8）を前提に書いたもので、提出・照合型での扱いは [構想 §8](governance-concept.md#8-中央実行型の構想との対応維持変更降格) に示す。実行基盤では未実装・未検証。企業の実PJ適用は現段階の対象外で、ローカル/合成検証の準備資料として扱う。
