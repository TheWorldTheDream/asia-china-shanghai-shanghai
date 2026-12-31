# 长宁区 · 中山公园与苏州河

本区块沿长宁路、中山公园和苏州河弯道连续取景，范围见 `manifest.json`。可从汇川路步行观察龙之梦东立面，沿长宁路向西行车，或从苏州河上回望原圣约翰大学校园。水面采用统一的 0 m 模拟水位，未考虑潮汐。

| 地标 | 实景核对与近似处理 |
| --- | --- |
| [中山公园龙之梦](building/cloud-nine.json) | 参照设计院与高层建筑资料取塔顶 238 m，分离玻璃塔楼、深色侧翼和弧形商业裙房。低模仍保留地图分部标注的高度。 |
| [圣玛利亚女中旧址钟楼与礼堂](building/st-marys-hall.json) | 依据区志资料取钟楼 20 m。按照片还原钟面、拱廊和瓦屋面，附属廊道的细部尺寸为估算值。 |
| [思颜堂](building/siyan-hall.json) | 根据华政现状图册和老照片复原青砖墙、红砖券廊与高低不等的两翼。按可见楼层和比例估算屋顶标高为 16.8 m。 |

[照片与街区风格记录](building/references/reviewed.json)仅用于目视核对。夜景灯带和窗光为模拟效果。其余建筑按 OSM 足迹、用途与街区类型编译，九种风格用于区分街景，不能据此确认单栋建筑的实际饰面。原始地图、地形和地表覆盖来源及许可见 [manifest.json](manifest.json)，模型散列与核对记录见 [building/index.json](building/index.json)。

## 重建

在仓库根目录使用安装了 NumPy、Shapely、osmium 和 rasterio 的 Python 环境。首先将 [Geofabrik 上海提取文件](https://download.geofabrik.de/asia/china/shanghai.html) 放到下列 PBF 路径。更新地图和在线照片索引可能改变结果。

```sh
r=asia/china/shanghai/shanghai/changning
raw=raw-sources/changning
python3 pipeline/prepare_shanghai_osm.py --pbf raw-sources/pudong/osm/shanghai.osm.pbf --bounds 121.408 31.2174 121.4176 31.2281 --channel 苏州河 --out "$raw/osm/changning.zip"
python3 pipeline/prepare_shanghai_raster.py --district changning --bounds 121.408 31.2174 121.4176 31.2281
python3 pipeline/scout_building_references.py --region-dir "$r" --osm-zip "$raw/osm/changning.zip" --online
python3 pipeline/build_region.py --region-dir "$r" --config-json "$r/region-config.json" --osm-zip "$raw/osm/changning.zip" --dem-json "$raw/raster/dem.json" --ground-json "$raw/raster/ground.json" --landcover-json "$raw/raster/landcover.json"
python3 pipeline/build_shanghai_changning.py
python3 pipeline/build_shanghai_changning_siyan.py
python3 pipeline/sync_building_provenance.py --region-dir "$r"
python3 pipeline/export_engine_package.py --region-dir "$r"
node pipeline/validate_region.mjs "$r"
```
