# 上海市黄浦区 · 外滩与苏州河口

行政区划代码为 310101。本区块采用 WGS84 外滩中北段矩形范围 `[121.483,31.234,121.49,31.246]`，东缘截于黄浦江水面，包含苏州河口。原点为 `(121.4865,31.240,0)`，ENU +X 向东、+Y 向上、-Z 向北。范围为核心风貌展示片区，非黄浦区行政界域。

## 资产与建筑模型

- 低、中精度地形、水系、地表路网和建筑群来自开源地理数据，共 228 栋低模，216 栋中模（12 个地标重叠轮廓剔除），8 种编译器建筑风格、110 段道路和 4 个水域多边形。
- [和平饭店北楼](building/peace-hotel-north.json)、[江海关大楼](building/customs-house.json)、[汇丰银行大楼旧址](building/hsbc-building.json)为原创独立 LoD3。参照开放日夜照片重建主要窗洞、柱廊、钟楼、尖顶、穹顶和暖色灯带，使用共享 PBR 材质。照片原件不随模型分发。
- [建筑档案总索引](building/index.json)包含建筑原型考证、参考出处及 GLB SHA-256 哈希。
- 普通楼宇高度按 OSM 高度/层数、DSM 地表高度与类型先验分级推断。历史风貌街区优先使用石材立面共享材质，现代住宅及商业建筑等按类型和开源地类分类。风格覆盖以实际地理范围为准。海关钟面为静态指针示意，精模细部按照片近似，未重建建筑内部。
- 地表高程为 DSM 结合地类滤除建筑及水像元的估算，不等同测绘级 DTM。河面采用 0 米相对 EGM2008 的固定简化水位。运行时自动巡游沿 OSM 黄浦江中心线，边界附近不横向偏移。

## 来源与许可证

| 数据 | 来源 |
| --- | --- |
| 建筑轮廓、路网、水域 | [© OpenStreetMap contributors (ODbL 1.0)](https://www.openstreetmap.org/copyright)，[Geofabrik 2026-12-30T21:21:26Z 上海快照](https://download.geofabrik.de/asia/china/shanghai/shanghai-261230.osm.pbf) |
| 地形 | [Copernicus DEM GLO-30](https://doi.org/10.5270/ESA-c5d3d65)，2021 版 EGM2008 正高 |
| 地类 | [ESA WorldCover 2021 v200（CC BY 4.0）](https://doi.org/10.5281/zenodo.7254221) |
| 实景参考 | [照片清单、作者与许可](building/references/reviewed.json)，[建筑档案索引](building/index.json) |
| 生成网格 | TheWorld Contributors，原创建筑几何 CC BY 4.0，开源 OSM 派生数据库 ODbL 1.0 |

PBF 快照 SHA-256 为 `e5c0866591d107b3bfdf1f715cb6f7e56296a475a469b834c5cd6acc40701b2b`。Copernicus 完整版权署名及下载来源见 [manifest.json](manifest.json)。

## 可重复构建

在仓库根目录使用 Python 3.11+ 环境，安装 NumPy、Shapely 2.1+、osmium、Rasterio。共享的上海市 PBF 快照及 TIFF 缓存放入项目约定的 `raw-sources/` 目录后执行：

```bash
python3 pipeline/prepare_shanghai_osm.py \
  --bounds 121.483 31.234 121.49 31.246 \
  --channel 黄浦江 --out raw-sources/huangpu/osm/huangpu.zip
python3 pipeline/prepare_shanghai_raster.py \
  --district huangpu --bounds 121.483 31.234 121.49 31.246
python3 pipeline/build_shanghai_huangpu_landmarks.py
REGION=asia/china/shanghai/shanghai/huangpu
python3 pipeline/scout_building_references.py --region-dir "$REGION" \
  --osm-zip raw-sources/huangpu/osm/huangpu.zip
python3 pipeline/build_region.py --region-dir "$REGION" \
  --osm-zip raw-sources/huangpu/osm/huangpu.zip \
  --dem-json raw-sources/huangpu/raster/dem.json \
  --ground-json raw-sources/huangpu/raster/ground.json \
  --landcover-json raw-sources/huangpu/raster/landcover.json
npm run provenance:sync -- --region-dir "$REGION"
npm run export:engines -- --region-dir "$REGION"
npm run catalog:sync
npm run validate -- "$REGION"
```

[UE5 / Unity 变换清单](engine-manifest.json) · [OGC 3D Tiles 1.1](tileset.json)
