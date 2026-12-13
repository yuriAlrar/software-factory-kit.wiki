# このプロジェクトの規則

### PR-001

**設定キーを足したら「既定値・テンプレート・プリセット・設定リファレンス」の 4 箇所を揃える**

- 重さ: 必須
- 見るところ: `scripts/config.mjs` の `DEFAULT_CONFIG` / `templates/sfk/config.json` / `templates/sfk/presets/*.json` / `docs/config-reference.md`。プリセットごとに既定値を空にするなら、その理由が issue か注記にあるか。
- なぜ: 1 箇所でも欠けると、導入先 PJ で機能が無言で無効になる（`DEFAULT_CONFIG` が空配列を補うため、エラーにならず気づけない）。
- 例: #35 レビュー 1 回目。`deps` ブロックは 4 箇所揃っていたが、`monorepo.json` の `sharedDirs` だけが空で、同時に配る `templates/orca/orca.yaml` の `sharedDirectories: [node_modules]` と食い違い、monorepo PJ では D1〜D4 の診断が全く働かない状態だった。
- 確認日: 2026-12-14（件数: 1）

### PR-002

**`doctor` の表示ラベル（`[OK]`/`[WARN]`/`[NG]`）と終了コードの対応を全箇所で揃える**

- 重さ: 推奨
- 見るところ: `bin/sfk` の `doctor` 内で `[NG]` を出す全箇所。新しく「非ゼロ終了する `[NG]`」を足したとき、既存の `[NG]` も同じ扱いになっているか。
- なぜ: 同じラベルが箇所によって終了コードを変えると、利用者も CI も「`[NG]` が出たら失敗」と判断できなくなる。
- 例: #35 レビュー 1 回目。依存未インストールの `[NG]` は `exit 1` する一方、既存の `.sfk/config.json の JSON が壊れています` の `[NG]`（`bin/sfk:163`）は `warn` のみを増やして `exit 0` のままだった。
- 確認日: 2026-12-14（件数: 1）

### PR-003

**`set -eu` の bash で外部コマンドの出力を集計するときは、パイプを使わず here-doc で読む**

- 重さ: 必須
- 見るところ: `bin/sfk`・`harness/hooks/**/*.sh` の `while ... read` ループ。`cmd | while read` になっていないか（サブシェルでカウンタ更新が消える）。`$(...)` が失敗したとき `|| true` で受けているか。`[ ... ] && continue` がループ本体や関数の最後の文になっていないか（`set -e` で異常終了する）。
- なぜ: フックと CLI はフェイルオープンが契約（ルート `CLAUDE.md` §1.4）。集計が消えたり途中終了すると、診断結果が静かに壊れる。
- 例: #35 レビュー 1 回目。`bin/sfk` の `doctor` は here-doc（`<<DEPS_EOF`）で読んでおり `ok`/`warn`/`ng` が正しく残っていた（実地確認済み）。この形を維持する。
- 確認日: 2026-12-14（件数: 1）
