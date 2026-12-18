# このプロジェクトの規則

### PR-001

**設定キーを足したら「既定値・テンプレート・プリセット・設定リファレンス」の 4 箇所を揃える**

- 重さ: 必須
- 見るところ: `scripts/config.mjs` の `DEFAULT_CONFIG` / `templates/sfk/config.json` / `templates/sfk/presets/*.json` / `docs/config-reference.md`。プリセットごとに既定値を空にするなら、その理由が issue か注記にあるか。
- なぜ: 1 箇所でも欠けると、導入先 PJ で機能が無言で無効になる（`DEFAULT_CONFIG` が空配列を補うため、エラーにならず気づけない）。
- 例: #35 レビュー 1 回目。`deps` ブロックは 4 箇所揃っていたが、`monorepo.json` の `sharedDirs` だけが空で、同時に配る `templates/orca/orca.yaml` の `sharedDirectories: [node_modules]` と食い違い、monorepo PJ では D1〜D4 の診断が全く働かない状態だった。
- 例: #35 レビュー 2 回目。`monorepo`・`python` の `sharedDirs` は「空のまま」をユーザーが選び、`docs/config-reference.md` にプリセット別の既定値と理由の表、および「空のままだと検知が働かない」注意を明記して決着した（空にするなら理由を文書に残す、が結論）。
- 例: #57 レビュー 1 回目。`worktree.include` をテンプレート・プリセット 3 つ・`docs/config-reference.md` には足したが、`scripts/config.mjs` の `DEFAULT_CONFIG` に入っていなかった（読むのが bash の jq だけでも、JS 側の既定値の正本として揃える）。
- 確認日: 2026-12-18（件数: 2）

### PR-002

**`doctor` の表示ラベル（`[OK]`/`[WARN]`/`[NG]`）と終了コードの対応を全箇所で揃える**

- 重さ: 推奨
- 見るところ: `bin/sfk` の `doctor` 内で `[NG]` を出す全箇所。新しく「非ゼロ終了する `[NG]`」を足したとき、既存の `[NG]` も同じ扱いになっているか。
- なぜ: 同じラベルが箇所によって終了コードを変えると、利用者も CI も「`[NG]` が出たら失敗」と判断できなくなる。
- 例: #35 レビュー 1 回目。依存未インストールの `[NG]` は `exit 1` する一方、既存の `.sfk/config.json の JSON が壊れています` の `[NG]`（`bin/sfk:163`）は `warn` のみを増やして `exit 0` のままだった。
- 例: #35 レビュー 2 回目。終了コードは両方の `[NG]` で揃ったが、終了時の 1 行（`bin/sfk:284`）が依存専用の文のままで、設定 JSON が壊れた `[NG]` でも「依存の初期化が未了」と出た（実地で再現）。ラベルと終了コードを揃えるときは、まとめの文言も原因に依らない形にする。
- 例: #35 レビュー 3 回目。まとめが `解消が必要な問題があります（上の [NG] を参照）` へ汎用化し、結果行も `OK n / WARN m / NG k` に分かれた（`[NG]` 2 種・`[WARN]` 17 件の実地確認で件数と終了コードが一致）。なお集計は `warn` に `ng` も足して表示で引く形なので、カウンタは分けておくと読み違えにくい。
- 確認日: 2026-12-14（件数: 3）

### PR-003

**`set -eu` の bash で外部コマンドの出力を集計するときは、パイプを使わず here-doc で読む**

- 重さ: 必須
- 見るところ: `bin/sfk`・`harness/hooks/**/*.sh` の `while ... read` ループ。`cmd | while read` になっていないか（サブシェルでカウンタ更新が消える）。`$(...)` が失敗したとき `|| true` で受けているか。`[ ... ] && continue` がループ本体や関数の最後の文になっていないか（`set -e` で異常終了する）。
- なぜ: フックと CLI はフェイルオープンが契約（ルート `CLAUDE.md` §1.4）。集計が消えたり途中終了すると、診断結果が静かに壊れる。
- 例: #35 レビュー 1 回目。`bin/sfk` の `doctor` は here-doc（`<<DEPS_EOF`）で読んでおり `ok`/`warn`/`ng` が正しく残っていた（実地確認済み）。この形を維持する。
- 確認日: 2026-12-14（件数: 1）

### PR-004

**`scripts/` に実行単位を足したら、ルート `CLAUDE.md` §2 の一覧と利用者向けの説明も揃える**

- 重さ: 推奨
- 見るところ: 新しい `scripts/*.mjs`・`bin` サブコマンドを足したときの ルート `CLAUDE.md` §2「ディレクトリ構成」（`scripts/` の列挙）と、`README.md`・`docs/` の該当記述。
- なぜ: §2 の一覧は担当エージェントが置き場所を決めるときの唯一の手がかりで、抜けると次の変更で置き場所が散る。設定キーの 4 箇所（PR-001）と同じ「同時に直す箇所」の一つ。
- 例: #35 レビュー 2 回目。`scripts/doctor-deps.mjs` を足したが `CLAUDE.md:30` の `scripts/` の列挙に入っていなかった（`README.md`・`docs/config-reference.md`・`docs/onboarding.md` は更新済み）。
- 例: #35 レビュー 3 回目。`CLAUDE.md:30` に追記され、`chmod +x`（§4）と `sync/deploy.sh` の配布対象（`scripts` ディレクトリ丸ごと）も満たしていることを確認した。
- 例: #57 レビュー 1 回目。`sync/git-entry.sh` が §2 の `sync/` の列挙に無く、拡張子の無い新しいシェル `templates/sfk/hook-relay` が §3 の構文チェックの `find`（`*.sh`・`bin/sfk`・`templates/sfk/sfk`・`templates/githooks/*`）と §4 の実行権限の列挙から漏れていた。**拡張子の無いシェルを足したら §3・§4 のパス列挙も見る**。
- 確認日: 2026-12-18（件数: 2）

### PR-005

**`reusable-policy.yml` は全導入先が `@main` で呼ぶので、入力・出力・実行環境の後方互換と「導入先の中身で変わる既定値」を確かめる**

- 重さ: 必須（後方互換を壊す変更）/ 推奨（既定値の明示）
- 見るところ: `.github/workflows/reusable-policy.yml` の `workflow_call.inputs`（名前・型・既定値）、`runs-on`、`permissions`、使うアクションの版。アクションの版を上げるときは、新しい版で**導入先リポジトリの中身（`package.json` の `packageManager` など）によって挙動が変わる既定値**が増えていないか、ランナーの最低要件（`runs-on` が `ubuntu-latest` 固定なら気にしなくてよい）、呼び出し側のトリガー（`templates/github/workflows/sfk-policy.yml` は `pull_request`）で影響する破壊的変更か。
- なぜ: 導入先は版を固定せず `@main` を呼ぶため、ここでの変更はマージした瞬間に全導入先の全 PR へ効き、導入先側では直せない。導入先ごとに中身が違うので、sfk 自身の CI が通っても導入先で壊れうる。
- 例: #40 レビュー 1 回目。`checkout@v7`・`setup-node@v7` へ上げるとき、入力・出力・`runs-on`・`permissions` は不変、`setup-node` の自動キャッシュ（`packageManager` が npm のとき既定で有効）は `package-manager-cache: false` で明示的に止めていた（ポリシー判定は依存を入れないので、キャッシュは無駄なうえロックファイルの有無で挙動が変わる）。良い例。
- 確認日: 2026-12-18（件数: 1）
