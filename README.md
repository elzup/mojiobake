# mojiobake

文字化け faker — seed 付き乱数で「それっぽい化け文字列」を生成する npm モジュール + demo。

- 実在のエンコーディング事故の忠実な再現は目指さない
- 非可逆でよい (元に戻せなくてよい)
- seed 付き乱数なので、同じ seed なら同じ化けを再現できる (faker.js の文字化け版)

## 生成の系統 (予定)

バイト破壊 / Zalgo / グリフすり替え / 断片混入 / フォント依存字形

## status

構想段階。設計メモは start-stations リポジトリの `ideas/mojibake-lab.md` にある。
