# t-azk

AI にコードを書かせる基盤の設計と品質保証 / Laravel・Vue・PostgreSQL

実際に踏んだ失敗から法則を取り出して書いています。コード例は自宅で書き直した最小再現です。

- 記事: https://zenn.dev/t_azk （読む順番は https://azusv.com に記載しております）
- 再現コード: [azusv-repro](https://github.com/t-azk/azusv-repro)

## まず読む 3 本

1. [「テストが通る」と「守られている」は別](https://zenn.dev/t_azk/articles/ai-tests-passed-24-of-24) — 仕様を反転してもテストが 24/24 で通った。「緑」をどう疑うか
2. [「宣言しない」を違反にする](https://zenn.dev/t_azk/articles/php-attributes-as-ai-guardrails) — AI が書くコードに規約を守らせる仕組みを、属性と静的検査で作った
3. [終了コードで採点する](https://zenn.dev/t_azk/articles/judge-by-exit-code-not-by-llm) — その仕組みが事故を減らしているかを、評価セットで測った
