# レビューのナレッジ

<!-- このページと _Sidebar は sfk（.sfk/sfk wiki push）が作る。手で直さない。 -->

コードレビューで見つけた観点。レビュー担当（`.claude/agents/code-reviewer.md`）が足し・直し・統合・廃止する。目的・読み方・書き方・見直しの決まりは [Review-knowledge-guide](Review-knowledge-guide)、統合・廃止の記録は [Review-knowledge-history](Review-knowledge-history)。

## 目次（7 項目）

- [このプロジェクトの規則](Review-knowledge-project-rules)（3 項目）
  - [PR-001](Review-knowledge-project-rules#pr-001) 設定キーを足したら「既定値・テンプレート・プリセット・設定リファレンス」の 4 箇所を揃える
  - [PR-002](Review-knowledge-project-rules#pr-002) `doctor` の表示ラベル（`\[OK\]`/`\[WARN\]`/`\[NG\]`）と終了コードの対応を全箇所で揃える
  - [PR-003](Review-knowledge-project-rules#pr-003) `set -eu` の bash で外部コマンドの出力を集計するときは、パイプを使わず here-doc で読む
- [一般的なコーディング規則](Review-knowledge-general)（2 項目）
  - [GN-001](Review-knowledge-general#gn-001) ESM スクリプトの「直接実行の判定」は `fileURLToPath(import.meta.url)` で比較する
  - [GN-002](Review-knowledge-general#gn-002) 別の関数が作った表示用の文章を正規表現で削って再利用しない
- [テストコード](Review-knowledge-testing)（2 項目）
  - [TS-001](Review-knowledge-testing#ts-001) テスト名に issue 番号を入れて、要件まで辿れるようにする
  - [TS-002](Review-knowledge-testing#ts-002) 「一致しています」「問題なし」を出す分岐は、比較が 1 件でも行われたときだけ通るか確かめる
- [セキュリティ](Review-knowledge-security)（0 項目）
- [パフォーマンス](Review-knowledge-performance)（0 項目）
