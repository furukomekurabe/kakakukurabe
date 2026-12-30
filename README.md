# かかくくらべ（価格監視メディア）

- サイト名：かかくくらべ（2026-12-30決定。「たんかくらべ」は既存サイトTANKAと被るため不採用）
- 公開URL（予定）：https://furukomekurabe.github.io/kakakukurabe/ （GitHubリポジトリ furukomekurabe/kakakukurabe）
- 形態：週次自動収集 → 単価ランキング → note週次発信＋X値下がり速報 → アフィリエイト
- 差別化：固定SKUの価格履歴蓄積による買い時判定（過去90日の最安比）。競合 TANKA・まいにち単価は楽天のみ＆ジャンル最安方式。
- データ：data/sku_list.csv（固定40品）、data/price_history.csv（価格履歴）
- データ取得：Yahoo!ショッピングAPI（Client IDは ~/workspace/price-watch/yahoo_api.env）。API疎通は403で切り分け中（2026-12-30時点）。
- GitHub準備に必要なユーザー作業：リポジトリ kakakukurabe の作成と、発行済みトークンの対象リポジトリへの追加（くらべ倉庫のときと同じ手順）。
