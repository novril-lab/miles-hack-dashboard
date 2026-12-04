# マイルハックダッシュボード

特典航空券のお得ルート、アラスカ航空（Atmos Rewards）1,500マイル未満で狙える路線、バイマイル（マイル購入・移行セール）の単価計算、空席検索の条件を1画面にまとめた「マイルハックダッシュボード」の配布用リポジトリです。

**リポジトリURL:** https://github.com/novril-lab/miles-hack-dashboard

## 構成ファイル

- `miles-hack-dashboard-pickle.html` — AIアプリ（Pickleなど）にそのまま組み込める単体HTMLファイル。セール情報の初期値も内蔵しているので、この1枚だけで動きます。
- `data/sales.json` — 毎日12時過ぎに自動更新される最新の為替レート・バイマイル／移行セール情報。

## AI向け 1発セットアップ手順

友人にこのリポジトリのURL（https://github.com/novril-lab/miles-hack-dashboard）を渡して「このREADME通りにセットアップして」と頼むだけで動きます。

1. `https://novril-lab.github.io/miles-hack-dashboard/miles-hack-dashboard-pickle.html` をダウンロードし、内容の書き換えや省略をせずそのまま使ってミニアプリ（タイトル：「マイルハックダッシュボード」、アイコン：「✈️」）を作成し、開けるリンクを返す。
2. 毎日12:15に `https://novril-lab.github.io/miles-hack-dashboard/data/sales.json` を読み取り、作成したミニアプリの状態（キー名：`miles_sales_json`）をそのJSONの中身で上書き更新する定期スケジュールを1つ登録する。

## メモ

- `data/sales.json` は毎日12時過ぎに更新され、`updated_at` に「◯◯時点」として表示されます。
- 情報は参考値です。実際の必要マイル・燃油・諸税は各航空会社の予約画面で確認してください。
