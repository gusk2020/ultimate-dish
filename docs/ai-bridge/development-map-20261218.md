# AI開発マップ（2026-12-18 / ラウンド game-maintenance-20261218-01）

> 中央受付 gusk2020/ai-work-bridge の Issue #11 による読み取り点検の結果。**このファイルだけが追加物**で、ゲームコード・設定・セーブ・公開版は変更していない。
> 事実＝実際に確認した内容、疑い／提案＝未検証の推測として区別する。トークン削減などの効果は**実測していないため断定しない**。

## 次のAIが最初に読む最小情報
- 既定ブランチ `main` @ `4de7ead`（2026-10-11, PR #11 Phase 11: 役割純化・鑑定・ルーチン・遠征 を取り込み）。タイトル: Catenary Devourers & Delicacies。React 18 + Vite + Tailwind。
- 未マージ: PR #13（fix/issue-12-pages-job-permissions, 非Draft, +15/-7, 1ファイル, Pagesの権限をdeployジョブに限定）。#14 は中央受付の試験PR。
- `phase2〜phase11` ブランチは各フェーズの履歴。削除不可。

## 所在と参照優先順
1. `README.md`（動かし方・構成表）→ `src/data/`（食材・調理法・クエスト）→ `src/game/{cooking,evaluation,quest}/` → `src/state/`（単一ストア）→ `src/pages`, `src/components`
2. `src/services/` は文章・画像生成のmock層（AI接続時はここだけ差し替え）。
3. テスト: `npm test`（vitest）。`src/` 内に11件のテストファイル。ビルド: `npm run build`（`tsc -b && vite build`）。

## 保護すべきもの
- `pages.yml` が main push で公開。`ci.yml` は PR と main push で実行（最新CIは 4de7ead で success）。
- **セーブ**: README では状態はメモリのみで再読込で消える設計。永続セーブ未実装と読めるが、コード全体は**未確認**。

## リスク・推奨
- 事実: PR #13 が未マージで、Pagesの権限が広いまま（セキュリティ上の改善）。マージはユーザー判断（本ラウンド未実施）。
- 提案: `docs/` が無いため、フェーズごとの仕様は README の設計メモに集約されている。次の大改修前に仕様文書を `docs/` に分けると再読込が減る可能性（未測定）。

## 計測の可否
- CI結果はAPIで取得可能。ゲーム内の性能・保存復元は該当機能が未実装のため対象外。

## 中央受付への参照
- 受付: https://github.com/gusk2020/ai-work-bridge （`docs/ROUTING-AND-SAFETY.md`、`docs/EXECUTION-METRICS.md`）
- 作業は ChatGPT での明示GO → 受付Issue → `ai-bridge-go` ラベル1回 → Claude 1回実行 → 最終コメント1件、の一往復。マージ・公開・削除・課金は個別承認が必要。

## 計測
- 本点検での使用量・トークン・費用は取得手段がなく**不明**（0ではない）。所要時間は受付Issueの最終コメントを参照。
