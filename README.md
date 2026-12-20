# Codex Skills

保守調査で使う個人のスキル集です。Backlog の課題、実装、データのどこから調査を始めるかに応じて選べます。

## スキル一覧

| 調べたいこと | スキル | 得られるもの |
| --- | --- | --- |
| 課題の経緯と次に確認すること | [backlog-investigation](skills/backlog-investigation/SKILL.md) | 課題とコメントの要約、実装の調査結果、必要に応じて確認用 SQL |
| 現在のコードがどう動くか | [executable-spec-investigation](skills/executable-spec-investigation/SKILL.md) | 実行経路に沿った分岐条件と根拠となるコード |
| 画面やバッチの対象に入らない理由 | [implementation-investigation-sql](skills/implementation-investigation-sql/SKILL.md) | 実装の条件を再現する SQL と結果の読み方 |
| データの不整合をどう確認するか | [maintenance-investigation-sql](skills/maintenance-investigation-sql/SKILL.md) | 調査用 SELECT 文、既存 SQL のレビューや改善案 |

## Codex への導入

macOS / Linux で以下を実行すると、同名のスキルがある場合はそのまま残し、新しいものだけを追加します。

```sh
git clone https://github.com/splite-hub/codex-skills.git
cd codex-skills
dest="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$dest"
for skill in skills/*; do
  if [ ! -e "$dest/${skill##*/}" ]; then
    cp -R "$skill" "$dest/"
  fi
done
```

Codex を再起動し、調査対象のプロジェクトでスキル名を指定します。Backlog の課題取得には、対象の課題を閲覧できる Backlog 連携が必要です。

## 使用例

注文一覧に表示されない注文を調べる場合、次のように依頼します。

> $implementation-investigation-sql 注文一覧の検索処理を追い、注文 ID を指定して、どの表示条件から外れたかを確認できる SQL を作成してください。

このスキルは先に `executable-spec-investigation` で表示条件を特定し、続いて `maintenance-investigation-sql` で確認用の SQL を組み立てます。個別に導入する場合も、この3件を同じ親ディレクトリに配置してください。

## 構成

[poteto さんの pstack](https://github.com/cursor/plugins/tree/main/pstack) を参考に、各スキルの手順を `skills/<スキル名>/SKILL.md` にまとめています。Codex 用の表示名や入力例は、各スキルの `agents/openai.yaml` に任意で定義します。
