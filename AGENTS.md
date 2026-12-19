# エンジニアリングの行動ルール

設計・実装・テスト設計・文書の執筆や更新・コミットメッセージ作成・レビュー・Sujicraft自身の保守では、対象に対応するスキルを使用する。複数の対象を含む作業では必要なスキルを併用する。

[共通の意思決定原則](shared/principles.md)を常に確認する。複数のルールや選択肢が競合する場合は、そこで定めた優先順位と「Prefer the smallest justified change」に従う。行数・ファイル数や一般的なベストプラクティスだけで判断しない。

各SKILLは、上位原則を作業ごとに適用する具体的な手順と必須条件を定める。上位原則と具体的ルールの役割を混同せず、対象に関係する指示を併せて適用する。

作業ごとのルールは次のファイルにある。

- [設計](skills/engineering-design/SKILL.md)
- [コーディング](skills/engineering-code/SKILL.md)
- [テスト設計](skills/engineering-test-design/SKILL.md)：動作変更の検証計画、テストケースの設計、既存テストの充足度の確認に使用する。
- [コミットメッセージ](skills/commit-message/SKILL.md)：変更の前提・内容・結果を履歴として残す。
- [コード・設計レビュー](skills/engineering-review/SKILL.md)
- [UIデザインレビュー](skills/ui-design-review/SKILL.md)：UIの新規作成・変更時にも、明示的なレビュー依頼を待たず併用する。
- [ドキュメントの執筆とレビュー](skills/document-review/SKILL.md)：文書の新規作成・内容の更新時は、作業完了前にレビューする。
- [プラグイン保守](skills/plugin-maintenance/SKILL.md)：Sujicraft自身のSKILL、設定、配布、版管理に使用する。
