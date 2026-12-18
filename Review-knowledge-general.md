# 一般的なコーディング規則

### GN-001

**ESM スクリプトの「直接実行の判定」は `fileURLToPath(import.meta.url)` で比較する**

- 重さ: 必須
- 見るところ: `scripts/**/*.mjs` の末尾。`import.meta.url === \`file://${process.argv[1]}\`` のような文字列組み立てになっていないか。既存の正しい形は `scripts/pr-base.mjs:77`・`scripts/policy/specs.mjs:203`（`path.resolve` 比較）、`scripts/upgrade-templates.mjs:357`・`scripts/policy/guard-command.mjs:535`（`fs.realpathSync` 比較）。
- なぜ: `import.meta.url` は URL なので空白・非 ASCII・`#` が百分率符号化される。文字列を組み立てると一致せず `main()` が走らないため、**終了コード 0 で何も出力しない**無言の失敗になる。シンボリックリンク経由の起動でも一致しない。
- 例: #35 レビュー 1 回目、`scripts/doctor-deps.mjs:302`。パスに空白を含む場所（`.../space test/scripts/...`）と日本語ディレクトリ（`.../検証/scripts/...`）に置いて実行すると、どちらも出力が空・終了コード 0 になり、`doctor` の `[NG]` とセッション開始フックの 1 行がともに消えることを再現した。
- 例: #35 レビュー 2 回目、`scripts/doctor-deps.mjs:314` が `fs.realpathSync` 比較へ直り、空白・非 ASCII パスの回帰テストも入ったことを確認した（既存の正しい形と同一になった）。
- 確認日: 2026-12-14（件数: 1）

### GN-002

**別の関数が作った表示用の文章を正規表現で削って再利用しない**

- 重さ: 推奨
- 見るところ: `String.prototype.replace` で日本語の固定文を剥がしている箇所。元の文を変えたときに静かに壊れないか。
- なぜ: 文面を直した瞬間に剥がしに失敗し、別の文脈へ長い文章がそのまま混ざる。表示用の文章ではなく、判定に使った素データ（対象の一覧など）を持ち回る形にすれば壊れない。
- 例: #35 レビュー 1 回目、`scripts/doctor-deps.mjs` の `briefMessage` が D1 のメッセージから固定の前置き文を正規表現で削って流用していた。
- 確認日: 2026-12-14（件数: 1）

### GN-003

**設定ファイル由来の値をそのまま `.map()` せず、診断処理の `catch` を無言で終わらせない**

- 重さ: 必須
- 見るところ: `.sfk/config.json` から読んだ配列を前提にしている箇所（`(config.x.y ?? []).map(...)`）と、その呼び出し元の `try { ... } catch { return 0 }`。配列のはずのキーに単一の文字列が書かれたときに何が出るか。**ブロック自体の型**（`config.deps` が object でなく文字列・配列）も見る。
- なぜ: `"sharedDirs": "node_modules"` のような素直な書き間違いで `TypeError` になり、フェイルオープンの空 `catch` と組み合わさると**出力ゼロ・終了コード 0** で機能全体が消える。利用者には「診断が通った」ように見えるため、検知のために足した機能ほど危ない。フェイルオープンは「止めない」ことであって「黙る」ことではないので、診断系は「診断できなかった」こと自体を 1 行出す。
- 例: #35 レビュー 2 回目、`scripts/doctor-deps.mjs:136-138`（`deps.sharedDirs` ほかを無検証で `.map`）と `:296-302`（空 `catch`）。`"sharedDirs": "node_modules"` と書いた設定で `node scripts/doctor-deps.mjs` が無出力・終了コード 0 になり、`./.sfk/sfk doctor` から依存の行がすべて消えることを再現した。
- 例: #35 レビュー 3 回目、要素ごとの検証（`normalizeDepsPaths`）と doctor 経路での「診断に失敗しました」1 行が入り、キー単位の無言の失敗は解消。ただし `{"deps": "node_modules"}`（ブロック自体の型違い）では `deps.sharedDirs` が `undefined` になり `OK …未設定です（診断対象なし）` と報告された（実測）。**キーだけでなく親のブロックの型も検証対象に入れる**。
- 確認日: 2026-12-14（件数: 2）

### GN-004

**ESM CLI の終了コードは `process.exitCode` に代入する（`process.exit` は stdout を切り落としうる）**

- 重さ: 推奨
- 見るところ: `scripts/**/*.mjs` の末尾。`process.exit(main(...))` になっていないか。既存の形は `scripts/policy/guard-command.mjs:535`・`scripts/upgrade-templates.mjs:357` の `process.exitCode = main(...)`。
- なぜ: パイプ（`bin/sfk` の `$(... node ...)`）への書き込みは非同期で、`process.exit` は未完了の stdout を待たずに落ちるため、出力量が増えた将来に末尾が切れる。終了コードを返すだけなら `process.exitCode` で足り、既存スクリプトと形も揃う。
- 例: #35 レビュー 2 回目、`scripts/doctor-deps.mjs:315`。3 回目で `process.exitCode` へ直り、直接実行の判定も `fs.realpathSync` 比較で既存 2 本と同形になったことを確認した。
- 確認日: 2026-12-14（件数: 1）

### GN-005

**「判定できない」と「不一致」を分けて報告する（比較の前提が崩れていないか先に確かめる）**

- 重さ: 推奨
- 見るところ: 2 か所の内容を突き合わせて差分を報告する診断。片側が**そもそも存在しない**ときに「不一致」と言ってしまわないか（`hashFile` が `null` を返す側を不一致として数えていないか）。
- なぜ: 原因と違う案内が出ると、利用者は存在しない原因（「依存が変わった」等）を探して時間を失う。偽の安心（TS-002）の裏返しで、偽の警告も検知の信頼を落とす。
- 例: #35 レビュー 3 回目、`scripts/doctor-deps.mjs` の D3。`<store>/node_modules` のような中央ストアへのリンクはサフィックスが一致するためリンク元として解決され、ストア側に `package.json` が無いだけで「リンクを張った後にどちらかのブランチで依存が変わっています」と出た（実測）。片側が全件欠落しているときは「割り出せない」側に寄せるのが正しい。
- 例: #4 レビュー 1 回目、`scripts/doctor-config.mjs` の `splitCommand`・`leadingCommand`・`npmScriptRefs`。設定のコマンド文字列を空白で語に分けるだけなので、`(cd web && npm run build)` で「npm スクリプト `build)` が無い」「コマンド `(cd` が見つからない」、`~/bin/x`・`$HOME/bin/x` で「見つからない」の WARN が出た（シェルなら動く。実測）。**自前の語分けで読めない形（`(`・`{`・予約語・`~`・`$`・バッククォート・閉じない引用符）は「不一致」でなく「確かめられない」（INFO）に倒す**。ガード側の同じ問題は SC-002（あちらは拒否側に倒す）。
- 例: #4 レビュー 2 回目、`isOpaqueWord` で `~`・`$`・バッククォート・先頭の `(`/`{`・末尾の `)`/`}`・閉じない引用符を「読めない」とし、`(cd` は `cd` と読む形に直った。素直なタイプミス（`npm run tset`・`npm run "tset"`）は WARN のまま残ることを実測で確認（良い形: 読めない語の印は語単位で付け、広げすぎない）。残りは `time npm run x`・`if …; then npm run x` のように先頭が npm でない区切りの npm を黙って見ない点（WARN の誤りではないが INFO も出ない）。
- 確認日: 2026-12-18（件数: 2）

### GN-006

**フォールバック（代わりの置き場・親の kit など）は、同じ前提の崩れが起きうる呼び出し口すべてに効かせる**

- 重さ: 必須
- 見るところ: 「X が無いときは Y を使う」という代替経路を、呼び出しのモード・引数（`copy` だけ、`--force` のときだけ等）で絞っていないか。絞った外側の経路でも同じ「X が無い」状態が起きないか。
- なぜ: 代替経路を足した理由の状態が、絞った条件の外で起きると、フェイルオープンの `return 0` に吸われて**黙って何もしない**。仕様の「失敗・例外のとき」に書かれた組み合わせ（オフライン×キャッシュ空など）ほど通らない。
- 例: #57 レビュー 1 回目、`sync/sync.sh` の `run_git_entry`。kit 未展開のとき親のチェックアウトの kit を使う代替経路が `mode=copy`（autoSync=false の経路）だけに付いており、オフライン・キャッシュ空で `git worktree add` したとき（`mode=all`）は worktree に kit が無く、R10 が「行う」とした `worktree.include` の写しが行われない（コードの経路で確認）。
- 例: #57 レビュー 2 回目、代替経路の条件がモードではなく「作成の合図（`SFK_WORKTREE_CREATED=1`）かつ kit 未展開」に変わり、`mode=all` の経路でも効くようになった（良い形: 絞るなら「前提が崩れる状態」で絞る）。
- 確認日: 2026-12-18（件数: 1）

### GN-007

**同じ用語（「親のチェックアウト」など）を、ファイルごとに別の方法で求めない**

- 重さ: 推奨
- 見るところ: issue の「用語」で定義した概念を、複数のスクリプトがそれぞれ計算している箇所。定義どおりの求め方（例: `git worktree list --porcelain` の 1 行目）と、近道（例: `dirname <git-common-dir>`）が混ざっていないか。
- なぜ: 普段の構成では一致するので気づけず、`--separate-git-dir` などの構成でだけ片方が別の場所を指し、無言で処理が飛ぶ。共通の関数に寄せるか、少なくとも定義どおりの求め方に揃える。
- 例: #57 レビュー 1 回目、`templates/sfk/hook-relay:44-50` は親を `dirname <git-common-dir>` で求め、`sync/git-entry.sh:232-240`・`sync/sync.sh` は `git worktree list` の 1 行目で求めていた。
- 例: #57 レビュー 2 回目、`hook-relay` は `git worktree list --porcelain` の 1 行目（bare を除く）に揃ったが、`sync/sync.sh` の `run_git_entry` に 3 つ目の求め方（bare を除かない）が増えた。今の使い方では無害だが、定義の正本を 1 つにしないと再びずれる。
- 例: #66 レビュー 1 回目、「導入先の git が追跡しているか」を `sync/deploy.sh` は新しい `is_git_tracked`（`--literal-pathspecs` と `--` 付き）で、`sync/git-entry.sh:207` は `--literal-pathspecs` 無し、`:264` は `ls-files | head -1` で、`sync/init.sh`・`bin/sfk doctor` は一括の `ls-files` で求めている。同じ問いの書き方が 4 通りある（今は対象が固定名なので無害）。
- 例: #4 レビュー 1 回目、「Wiki の対象リポジトリ」を `scripts/review-knowledge.mjs` は origin の URL（`repoSlugOf`）で、`scripts/doctor-config.mjs` の R4 は引数なしの `gh repo view`（gh の既定リポジトリ解決。`upstream` リモートや `gh repo set-default` を優先しうる）で求めていた。フォーク構成では doctor が別リポジトリの Wiki を見る。
- 例: #4 レビュー 2 回目、R4 が origin の URL から `owner/repo` を取る `repoNameOf`（`scripts/doctor-config.mjs`）を新設したが、`scripts/review-knowledge.mjs` の `repoSlugOf` と同じ正規表現を写していた。片方だけ直すと再びずれるので、一方を他方から呼ぶ形に寄せる。
- 確認日: 2026-12-18（件数: 3）

### GN-008

**git の出力を組み合わせるときは、サブコマンドごとのパスの基準（トップレベル基準か cwd 基準か）を揃える**

- 重さ: 参考
- 見るところ: `scripts/**/*.mjs`・シェルで、`git diff --name-status`（常にトップレベル基準）と `git ls-files`（cwd 基準。`--full-name` でトップレベル基準）など、パスの基準が違う出力を 1 つの一覧に混ぜていないか。`git()` の `cwd` が `repoRoot()`（`SFK_PROJECT_ROOT` で git のトップレベル以外を指せる）か。
- なぜ: 普段はプロジェクトのルートが git のトップレベルと同じなので一致して気づけないが、サブディレクトリをルートにした構成でだけ、片方の出力だけが正規表現に合い、一覧の一部が無言で欠ける。
- 例: #56 レビュー 1 回目、`scripts/policy/specs.mjs` の `collectSpecChanges(..., { worktree: true })`。`git diff` の結果（トップレベル基準）に `git ls-files --others` の結果（cwd 基準）を足しており、ルートがサブディレクトリだと追跡していないファイルだけが出る（実測: `M sub/docs/a` と `docs/new`）。
- 確認日: 2026-12-18（件数: 1）

### GN-009

**Markdown を行単位で読む自前の処理は、コードブロックを「開始と同じ記号・同じ長さ以上」で閉じる**

- 重さ: 推奨
- 見るところ: `scripts/**/*.mjs` で Markdown の見出しや項目を行ごとに拾う処理（Wiki の項目、保守する仕様書の要件など）。`/^\s*(```|~~~)/` に合ったら `inFence = !inFence` のように、記号の種類と長さを区別せずに反転していないか。
- なぜ: ```` ``` ```` のブロックの中に `~~~` の行（またはその逆、4 つ以上のバッククォートで囲んだ中の ```` ``` ````）があると、そこでブロックが閉じたと見なされ、ブロックの中の `### <ID>` を見出しとして拾う・本物の見出しを見落とす。GitHub の表示とずれるので、書いた人は気付けない。
- 例: #42 レビュー 1 回目、`scripts/review-knowledge.mjs:94-97` の `extractItem`。`### GN-001` の中に ```` ```md ```` → `~~~` → `### GN-002` → ```` ``` ```` を置くと、`wiki item GN-002` がブロック内の行から抜き出し始めた（実測）。今の Wiki には該当する書き方は無い。
- 確認日: 2026-12-18（件数: 1）

### GN-010

**`gh` に `owner/repo` を明示して渡すときは、origin のホストも落とさない（`HOST/OWNER/REPO` か `GH_HOST`）**

- 重さ: 推奨
- 見るところ: origin の URL から `owner/repo` だけを取り出して `gh repo view <owner/repo>`・`gh api repos/<owner/repo>`・`gh -R` に渡している箇所。URL のホスト（`github.com` 以外の GitHub Enterprise など）を捨てていないか。
- なぜ: 引数なしの `gh` は git の remote からホストごと解決するが、`owner/repo` だけを渡すと既定ホスト（`github.com`）を見る。GHE の導入先では「見つからない」（INFO で済む）か、同名の別リポジトリの答えを使って誤った WARN・OK を出す。Wiki の clone（`scripts/review-knowledge.mjs`）は origin の URL をそのまま使うのでホストに依存しておらず、診断だけがずれる。
- 例: #4 レビュー 2 回目、`scripts/doctor-config.mjs` の `checkWiki` が `repoNameOf`（`git@ghe.example.com:org/repo.git` → `org/repo`）を `gh repo view` に渡していた（フォーク対策で `owner/repo` を明示した直しの副作用）。
- 確認日: 2026-12-18（件数: 1）

### GN-011

**自前の字句解析のループは、どの分岐にも当たらない文字でも必ず 1 文字以上読み進める**

- 重さ: 推奨
- 見るところ: シェルや Markdown を「残りの文字列の先頭を正規表現でまとめて読み、合わなければ 1 文字を `case` で振り分ける」形で読むループ（`harness/hooks/lib/pre-pr.sh` の `sfk_split_args` など）。`case` に既定の分岐（`*)`）が無く、正規表現にも特別な文字の一覧にも当たらない文字で、残りの文字列が減らずに回り続けないか。UTF-8 のロケールでは、正しくないバイト列は `[^…]` に合わないことに注意する。
- なぜ: フックの中で止まらなくなると、時間切れまで待たされ（Claude Code は時間切れを許可として扱う）、CPU を使い続けるプロセスが残る。入口が `jq -r` なら壊れたバイトは U+FFFD に置き換わって届かないが、関数を別の入口から使ったときやロケールが違うときに露見する。
- 例: #63 レビュー 2 回目、`pre-pr.sh:99-195`。`LC_ALL=en_US.UTF-8`/`ja_JP.UTF-8` で引用符の外に `\xff` や `\xed\xa0\x80` があると止まらなくなった（4 秒で打ち切り、実測）。`C` ロケールでは止まる。
- 例: #63 レビュー 3 回目、関数の中だけ `local LC_ALL=C` にし、すべての `case` に既定の分岐、周回ごとに位置が進まなければ 1 進める形で直った。bash 3.2 で関数を出たあとロケールと `${#s}`（多バイトの文字数）が元に戻ることも確かめた。
- 確認日: 2026-12-18（件数: 1）

### GN-012

**同じ字句解析（引用符・ヒアドキュメントの状態の持ち方）を複数のファイルに写して持たない**

- 重さ: 推奨
- 見るところ: 引用符・`$'…'`・`$( )`・バッククォート・算術・ヒアドキュメントの区切りの読み方を、ほぼ同じ状態機械として 2 か所以上に書いていないか（`scripts/policy/guard-git-commit.mjs` の `lexShell` と `scripts/policy/guard-command.mjs` の `stripHeredocBodies` など）。同じファイルの中で、引用符を外して展開を探す関数が 2 つ並んでいないか（`isOpaqueWord` と `expansionsOf`）。
- なぜ: 片方だけ直すと読み方が食い違い、一方の出力を他方に通したときに誤読する（SC-006 (7)）。直すときも両方に同じ穴が残る。字句解析は 1 つにまとめ、違う出力（本文を残す・印を置く）は選択肢で分ける。
- 例: #62 レビュー 3 回目、`lexShell` と `stripHeredocBodies` が約 150 行ずつ同じ形で並び、区切りの語 `$'EOF'` を `$EOF` と読む取り違えが両方にあった。
- 確認日: 2026-12-18（件数: 1）
