# 予備のデータ（第7回）

第7回の演習ノートブック（`E07_open_data.ipynb`）が，Open-Meteo から気象データを取得できないときに読むデータ．

| ファイル | 都市 | 要求した北緯，東経（度） |
|---|---|---|
| `saitama.json` | さいたま市 | 35.86，139.65 |
| `sapporo.json` | 札幌市 | 43.06，141.35 |
| `naha.json` | 那覇市 | 26.21，127.68 |

- 中身：Open-Meteo Historical Weather API（<https://archive-api.open-meteo.com/v1/archive>）の応答の本体（JSON）．値は変えていない
- 条件：ノートブックの関数 `get_weather` と同じ
  - 期間：2025-01-01〜2025-12-31（365日）
  - 日ごとの値：`temperature_2m_max`（日最高気温，℃），`temperature_2m_min`（日最低気温，℃），`precipitation_sum`（日降水量，mm）
  - `timezone=Asia/Tokyo`，`models=era5`
- 取得した日：2026-12-05．2026-12-12 の応答と同じ値（`generationtime_ms` を除く）

## 出典とライセンス

- Weather data by [Open-Meteo.com](https://open-meteo.com/)．ライセンスは CC BY 4.0（<https://open-meteo.com/en/licence>）
  - Zippenfenig, P. (2023). Open-Meteo.com Weather API [Computer software]. Zenodo.
- 元のデータ：ERA5（Hersbach, H. et al. (2023). ERA5 hourly data on single levels from 1940 to present. Copernicus Climate Change Service (C3S) Climate Data Store）．Generated using Copernicus Climate Change Service information.
  - 1時間ごとの値から，Open-Meteo が日ごとの値を計算したもの
