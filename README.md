# Noctrail 法務・サポートページ

| 項目 | 内容 |
| --- | --- |
| 作成日 | 2026-12-08 |
| 更新日 | 2026-12-08 |
| バージョン | 2026.12.08 |
| 作成者 | Claude |
| 更新者 | Claude |

## 概要

iPhone アプリ「Noctrail」（枕元でいびき・寝言と近隣の騒音を記録する。買い切り）のプライバシーポリシー・利用規約・サポートを、
GitHub Pages で公開するためのリポジトリ。

アプリ本体のリポジトリ: `naruberio/noctrail-app`（private）。判断の記録は本体の `docs/decisions.md`。

## ページ一覧

| 用途 | 英語（正本） | 日本語 |
| --- | --- | --- |
| 入口 | `index.html` | （同じページに併記） |
| プライバシーポリシー | `privacy-policy.html` | `privacy-policy-ja.html` |
| 利用規約 | `terms.html` | `terms-ja.html` |
| サポート | `support.html` | `support-ja.html` |

公開後の URL（拡張子なしで登録する。GitHub Pages は `foo.html` を `/foo` でも返す）:

| 用途 | URL |
| --- | --- |
| 入口 | https://naruberio.github.io/noctrail-legal/ |
| プライバシーポリシー | https://naruberio.github.io/noctrail-legal/privacy-policy |
| 利用規約 | https://naruberio.github.io/noctrail-legal/terms |
| サポート | https://naruberio.github.io/noctrail-legal/support |
| 日本語版 | 上の各 URL の末尾に `-ja` |

App Store Connect には、Privacy Policy URL に `/privacy-policy`、Support URL に `/support` を入れる。
アプリの設定画面のリンクも同じ URL にする（本体の定数を 1 か所で持つ）。

## 環境構築

不要。HTML と CSS だけで、ビルドしない（`.nojekyll` で GitHub Pages の Jekyll を通さない）。
手元で見るときは `index.html` をブラウザで開く。

## 使い方（改訂のしかた）

1. 英語と日本語を同じ変更で直す（片方だけ直さない）。冒頭の日付も直す。
2. 下の「実装との対応」と食い違わないか確かめる。アプリの動き（権限・保存・送信・削除）が変わったら、同じ工程でここも直す。
   - とくにマイクの節（プライバシーポリシーの `#prompts`）は、マイクを使うのは「記録のあいだ」と「設定の画面で感度を
     確かめているあいだ」だけで、記録していないときの確かめは録音も保存もせず、設定の画面を離れるか Noctrail が
     バックグラウンドに移ると止まる、という前提で書いている（本体の D-14 の追記 2・D-17）。マイクを使う場面や
     止まる条件が変わったら、同じ工程でこの節を書き直す。
3. 見える文言の決まりを守る（アプリの `CLAUDE.md`・設計書 §5.13）。
   - 医療の語を使わない。例外は利用規約 第 2 条の定型の注意書き 1 文だけで、1 字も変えない。
   - 騒音の記録は「目安」と書く。「証拠」「証明」「evidence」「proof」を使わない。
   - 「端末の中だけに保存」「端末の外に出さない」と書かない（録音は iCloud バックアップに含まれる）。「アプリから外部に送らない」と書く。
   - 価格を書かない（価格は全社で変わりうる）。
4. 改訂したら、本体の `docs/decisions.md` D-14 の手順で確かめる。
5. ブランチを切って PR を出し、main へのマージで公開される。

## ディレクトリ構成

```
index.html                入口（英日併記）
privacy-policy(-ja).html  プライバシーポリシー
terms(-ja).html           利用規約
support(-ja).html         サポート（よくある質問と連絡先）
style.css                 全ページ共通の見た目（アプリと同じ暗い配色）
.nojekyll                 Jekyll を通さない
```

## 実装との対応

| ページの記述 | 本体の根拠 |
| --- | --- |
| 通信しない・解析や広告の SDK なし・「データの収集なし」 | `CLAUDE.md`「通信をしない」・要件 NFR-06・`app.json` の `privacyManifests` |
| 録音は iCloud バックアップに含まれる | `decisions.md` D-10・設計書 §4.3 |
| 権限はマイク・音声認識・通知の 3 つ。音声認識は端末内だけ、通知は音なしのローカル通知 | 設計書 §5.1 の 8・§5.5・§5.11 |
| 遅延中・時間帯の外もマイクを使う理由 | 設計書 §5.11.2 |
| 記録していないときの感度の確かめ（録音も保存もしない・設定の画面を離れるかバックグラウンドで止まる） | `decisions.md` D-17（`feature/kan-1276-meter`。マージ前）・D-14 の追記 2 |
| 記録を丸ごと消すのは夜の詳細の画面の下（一覧からは消さない） | 設計書 §5.6「記録の削除」・`app/night/[id].tsx` |
| 除外は「いびきではない」で、いびきモードのいびきの区間だけ | 要件 FR-REV-06・`src/components/segments/SegmentActionSheet.tsx` |
| 区間の削除・記録の削除・保存の上限は確認してから | 要件 FR-REV-10・FR-STO-02・FR-STO-03、設計書 §5.6・§5.8 |
| PDF の中身・音の大きさは目安 | 要件 FR-SHR-02・FR-SHR-03、設計書 §5.9 |
| 自動停止の既定（9 時間・7 回）・保存の上限（1・2・5 GB、既定 2 GB） | 要件 FR-REC・FR-STO-02 |

## 関連ドキュメント

- 本体 `docs/decisions.md`（このページの方針と置き場の決定）
- 本体 `docs/design-specification.md` §5.10・§5.11・§5.13

## 連絡先

konpei.work@gmail.com
