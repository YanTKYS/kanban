# AGENTS.md

iKanban（単一HTMLのKanbanツール）を開発するエージェント向けの最低限のルールです。機能・データ保存・バックアップ・既知の制限の正本は [README.md](./README.md)、変更履歴は [CHANGELOG.md](./CHANGELOG.md) です。ここには重複して書きません。

## 構成と役割

- `iKanban.html` が実用版、`iKanbanPilot.html` がUI検証用のPilot版です。役割を混同せず、指示のない限り片方の変更をもう片方へ反映しません。
- 各HTMLは、HTML / CSS / JavaScriptを1ファイルにまとめた構成を維持します。ビルド工程、外部ファイルへの分割、外部CDN・外部API・外部ライブラリを追加しません。
- 各HTML先頭のMITライセンス表示（HTMLコメント）を削除しません。

## データの扱い

- 内部の列ID（`todo` / `doing` / `review` / `done`）は固定です。変更できるのは列の表示名だけです。
- `localStorage` のキー（`ikanban.board.v1`、`ikanban.theme.v1`、`ikanban.columnLabels.v1` など）とバックアップJSONの形式（`formatVersion`）を、指示なく変更しません。変更する場合は既存データとの互換と移行を先に確認します。
- 読込・復元・取り消しの失敗時は、既存のデータを上書きしたり消したりしません。保存に失敗したまま画面だけを更新しません（現行の検証・退避の挙動を弱めない）。

## 進め方

- Issueの変更範囲を守り、要件外の再設計・デザイン変更・過剰なテストや追加ルールを入れません。
- 主要な変更は [CHANGELOG.md](./CHANGELOG.md) の方針に従って記載します。仕様が変わる場合は README.md も更新します。
- 配備対象は `.github/workflows/pages.yml` が定める `iKanban.html` と `LICENSE` です。配備対象や配備の仕組みは指示なく変えず、`AGENTS.md` を配備対象に追加しません。
- ブラウザで確認できていない事項は、PRに明記します。
