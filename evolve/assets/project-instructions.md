# Optional project instruction

Append the following to existing applicable `AGENTS.md` / `CLAUDE.md` if you want to encourage learning in ordinary sessions. Do not replace existing instructions or add duplicate copies if one file already imports the other.

## 継続的な自己改善

PRレビュー対応・バグ修正・繰り返し発生するCIエラーの解消後、再利用可能な再発防止の機会があれば `evolve` Skill を使用する。指摘者による扱いの差を設けず、仕様と再現可能な証拠で妥当性を判断する。学習結果は可能な限り既存のLint・テスト・型・アーキテクチャ制約として蓄積し、修正前後と正常ケースで検証する。既存の制約・CIを弱めない。改善は原則として機能変更から分離し、無断でコミット・push・PR作成・マージしない。学習する価値がない場合は何も追加しなくてよい。

This instruction encourages invocation; it does not guarantee execution. The explicit `evolve` invocation is the reliable operational entry point (subject to host availability and permissions).
