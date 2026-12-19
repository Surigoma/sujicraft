# Sujicraft

<img src="assets/branding/sujicraft-icon-joinery.png" alt="Sujicraft：コードの括弧と継ぎ手を組み合わせたアイコン" width="160" />

Sujicraft（スジクラフト）は、AIコーディングエージェント向けに、設計・実装・テスト設計・技術文書・コミットメッセージ・レビューの判断基準をまとめた個人用スキル集。「筋の通った」設計・実装・レビューを目指す。複数の実行環境で使える構成にし、会話と実例を通じて育てる。

Ponytailのように、作業ごとの具体的なルールは `skills/`、競合時の優先順位を含む共通の意思決定原則は `shared/` に置く。実行環境ごとのアダプターは必要最小限にする。

## 現在のスキル

- [engineering-design](skills/engineering-design/SKILL.md)：設計と変更計画
- [engineering-code](skills/engineering-code/SKILL.md)：実装時の判断と進め方
- [engineering-test-design](skills/engineering-test-design/SKILL.md)：要件とリスクに基づくテスト観点・ケース・テストレベルの設計、既存テストの充足度の確認
- [commit-message](skills/commit-message/SKILL.md)：変更の前提・内容・結果を伝えるコミットメッセージの作成とレビュー
- [engineering-review](skills/engineering-review/SKILL.md)：コード・設計のレビュー
- [ui-design-review](skills/ui-design-review/SKILL.md)：UIの新規作成・変更時と明示的な依頼時のデザインレビュー（情報構成・視線誘導・ユーザーフロー・見た目・アクセシビリティ）
- [document-review](skills/document-review/SKILL.md)：技術文書の執筆・校正と、作成・更新後のレビュー
- [plugin-maintenance](skills/plugin-maintenance/SKILL.md)：Sujicraft自身のSKILL・設定・配布・版管理

## Codexへの導入

[導入手順](adapters/codex/README.md)に沿ってローカル配布元からインストールする。8つのSKILLと[共通の意思決定原則](shared/principles.md)をまとめて配布する。

Claude CodeとGrok Buildでも同じ8つのSKILLを利用できる。[Claude Code導入手順](adapters/claude-code/README.md) と [Grok Build導入手順](adapters/grok-build/README.md) を参照する。検証範囲は [対応環境の検証記録](validation/compatibility.md) に記録する。

## 育て方

1. 複数の選択肢やルールが競合したときの上位の判断基準を `shared/principles.md` に置く。
2. 作業ごとの進め方を各 `skills/*/SKILL.md` に置く。
3. `AGENTS.md` は常時適用する指示として読み込めるよう、短く保つ。
4. 実行環境ごとのアダプターは、スキル本体を複製せず、参照または読み込みにとどめる。
5. 実際の仕事の具体例を通じて改善する。観察した成功・失敗に裏付けられたルールを優先する。

## 検証記録

[依頼例による机上評価](validation/scenarios.md)に、判断例と未確定事項を記録する。実環境での動作検証とは区別する。

[更新後の再検証](validation/revalidation.md)に、テスト確認とUI実画面検証の境界ケースを記録する。

[テスト設計テンプレートの適用検証](validation/test-design-templates.md)に、過去の実際の変更3件のテスト設計と再実行結果を記録する。

[テスト設計テンプレートの独立評価](validation/test-design-independent.md)に、別エージェントによる形式選択とテスト設計の結果を記録する。

[数値基準の独立評価](validation/test-design-metrics.md)に、過去の変更例でカバレッジと必須ケース等を実測した結果を記録する。

[CertPouchでの独立評価](validation/test-design-certpouch.md)に、Go製の別プロジェクトの実際の変更に適用した結果を記録する。

## 現在の状態

v0の作成途中。共通の意思決定原則と8つのスキルを整備しており、会話と実例を通じて判断基準を具体化する。Codex向けの配布設定とZIP生成を実装。検証範囲は [配布検証記録](validation/packaging.md) を参照する。
