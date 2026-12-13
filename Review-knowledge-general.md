# 一般的なコーディング規則

### GN-001

**ESM スクリプトの「直接実行の判定」は `fileURLToPath(import.meta.url)` で比較する**

- 重さ: 必須
- 見るところ: `scripts/**/*.mjs` の末尾。`import.meta.url === \`file://${process.argv[1]}\`` のような文字列組み立てになっていないか。既存の正しい形は `scripts/pr-base.mjs:77`・`scripts/policy/specs.mjs:203`（`path.resolve` 比較）、`scripts/upgrade-templates.mjs:357`・`scripts/policy/guard-command.mjs:535`（`fs.realpathSync` 比較）。
- なぜ: `import.meta.url` は URL なので空白・非 ASCII・`#` が百分率符号化される。文字列を組み立てると一致せず `main()` が走らないため、**終了コード 0 で何も出力しない**無言の失敗になる。シンボリックリンク経由の起動でも一致しない。
- 例: #35 レビュー 1 回目、`scripts/doctor-deps.mjs:302`。パスに空白を含む場所（`.../space test/scripts/...`）と日本語ディレクトリ（`.../検証/scripts/...`）に置いて実行すると、どちらも出力が空・終了コード 0 になり、`doctor` の `[NG]` とセッション開始フックの 1 行がともに消えることを再現した。
- 確認日: 2026-12-14（件数: 1）

### GN-002

**別の関数が作った表示用の文章を正規表現で削って再利用しない**

- 重さ: 推奨
- 見るところ: `String.prototype.replace` で日本語の固定文を剥がしている箇所。元の文を変えたときに静かに壊れないか。
- なぜ: 文面を直した瞬間に剥がしに失敗し、別の文脈へ長い文章がそのまま混ざる。表示用の文章ではなく、判定に使った素データ（対象の一覧など）を持ち回る形にすれば壊れない。
- 例: #35 レビュー 1 回目、`scripts/doctor-deps.mjs` の `briefMessage` が D1 のメッセージから固定の前置き文を正規表現で削って流用していた。
- 確認日: 2026-12-14（件数: 1）
