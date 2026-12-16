<picture>
  <source media="(max-width: 640px)" srcset="assets/header-mobile.png">
  <img src="assets/header.png" alt="Data Engineering · Python / SQL ｜ 時系列データの欠損3件を検出して補完">
</picture>

**PythonとSQLで、集計結果を元の明細までたどれる仕組みを作っています。**

**公開デモ**　[商談ダッシュボード](https://crm-kpi-dashboard-mxzspgar3faejwppknu5x7.streamlit.app/) · [打順別OPS](https://dodgers-war-analysis-n2ayxkwwwkftewh7crwyv4.streamlit.app/)

**[米国株の時系列収集](https://github.com/flopsy212/us-stock-monitor-demo)**　[欠損検出SQL](https://github.com/flopsy212/us-stock-monitor-demo/blob/main/sql/gaps.sql) · [テスト](https://github.com/flopsy212/us-stock-monitor-demo/blob/main/tests/test_monitor.py)<br>
架空の株価データの欠損をSQLiteで検出し、Pythonで3件を復旧。再実行時の再取得は0回です。

**[CRM商談分析](https://github.com/flopsy212/crm-kpi-dashboard)**　[集計SQL](https://github.com/flopsy212/crm-kpi-dashboard/blob/main/sql/kpi_queries.sql) · [画面テスト](https://github.com/flopsy212/crm-kpi-dashboard/blob/main/tests/test_dashboard.py)<br>
商談300件のうち、決着した106件を分母にして受注率を計算。75件の受注で70.8%です。

**[店舗売上ETL](https://github.com/flopsy212/Sales-etl-streamlit)**　[正規化](https://github.com/flopsy212/Sales-etl-streamlit/blob/main/normalize.py) · [再実行テスト](https://github.com/flopsy212/Sales-etl-streamlit/blob/main/tests/test_etl.py)<br>
同じCSVを2回取り込んでも80明細・744,900円のまま。同額の別取引は残します。

**[EC売上マート](https://github.com/flopsy212/bigquery-sales-mart-demo)**　[GoogleSQL](https://github.com/flopsy212/bigquery-sales-mart-demo/blob/main/sql/mart.sql) · [出力CSV](https://github.com/flopsy212/bigquery-sales-mart-demo/blob/main/docs/sales.csv)<br>
返品を明細ごとにまとめてから結合。売上の二重計上を防ぎ、純売上4,000円を照合します。

**その他**　[Excel照合](https://github.com/flopsy212/excel-check-automation) · [営業転換率](https://github.com/flopsy212/sales-kpi-analysis) · [打線比較](https://github.com/flopsy212/dodgers-war-analysis)

個人開発のサンプルです。BigQuery向けのSQLはローカルのDuckDBで検証しました。
