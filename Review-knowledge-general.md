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
- 例: #94 レビュー 1 回目、`bin/sfk` の `update` が、`upgrade-templates.mjs --apply` の表示用の行（`  - [update] .sfk/sync.sh`）を `grep` で読んで「書き換えたシム」を決めていた。表示の書式を直すと案内が黙って出なくなる。機械向けの出力（`--check --brief` と同じ形の一覧など）を足して読む。
- 確認日: 2026-12-19（件数: 2）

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
- 例: #90 レビュー 1 回目、`sync/sync.sh` のアーカイブ取得。一時ディレクトリを作れない（`mktemp` の失敗）ときも「リモートから取得できず…（オフラインまたはネットワーク制限）」と同じ文言・同じ状態（`offline-missing`）になり、`mktemp` 自身のエラーも `2>/dev/null` で消えた。手元の書き込みの失敗とネットワークの不通は、文言か状態の詳細で分ける。
- 確認日: 2026-12-19（件数: 3）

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
- 例: #88 レビュー 1 回目、「実効の保護パス」を新しい `sfk_protected_dirty_paths`（`harness/hooks/lib/common.sh`）は「既定 + `policy.protectedPaths` − `protectedPathsAllow`」で求め、書き込みガード（`guard-sfk-write.sh:32-35`・`guard-command.mjs:67-76`）と `sfk status` の表示が含める `.sfk/.manifest` の同期ファイルを入れていなかった。今は同期ファイルがすべて既定の一覧の下にあるので無害だが、`harness/skills/` に 2 つ目のスキルを足すと一覧から漏れる。**「ガードと同じ一覧」と言うなら、ガードが足す動的な分（manifest）まで同じ関数から取る**。
- 例: #69 レビュー 1 回目、#66 で 4 通りあった「git が追跡しているか」を `sync/git-tracked.sh` の `sfk_git_tracked` 1 つにまとめた（良い形）。ただしまとめるとき一番厳しい書き方（`--literal-pathspecs`）にそろえたため、それまで `--literal-pathspecs` 無しだった呼び出し口（`git-entry.sh` の `do_include` など）が、利用者の `GIT_GLOB_PATHSPECS`・`GIT_ICASE_PATHSPECS` で git が失敗して「追跡なし」になる形を新たに受け継いだ（PR-006）。**判定をまとめるときは、各呼び出し口の旧い書き方で通っていた環境を、新しい 1 つの書き方でも通るか比べる**。
- 例: #3・#33 レビュー 1 回目、init 用に足した `scripts/watch-paths.mjs`（testWatchPaths の実在）と `scripts/remote-branches.mjs`（宛先ブランチが origin にあるか）が、#4 の `scripts/doctor-config.mjs` の R3・R1 と同じ問いを別の書き方で持っていた（実在は `lstat` と `existsSync`・`..` の扱いが違う、ブランチは `ls-remote` と手元の `refs/remotes/origin/*`、`cleanGitEnv` は写し）。`scripts/python-preset.sh` の「メインのチェックアウト」も `dirname <git-common-dir>` で、`sync/git-entry.sh` の `parent_checkout`（`worktree list` の 1 行目）と別の求め方。**init と doctor で同じ設定を確かめるときは、判定の関数を 1 つにして両方から呼ぶ**。
- 確認日: 2026-12-19（件数: 6）

### GN-008

**git の出力を組み合わせるときは、サブコマンドごとのパスの基準（トップレベル基準か cwd 基準か）を揃える**

- 重さ: 参考
- 見るところ: `scripts/**/*.mjs`・シェルで、`git diff --name-status`（常にトップレベル基準）と `git ls-files`（cwd 基準。`--full-name` でトップレベル基準）など、パスの基準が違う出力を 1 つの一覧に混ぜていないか。`git()` の `cwd` が `repoRoot()`（`SFK_PROJECT_ROOT` で git のトップレベル以外を指せる）か。
- なぜ: 普段はプロジェクトのルートが git のトップレベルと同じなので一致して気づけないが、サブディレクトリをルートにした構成でだけ、片方の出力だけが正規表現に合い、一覧の一部が無言で欠ける。
- 例: #56 レビュー 1 回目、`scripts/policy/specs.mjs` の `collectSpecChanges(..., { worktree: true })`。`git diff` の結果（トップレベル基準）に `git ls-files --others` の結果（cwd 基準）を足しており、ルートがサブディレクトリだと追跡していないファイルだけが出る（実測: `M sub/docs/a` と `docs/new`）。
- 例: #88 レビュー 1 回目、`sfk_protected_dirty_paths`。pathspec は `git -C <ルート>` 基準（cwd 基準）で渡すが、`git status --porcelain` の出力は**常にトップレベル基準**（`status.relativePaths` を見ない）。ルートがサブディレクトリだと `sub/.sfk/sync.sh` の形で出て、`protectedPathsAllow` の `.sfk/sync.sh` で外れず、doctor の案内（`git add -- <パス>`）もルートから打つと別のパスになる（実測）。`--porcelain` を使うなら `rev-parse --show-prefix` を外すか、基準を揃える。
- 確認日: 2026-12-19（件数: 2）

### GN-009

**Markdown を行単位で読む自前の処理は、コードブロックを「開始と同じ記号・同じ長さ以上」で閉じる**

- 重さ: 推奨
- 見るところ: `scripts/**/*.mjs` で Markdown の見出しや項目を行ごとに拾う処理（Wiki の項目、保守する仕様書の要件など）。`/^\s*(```|~~~)/` に合ったら `inFence = !inFence` のように、記号の種類と長さを区別せずに反転していないか。
- なぜ: ```` ``` ```` のブロックの中に `~~~` の行（またはその逆、4 つ以上のバッククォートで囲んだ中の ```` ``` ````）があると、そこでブロックが閉じたと見なされ、ブロックの中の `### <ID>` を見出しとして拾う・本物の見出しを見落とす。GitHub の表示とずれるので、書いた人は気付けない。
- 例: #42 レビュー 1 回目、`scripts/review-knowledge.mjs:94-97` の `extractItem`。`### GN-001` の中に ```` ```md ```` → `~~~` → `### GN-002` → ```` ``` ```` を置くと、`wiki item GN-002` がブロック内の行から抜き出し始めた（実測）。今の Wiki には該当する書き方は無い。
- 例: #62（3 つ目の版）レビュー 1 回目、テストの `tests/sfk-commit-docs-r7.test.mjs` の `codeParts`。` ``` ` と `~~~` を区別せず反転しており、文書にどちらかを入れ子にすると検査が空振りする（今の文書には該当なし）。テストの中の Markdown 読みも同じ。
- 確認日: 2026-12-19（件数: 2）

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

### GN-013

**`LC_ALL=C` の bash で `${#x}` を「文字数」として使わない（バイト数になる）**

- 重さ: 推奨
- 見るところ: bash のスクリプトで `LC_ALL=C` にしたうえで `${#x}`・`${x:i:1}` を「文字数」「1 文字」として使い、上限や表示の文言を「文字」で書いている箇所。仕様が「N 文字」と決めているのに、日本語（UTF-8 で 1 文字 3 バイト）を含む入力で 1/3 の長さで当たらないか。テスト側の読み方（JS の `length` は UTF-16 の単位）とも食い違わないか。
- なぜ: 日本語の本文がふつうのプロジェクトでは、仕様より早く上限に当たり、理由の文言（「N 文字を超える」）が事実と合わなくなる。上限をバイトで決めるなら仕様と文言もバイトにし、文字で決めるなら数え方を揃える。
- 例: #62（作り直し）レビュー 2 回目、`guard-git-commit.sh:22-23,77`。`git commit -m "<あ を 1400 文字>"`（1416 文字・4216 バイト）が「長さが 4096 文字を超える」で止まった（実測）。拒否側に倒れるだけなので推奨。
- 確認日: 2026-12-19（件数: 1）

### GN-014

**時間で打ち切る外部コマンド（`git ls-remote` など）は、対話の入力待ちと、打ち切った後に残る子プロセスも塞ぐ**

- 重さ: 推奨
- 見るところ: 同期・フックなどフェイルオープンの経路で、`( cmd ) & sleep N; kill` の形で外部コマンドに時間の上限を付けている箇所。`git` の https なら `GIT_TERMINAL_PROMPT=0`（認証を聞かない）を付けているか。`kill` が届くのはそのプロセスだけで、子（`git-remote-https` など）や偽物の中の `sleep` が残らないか（プロセスグループで止める・コマンド自身の時間制限 `-c http.lowSpeedLimit=… -c http.lowSpeedTime=…` を併せる）。
- なぜ: 取得元が非公開・名前の誤りのとき、`git` は端末に「Username for 'https://github.com':」を出して入力を待つ。上限で切れても、利用者の端末に問いが残り、打ち込んだ文字が次のコマンドに流れる。打ち切った後の子プロセスは、ネットワークが悪いと長く残り、同期のたびに増える。
- 例: #73 レビュー 1 回目、`sync/sync.sh` の `ls_remote_tags`（5 秒で `kill`）。`GIT_TERMINAL_PROMPT` が無く、`kill` は `exec` した `git` だけに届く。テストの偽の `git` の `sleep 14` も同じ理由で残った。
- 例: #73 レビュー 2 回目、`GIT_TERMINAL_PROMPT=0` と速度の下限（`http.lowSpeedLimit`/`Time`）が入り、子は `pgrep -P` でたどって止める形になった。ただし速度の下限を `GIT_CONFIG_COUNT=2 GIT_CONFIG_KEY_0=…` で渡したため、利用者が環境変数で渡している git の設定（`GIT_CONFIG_COUNT`・`KEY_n`。プロキシや `url.<base>.insteadOf` など）をそのコマンドでは消してしまう。足すだけなら `git -c <key>=<value>` を使う（`GIT_CONFIG_PARAMETERS` に積まれ、既存の値を消さない）。また `pgrep` はサンドボックスの中など一覧を取れない環境で失敗する（macOS の Seatbelt で `Cannot get process list`）。その場合は親だけを止める形に落ちるので、子を確実に終わらせるのはコマンド自身の時間制限（速度の下限）のほうになる。
- 例: #94 レビュー 1 回目、新しいシム `templates/sfk/sync.sh` の取得の経路が、同期の本体の古い書き方（API が取れないときの `git ls-remote https://github.com/<repo>.git`。時間の上限も `GIT_TERMINAL_PROMPT=0` も無い）をそのまま写していた。API が 404 になる非公開の `kit.repo` で、ちょうどこの代わりの経路に入る。シムは直すと全導入先のコミットが要るので、写す前に直す（PR-008）。
- 例: #94 レビュー 2 回目、`GIT_TERMINAL_PROMPT=0`・`</dev/null`・`-c http.lowSpeedLimit/Time` が入った。ただし速度の下限は転送が始まってからの判定で、名前解決と接続の段階は縛らない（git には接続の時間上限の設定が無く、パケットを捨てる網では OS の接続待ち（数十秒〜2 分）まで戻らない）。**速度の下限だけで「時間の上限」とみなさない**。その値が無くても済む経路（シムの `remote_sha` はアーカイブのハッシュで代わりがきく）なら呼ばない、が一番確か。
- 例（良い形と残り）: #3 レビュー 1 回目、`scripts/remote-branches.mjs` は `spawn(..., { detached: true })` で新しいプロセスグループにし、時間切れで `process.kill(-pid)`、`GIT_TERMINAL_PROMPT=0`・stdin を `ignore`・`-c http.lowSpeedLimit/Time` まで揃えた（端末が無いので ssh の問いも出ない）。ただし環境から `GIT_*` を全部外しており、利用者の `GIT_CONFIG_PARAMETERS`（プロキシの設定など）・`GIT_CONFIG_COUNT`/`KEY_n`（safe.directory など）・`GIT_SSH_COMMAND`・`GIT_ASKPASS` まで消える。**外すのはリポジトリの場所を変える変数（`GIT_DIR`・`GIT_WORK_TREE`・`GIT_INDEX_FILE`・`GIT_COMMON_DIR` など）に絞る**。
- 確認日: 2026-12-19（件数: 3）


### GN-015

**出力を出さない契約の bash で、`cmd > file 2>/dev/null` を「書けなくても黙る」書き方として使わない**

- 重さ: 必須（フック・同期など「何も出さない」が契約の経路）/ 推奨（それ以外）
- 見るところ: フック・同期のシェルで、書けない場所への書き込みを `printf … > "$f" 2>/dev/null || …` の形で黙らせているつもりの箇所。リダイレクトは左から順に処理されるので、`> "$f"` が失敗した時点では `2>/dev/null` はまだ効いておらず、シェル自身の「Permission denied」が標準エラーに出る。`{ printf … > "$f"; } 2>/dev/null` のように外側で包むか、`2>/dev/null` を先に書く。
- なぜ: 裏で走る経路（標準エラーを `/dev/null` につないだ子）ではテストで気づけず、利用者の前で同じ関数を呼ぶ経路（`git worktree add` のフックなど）だけで、git の出力に sfk の内部パスを含むエラーが混ざる（ルート `CLAUDE.md` §1.4 のフェイルオープン、「何も出さず」）。
- 例: #93 レビュー 1 回目、`templates/sfk/hook-relay` の `lock_try`（`printf … > "$tmp" 2>/dev/null`）。共通 git ディレクトリが書けないとき、作成の合図の `post-checkout` が待ちの間 0.2 秒ごとに「…/sfk-sync.lock.tmp.<pid>: Permission denied」を出した（実測）。裏の同期は標準エラーが `/dev/null` なのでテストが通っていた。
- 例: #94 レビュー 1 回目、新しいシム `templates/sfk/sync.sh` の `write_status`（`{ … } > "$STATUS_FILE" 2>/dev/null`）。`--quiet --status-file <無いディレクトリ>/s` で「No such file or directory」が標準エラーに出た（実測）。同期の本体 `sync/sync.sh` の `write_status` も同じ形（#94 より前から）。
- 確認日: 2026-12-19（件数: 2）

### GN-016

**自前のロックファイルは「取れない（作れない）」と「使用中」を分け、古いロックの判定から削除までの間に他人が取り直す競合と、`kill -0` の権限エラーを考える**

- 重さ: 必須（作れないのに待ち続ける・出力が出る）/ 推奨（競合・権限エラー）
- 見るところ: `ln`・`mkdir`・`set -C` で作るロックの取得関数。(1) 失敗の理由（書けない・既にある）を 1 つの戻り値にまとめ、呼び出し側が「使用中なら待つ」ループで書けないときも上限まで待っていないか。(2) 「古いか判定 → `rm` → 作り直す」の間に別の取り手が古いロックを消して自分のロックを置くと、後の `rm` がその新しいロックを消して 2 本が同時に走る。判定した中身と消す直前の中身が同じかを確かめる（`mv` で退避してから中身を見比べる等）。(3) `kill -0 <pid>` は他の利用者のプロセスやサンドボックスの外のプロセスに対して「Operation not permitted」で失敗する。これを「生きていない」と読むと、生きている持ち主のロックを古いとして奪う（「No such process」だけを死んだとみなす）。
- なぜ: 「同時に 1 本だけ」が仕様のとき、まれな競合で同期が 2 本走り、展開先を同時に書き換える。書けない環境（エージェントのサンドボックス・読み取り専用の共有）で、待つ理由の無い操作を上限いっぱい待たせる。
- 例: #93 レビュー 1 回目、`templates/sfk/hook-relay` の `lock_try`・`lock_is_stale`。作成の合図の経路は `lock_try` の失敗をすべて「使用中」として扱い、共通 git ディレクトリが書けないときも `SFK_HOOK_LOCK_WAIT_SECONDS`（既定 30 秒）いっぱい待った（実測 5 秒設定で 6 秒）。`kill -0 1` は rc=1（権限エラー）で、古いとみなされる。
- 例: #93 レビュー 2 回目、`mv` で退避して見比べる形になったが、見比べる元（`snap=$(cat …)`）を判定（`lock_is_stale` の中の `sed`・`kill`・`ps`）の**後**に読んでいたため、その間に取り直された新しいロックを「同じ中身」として消せる窓が残った。**判定に使った中身そのものを控える**（1 回読んだ中身で判定し、その中身と退避後の中身を比べる）。また権限エラーの代わりに `ps -p` で確かめる形にしたが、macOS のエージェントのサンドボックスでは `/bin/ps`（setuid）の実行自体が「operation not permitted」で rc=127 になり、結局「死んだ」とみなした（実測）。**確かめるコマンドが動かなかった（126・127）ときは「生きている」側に倒す**。
- 例: #93 レビュー 3 回目（直った形）、`kerr=$(LC_ALL=C kill -0 "$pid" 2>&1)` の文言で「No such process」だけを死んだとみなし、権限エラーは生きている、文言で決められないときは `ps -p` の rc=1 だけを死んだとみなす（126・127 は生きている）。翻訳された文言（日本語の strerror）を偽の `kill` で流しても、死んだプロセスは `ps` が動けば古い・動かなければ 600 秒判定へ、権限エラーは生きている、と安全側に倒れた（bash 3.2 で実測）。文言で分ける形は、**文言が想定と違っても「生きている」に倒れる経路**を必ず用意する。
- 確認日: 2026-12-19（件数: 1）

### GN-017

**bash で外から来た数字（環境変数・設定）を `$(( ))` や `-lt` に入れるときは、先頭の 0 を 8 進数として読ませない（`10#` を付ける）**

- 重さ: 推奨
- 見るところ: `case "$v" in *[!0-9]*) …` で「0 以上の整数」と確かめたあと、その値をそのまま `$(( … + v ))` に入れている箇所。`08`・`09` は「value too great for base」で算術が失敗し、`010` は 8 として読まれる。`$((10#$v))` で 10 進数に揃える。
- なぜ: 確かめ方は通るのに算術で失敗し、`set -u` の下では次の行の未定義の変数で処理ごと止まる。フックでは標準エラーにエラーが出て、本来の処理（同期）が飛ぶ。
- 例: #93 レビュー 1 回目、`templates/sfk/hook-relay` の `env_seconds`。`SFK_HOOK_LOCK_WAIT_SECONDS=08` で作成の合図の `post-checkout` が「08: value too great for base」を出し、作成時の同期を行わなかった（macOS の bash 3.2 で実測）。
- 確認日: 2026-12-19（件数: 1）

### GN-018

**bash で `$(date +%s) + N` を待ちの期限にすると、実際の待ちは N−1〜N 秒になる（N=1 ならほぼ 0 秒もありうる）**

- 重さ: 推奨（その秒数を確かめるテストが揺れるときは必須）
- 見るところ: `deadline=$(( $(date +%s) + N ))` と `[ "$(date +%s)" -lt "$deadline" ]` で待つループ。`date +%s` は秒の切り捨てなので、始めた時刻の秒の中の位置しだいで待ちが最大 1 秒短くなる。環境変数で秒数を小さく（1・2 秒）できる作りだと、値の意味が「0〜1 秒」になる。
- なぜ: 「N 秒待つ」を確かめるテストが、秒の中の位置しだいで通ったり落ちたりする（全件では通り、単体で流すと落ちる、など）。テスト側で幅を受け入れる回避（何度か試す）が要件ごとに食い違いやすい。始めた時刻から経った回数（`sleep` の回数や bash の `SECONDS` を始めに 0 にする等）で測る、または「N 秒以上」を保つ比較にする。
- 例: #93 レビュー 2 回目、`templates/sfk/hook-relay` の作成時のロック待ち（`SFK_HOOK_LOCK_WAIT_SECONDS`）と途中の操作の待ち（`SFK_HOOK_SYNC_WAIT_SECONDS`）。`tests/hook-relay-r9.test.mjs` の「01 は 1 秒待つ（≥ 800ms）」が単体で 3 回続けて落ちた（約 500ms）。R10 のテストは「0〜1 秒の幅がある」として試行を繰り返す回避をしていた。
- 例: #93 レビュー 3 回目（直った形）、`sleep 1` を N 回（作成時は `sleep 0.2` を N×5 回、小数を受けない `sleep` なら 1 秒を N 回）眠った回数で数える形にした。0 は眠らない。テスト側に残った「0〜1 秒の幅」の回避とコメントは、実装を直したら合わせて外す。
- 例: #101 レビュー 1 回目（テスト側）、`tests/hook-relay-r10-r11.test.mjs` の `=08`/`=010` は、ロックを持った時間をロックの中身の `started=`（`date +%s`、秒の切り捨て）から測る。始まりが最大 1 秒早く見えるので「N 秒以上」の下限は最大 1 秒甘くなる（`010` を 8 進で 8 秒待つ退行との余裕は約 1 秒）。秒の切り捨ての値を下限の確かめに使うときは、甘くなる向きと幅を見積もる。
- 確認日: 2026-12-19（件数: 2）

### GN-019

**シェルの `mktemp` は `"${TMPDIR:-/tmp}/<接頭辞>.XXXXXX"` のテンプレートを明示する（macOS の素の `mktemp`・`mktemp -d`・`-t <接頭辞>` は TMPDIR を見ない）**

- 重さ: 必須（同期・フックなど、サンドボックスの中でも動く必要がある経路）/ 推奨（それ以外）
- 見るところ: `bin/sfk`・`sync/*.sh`・`templates/sfk/*`・`templates/githooks/*`・`install.sh` に足した `mktemp`。引数なし・`-d` だけ・`-t <接頭辞>` の形、および「失敗したら素の `mktemp -d` に逃げる」二段目。失敗したときに空のパス（`"$tmp/kit.tar.gz"` が `/kit.tar.gz` になる）を使い続けないか。
- なぜ: macOS の `/usr/bin/mktemp` はテンプレートが無いと `/var/folders/...` に作ろうとする。そこへ書けない環境（Claude Code のサンドボックス）では `Operation not permitted` で落ち、テストでは偽の `mktemp` を挟まないと通らず、本番の不具合が隠れる。Linux では TMPDIR を見るので CI では気づけない。
- 例: #90 レビュー 1 回目、`sync/sync.sh`・`templates/sfk/sync.sh`・`install.sh`・`sync/run-hook.sh` を明示テンプレートに統一し、テストの偽の `mktemp` を外した（直った形）。
- 確認日: 2026-12-19（件数: 1）
