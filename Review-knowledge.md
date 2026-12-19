# レビューのナレッジ

<!-- このページと _Sidebar は sfk（.sfk/sfk wiki push）が作る。手で直さない。 -->

コードレビューで見つけた観点。レビュー担当（`.claude/agents/code-reviewer.md`）が足し・直し・統合・廃止する。目的・読み方・書き方・見直しの決まりは [Review-knowledge-guide](Review-knowledge-guide)、統合・廃止の記録は [Review-knowledge-history](Review-knowledge-history)。

## 目次（56 項目）

- [このプロジェクトの規則](Review-knowledge-project-rules)（10 項目）
  - [PR-001](Review-knowledge-project-rules#pr-001) 設定キーを足したら「既定値・テンプレート・プリセット・設定リファレンス」の 4 箇所を揃える
  - [PR-002](Review-knowledge-project-rules#pr-002) `doctor` の表示ラベル（`\[OK\]`/`\[WARN\]`/`\[NG\]`）と終了コードの対応を全箇所で揃える
  - [PR-003](Review-knowledge-project-rules#pr-003) `set -eu` の bash で外部コマンドの出力を集計するときは、パイプを使わず here-doc で読む
  - [PR-004](Review-knowledge-project-rules#pr-004) `scripts/` に実行単位を足したら、ルート `CLAUDE.md` §2 の一覧と利用者向けの説明も揃える
  - [PR-005](Review-knowledge-project-rules#pr-005) `reusable-policy.yml` は全導入先が `@main` で呼ぶので、入力・出力・実行環境の後方互換と「導入先の中身で変わる既定値」を確かめる
  - [PR-006](Review-knowledge-project-rules#pr-006) 導入先のファイルを消す・上書きする処理は、git の追跡を確かめ、「確かめられない」ときの倒し方を決めておく
  - [PR-007](Review-knowledge-project-rules#pr-007) ハーネスの手順（`process.md` の手順 1〜7・担当の段階）を変えたら、要約と「手順 N へ戻る」の参照も揃える
  - [PR-008](Review-knowledge-project-rules#pr-008) 導入先にコミットされるシム（`templates/sfk/*`・`templates/githooks/*`）に足す処理は、後から直せない前提で見る
  - [PR-009](Review-knowledge-project-rules#pr-009) 「どこからも参照されていない」と判定して削除を案内する診断は、参照元を広めに取り、判定の範囲を案内の文に書く
  - [PR-010](Review-knowledge-project-rules#pr-010) プリセットの `testWatchPaths` を絞る・init で削る変更は、決めた構成の外にあるソースの変更で pre-commit のテストが一度も流れなくならないかを見る
- [一般的なコーディング規則](Review-knowledge-general)（19 項目）
  - [GN-001](Review-knowledge-general#gn-001) ESM スクリプトの「直接実行の判定」は `fileURLToPath(import.meta.url)` で比較する
  - [GN-002](Review-knowledge-general#gn-002) 別の関数が作った表示用の文章を正規表現で削って再利用しない
  - [GN-003](Review-knowledge-general#gn-003) 設定ファイル由来の値をそのまま `.map()` せず、診断処理の `catch` を無言で終わらせない
  - [GN-004](Review-knowledge-general#gn-004) ESM CLI の終了コードは `process.exitCode` に代入する（`process.exit` は stdout を切り落としうる）
  - [GN-005](Review-knowledge-general#gn-005) 「判定できない」と「不一致」を分けて報告する（比較の前提が崩れていないか先に確かめる）
  - [GN-006](Review-knowledge-general#gn-006) フォールバック（代わりの置き場・親の kit など）は、同じ前提の崩れが起きうる呼び出し口すべてに効かせる
  - [GN-007](Review-knowledge-general#gn-007) 同じ用語（「親のチェックアウト」など）を、ファイルごとに別の方法で求めない
  - [GN-008](Review-knowledge-general#gn-008) git の出力を組み合わせるときは、サブコマンドごとのパスの基準（トップレベル基準か cwd 基準か）を揃える
  - [GN-009](Review-knowledge-general#gn-009) Markdown を行単位で読む自前の処理は、コードブロックを「開始と同じ記号・同じ長さ以上」で閉じる
  - [GN-010](Review-knowledge-general#gn-010) `gh` に `owner/repo` を明示して渡すときは、origin のホストも落とさない（`HOST/OWNER/REPO` か `GH_HOST`）
  - [GN-011](Review-knowledge-general#gn-011) 自前の字句解析のループは、どの分岐にも当たらない文字でも必ず 1 文字以上読み進める
  - [GN-012](Review-knowledge-general#gn-012) 同じ字句解析（引用符・ヒアドキュメントの状態の持ち方）を複数のファイルに写して持たない
  - [GN-013](Review-knowledge-general#gn-013) `LC_ALL=C` の bash で `${#x}` を「文字数」として使わない（バイト数になる）
  - [GN-014](Review-knowledge-general#gn-014) 時間で打ち切る外部コマンド（`git ls-remote` など）は、対話の入力待ちと、打ち切った後に残る子プロセスも塞ぐ
  - [GN-015](Review-knowledge-general#gn-015) 出力を出さない契約の bash で、`cmd > file 2>/dev/null` を「書けなくても黙る」書き方として使わない
  - [GN-016](Review-knowledge-general#gn-016) 自前のロックファイルは「取れない（作れない）」と「使用中」を分け、古いロックの判定から削除までの間に他人が取り直す競合と、`kill -0` の権限エラーを考える
  - [GN-017](Review-knowledge-general#gn-017) bash で外から来た数字（環境変数・設定）を `$(( ))` や `-lt` に入れるときは、先頭の 0 を 8 進数として読ませない（`10#` を付ける）
  - [GN-018](Review-knowledge-general#gn-018) bash で `$(date +%s) + N` を待ちの期限にすると、実際の待ちは N−1〜N 秒になる（N=1 ならほぼ 0 秒もありうる）
  - [GN-019](Review-knowledge-general#gn-019) シェルの `mktemp` は `"${TMPDIR:-/tmp}/<接頭辞>.XXXXXX"` のテンプレートを明示する（macOS の素の `mktemp`・`mktemp -d`・`-t <接頭辞>` は TMPDIR を見ない）
- [テストコード](Review-knowledge-testing)（11 項目）
  - [TS-001](Review-knowledge-testing#ts-001) テスト名に issue 番号を入れて、要件まで辿れるようにする
  - [TS-002](Review-knowledge-testing#ts-002) 「一致しています」「問題なし」を出す分岐は、比較が 1 件でも行われたときだけ通るか確かめる
  - [TS-003](Review-knowledge-testing#ts-003) フック（`harness/hooks/**`）の挙動を変えたら、ディスパッチャ経由の契約テストで出力を固定する
  - [TS-004](Review-knowledge-testing#ts-004) CLI の結合テストで `install.sh` による導入を `it` ごとに繰り返さない（1 ファイルで全体の時間を支配しない）
  - [TS-005](Review-knowledge-testing#ts-005) 期待値を決められる入力で、「どちらでもよい」マッチャーを使わない
  - [TS-006](Review-knowledge-testing#ts-006) 優先順のある決め方（引数 → 設定 → 既定など）は、上位と下位が食い違う入力で順を固定する
  - [TS-007](Review-knowledge-testing#ts-007) 文書（エージェント定義・README など）を要件とするテストは、文の言い回しではなく、手順に欠かせない語の有無と順序で確かめる
  - [TS-008](Review-knowledge-testing#ts-008) 外部 CLI（`gh` など）を呼ぶ経路は、その要件を確かめるテスト以外でも偽物か無効化で塞ぐ
  - [TS-009](Review-knowledge-testing#ts-009) 外部 CLI の偽物は、本体が渡す加工のオプション（`--jq`・`--template`・`--format` など）を読み捨てず、本物と同じ形の生データに適用する
  - [TS-010](Review-knowledge-testing#ts-010) 時間の上限を確かめるテストを負荷に強くするときは、上限を緩めずに「同時に流した比較対象との差」や印で見る
  - [TS-011](Review-knowledge-testing#ts-011) 「source して関数を呼ぶ」テストを `bash -c '. "$0"; f "$@"' <lib>` で書かない（ライブラリの直接実行の判定に当たり、関数の経路を通らない）
- [セキュリティ](Review-knowledge-security)（14 項目）
  - [SC-001](Review-knowledge-security#sc-001) ガードの高速パス（前段の文字列フィルタ）は、後段の判定が正規化して拾う書き方をすべて通す条件にする
  - [SC-002](Review-knowledge-security#sc-002) シェルの自前パーサで「コマンド名」や括弧の範囲を決めるときは、予約語・`{ }`・コメント・`case` の `)` を考える
  - [SC-003](Review-knowledge-security#sc-003) ガードで「判定できない」ときに許可へ倒す例外を作るなら、その例外が保護対象の名前を通さないか確かめる
  - [SC-004](Review-knowledge-security#sc-004) ガードがコマンド文字列からオプションの値を取り出すときは、そのコマンドが実際に使う値と同じものを選ぶ（重複は最後・引用符の中の語は拾わない）
  - [SC-005](Review-knowledge-security#sc-005) フックの拒否理由に、環境変数を展開した値をそのまま載せない
  - [SC-006](Review-knowledge-security#sc-006) 自前のシェル字句解析で「データ（本文・引用符の中）」として外す範囲が、bash が実際にコマンドとして実行する経路を含んでいないか確かめる
  - [SC-007](Review-knowledge-security#sc-007) 引用符で囲まない展開（`$X`・`$(…)`）は、値の位置にあっても語の数を変えうるので、オプションの位置を決めたことにしない
  - [SC-008](Review-knowledge-security#sc-008) 自前でコマンドを語に分けるときは、区切りを bash と同じ（空白とタブ）にし、bash が区切らない文字で区切らない
  - [SC-009](Review-knowledge-security#sc-009) 自前でオプションを読み飛ばしてサブコマンドや値の位置を決めるときは、知らないオプションを「値を取らない」として飛ばさない
  - [SC-010](Review-knowledge-security#sc-010) 引用符を外して語を照合する前処理は、`$'…'`・`$"…"` の `$` も扱う（引用符だけ外すと別の語になる）
  - [SC-011](Review-knowledge-security#sc-011) 行の継続（バックスラッシュ + 改行）を外す前処理は、bash が継続と読まない形（エスケープしたバックスラッシュ・コメントの末尾）まで外さない
  - [SC-012](Review-knowledge-security#sc-012) シェルで一時ファイルを `${TMPDIR:-/tmp}/<名前>.$$` のような決め打ちの名前で作らず、`mktemp` で作って `trap` で消す
  - [SC-013](Review-knowledge-security#sc-013) ガードを「厳しくする」変更は、語をデータとして渡す日常の使い方（検索・本文の引数・メッセージ）を新たに止めないか、変更前と比べて確かめる
  - [SC-014](Review-knowledge-security#sc-014) 導入先で自動で流すコマンドの既定値（プリセットの `test`・`preCommitTest` など）に `npx <パッケージ>` を使うなら、入っていないパッケージを取りに行かない形（`npx --no`）にする
- [パフォーマンス](Review-knowledge-performance)（2 項目）
  - [PF-001](Review-knowledge-performance#pf-001) 候補の数に上限を設けたら、上限を超えた後は計算を打ち切る（入力の長さに比例して増え続けさせない）
  - [PF-002](Review-knowledge-performance#pf-002) bash で「残りの文字列を先頭から削りながら」読むと、特別な文字の数 × 文字列の長さで遅くなる
