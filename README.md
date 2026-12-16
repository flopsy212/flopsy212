![Data Engineering · Python / SQL ｜ 時系列データの欠損3件を検出して補完](assets/header.png)

**PythonとSQLで、集計結果を元の明細までたどれる仕組みを作っています。**

たとえば店舗売上のサンプルでは、同じCSVを2回取り込んでも **80明細・744,900円**。同額の別取引は残します。

| 個人開発 | サンプルで確かめられること | 実装・デモ |
| :--- | :--- | :--- |
| [米国株の時系列収集](https://github.com/flopsy212/us-stock-monitor-demo) | 欠けた3件を再取得し、12件すべてを保存 | [欠損検出SQL](https://github.com/flopsy212/us-stock-monitor-demo/blob/main/sql/gaps.sql) · [復旧テスト](https://github.com/flopsy212/us-stock-monitor-demo/blob/main/tests/test_monitor.py) |
| [CRM商談分析](https://github.com/flopsy212/crm-kpi-dashboard) | 決着した106件のうち75件を受注（70.8%） | [公開デモ](https://crm-kpi-dashboard-mxzspgar3faejwppknu5x7.streamlit.app/) · [集計SQL](https://github.com/flopsy212/crm-kpi-dashboard/blob/main/sql/kpi_queries.sql) |
| [店舗売上ETL](https://github.com/flopsy212/Sales-etl-streamlit) | CSV・Excelの表記をそろえ、二重計上を防止 | [正規化](https://github.com/flopsy212/Sales-etl-streamlit/blob/main/normalize.py) · [再実行テスト](https://github.com/flopsy212/Sales-etl-streamlit/blob/main/tests/test_etl.py) |
| [EC売上マート](https://github.com/flopsy212/bigquery-sales-mart-demo) | 返品を明細ごとにまとめ、純売上4,000円を照合 | [BigQuery向けSQL](https://github.com/flopsy212/bigquery-sales-mart-demo/blob/main/sql/mart.sql) |

**ほかの作品**　[ExcelのID照合](https://github.com/flopsy212/excel-check-automation)　·　[打線比較](https://github.com/flopsy212/dodgers-war-analysis)（[公開デモ](https://dodgers-war-analysis-n2ayxkwwwkftewh7crwyv4.streamlit.app/)）　·　[営業活動の転換率](https://github.com/flopsy212/sales-kpi-analysis)

架空のデータやサンプルを使っています。BigQuery向けのSQLはローカルのDuckDBで検証しました。
