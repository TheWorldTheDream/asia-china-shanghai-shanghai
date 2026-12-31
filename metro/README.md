# 上海中心城区连片地图

[城市清单](../metro.json)覆盖东经 121.404°–121.541°、北纬 31.161°–31.265°，从徐汇滨江延伸到北外滩与杨浦滨江，沿苏州河向西抵达中山公园。范围是上海市中心城区的连续矩形切片，不代表全市行政范围。

## 图层与计数

三行三列共九块瓦片，西北角为 `r0c0`。各瓦片使用独立的 WGS84 原点和 Y 向上米制坐标。合并时按城市与局部的每经纬度米数之比缩放 X 和 Z，再将各局部原点换算为城市 ENU 偏移。避免叠加各区原有的地形、河面和道路，以免重复绘制。

| 层级 | 城市瓦片 | 八个重点区块 |
| --- | --- | --- |
| 低 | 连续地形、河面、道路和 35,953 个有效建筑轮廓 | 由城市低模统一呈现 |
| 中、高 | 城市地表和重点区块以外的 33,989 个建筑轮廓 | 1,884 个 LoD2 背景建筑，24 座 LoD3 地标合计替换 80 个原始轮廓 |

地图原始数据含 35,954 个候选轮廓。经统一几何简化后，雨棚 `way/440429838` 约 14.4 m²，低于批量编译器的 18 m² 准入面积。其余按 OSM 对象类型、编号与中心点分配至唯一瓦片，保留跨边界的完整建筑以及共用同一编号的独立塔楼。

八区单独加载时共有 2,012 个建筑轮廓。虹口、黄浦和浦东的取景范围在外滩一带交叠。连片模式保留虹口的原始图层，黄浦与浦东各使用一份独立的中模，分别剔除 16 和 32 个重复轮廓。去重后八区共 1,964 个轮廓。每次生成时核对地标的替换编号及避让数量。[来源档案](provenance.json)列出所有去重记录、替代路径、输入文件和模型的 SHA-256。单区仍使用各自的原版文件和建筑档案。

## 地形、水体与建筑

- © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，ODbL 1.0。[Geofabrik 上海快照](https://download.geofabrik.de/asia/china/shanghai/shanghai-261230.osm.pbf)时间为 2026-12-30T21:21:26Z。全域裁切后有 13,377 段地面道路中心线和 243 个水面多边形。再按瓦片边界切分道路中心线和水体，保留河岸拐点与岛屿。桥面高度为模拟值。
- [Copernicus DEM GLO-30](https://doi.org/10.5270/ESA-c5d3d65) 经地表过滤和八区过渡融合，得到全域共用的 493 × 374 地面高程网格。植被及建成区参考 [ESA WorldCover 2021 v200](https://doi.org/10.5281/zenodo.7254221)。水面设为 0 m，河床下沉 2 m，未模拟潮汐与实际水深。
- 低模优先采用 OSM 高度和楼层，缺失值由地表高差、建筑用途及体量估算。大多数外围建筑高度为推算值。八个重点区块的实景照片核对和细部假设见各区 `building/`。完整署名及许可见 [metro.json](../metro.json) 的 `attribution`。

## 复建

从仓库根目录运行，使用安装 NumPy、Shapely ≥ 2.1、osmium 和 Rasterio 的 Python 环境。请先备齐八区清单、地标注册表及照片风格记录，将上述上海快照保存为 `raw-sources/pudong/osm/shanghai.osm.pbf`。若上游轮换了历史文件，使用与档案散列一致的本地缓存。

```sh
python3 pipeline/prepare_shanghai_osm.py --bounds 121.404 31.161 121.541 31.265 \
  --channel 黄浦江 --channel 苏州河 --out raw-sources/shanghai/metro/osm.zip
python3 pipeline/prepare_shanghai_metro_raster.py
python3 pipeline/build_shanghai_metro_context.py --jobs 3
python3 pipeline/build_shanghai_metro_context.py --verify
npm run provenance:sync
npm run catalog:sync
npm run export:engines
npm run validate
```

可单独运行 `--verify`，无需下载原始数据。该命令从交付的 GLB 文件读取顶点、索引、法线与材质引用，核对散列，并将两档地形和水面还原到同一米制坐标系，逐条比对相邻瓦片的 36 组边界。若顶点数量不一致，或对应点距离超过 1 毫米，检查会失败。这个误差衡量模型接缝，不表示地图和高程的测绘精度。
