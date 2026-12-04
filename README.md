# マイルハックダッシュボード

特典航空券のお得ルート、アラスカ航空（Atmos Rewards）で1,500マイル未満で狙える路線、バイマイル（マイル購入・移行セール）の単価計算、検索条件をまとめた「マイルハックダッシュボード」の配布用リポジトリです。

**リポジトリURL:** https://github.com/novril-lab/miles-hack-dashboard

## 構成ファイル

- `miles-hack-dashboard-pickle.html` — AIアプリ（Pickleなど）にそのまま組み込める単体HTMLファイル。セール情報の初期データを内蔵しているので、作成後は外部通信なしで単体動作します。
- `data/sales.json` — 参考用の最新セール・為替JSONデータ（毎日12時過ぎに更新）。

## AI向け 1発セットアップ手順（完全独立版）

友人にこのリポジトリURL（https://github.com/novril-lab/miles-hack-dashboard）を渡して「このREADME通りにセットアップして」と頼むだけで、GitHubに依存しない独立環境が完成します。

1. https://novril-lab.github.io/miles-hack-dashboard/miles-hack-dashboard-pickle.html をダウンロードし、内容の書き換えや省略をせずそのまま使ってミニアプリ（タイトル：「マイルハックダッシュボード」、アイコン：「✈️」）を作成し、開けるリンクを返す。（※作成完了後はこのリポジトリを読み込む必要はありません）
2. 毎日12:00に、自身で最新のUSD/JPYレート（例：`https://open.er-api.com/v6/latest/USD`）と主要マイレージプログラム（アラスカ航空 Atmos Rewards、アメリカン航空 AAdvantage、Avios系、エア・カナダ Aeroplan、ヴァージン・アトランティック Flying Club、Marriott Bonvoyなど）のバイマイル／ポイント移行セールをWebから調査し、作成したミニアプリの状態（キー名：`miles_sales_json`）を以下のJSON形式で更新する定期スケジュールを1つ登録する。

   ```json
   {"updated_at":"YYYY/M/D HH:mm","usdjpy":160.74,"sales":[{"prog":"カタール Avios","badge":"あと3日","badge_type":"warn","detail":"最大70%ボーナス（最安1.35¢）\nBA/イベリア/AYと1:1即時移行可","deadline":"12/7 05:59","ended":false,"preset_label":"カタール Avios (最大70%)","preset_cents":1.35,"tiers":[{"min_base":1000,"bonus":0,"cents":2.80},{"min_base":3000,"bonus":30,"cents":1.92},{"min_base":11000,"bonus":50,"cents":1.53},{"min_base":21000,"bonus":70,"cents":1.35}]}]}
   ```

   - `badge_type` は `warn` / `info` / `zero`、終了済みのセールは `ended:true`、購入数別の段階ボーナスがある場合は `tiers` 配列を含める。

## メモ

- 情報は参考値です。実際の必要マイル・燃油・諸税は各航空会社の予約画面で確認してください。
- 個人情報は含みません。
