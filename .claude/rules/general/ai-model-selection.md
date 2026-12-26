---
description: AI モデル選定指標
paths:
  - "registries/harness-manifest.yaml"
  - "agents.yaml"
  - "skills/agent-dispatch/**"
  - "tools/ai-worker-mcp/**"
  - ".claude/rules/general/ai-model-selection.md"
---

<!-- [2026-11-10][fix]
背景: 伸太郎さん 2026-11-10「Fable 5.2 にともなってプロンプトの修正が必要」。承認済みプランの質問 delegate は A。
  公式ガイド: 委譲を促す常設の文があると Fable 5.2 は進んで委譲し、費用が増える。費用を先に書いた説明で委譲は約3分の1減った。
  守る決まり: まとまった実装・並列・大量読みの委譲と、モデルの割り振り（agents.yaml）は変えない。Sol など実装禁止のモデルは従来どおり。
  他案不採用: 合図を消す案は、大きな実装を本体が抱えて使用量が増えるため不採用。行数で判定する仕組みの新設は、数え方の分岐を増やすだけなので不採用。
対応: 「境界」段落と Fable 使用条件に「1ファイル・数行の直しは PM 役が直接やってよい」を追記（中身の正本は agents.yaml small_direct_edit。ここへは複製しない）。
-->

<!-- [2026-07-18][fix]
背景:
  - ユーザー依頼意図: 常駐ルールを短くしても、Codex effort 方針を変えた理由と旧判断を追跡できる状態を保つ。
  - 守るべき業務ルール: `high` は「Codexで実装」の既定に限り、軽微タスクは `medium`、レビューは codex-review、`xhigh` はユーザー明示時だけにする。
  - 他案不採用理由: 旧既定 `medium` へ一律に戻す案は新しい実測を反映できず、長い実測ログを常駐ルールへ戻す案はコンテキストを再肥大化させるため不採用。
対応: 判断理由だけを CaD に残し、詳細な実測ログは agent-dispatch references を正本とする。
-->

# AI モデル選定指標（CodeBar残量バランス / GPT-6 / GLM 5.3 / Kimi K3.1 Pro）

全 PJ 共通。コード実装をAIエージェントに任せる際の初期ヒューリスティック。

> ⚠️ これは**法則ではなく初期判断**。母数が小さい（初期 n=4 + 追加観測・人が見ながら実行）。矛盾する観測が出たら現状を優先し、実測ログ（references）を更新すること。

---

## 0-bis. Codex 指名時の固定ルール

- **`codexで実装` / `Codexで実装` / `codex実装` / `Codex実装`** と言われた時だけ、Codex 実装として扱う。
- Codex 実装は `agents.yaml#worker_delegation.codex_model_routing` で **Codexの台帳既定**（無効時は該当 role の fallback_catalog_entry）に解決する。作業量・難度に応じて **medium / high / xhigh / max** を使い分ける（既定 max）。PM・レビュー専用モデルを実装に使わない。旧世代と Spark は実装候補にしない。
- Codex の敵対的レビューは `agents.yaml#task_routing.adversarial_review` を参照する。同項の catalog_entry と codex_default_effort を使い、難度に応じて codex_difficult_efforts から選ぶ。
- Codex の Fast は **明示指定時だけ**許可する。自動選択では標準速度を使う。
- 週次枠は10%を予備として残す。上限到達、残量不明、古い計測値では Codex 実装を停止し、別の利用可能な provider を選ぶ。
- モデルを更新するときは `agents.yaml` の catalog entry と役割参照だけを変更する。コードやこのルールへ runtime ID を追加しない。
- **「実装」だけでは Codex 固定にしない**。Cursor / Kimi / GLM / Claude / Codex のどれで進めるかを文脈で判断し、不明なら確認する。
- **「レビュー」または「codexでレビュー」** は既存の `codex-review` 導線を使う。実装の役割選択へ巻き込まない。

---

## 4. 使い分けガイド（第一候補）

<!-- [2026-08-08][feat] ctx-slim 柱3: AI worker 委譲の既定化
背景:
  - ユーザー依頼意図: $200 プラン上限対策として Claude 本体のトークン消費を抑えるため、実装・大量読みを
    AI worker へ寄せる運用を既定化する（ctx-slim プラン承認済み・2026-08-08）。大量読みの第一候補は
    伸太郎殿の指名により Kimi 長大 context 系とする（2026-10-24 時点の現行は K3.1 Pro。
    「Fable の蒸留」説は未確認情報のため根拠にしない）。
  - 守るべき業務ルール: モデル実名・context 上限値をここへハードコードしない（agents.yaml の
    kimi_model_routing を実行時参照）。ガバナンス領域（.claude/ hook 等）は worker が編集できないため
    従来どおり Claude が担う。
  - 他案不採用理由: 専用ルール新設は常時ロード量を増やし ctx-slim の目的に反するため不採用。既存 §4 への
    追記に留める。委譲手順の複製も skills/agent-dispatch との二重管理になるため不採用。
[2026-08-08][feat] 境界行を追記（worker-speed プラン B）。実測（job 8714b5dc）で小タスクの往復コストが
  実装時間を上回る事例が出たため、既定の適用範囲を1行で明示する。閾値・手順の詳細は skills/agent-dispatch
  が正本（ここへ複製しない）。専用ルール新設は ctx-slim に反するため不採用。
[2026-10-09][feat] 実装サブエージェント（Haiku / Luna / Sonnet）と effort 使い分け方針の反映。
  Claude Code 実装サブエージェントは Haiku（現行 5.5・可変・既定 medium）を主力とし、大規模・難所は Sonnet（既定 high）。
  Codex 実装サブエージェントは Luna（既定 max）。作業量や難度に応じて medium / high / xhigh / max を使い分ける。
[2026-10-27][feat] Codex 実装の第一候補を GPT-6.1 Terra へ（伸太郎さん 2026-10-27「terra 6.1 を luna よりも優先」）。
  Luna は agents.yaml の fallback_catalog_entry に残す（切替は旧経路を残す原則）。runtime ID は agents.yaml だけに書く。
  Kimi の古い記述（K3 は敵対的レビュー用）は 2026-10-13 の Sol 固定化に合わせて直した。
-->

**既定（2026-08-08 ctx-slim）**: 実装・大量読み（リポ横断の読み込み・大規模ファイル調査）は AI worker への委譲を既定とし、Claude（PM）は設計・検証・統括に徹する。大量読みの第一候補は **Kimi（現行 K3.1 Pro・1M）**（長大 context 対応。選択条件・上限は `agents.yaml` の `kimi_model_routing` を正本とする）。目的: Claude 本体のクレジット消費を抑える（ガバナンス領域 `.claude/` `hook` 等は worker 編集不可のため従来どおり Claude が担う）。

**境界（2026-08-08・2026-10-09 改定）**: 1ファイル・数行の直しは Claude の PM 役（Fable など）が直接やってよい（正本は `agents.yaml` の `task_routing.fable_usage_policy.small_direct_edit`。Sol など実装禁止のモデルは対象外）。それより大きい小実装（見積り10分未満）とガバナンス領域（`.claude/` `hook` 等の worker 編集不可領域）のまとまった実装はサブエージェント内製、大タスク・並列・大量読みは worker（判定手順は `skills/agent-dispatch` が正本）。Claude Code の実装サブエージェントは **Haiku（現行 5.5・可変・既定 medium）** を主力とし、大規模・高難度・複数ファイルは **Sonnet（既定 high）** を使う。Codex の実装サブエージェントは **Codexの台帳既定（既定 max・fallback Luna）**。どちらも作業量・難度に応じて **medium / high / xhigh / max** を使い分ける。

<!-- [2026-12-03][feat]
背景: 伸太郎さん 2026-12-03 の依頼と回答。AI Worker の担当に Devin（SWE-2.1）を加える。
  守るべき業務ルール: Devin は前払いの残高を自動で使い続けるため、残量が測れて上限未満の時だけ使う。
  他案不採用: 名指しの時だけ使う案（2026-11-21）は、2026-12-03 の本人回答「自動の振り分けにも入れる」で改めた。
対応: 職人の並びに Devin を足し、残量の条件を1行で書いた。任せ方の正本は agent-dispatch。
-->
**三役の呼称**: 監督=Claude / Codex / Cursor（PM クライアント）／参謀=Kimi（現行 K3.1 Pro）／職人=CodeBar残量と task fit で配分する Codexの台帳既定（量に応じ medium〜max）・Kimi K3.1 Pro・GLM 5.3 系・Gemini Flash High・Devin（モデルと強さは台帳を参照）。Kimi K2.8 Preview・K3 は明示指定の互換経路で、実装のfallbackにはしない（敵対的レビューの担当は台帳を参照）。OpenCode GoはAI Worker候補から除外する。現行モデルと経路の正本は `agents.yaml#model_catalog` と `worker_delegation`。Devin の起動の条件と、追加利用を止める設定・任せ方は `skills/agent-dispatch/references/ai-worker-routing.md` を参照。

**Fable 使用条件（2026-08-11・ctx-save）**: Fable は難所（設計・承認判断／原因不明バグの診断／ガバナンス領域編集）限定。調査・大量読み・軽作業は使わない（1ファイル・数行の直しは除く）。重い調査が主目的のセッションは、セッションモデル自体を Sonnet 既定で開始する（第二弾 2026-08-11）。正本・境界の全文は `agents.yaml` の `task_routing.fable_usage_policy`（`session_model_default` 含む）を参照（複製しない）。

<!-- [2026-09-03][feat]
背景:
  - ユーザー依頼意図: 調査・監査を含むサブエージェントの節約時切替を共通化する。
  - 守るべき業務ルール: `agents.yaml#subagent_routing` を唯一の役割別正本とし、OpenCode GoはAI Workerで使わない。
  - 他案不採用理由: 本ruleへ固定モデルやfallback順を重複記載する案は世代交代時にドリフトするため不採用。
対応: role resolverを必須化し、固定モデル指定の旧規約を置き換える。
-->

**調査・監査系サブエージェントへ委譲する時の規約**: `scripts/resolve-subagent.py <role>` で `agents.yaml#subagent_routing` を解決する。候補順を本ruleへ複製しない。image / stitch はSonnet内製を維持し、AI Workerでは `ocg` / `opencode-go/*` を使わない。

| タスク種別 | 第一候補 | 理由 |
|-----------|---------|------|
| 仕様が明確・クリーンさ重視・UI/結線・お手本コード | **CodeBar残量が多い高品質候補（GLM / Codexの台帳既定 / Kimi K3.1 Pro / Gemini High）** | 固定 provider に寄せず、残量と task fit の同じ品質帯から選ぶ |
| 通常の実装 / DB・認証・本番・横断 | **CodeBar残量が多い高品質候補** | 明示の安全条件・難度条件を残量加点で覆さない |
| 小〜中の明確な実装 | **Codexの台帳既定 または残量に余裕のある Kimi K3.1 Pro / GLM / Gemini High** | Codex 実装は台帳の実装モデル（fallbackも台帳参照）・effort max。Kimi 実装はK3.1 Pro |
| 難所・広域変更 | **同じ実装候補から task fit で選ぶ** | PM・レビュー専用モデルを実装に使わない。Codex実装時は台帳の実装モデル（fallbackも台帳参照）・effort max |
| 複雑バックエンド・高品質候補の枯渇時 | **役割resolverが返す利用可能候補** | `agents.yaml#subagent_routing` の順序に従う |
| 巨大 context の読み込み・リポ横断調査 | **Kimi K3.1 Pro**（参謀。実装で選ばれた場合も同じ高品質枠） | 1M context 対応。用途に応じて参謀と職人を分ける |

### CodeBar残量バランス（自動選定の共通ルール）

`agents.yaml.worker_delegation.usage_balance` を正本とする。`get_worker_capabilities(include_usage: true)` で CodeBar の使用済み割合を確認し、残量が多い高品質 routeへ配分する。task fit、明示 provider、難所・安全条件、hard limit は残量加点より優先する。stale / future / unknown の計測値は自動バランスへ使わない。OpenCode GoはAI Worker候補から除外する。

### Kimi 内モデル選択（決定論的）

`agents.yaml.worker_delegation.kimi_model_routing` を正本とする。Kimi 実装は K3.1 Pro（long-context も同じモデル。K2.8 Preview は明示指定の互換経路）を使う。敵対的レビューは `agents.yaml#task_routing.adversarial_review` を参照。K2.8 Preview・K3 を実装へ自動投入しない。経路の互換性と現在の CLI 版を実測できていない時は、利用可能と見なさない。

- 長大 context 条件: `requires_long_context=true`、推定contextが既定モデルの13/16（1Mなら約852K token）超、または推定不能かつraw UTF-8が既定モデルcontextの2倍超。閾値は catalog `context_window` から計算する（`agents.yaml` が正本）。
- K3.1 Pro: 上限1,048,576 token、effort `low` / `high` / `max` を `kimi_variant` で指定可（既定 `high`）。K2.8 Preview も同じ上限・effort。
- 選定結果: `reason_code` / `selected_model` / `estimated_context` / `fallback_reason` を必ず残す。
- モデル切替: 新sessionを開始し、必要情報の要約だけを渡す。履歴を丸ごと移送しない。

GLM 5.3 の reasoning_effort は low / high / max（thinking 無効化は不可。コーディング既定は max。low / high は明示指定時のみ。他の値はルーティングのバリデーションで拒否される）。母数は n=4 の初期観測であり法則ではない（冒頭⚠️参照）。

---

## 5. 運用上の必須ガード（モデルの弱点を相殺する）

<!-- [2026-11-04][fix] Issue #1204
背景:
  - ユーザー依頼意図: ai-worker 委譲で「これを入れると壊れる」と書かれていた CaD 警告コメントと
    `eslint-disable-next-line` 行を、worker が「不要な抑制」とみなして削除し、依存配列を変えて
    不具合を戻した後退（jtt-system 小判ねこ R18・店舗切替不能）の再発を防ぎたい。
  - 守るべき業務ルール: `eslint-disable` 行と直上/直下の理由説明（警告）は機械的 lint 修正の
    対象外。外す判断にはルール名と理由の読み取りが必須で、外した理由は summary に明記する。
    依存配列の変更は意味論の変更であり「機械的な lint 修正」ではない。
  - 他案不採用理由: `tools/ai-worker-mcp` の sharedQualityRules（worker 既定プロンプトへの
    機械焼き込み）に同文を足す案は、Issue の改善案1「§5 に1行足すのが最小コスト」および
    「正本は1か所・写しは生成/配布で揃える」方針のスコープ外のため不採用（恒久化は別 Issue 候補）。
    completion gate での diff 検査（改善案2）も本変更の範囲外。
対応: §5 の必須ガードへ「eslint-disable と警告コメントの取り扱い」1項目を追加した。
-->

- **完了の定義を検証可能に**（Kimi の過大申告対策）: 「スクショは git にコミット」「テストは緑のログを示す」等、"やったと言うだけ"を許さない。
- **スコープを超えるなを明示**（Kimi の過剰実装対策）: 「指定範囲のみ。追加の堅牢化は別 PR」。
- **長時間タスクは声がけ / 自動継続**（GLM の停滞対策）。
- **リポの前提を渡す**（GLM の取り違え対策）: 言語・パッケージ管理の前提を明記。
- **既存 CaD コメント規約に倣わせる**: 新規関数・ブロック追加時は対象ファイルの既存様式（日付・種別・背景3点）に倣うと明記する。
- **`eslint-disable` コメントと、その直上/直下の理由説明（「これを入れると壊れる」等の警告）は、ルール名と理由を読んだうえでしか外さない**: 外す場合は外した理由を summary に書く（依存配列の変更は意味論の変更であり、機械的な lint 修正ではない）。

---

## 6. 候補提案とディスパッチ

実装委譲・並列実装の話題が出たら §4 を根拠に「GLM 5.3 向き / Kimi向き」を 1 行理由つきで先に提案し、Kimi 実装は K3.1 Pro を選ぶ。ディスパッチ実行は `agent-dispatch` スキルへ（未導入環境では §4・§5 のみ使う）。役割分担: 方針選定・委譲・進捗確認・結果回収 = Claude / Codex。実行は `agents.yaml` の有効 provider だけを AI Worker MCP 経由で行う。プロンプトには §5 の必須ガードを必ず織り込む。

詳細手順は `skills/agent-dispatch/` を参照（本ルールは方針、skill は手順＝DRY）。

<!-- [2026-08-13][fix]
背景:
  - ユーザー依頼意図: 2026-08-13 に AI Worker MCP へ provider:"auto" で委譲したところ、codexbar 実測で
    glm/ocg/kimi/antigravity の4ルートが ok（残量あり）だったにも関わらず、auto ルーターが unknown 判定の
    opencode/latest ルートを選び、さらに agents.yaml の model_catalog に存在しない model_id
    （opencode-go/kimi-k3）で起動し、629秒間ハートビートゼロ・0行編集のまま沈黙死した
    （job_id 59003758-c6b7-4cb3-af0a-5470685ed4ef）。同一経路の失敗は課題 #74（empty_diff）に続く再発であり、
    根本原因は委譲前に既存ツール `get_worker_capabilities` を呼ばず auto 任せにした PM 側の運用だった。
  - 守るべき業務ルール: `plan-commitment-tracking.md` §3「AI worker 摩擦は観測＝即発火（正本修正）」。
    委譲前 preflight は既存 MCP ツールを使うだけで防げる摩擦であり、義務化しないと再発する。
  - 他案不採用理由:
    1) auto ルーター側だけを直す案は tools/ai-worker-mcp/ のコード修正が別タスク範囲であり、
       本追記は PM 側の運用義務（rule）を先に固定する目的のため不採用（別タスクで扱う）。
    2) 手順を skill 側だけに書いてルールへ書かない案は、義務が「常時ロードされるルール」に無いと
       auto 任せの再発を防げないため不採用（義務はルール、手順は skill の二段構えを維持）。
対応: 委譲前 preflight（get_worker_capabilities 必須化・unknown ルート不採用・台帳外モデル禁止・
  2分ハートビート早期見切り）を全PJ共通の義務として追記した。
-->

**委譲前 preflight を必須にする（2026-08-13）**: AI Worker MCP へ委譲する前に必ず `get_worker_capabilities`（`include_usage: true`）を呼び、`state: ok` のルートから **provider を明示指名**する。`provider: "auto"` 任せを既定にしない。

- **`unknown` を「使える」と見なさない**: 残量が `unknown` のルートは、`ok` のルートが 1 つでも存在する限り選ばない。
- **台帳に無いモデルを使わない**: `agents.yaml` の `model_catalog` に `availability: verified` として存在しない model_id では委譲しない。
- **早期見切り**: 委譲後 2 分でハートビート（最初の意味のある出力）が無ければ、stale 判定を待たずキャンセルして別ルートへ振る。
- 上記は**全 PJ 共通**の義務であり、対象 PJ を限定しない。

詳細手順（preflight の呼び出し順・2分ハートビート確認手順）は `skills/agent-dispatch/SKILL.md` を参照（本ルールは義務、skill は手順＝DRY）。

---

## 8. 関連

- `skills/agent-dispatch/` — `agents.yaml` と AI Worker MCP を使う worker 委譲手順（本ルールの実行系）
- `skills/kimi-sync/` — Kimi CLI のPJアタッチ（`sync-kimi-from-cc.py`）
- `.claude/rules/general/response-style.md` — 出力簡潔性
- `.claude/rules/general/visual-progress-map.md` — 進捗可視化
- `dotfiles/kimi/config.toml.base` — Kimi Code CLI の loop/permission 既定（`max_steps_per_turn` 等）
- 実測ログ・スコアカード・OpenCode Go 選定指標の全文: `<AGENT-HUB>/skills/agent-dispatch/references/model-selection-evidence.md`

`<AGENT-HUB>` は中央ハブrepoのルートを表す（標準配置は `~/business/AGENT-HUB`、別環境では実際の配置先）。

**追記ルール: 実測ログ・スコアカードは references（上記）へ追記し、本ルールには足さない（再肥大化防止）。**
