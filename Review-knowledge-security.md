# セキュリティ

### SC-001

**ガードの高速パス（前段の文字列フィルタ）は、後段の判定が正規化して拾う書き方をすべて通す条件にする**

- 重さ: 必須
- 見るところ: `harness/hooks/lib/guard-sfk-command.sh` のように、Node の判定本体（`scripts/policy/guard-command.mjs`）を起動する前に `grep` で「関係なさそうなコマンド」を素通しさせている箇所。前段が**生のコマンド文字列**に対して保護パス全体（`shared/vendor` など）の部分一致を要求していないか。後段は `path.posix.normalize`・引用符の連結・`./` の除去をしてから照合するため、`shared//vendor`・`shared/./vendor`・`shared/'vendor'`・`"shared"/vendor` は後段なら拒否されるのに前段で落ちる。
- なぜ: 前段で `exit 0` した時点で「許可」が確定するので、前段の条件が後段より狭いと、そのまま保護のすり抜けになる。既定の保護パスは `\.sfk` のような短い断片で前段を組んでいて正規化の差に強いが、設定から足した要素で同じ形を守らないと穴が開く。前段は「後段が拒否しうるものは必ず通す」（偽陰性ゼロ）を条件にし、迷ったら前段を外す（後段を必ず走らせる）。
- 例: #47 レビュー 1 回目、`guard-sfk-command.sh:19-31`。`protectedPaths: ["shared/vendor/"]` で `echo x > shared//vendor/a.ts`・`echo x > shared/./vendor/a.ts`・`rm -rf shared/'vendor'`・`rm -rf "shared"/vendor` が、判定本体単体では拒否（終了コード 1）なのにフック経由では許可（0）になることを実測した。変更前は `protectedPaths` を書いた PJ では前段を飛ばしていたため、これは既存 PJ に対する後退でもある。
- 確認日: 2026-12-16（件数: 1）
