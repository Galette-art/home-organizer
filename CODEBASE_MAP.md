# CODEBASE_MAP — home-organizer（自宅の整理整頓）

作業用クローンの地図。要約であり、コードと食い違うときはコードを正とする。

## ファイル構成
- `index.html` — 画面・スタイル・アプリ処理のすべて（単一ファイル、約1,600行）
- `cloud-sync.js` — Supabase経由のクラウド同期（手動実行が現行仕様）
- `supabase-config.js` / `supabase-setup.sql` — Supabase接続設定と初期化SQL
- `manifest.json` / `service-worker.js` / `icons/` — PWA関連
- `README.md` — 機能仕様の正本
- `CHANGELOG.md` — 変更履歴
- `archive/` — 旧版の保管

## データの持ち方
- 本体データ（locations / items / tags）は localStorage キー `homeOrganizerPhase1` にJSONで保存
- 写真は IndexedDB（PHOTO_STORE）に分離保存し、本体データからは `photo:<id>` 参照で引く。`data:` で始まる値は埋め込み扱い
- 整合性チェックは `validateDataGraph`
- バックアップ書き出し `exportBackup`（index.html:470付近）：写真を解決して `{format:'home-organizer-backup', version:1, exportedAt, data, photos}` のJSONをダウンロード。2026-11-30の修正で、写真データが見つからない参照は失敗にせず、その項目を写真なし（photo=null）として書き出し、件数をトーストで知らせる
- 復元は `restoreBackupFile`：形式と写真の有無を検証してから置き換える（写真参照が残っていると復元できないため、書き出し側で参照を外すのが前提）

## 既知の注意点
- 写真のIndexedDB保存が失敗すると参照だけが残り、旧仕様の書き出しは全体が失敗した（2026-11-30修正済み）
- 「追加」タブのレイアウトはユーザー確定済み。変更しない
- クラウド同期は完全手動。ポップアップではなくステータス表示（fix/manual-backup-no-popup で変更済み）
