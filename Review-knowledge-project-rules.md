# このプロジェクトの規則

### PR-001

**設定キーを足したら「既定値・テンプレート・プリセット・設定リファレンス」の 4 箇所を揃える**

- 重さ: 必須
- 見るところ: `scripts/config.mjs` の `DEFAULT_CONFIG` / `templates/sfk/config.json` / `templates/sfk/presets/*.json` / `docs/config-reference.md` / `scripts/doctor-config.mjs` の `CONFIG_SCHEMA`（#4 以降。doctor の型の検査の表）。プリセットごとに既定値を空にするなら、その理由が issue か注記にあるか。
- なぜ: 1 箇所でも欠けると、導入先 PJ で機能が無言で無効になる（`DEFAULT_CONFIG` が空配列を補うため、エラーにならず気づけない）。
- 例: #35 レビュー 1 回目。`deps` ブロックは 4 箇所揃っていたが、`monorepo.json` の `sharedDirs` だけが空で、同時に配る `templates/orca/orca.yaml` の `sharedDirectories: [node_modules]` と食い違い、monorepo PJ では D1〜D4 の診断が全く働かない状態だった。
- 例: #35 レビュー 2 回目。`monorepo`・`python` の `sharedDirs` は「空のまま」をユーザーが選び、`docs/config-reference.md` にプリセット別の既定値と理由の表、および「空のままだと検知が働かない」注意を明記して決着した（空にするなら理由を文書に残す、が結論）。
- 例: #57 レビュー 1 回目。`worktree.include` をテンプレート・プリセット 3 つ・`docs/config-reference.md` には足したが、`scripts/config.mjs` の `DEFAULT_CONFIG` に入っていなかった（読むのが bash の jq だけでも、JS 側の既定値の正本として揃える）。
- 例: #4 レビュー 1 回目。doctor の型の検査のため `CONFIG_SCHEMA` に `docs/config-reference.md` の表を写した（今回は全キー一致を確認）。揃える箇所が 5 つになったので、表と `CONFIG_SCHEMA` のキー集合を突き合わせるテストがあると抜けを機械で捕まえられる。
- 確認日: 2026-12-18（件数: 3）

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
- 例: #62（3 つ目の版）レビュー 1 回目。`scripts/sfk-commit.sh` と `bin/sfk commit` を足したが、ルート `CLAUDE.md:30` の `scripts/` の列挙と `README.md:60-67` の `.sfk/sfk` の一覧に入っていなかった。`docs/onboarding.md:117` の「エージェントのコミットも止まります」も、`core.hooksPath` を固定する `sfk commit` では事実と合わなくなった。
- 例: #88 レビュー 1 回目。`bin/sfk doctor` に保護パスの差分の確かめを足し、`bin/sfk` の使い方の 1 行は直したが、`README.md:73` の doctor の説明は古いままだった。**doctor の項目を足したら `README.md` の一覧の行も見る**。
- 確認日: 2026-12-19（件数: 4）

### PR-005

**`reusable-policy.yml` は全導入先が `@main` で呼ぶので、入力・出力・実行環境の後方互換と「導入先の中身で変わる既定値」を確かめる**

- 重さ: 必須（後方互換を壊す変更）/ 推奨（既定値の明示）
- 見るところ: `.github/workflows/reusable-policy.yml` の `workflow_call.inputs`（名前・型・既定値）、`runs-on`、`permissions`、使うアクションの版。アクションの版を上げるときは、新しい版で**導入先リポジトリの中身（`package.json` の `packageManager` など）によって挙動が変わる既定値**が増えていないか、ランナーの最低要件（`runs-on` が `ubuntu-latest` 固定なら気にしなくてよい）、呼び出し側のトリガー（`templates/github/workflows/sfk-policy.yml` は `pull_request`）で影響する破壊的変更か。
- なぜ: 導入先は版を固定せず `@main` を呼ぶため、ここでの変更はマージした瞬間に全導入先の全 PR へ効き、導入先側では直せない。導入先ごとに中身が違うので、sfk 自身の CI が通っても導入先で壊れうる。
- 例: #40 レビュー 1 回目。`checkout@v7`・`setup-node@v7` へ上げるとき、入力・出力・`runs-on`・`permissions` は不変、`setup-node` の自動キャッシュ（`packageManager` が npm のとき既定で有効）は `package-manager-cache: false` で明示的に止めていた（ポリシー判定は依存を入れないので、キャッシュは無駄なうえロックファイルの有無で挙動が変わる）。良い例。
- 例: #55 レビュー 1 回目。ワークフローから `check-pr.mjs` に `--default-branch` を足した。ワークフローは `@main`、スクリプトは `sfk-ref` の版なので、**古い版のスクリプトが知らない引数を受けても落ちないか**（`readArgs` が初版から未知のキーを読み捨てる形か）と、逆に古いワークフロー＋新しいスクリプトで引数が来ないときにフェイルオープンになるか（`actions/checkout` は `refs/remotes/origin/HEAD` を作らないので代わりの読み方は CI ではほぼ効かない）を確かめた。どちらも問題なし。良い例。
- 確認日: 2026-12-18（件数: 2）

### PR-006

**導入先のファイルを消す・上書きする処理は、git の追跡を確かめ、「確かめられない」ときの倒し方を決めておく**

- 重さ: 必須（追跡済みのファイルを無言で消す・書き換える）/ 推奨（判定の書き方の揃え）
- 見るところ: `sync/deploy.sh`・`sync/git-entry.sh`・`scripts/upgrade-templates.mjs` など、導入先の作業ツリーで `rm`・`cp`・`mv` する箇所。消す根拠が sfk 側の記録（`.sfk/.manifest` 等）だけになっていないか。追跡の判定は `git --literal-pathspecs ... ls-files --error-unmatch -- <path>` の形か（記録の行がそのまま pathspec の魔法として解釈されない）。git が無い・リポジトリでないときにどちらへ倒すかがコメントとテストで決まっているか。記録から外したファイルが、`init.sh`・`doctor` の「追跡されたまま残っている」案内（#19）から見えなくなってよいか。
- なぜ: ルート `CLAUDE.md` §1.3 の非破壊アップグレード。sfk の記録は古くなりうる（導入先が後から追跡に入れる、テンプレートが廃止される）ので、記録だけを信じると導入先が管理しているファイルを `--force` で消す。逆に記録から外すと、案内の対象からも外れて古いファイルが無言で残る。
- 例: #66 レビュー 1 回目、`sync/deploy.sh` の古い `.manifest` の掃除が、導入先が追跡する `.worktreeinclude` を消していた。`is_git_tracked` で追跡済みを飛ばし、新しい `.manifest` からは「配らない追跡済み」と「消さずに残した追跡済み」だけを外す（配り続ける追跡済みは記録に残して #19 の案内を生かす）形で直った。git が無いときは従来どおり掃除（フェイルオープン）。判定を呼ぶのは掃除対象の行だけなので、git の起動は「1 + 廃止された行の数」で済む。
- 例: #94 レビュー 2 回目、`scripts/upgrade-templates.mjs` の `writeFileEnsured` を「一時ファイルに書いて `rename`」に変えた（動いているシムを読み途中で壊さないため）が、シムだけでなく `.gitignore`・`.claude/settings.json` など全部の書き込みに効いた。導入先がシンボリックリンクにしているファイル（共有の設定・dotfiles）は、リンクが通常ファイルに置き換わり、リンク先は更新されなくなる（実測。それまでの `writeFileSync` はリンク先へ書いていた）。**書き方（上書き → 置き換え）を変えるときも、シンボリックリンク・ハードリンク・所有者が変わらないかを見る**。置き換えが要るものだけに絞るか、`realpath` の先に一時ファイルを置く。
- 例（直った形）: #94 レビュー 3 回目、置き換えはシム 3 つだけ（引数 `{ atomic: true }`）にし、ほかは従来の `writeFileSync`。シムがリンクなら `realpathSync` の実体の隣に一時ファイルを置いて `rename` する。リンクのまま残りリンク先が更新されることをテストで固定した。なお `realpath` が失敗する壊れたリンクは、通常ファイルに置き換わる（倒し方として許容するならコメントに書く）。
- 例: #69 レビュー 1 回目、判定を `sfk_git_tracked`（`sync/git-tracked.sh`）にまとめた。`--literal-pathspecs` は、利用者の環境に `GIT_GLOB_PATHSPECS=1`・`GIT_ICASE_PATHSPECS=1` があると git が `fatal: global 'literal' pathspec setting is incompatible…` で失敗し（実測）、関数は「git が失敗 = 追跡なし」で 1 を返す。結果、追跡している `.worktreeinclude` を書き換え、古い `.manifest` の追跡済みファイルを消す側に倒れる。**`--literal-pathspecs` を付けるなら、同じ subshell で `GIT_LITERAL_PATHSPECS`・`GIT_GLOB_PATHSPECS`・`GIT_NOGLOB_PATHSPECS`・`GIT_ICASE_PATHSPECS` も外す**。あわせて「git が失敗した（判定できない）」と「追跡なし」を同じ終了コードにすると、消す側の呼び出し口が倒し方を選べない（GN-005）。
- 例: #5 レビュー 1 回目、doctor のシムの追跡の確かめ（`sfk_untracked_shim_paths`）が `git --literal-pathspecs ls-files` の失敗を `|| return 0`（未追跡なし）で受け、`GIT_GLOB_PATHSPECS=1` の環境で未追跡のシムがあっても `[OK] … 追跡されています` と出た（実測）。#69 と同じ環境変数の穴に、「判定できない → 問題なし」の倒し方（GN-005・TS-002）が重なった形。**診断の側は、git が失敗したら OK ではなく「確かめられない」を出す**。
- 例: #31 レビュー 1 回目、旧フックの残りを消すコマンドの案内。追跡の判定 `git ls-files -- <パス>` に `--literal-pathspecs` が無く、未追跡の `.claude/hooks/a[1].sh` が、追跡済みで**参照されている** `a1.sh` に当たって「追跡済み」と判定され、`git rm -r -- .claude/hooks/a\[1\].sh` を案内した。このコマンドは git の pathspec として `a1.sh` を消す（`git rm -n` で実測）。**利用者に打たせる `git rm`/`git add` の案内も、判定と同じく pathspec の魔法を無効にした形（`git --literal-pathspecs rm …` か `:(literal)`）で出す**。
- 例（直った形）: #69 レビュー 2 回目、`sfk_git_tracked` が 0（追跡）・1（追跡なし。git が無い・リポジトリでない）・2（リポジトリの中なのに git が失敗）を返し、「リポジトリの中か」は git を使わず `<root>` かその上の `.git`（ファイルも可）で決める形になった。消す・上書きする側（`deploy.sh`・`git-entry.sh`・`upgrade-templates`）は 2 で残す側、診断（`init.sh`・`doctor`）は 2 で WARN。ただし診断の前段に `git rev-parse --is-inside-work-tree` の門があり、safe.directory のように**リポジトリの発見そのものが失敗する**ときは門で落ちて 2 の分岐に届かず、行ごと黙って消える（壊れた index は rev-parse が通るので届く）。**「判定できない」を足したら、呼び出し元の前段の門が同じ失敗で先に黙っていないかも見る**。また消さずに残した廃止ファイルを新しい `.manifest` に戻す形は、次の同期で掃除をやり直せる一方、そのファイルがガード（`guard-sfk-write.sh` の manifest 保護）の対象に残る点も意図として確かめる。
- 例: #5・#31 レビュー 2 回目、`git rev-parse --is-inside-work-tree` の失敗をどちらも「リポジトリでない」に寄せていた。#5 は `GIT_TEST_ASSUME_DIFFERENT_OWNER=1`（safe.directory の拒否）と壊れた `.git/HEAD` で戻り値 1 になり、doctor は行ごと黙り、init は git のリポジトリなのに「git のリポジトリにしたうえで」と案内した（実測）。#31 は `ls-files … | head -n 1` でパイプの終了コードが `head` のものになり、壊れた index で git が失敗すると追跡済みのフックに `git rm` でなく `rm -r` を案内した（実測）。**「git が失敗した」を拾うなら、git の終了コードをパイプで消さず、「リポジトリか」は #69 のように git を使わず `.git` の有無で決める**。
- 例（直った形）: #31 レビュー 3 回目、`bin/sfk` の `check_orphan_legacy_hooks`。「リポジトリの中か」は `.git` の有無（`_orphan_in_repo`）、git が使えたかは別のフラグ（`git_ok`）に分け、`ls-files` の終了コードはパイプを通さず `|| ls_rc=$?` で受ける。確かめられないもの（safe.directory・壊れた index・壊れた HEAD・git が無い）は `rm -r` に寄せず、`git rm -r -- ':(literal)…'` を先に試す案内の別枠にし、置き場を決められない `.githooks/` は挙げない（消さない側）。4 通りとも参照されているフックに当たらないことを実測。残る細かな点は、git が無いときも「git が失敗して」の文言になること。
- 確認日: 2026-12-19（件数: 8）

### PR-007

**ハーネスの手順（`process.md` の手順 1〜7・担当の段階）を変えたら、要約と「手順 N へ戻る」の参照も揃える**

- 重さ: 推奨
- 見るところ: `harness/rules/process.md` の手順の名前・中身を変えたとき、`harness/rules/agy-adapter.md` の「手順 1〜7（1: … → 2: … ）」の要約行と担当の表、各 `harness/agents/*.md` の `description`、`process.md` 内の「手順 N からやり直す」「手順 N に戻る」の参照が、新しい中身で読んでも正しいか（戻った先で余計な段階（ユーザーの承認待ちなど）をくり返さないか）。
- なぜ: 配る `.claude/CLAUDE.md` は `process.md` から作られるが、AGY 向けの要約や戻りの参照は手で写した文なので、片方だけ直すと担当や AGY が古い手順で動く。
- 例: #60 レビュー 1 回目。手順 2 を「実装とテスト計画」、手順 3 に計画の確認・承認を足したが、`agy-adapter.md:48` の要約は「2: 実装 → 3: テスト」のまま。手順 5 の「手順 3 からやり直します」は、計画の確認・承認までくり返すとも読めた。
- 確認日: 2026-12-18（件数: 1）

### PR-008

**導入先にコミットされるシム（`templates/sfk/*`・`templates/githooks/*`）に足す処理は、後から直せない前提で見る**

- 重さ: 必須（フェイルオープン・無出力・時間の上限の欠け）/ 推奨（キット側に置ける処理をシムに置いている）
- 見るところ: `templates/sfk/sync.sh`・`templates/sfk/sfk`・`templates/sfk/run-hook.sh`・`templates/sfk/hook-relay`・`templates/githooks/*` の差分。(1) その処理はキット（`.sfk/kit/`）の側に置けないか。(2) シムに置くなら、同期の本体と同じ守り（外部コマンドの時間の上限と認証の問いを出さない、標準出力・標準エラーに出さない、失敗しても 0 で抜ける、引数の端（値の無いオプション））を全部そろえているか。同期の本体から写した部分に、本体の古い欠けをそのまま持ち込んでいないか。
- なぜ: キットは自動同期で全導入先に届くが、シムは導入先で `./.sfk/sfk update` とコミットをするまで古いまま残る（#94 の目的そのもの）。シムに入れた欠けは、直しても届くまでに長くかかり、届かない導入先も残る。
- 例: #94 レビュー 1 回目。キットが無いときの取得を新しいシムに置いた際、同期の本体の `git ls-remote`（時間の上限・`GIT_TERMINAL_PROMPT=0` 無し）と `write_status`（GN-015 の形）をそのまま写していた。
- 確認日: 2026-12-19（件数: 1）

### PR-009

**「どこからも参照されていない」と判定して削除を案内する診断は、参照元を広めに取り、判定の範囲を案内の文に書く**

- 重さ: 推奨
- 見るところ: `bin/sfk doctor` などで、ファイルが使われていないことを「特定の設定ファイルに名前が無い」で判定し、`git rm`・`rm` を案内する処理。参照元に、sfk 自身の設定（`.sfk/config.json` の `customCommitChecks`・`commands.*`）、ほかのフック置き場（`.githooks/*`）、Claude Code の別の書き場所（エージェント・スキルの frontmatter の `hooks`、`statusLine`）、`package.json` の scripts・CI が入っているか。入れないなら、警告の文に「どこを見たか」と「ほかから呼んでいないか確かめる」を書いているか。
- なぜ: 見落とした参照元から使っている PJ 固有のファイルに WARN と削除コマンドが出る。利用者は案内をそのまま打ちやすく、ルート `CLAUDE.md` §1.3（PJ 固有の設定を壊さない）に反する結果になる。判定は「参照あり」側に倒れる（誤って残す）ほうが害が小さい。
- 例: #31 レビュー 1 回目、参照元を `.claude/settings.json`・`.claude/settings.local.json`・`.agents/hooks.json` に限っていた。`.sfk/config.json` の `customCommitChecks: ["bash .claude/hooks/check-x.sh"]` で使っているフックに `[WARN]` と `git rm -r --` の案内が出た（実測）。
- 確認日: 2026-12-19（件数: 1）

### PR-010

**プリセットの `testWatchPaths` を絞る・init で削る変更は、決めた構成の外にあるソースの変更で pre-commit のテストが一度も流れなくならないかを見る**

- 重さ: 推奨（仕様が監視パスの一覧を決めているときは、仕様の直しとしてメインに渡す）
- 見るところ: `templates/sfk/presets/*.json` の `commands.testWatchPaths` から、構成に依らないパターン（`*.py`・`*.ts` など）を外す変更と、init で「実在しないもの」を落とす処理（`scripts/watch-paths.mjs`）。残る一覧が、その言語で一般的な別の構成（Python の flat レイアウト `<pkg>/`・ルート直下のモジュールなど）のソースに当たるか。
- なぜ: `testWatchPaths` が空でなく、どれにも当たらない変更は pre-commit がテストを飛ばす（`harness/hooks/git/pre-commit.sh`）。「空なら全変更で流す」の安全側から外れ、ソースだけを直したコミットが無言で通る。困るのは導入後しばらくしてからで、利用者は気付けない。
- 例: #33 レビュー 1 回目、python プリセットが `src`・`test`・`tests`・`pyproject.toml` だけになり（`*.py` を外した。R4 の指定）、`<pkg>/` と `tests/` の flat レイアウトでは init 後に `tests`・`pyproject.toml` だけが残って、パッケージのコードだけを直したコミットでテストが流れない。nuxt プリセット（#3）は `*.ts`・`*.vue` などのパターンを残しているので同じことは起きない。
- 確認日: 2026-12-19（件数: 1）
