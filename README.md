# openclaw-workspace

OpenClaw ワークスペースのテンプレート（`AGENTS.md` / `SOUL.md` / `IDENTITY.md` / `USER.md` / `TOOLS.md` ほか）です。

## 初期化

1. テンプレート各ファイルのプレースホルダを自身の環境に合わせて編集する
2. `BOOTSTRAP.md` の手順に従って初期化する（完了後も同ファイルは履歴として残置します）
3. 実運用データ（`memory/`、`MEMORY.md`、状態ファイル）はこのリポジトリにコミットしない（`.gitignore` 参照）

## コミットしてはいけないもの

- 秘密情報（トークン・鍵・認証情報）、個人情報（連絡先・位置情報・行動履歴）
- 実ホスト名・実アカウント名が入った実値（`TOOLS.md` にはプレースホルダのみ記入する）
- `memory/`、`MEMORY.md`、`*-state.json` などの実運用データ

## セキュリティ運用

- push 前にシークレットスキャンを実行する（`.github/workflows/secrets.yml`）
- スキャン除外（`.betterleaksignore`）を変更する場合は理由と見直し日をコメントで記録する
- 外向き操作（送信・公開・課金）はカテゴリごとに承認要否を `AGENTS.md` で確認する
