# 01_merge データ説明

対象ディレクトリ:
|格納先|ソース|条件|
|---|---|---|
|01_hokkaido_std|20260515_北海道_1979-2025_冬\01_merge|Barnes1Pass,TERRAIN_CORR=1|
|01_hokkaido_terrain_corr=0|20260516_TERRAIN_CORR=0|Barnes1Pass,TERRAIN_CORR=0|

目的:
- `01_*` は、本体解析が直接出力した `monthly TXT` と `NetCDF` を、後段の `02_features / 03_trend_cycle / 04_grouping` で扱いやすい `月別 TSV` に再構成した中間成果物である。
- `01_hokkaido*` の元データは、北海道250mメッシュ条件で1979～2025年をBranes1Passで気温の空間補間を行っている
- `01_hokkaido*` の元データは、北海道188行政区分を32エリア毎に処理し、結果をマージしている
- `01_hokkaido*` は、行政区分ごとの月別系列を共通形式にそろえている。

---

## 1. ディレクトリ構成

- `meta\`
  - `HOK250_1979-2025_1-2-3-12_area_land_mesh_count.tsv`
  - `HOK250_1979-2025_1-2-3-12_area_order.tsv`
  - `HOK250_1979-2025_1-2-3-12_merge_source_manifest.tsv`
- `temp\`
  - `temp_avg`, `temp_min`, `temp_max`
  - `temp_median`, `temp_p05`, `temp_p10`, `temp_p90`, `temp_p95`
- `threshold\`
  - `threshold_lo_m25 ... threshold_hi_p05` の月別系列
- `prob\`
  - `prob_lo_m25 ... prob_hi_p05` の月別系列
- `prob_hist\`
  - 元AMT出力 `prob_lo_histgram.txt` / `prob_hi_histgram.txt` から再構成した、閾値成立確率分布の派生月別系列
- `work\`
  - 生成途中の年別・一時 TSV

`meta` は導出根拠、`temp/threshold/prob` は後段で直接使う月別系列、`work` は再生成時の中間ファイルである。

---

## 2. エリア統計量の出し方

### 2.1 基本単位

- エリアは **行政区分ポリゴン** 単位である。
- 元設定は `hok_allmuni_manifest.tsv` によって `pass` ごとに分割されている。
- 各行政区分は、250m メッシュのポリゴン内陸地画素集合として扱われる。
- `全域` は行政区分とは別の追加スロットであり、北海道陸域全体を表す。

### 2.2 行政区分とメッシュ数

- `meta\HOK250_1979-2025_1-2-3-12_area_land_mesh_count.tsv`
  - 各行政区分ごとの `land_pixels` を持つ。
- これはエリア内の陸地メッシュ数であり、面積比率の正規化分母になる。

### 2.3 pass分割から全行政区分への再構成

本体出力は `HOK250_ALLMUNI_P01 ... P06` のように `pass` ごとに分かれている。

- 1つの `pass` に属する行政区分だけが、その `TXT/NetCDF` に入る。
- `merge_source_manifest.tsv` は
  - どの `pass`
  - どの元ファイル
  - どの行政区分
が `01_merge` の各系列に使われたかを記録している。

`01_merge` では、この `pass` 分割を解消し、**全行政区分を共通順序で並べた月別系列** に再構成している。

---

## 3. temp 系データの導出

### 3.1 平均・最低・最高

生成スクリプト:
- `analyze\hokkaidou\scripts\series\merge_temp_stat_monthly.py`

入力:
- `HOK250_ALLMUNI_P0x_*_temp_stat_hourly.nc`

導出:
- `temp_stat_hourly.nc` の `avg`, `temp_min`, `temp_max` を使う。
- 時刻次元から、対象 `年×月` の全ステップを抽出する。
- 各行政区分について月集計し、`temp_avg_monthly.tsv`, `temp_min_monthly.tsv`, `temp_max_monthly.tsv` を作る。

### 3.2 分位点

生成スクリプト:
- `analyze\hokkaidou\scripts\series\merge_temp_hist_quantiles.py`

入力:
- `HOK250_ALLMUNI_P0x_*_temp_hist_hourly.nc`

導出:
- `temp_hist_hourly.nc` にある **時刻別ヒストグラム count** を、月単位で足し合わせる。
- その月ヒストグラムから
  - `median`
  - `p05`
  - `p10`
  - `p90`
  - `p95`
を再構築する。

重要:
- ここでの `temp_median`, `temp_p05`, `temp_p10`, `temp_p90`, `temp_p95` は、**時間別ヒストグラムデータを月単位に再集計して導出した分位点** である。
- 直接 `時刻値を保存した配列` を読み直しているのではなく、**ヒストグラム count から再構成** している。

これは今回の分析で特に重要である。
- `temp_p50(=temp_median)` を平均的温暖化の主指標に使う
- `temp_p05/p10` を低温側指標に使う
という整理は、この月別再構成系列に基づいている。

---

## 4. threshold 系データの導出

生成スクリプト:
- `analyze\hokkaidou\scripts\series\merge_hok_txt_monthly.py`

入力:
- `HOK250_ALLMUNI_P0x_*_threshold_lo_stat_monthly.txt`
- `HOK250_ALLMUNI_P0x_*_threshold_hi_stat_monthly.txt`

対象閾値:
- `lo_m25, lo_m20, lo_m15, lo_m10, lo_m05, lo_000`
- `hi_p05`

### 4.1 元の解析プログラムでの考え方

threshold 系は、各時刻において
- ある閾値以下 (`lo`)
- ある閾値以上 (`hi`)
のメッシュを判定し、月単位に集計したものである。

例えば `lo_m10` は
- `T <= -10℃`
のメッシュ群を時刻ごとに作り、
- それが月の中でどれだけ出現したか
- どれだけ広がったか
- 何回現れた/消えたか
を記録している。

### 4.2 01_merge にある指標

各閾値について次を持つ。

- `exist_steps`
  - 月内で閾値面が存在した時刻数
- `area_mean_mesh`
  - 月内平均の該当メッシュ数
- `area_max_mesh`
  - 月内最大の該当メッシュ数
- `appear_count`
  - 閾値面が出現した回数
- `disappear_count`
  - 閾値面が消失した回数
- `area_mean_ratio`
  - `area_mean_mesh / land_pixels * 100`
- `area_max_ratio`
  - `area_max_mesh / land_pixels * 100`

### 4.3 面積比率の意味

`ratio` 系は、行政区分ごとの陸地メッシュ数で正規化した値である。

したがって、
- `area_mean_mesh`
  - 絶対的なメッシュ数
- `area_mean_ratio`
  - 行政区分面積差を除いた比率
を分けて持っている。

今回の地域比較や長期傾向では、主に `ratio` 系を使っている。

---

## 5. prob 系データの導出

生成スクリプト:
- `analyze\hokkaidou\scripts\series\merge_hok_txt_monthly.py`

入力:
- `HOK250_ALLMUNI_P0x_*_prob_lo_monthly.txt`
- `HOK250_ALLMUNI_P0x_*_prob_hi_monthly.txt`

対象閾値:
- `lo_m25, lo_m20, lo_m15, lo_m10, lo_m05, lo_000`
- `hi_p05`

### 5.1 元の解析プログラムでの考え方

prob 系は、各メッシュについて
- その月に対象閾値以下/以上になった **確率**
を計算し、その空間分布を行政区分単位に要約したものである。

threshold 系が
- 「閾値面が何メッシュあったか」
を直接数えるのに対し、

prob 系は
- 「各メッシュがどの程度の頻度で閾値条件を満たしたか」
の分布を集約する。

### 5.2 01_merge にある指標

各閾値について次を持つ。

- `positive_area_count`
  - 月内確率が正のメッシュ数
- `positive_area_ratio`
  - その面積比率
- `prob_max`
  - 行政区分内で最大の閾値成立確率
- `prob_mean`
  - 行政区分内の平均閾値成立確率

### 5.3 prob_hist 系データの導出

生成スクリプト:
- `31_Codex_step1\script\merge\merge_prob_histgram_monthly.py`

入力:
- `C:\USR\PRG3\AMT_RES\20260515_北海道_1979-2025_冬\HOK250_ALLMUNI_P0x_1979-2025_1-2-3-12_prob_lo_histgram.txt`
- `C:\USR\PRG3\AMT_RES\20260515_北海道_1979-2025_冬\HOK250_ALLMUNI_P0x_1979-2025_1-2-3-12_prob_hi_histgram.txt`
- `C:\USR\PRG3\AMT_RES\20260515_北海道_1979-2025_冬\hok_allmuni_manifest.tsv`

出力先:
- `01_merge\prob_hist\`

AMTの `prob_histgram` は、各メッシュの月内閾値成立確率を 0, 5, 10, ... 100% のビンに集計した、行政区分別の確率分布である。元ファイルは `年月 × BIN(%)` を行に持ち、列方向に `エリア × 閾値` が横展開されている。

`01_merge\prob_hist` では、他の一次加工データと同じように、項目別TSVへ正規化している。形式は全ファイル共通で、

```text
year    month   全域    札幌市中央区    ...
```

である。

対象方向:
- `prob_lo_*`
  - 閾値以下の成立確率分布
- `prob_hi_*`
  - 閾値以上の成立確率分布

対象閾値:
- `m30`, `m25`, `m20`, `m15`, `m10`, `m05`, `000`, `p05`, `p10`, `p15`

出力指標:

| 指標 | 意味 |
|---|---|
| `hist_eq_00_area_ratio` | 閾値成立確率が0%の面積比率 |
| `hist_gt_00_area_ratio` | 閾値成立確率が0%より大きい面積比率。既存 `positive_area_ratio` と同義の検算指標 |
| `hist_gt_05_area_ratio` | 閾値成立確率が5%より大きい面積比率 |
| `hist_gt_10_area_ratio` | 閾値成立確率が10%より大きい面積比率 |
| `hist_gt_20_area_ratio` | 閾値成立確率が20%より大きい面積比率 |
| `hist_gt_50_area_ratio` | 閾値成立確率が50%より大きい面積比率 |
| `hist_p50_prob` | エリア内メッシュの閾値成立確率分布の中央値。5%刻みビンから再構成 |
| `hist_p90_prob` | エリア内メッシュの閾値成立確率分布の90パーセンタイル。5%刻みビンから再構成 |

注意:
- AMT内部では、確率値 `val=0` はBIN 0、`0<val<=5%` はBIN 5、`5<val<=10%` はBIN 10に入る。
- このため `hist_gt_05_area_ratio` はBIN 10以上の合計であり、意味としては「5%より大きい面積比率」である。
- `hist_p50_prob` / `hist_p90_prob` は5%刻みの近似値であり、連続値の厳密な分位点ではない。
- `hist_gt_00_area_ratio` は既存の `positive_area_ratio` と概ね一致する。丸め差により小差が出る場合がある。

### 5.4 threshold 系との違い

- `threshold area_*`
  - 各時刻の閾値面積を数え、その月の平均/最大を取る
- `prob_*`
  - 各メッシュの月内成立確率を作り、その空間分布を要約する
- `prob_hist_*`
  - 各メッシュの月内成立確率の分布そのものから、一定頻度以上の面積比率や分位点を再構成する

したがって、
- `threshold_lo_m10_area_mean_ratio`
  - `-10℃以下` の広がりの月平均
- `prob_lo_m10_prob_mean`
  - `-10℃以下` になる傾向の強さの月平均
- `prob_lo_m10_hist_gt_10_area_ratio`
  - `-10℃以下` になる確率が10%より大きいメッシュの面積比率

は似ているが同一ではない。
今回の解析では、この両者を並行して用いている。

---

## 6. 重要な点

### 6.1 エリア統計量は行政区分ポリゴンである

この `01_merge` のエリア統計量は
- 市町村などの行政区分ポリゴンに対応した陸地メッシュ集合
に対して計算されている。

単一点観測や任意矩形平均ではない。

### 6.2 temp 分位点はヒストグラム再構築値である

今回の `temp_median`, `temp_p05`, `temp_p10`, `temp_p90`, `temp_p95` は、
- 時間別ヒストグラム count を月単位で再集計し、
- そこから分位点を取り直した値
である。

このため、外れ時刻に引っ張られにくく、月全体の分布構造を反映しやすい。

### 6.3 threshold / prob は導出思想が異なる

- `threshold`: 閾値面そのものの広がり・出現・消失
- `prob`: 閾値成立確率の空間分布

両者は補完的であり、
- 面積
- 継続性
- 極低温コアの保持
- 空間的な成立しやすさ
を分けて見られる。

---

## 7. 本ディレクトリの使い方

後段の解析では大きく次のように使う。

1. `02_features`
- 月別系列を特徴量へ変換
- `quality`, `reliability_corr`, `area_eval`, `terrain_meta_relation`

2. `03_trend_cycle`
- 長期傾向と周期変動の評価

3. `04_grouping`
- 行政区分群の骨格化
- 平年群 / 周期変動年 / 特異年の整理

そのため `01_merge` は、
- 元出力を保存する場所ではなく
- 後段解析に耐える統一形式の月別データ基盤
として位置づけるのが正しい。
