# 📜 更新履歴

更新履歴はこのファイルに記録します。

## v2.0.0（2026-12-09）

### 変更

- HTML/CSS/JS の基礎を再設計（sabasute v3.1.0 方式）。HTML はセマンティック構造（header/nav/main/section/footer、skip link、見出し階層、aria-labelledby）へ書き直し、CSS は style.css をデザイントークン→ベース→レイアウト→コンポーネントの層構成で再編した。配色・雰囲気は従来どおり維持。
- 見出し・ボタンの絵文字を廃止し、テーマ切り替えは SVG アイコン化。フッターはブランド＋説明＋ナビ構成に統一。
- 主ボタン（QRコードを作る）のグラデーションを濃色化し、白文字とのコントラスト 4.5:1 以上を確保。その他の文字色も両テーマで 4.5:1 以上を確認。
- Service Worker のキャッシュ名を qruya-v2 に更新。テストの期待値も合わせて更新。

- コード整形の基準として `.editorconfig` と `.prettierrc.json`（インデント2・二重引用符・セミコロン・LF・末尾改行）を追加し、Web コード一式（HTML/CSS/JS/JSON）に Prettier を適用した（`lib/` の同梱ライブラリと `windows/` は対象外）。整形は見た目のみで、ロジック・文言は不変。
- ディレクトリ構造は sabasute と同じ型（ルートに index.html / style.css / app.js / sw.js / manifest.webmanifest、純粋ロジックは js/、アイコンは icons/、テストは test(s)/、Windows 版は windows/）で両サイトとも既に統一済みのため、資産の移設は行わなかった。公開URLと Service Worker のキャッシュ参照を変えないための判断。

### 維持

- QR 生成方式・設定項目と既定値・描画方式・ダウンロードファイル名 `qruya-qr.png`・エラーメッセージ・テーマ保存キー `qruya-theme`・PWA 要素（manifest、sw.js、icons）はすべて従来どおり。

## v1.0.0（2026-11-28）

### 追加

- コアロジック（`js/qr-core.js`）の単体テストを追加（生成結果のゴールデン検証を含む、22件）。
- CI に手動実行（workflow_dispatch）と単体テストのステップを追加。

### 変更

- 統一開発フローに合わせてリポジトリをゼロから再作成し、バージョンを 1.0.0 にリセット。
- ロジックを DOM 非依存のコア（`js/qr-core.js`）と DOM 配線（`app.js`）に分離（挙動・保存形式は従来どおり）。
- Service Worker のキャッシュ名を qruya-v1 にリセット（旧実装は qruya-v3）。
- Windows 版の exe は Release に添付せず、ビルドスクリプト（`windows/build.bat` / `windows/build.sh`）で生成する形に変更。
- README のテーマ説明を実装どおり（手動トグル）に是正。

### 維持

- QR 生成方式（同梱 qrcode-generator 1.4.4、型番自動選択、UTF-8 符号化）、設定項目と既定値、描画方式（クワイエットゾーン4モジュール・中央寄せ）、ダウンロードファイル名 `qruya-qr.png`、エラーメッセージ、テーマ保存キー `qruya-theme` はすべて従来どおり。
- Windows 版（.NET 8 / WinForms、QRCoder 1.6.0）も同じ仕様で再実装。
