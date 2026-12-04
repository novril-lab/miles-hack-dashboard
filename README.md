# マイルハックダッシュボード

マイル（特典航空券）とバイマイルをまとめて確認できる、1枚のHTMLでできたダッシュボードです。

**公開URL:** https://novril-lab.github.io/miles-hack-dashboard/

## できること

- **お得ルート** — 燃油サーチャージがゼロになる特典航空券ルートを、アジア／欧米・中東／南米などエリア別に一覧表示
- **アラスカ1500** — アラスカ航空（Atmos Rewards）1,500マイル未満で狙える路線と、ストップオーバーの裏ワザ
- **バイマイル** — マイル購入・移行セールの状況と、円換算シミュレーター（ボーナス段階ごとの実質単価を自動計算）
- **検索・リンク** — 空席検索の条件メモと、各プログラムの公式サイトへのリンク

## セール情報の更新

セール・為替のデータは `data/sales.json` にあります。このファイルを書き換えてpushすれば、ページを開いたときに自動で読み込まれます。

```json
{
  "updated_at": "2026/12/4 12:05",
  "usdjpy": 160.74,
  "sales": [
    {
      "prog": "カタール Avios",
      "badge": "あと3日",
      "badge_type": "warn",
      "detail": "最大70%ボーナス（最安1.35¢）",
      "deadline": "12/7 05:59",
      "ended": false,
      "preset_label": "カタール Avios (最大70%)",
      "preset_cents": 1.35,
      "tiers": [
        { "min_base": 21000, "bonus": 70, "cents": 1.35 }
      ]
    }
  ]
}
```

- `updated_at` … ページ上部に「◯◯時点」として表示
- `usdjpy` … ドル円レート（計算機の初期値）
- `badge_type` … `warn` / `info` / `zero`
- `tiers` … `min_base`（購入マイル数）と `bonus`（ボーナス%）から実質単価 `cents` を段階計算

`data/sales.json` の取得に失敗した場合は、ページ内蔵のデフォルトデータで表示されます。

## Pickleユーザー向け配布ファイル

`miles-hack-dashboard-pickle.html` は、Pickleを使っている人に配布するための単体HTMLです（セール情報もファイル内蔵なので、この1枚だけで動きます）。

配布用URL: https://novril-lab.github.io/miles-hack-dashboard/miles-hack-dashboard-pickle.html

1. `miles-hack-dashboard-pickle.html` をダウンロードする
2. 自分のPickleのチャットに添付して「このHTMLでミニアプリを作って」と送る
3. 検索ボタン付きの自分専用ミニアプリとして使えます

## メモ

- ビルド不要。`index.html` と `data/sales.json` をそのまま置くだけで動きます。
- 情報は参考値です。実際の必要マイル・燃油・諸税は各航空会社の予約画面で確認してください。
