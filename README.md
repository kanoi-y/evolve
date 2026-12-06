# Evolve

Evolve は、解決済みの PR レビュー、バグ修正、CI の失敗から再発防止策を作る、Codex と Claude Code 向けの Agent Skill です。TypeScript・Python・両言語が混在するリポジトリで、修正前後の証拠をもとに、既存の lint、型、テスト、アーキテクチャ制約に組み込める最小の対策を検討します。

## インストール

[`gh skill install` に対応した GitHub CLI](https://cli.github.com/manual/gh_skill_install) を使います。導入先の Git リポジトリで、使うエージェントに合わせて実行してください。

```sh
# Codex
gh skill install kanoi-y/evolve evolve --agent codex --scope project

# Claude Code
gh skill install kanoi-y/evolve evolve --agent claude-code --scope project
```

すべてのプロジェクトで使う場合は、`--scope project` を `--scope user` に変更します。インストール後、対象プロジェクトで新しいセッションを開始してください。

### 手動インストール

リポジトリをクローンし、[`evolve/`](evolve/) ディレクトリを参照ファイルごとコピーします。既に同名のスキルがある場合は、上書き前に内容を比較してください。

| ツール | プロジェクト単位 | ユーザー単位 |
| --- | --- | --- |
| Codex | `.agents/skills/evolve/` | `~/.agents/skills/evolve/` |
| Claude Code | `.claude/skills/evolve/` | `~/.claude/skills/evolve/` |

## 最初の実行

修正が完了している PR を1件選び、まず `dry-run` で分析します。以下の `#128` は対象の PR 番号に置き換えてください。

| ツール | セッションで入力する例 |
| --- | --- |
| Codex | `$evolve learn PR #128 dry-run` |
| Claude Code | `/evolve learn PR #128 dry-run` |

`dry-run` は調査と提案までを行います。提案を確認し、変更案を評価する場合は `dry-run` を外して実行します。PR の取得には GitHub 接続または認証済みの `gh` が必要です。ローカルのコミット履歴、明示された修正指示、CI ログも調査に使えます。

## モード

| モード | 用途 |
| --- | --- |
| `learn` | 解決済みの事例を1件検討し、再発防止策を評価する |
| `bootstrap` | 過去の PR や既存の指示を調べ、対策の優先順位を付ける |
| `optimize` | 既存のルールやテストを統合・簡素化できるか評価する |
| `report` | 記録された対策と検証状況を読み取り専用で要約する |

検証結果は必要に応じて対象プロジェクトの `.evolve/registry.json` に記録します。テストや lint ルールは対象プロジェクトの既存の配置と CI に組み込みます。

## ファイル構成

- [`evolve/SKILL.md`](evolve/SKILL.md) はスキルの起点です。
- [`evolve/references/`](evolve/references/) には調査、検証、言語別の手順と [受け入れシナリオ](evolve/references/acceptance.md) が入っています。
- [`evolve/assets/`](evolve/assets/) には記録用テンプレートと、任意で使える [プロジェクト指示の追記例](evolve/assets/project-instructions.md) が入っています。

## 初期版の制限

v0.1.0 は指示文と参照ファイルで構成されます。専用 CLI、外部 LLM API、サーバー、追加の GitHub Actions は不要です。実プロジェクトでの評価と、Codex・Claude Code 上での動作検証は未実施です。検証に必要な証拠や隔離環境が足りない場合は、判定を保留します。
