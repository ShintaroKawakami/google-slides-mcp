<!-- agents-md-card:start -->
### CARD: gbrain-recall — My GBrainで必要なsourceを読む
- **いつ**: 毎回の応答前。相談・直し・判断は下表の追加確認も行う
- **何を**: My GBrainから判断軸 `shintaro-gbrain` と技術 `tech-gbrain-shared` を読む。会社 `jtt-gbrain` は許可・取得可能なら追加。接続選択とsource指定は `.claude/skills/agentmemory-routing/SKILL.md`（HUB正本: `skills/agentmemory-routing/SKILL.md`） に従う
- **できた状態**: `AVAILABLE` を確認した該当 brain を読んでから応答している（未確認・runtime unavailable は停止案内）
- **詳細**: `.claude/rules/general/gbrain-recall.md`
<!-- agents-md-card:end -->

# G-Brain リコール層（会話中の「読む側」発火条件）

制定経緯（CaD）: `~/business/AGENT-HUB/docs/architecture/rules-general-cad-archive.md`「gbrain-recall.md からの移設」節を参照。

## 0. scope 宣言（重複防止・複製しない）

本ルールは **非 plan の日常会話における「読む側」の発火条件だけ** を定義する。以下は別の正本が担当し、
本ルールでは内容を複製しない（G-Brain ハーネス設計仕様書 D9 役割分担表）:

| 責務 | 正本（変更しない・本ルールは複製しない） |
|------|------|
| plan 入口の preflight（読む） | `skills/plan-approval/plan-commitment-registry.yaml` seq 0.1 / 0.15 |
| 保存先の3層判断（書く） | `.claude/skills/agentmemory-routing/SKILL.md`（HUB正本: `skills/agentmemory-routing/SKILL.md`） + `agent-memory/registry/placement-policy.md` |
| put_page の安全手順・承認ゲート・合図式保存 | `skills/shintaro-gbrain/SKILL.md` |
| closeout 時の GBrain 候補承認キュー | `skills/handover-manual/SKILL.md`（合図式＝会話中の即時承認、closeout＝session 末の候補提示で別物） |
| auto-memory の参照 | `.claude/rules/general/memory-lookups.md`（相互参照のみ、内容は複製しない） |
| 敵対的レビュー手順（business） | `skills/adversarial-review/references/business-review.md` |

## 1. 発火条件表

毎回、応答前に共通の brain-first に従い My GBrain を確認する。相談・直し・判断では、下表の必要な情報源のうち未確認のものを追加で検索する。

| 発話・作業の性質 | 検索する先 | 例 |
|---|---|---|
| 相談・直し・判断（意見・修正方針） | My GBrainで **source `shintaro-gbrain` と `tech-gbrain-shared` の両方**（必須）＋ `jtt-gbrain` が許可・取得可能なら追加で | 「どう思う？」「直して」「修正して」「どうすれば」「どういう風に」 |
| バグ修正・障害調査・回帰の原因特定（上記に当たらない純粋な調査） | My GBrainでsource `tech-gbrain-shared` | 「〇〇が直らない」「なぜこのエラーが出るか」「前も似た不具合あったはず」 |
| 経営相談・戦略・クレーム対応・売上・オペレーション改善（上記に当たらない） | My GBrainでsource `shintaro-gbrain`（判断軸）＋ `jtt-gbrain`（会社の事実）が許可・取得可能なら両方 | 「この施策の戦略は」「クレームにどう対応すべきか」「売上を改善したい」 |
| 会社そのものの事実（誰が・どの取引先・何が動いているか） | My GBrainでsource `jtt-gbrain` | 「この件は誰の担当だっけ」「あの取引先との経緯は」「今どのPJが動いてる」 |
| 作業再開・引き継ぎ・「あの続き」 | `agentmemory`（continuation） | 「〇〇の続き」「前回どこまでやったか」 |

上表の「例」は説明用。hook（gbrain-recall-preflight）が実際に照合する発火語の正本は AGENT-HUB `hook-library/lib/gbrain-recall-policy.json` で、語の追加・変更はそこへ行う（本ファイルとスクリプトへ複製しない。2026-09-08 Policy as Code）。

3つの脳の切り分けは「その記述は誰／何がいなくなったら成立しなくなるか」で決める。

- `shintaro-gbrain` — 伸太郎さんが**別の会社を経営していても**まだ正しい（判断軸・好み）
- `jtt-gbrain` — **株式会社ジェイティティが無くなったら**意味を失う（人・取引先・PJ・会社としての戦略）
- `tech-gbrain-shared` — **JTT と無関係のどのプロジェクトでも**使える（技術の知見）

相手・送信先・権限が不明なら操作を止める。承認範囲内で戻せる内部作業だけ、前提を明記して進める。

## 1-bis. 接続の可用性とsource確認の境界

<!-- [2026-10-04][fix] 本人指定でMy GBrainを共通入口にする。旧2接続の必須化は廃止し、必要sourceの読取は保つ。 -->

My GBrainの可用性は `.claude/rules/general/tool-availability-resolution.md` の証拠順序とstatusで判定する。
読む入口は `my-gbrain`。旧接続 `tech-gbrain` / `shintaro-gbrain` は退役済み。`jtt-gbrain` は会社の記録の書き込み口として全PJ共通の接続に残す（読むのはMy GBrain）。
接続・sourceの選び方は `.claude/skills/agentmemory-routing/SKILL.md`（HUB正本: `skills/agentmemory-routing/SKILL.md`） の共通入口に従う。

相談・直し・判断で必須なのは、source `shintaro-gbrain` と `tech-gbrain-shared` の根拠確認。
旧接続の存在を条件とせず、`my-gbrain` の中で許可sourceを指定して読み、返却sourceを照合する。全sourceの上位検索に片方が出なかっただけで、両方を確認済みとしない。

- `AVAILABLE`: 認可された必要sourceを読んでから応答する。同じ根拠は別接続で読み直さない。
- `RUNTIME_UNAVAILABLE`: 読めない内容を推測で補わず、復旧を案内する。
- `NOT_SELECTED` / `UNPROVEN`: 未配布環境なら許可済みlegacy readの条件を確認する。読める経路が確認できるまで検索済みとしない。

会社source `jtt-gbrain` は許可・取得可能なら追加で読む。未許可・未取得ならその不足を一言添える。
会社の根拠が必要な判断を、個人sourceの推測で代用しない。読取不足を権限追加や別sourceへの保存で回避しない。

## 2. 検索実行の判断はモデル側に残す

本ルールは「検索しに行くべきタイミング」を定義するだけで、検索実行を強制する hook ではない。
`hook-library` の UserPromptSubmit hook（`gbrain-recall-preflight`）は軽量キーワード検知による
短いリマインドだけを担い、実際に検索するかどうかの判断はモデル自身が行う（仕様書 D6）。

## 3. 関連

- 手順・落とし穴の詳細: `skills/shintaro-gbrain/SKILL.md`
- 保存先判断の詳細: `.claude/skills/agentmemory-routing/SKILL.md`（HUB正本: `skills/agentmemory-routing/SKILL.md`）
- 仕様書: `claude-plans/2026-08-04-jtt-gbrain-harness-spec.md`（D6 / D9）

---

**追記ルール: 実測事例・長文詳細・制定経緯は `docs/architecture/rules-general-cad-archive.md` へ書き、本ルールには義務・トリガー・禁止事項だけ足す（再肥大化防止）。**
