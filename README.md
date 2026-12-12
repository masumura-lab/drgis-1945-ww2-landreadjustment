# 戦災復興区画整理事業区域（東京）

[災害復興GISデータアーカイブ](https://masumura-lab.jp/dr_gis/) のデータセットです。

- 最新版のダウンロード：[Releases](../../releases/latest)。常に `https://github.com/masumura-lab/drgis-1945-ww2-landreadjustment/releases/latest/download/<ファイル名>` で最新版を取得できます
- 解説ページ：https://masumura-lab.jp/dr_gis/datasets/drgis-1945-ww2-landreadjustment/
- 更新履歴：[CHANGELOG.md](CHANGELOG.md)

<!-- drgis:metadata:start -->
<!-- この範囲は metadata.yml から自動生成されます。直接編集せず、metadata.yml を直して `drgis.py meta` を実行してください。 -->

## データの概要

第二次世界大戦の戦災からの復興において、東京（旧東京市の区域）で実施された戦災復興土地区画整理事業の施行地区を図示したデータです。

番号の付いた地区（第1地区〜第42地区のうち原図にある地区）と、組合施行の地区の計42地物を収録しています。

| 項目 | 内容 |
|---|---|
| 対象災害 | 第二次世界大戦（戦災） |
| 対象地域 | 東京都区部 |
| 対象時期 | 1946- |
| 座標系（正本・GeoPackage） | EPSG:6668（GeoJSON は EPSG:4326） |
| 版 | 1.0.0 |
| 作成者 | 佐々木里菜（東京都立大学）、石原滉士（東京都立大学）、松澤智佳子（東京都立大学） |
| ライセンス | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| DOI | [10.5281/zenodo.25132417](https://doi.org/10.5281/zenodo.25132417) |

### ファイル

| ファイル | 内容 | ジオメトリ |
|---|---|---|
| `drgis-1945-ww2-landreadjustment.gpkg` のレイヤー `tokyo` / `drgis-1945-ww2-landreadjustment_tokyo.geojson` | 東京 | Polygon |

## 元のデータ（出典資料）

- 東京都建設局区画整理部計画課 編『甦った東京 : 東京都戦災復興土地区画整理事業誌』, 東京都建設局, 1987.3.（国立国会図書館デジタルコレクション、参照 2023-07-10） https://dl.ndl.go.jp/pid/9673405

## データ作成方法

『甦った東京』所収の大判地図を、佐々木里菜・松澤智佳子・石原滉士がスキャンしてジオリファレンスし、GeoTIFF形式で作成した（2023年5月）。

このラスタデータをもとに、佐々木里菜・石原滉士が事業地区の範囲をトレースし、GeoJSON形式で作成した（2023年5月）。

2026年の移行時に、GISソフトが付けた列（OBJECTID・Shape_Length・Shape_Area）を除いた。

### 精度・利用上の注意

原図のジオリファレンスとトレースによる位置誤差を含む。

地区名は原図の表記にならい、一部の地区は工区や枝番（例：第8-1地区）に分けて収録している。

## 属性の定義

| 列名 | 型 | 説明 |
|---|---|---|
| `Name` | 文字列 | 事業地区名（例："第1地区"、"新宿組合"、"田端組合第１工区"） |

## 引用

出典として「災害復興GISデータアーカイブ」と記載してください。論文等では CITATION.cff（GitHub の「Cite this repository」）または DOI を使ってください。

<!-- drgis:metadata:end -->
