# 上海市杨浦区 · 杨树浦百年工业滨江

行政区划代码 310110，WGS84 范围为 `[121.513, 31.2488, 121.539, 31.263]`。区块聚焦秦皇岛路码头至杨浦大桥西侧，涵盖杨树浦水厂、东方渔人码头、人人馆及世界技能博物馆。

| 资产 | 规模 |
| --- | ---: |
| LoD1 建筑轮廓 | 215 |
| LoD2 建筑（排除精模重叠） | 206 |
| LoD3 地标 | 3（替换 9 个 OSM 轮廓） |
| 路段 | 133 |
| 水域 | 3 |
| 地标占比 | 1.40% |
| 全部 GLB 文件 | 约 15.04 MiB |

## 实景考证

- [杨树浦水厂历史沿街建筑群](building/yangshupu-waterworks.json)。以公开可见的清水砖建筑、拱形门窗、红砖腰线、城垛与门楼为对象，工作中的水处理设施及室内工艺未建模。依据 Poiuytre 的 CC0 照片及文旅主管部门建筑说明，精确标高与立面内部分格按公开图示估算。
- [人人馆](building/ren-ren-exhibition-hall.json)。采用同济原作设计工作室发表的立面及 150×200 mm 钢柱、180×400 mm 木梁结构信息，模型有真实水平百叶、暖木梁、细柱及通透空间。
- [世界技能博物馆（永安栈房）](building/worldskills-museum.json)。重现原仓库双体、无梁楼盖外部节奏、水箱和新增平台，参考设计单位竣工资料及夜景照片。
- 东方渔人码头 A 区低精度轮廓的高度采用投资上海发布的 161.4 米、36 层数据。地标 A 区塔体仍使用批量 LoD2 简化轮廓，实际鱼形玻璃曲面未精雕。
- [建筑风貌核对表](building/references/reviewed.json)区分公共 CC0 影像与独立公开项目照片观察；照片未嵌入 GLB。未获得 Mapillary 图像，保留四向观察点和可重跑的采风记录。

## 开放数据与基准

[manifest.json](manifest.json) 包含完整数据授权及来源。

- © OpenStreetMap contributors，ODbL 1.0。Geofabrik 上海快照 2026-12-30T21:21:26Z，SHA-256 `e5c0866591d107b3bfdf1f715cb6f7e56296a475a469b834c5cd6acc40701b2b`。
- Copernicus DEM GLO-30，EGM2008 正高。由公开 30 m DSM 估计地表，地面高程范围 2.616–5.071 米。
- ESA WorldCover 2021 v200，CC BY 4.0。分类用于地面模型和材质；矢量岸线来自 OSM。
- 黄浦江、杨树浦港及区块内水面以统一 0 米演示水位处理，不代表实时潮汐或航道水深。
- 沿河普通建筑不足以完全覆盖实况，标签缺失时按 DSM 或类型推算。LoD2 高度分布为 12 个 OSM 标签、2 个 DSM 估算、200 个类型先验及 1 个有明确资料的高度校正。共九类建筑语义，金融塔采用实际蓝灰幕墙色。

## 复建

在仓库根目录运行。依赖 Python、NumPy、GDAL/rasterio 及 osmium、Shapely >= 2.1，共享材质由仓库本身提供。

```bash
# 原始 PBF 缓存路径为 raw-sources/pudong/osm/shanghai.osm.pbf。
# 若本地无缓存，从 manifest.json 所列 Geofabrik 来源取得并核对 SHA-256。
python3 pipeline/prepare_shanghai_osm.py \
  --pbf raw-sources/pudong/osm/shanghai.osm.pbf \
  --bounds 121.513 31.2488 121.539 31.263 \
  --channel 黄浦江 --out raw-sources/yangpu/osm/yangpu.zip

python3 pipeline/prepare_shanghai_raster.py \
  --district yangpu --bounds 121.513 31.2488 121.539 31.263

python3 pipeline/build_shanghai_yangpu_waterworks.py
python3 pipeline/build_shanghai_yangpu_renren.py
python3 pipeline/build_shanghai_yangpu_worldskills.py

r=asia/china/shanghai/shanghai/yangpu
python3 pipeline/scout_building_references.py --region-dir "$r" \
  --osm-zip raw-sources/yangpu/osm/yangpu.zip --online
python3 pipeline/build_region.py --region-dir "$r" \
  --osm-zip raw-sources/yangpu/osm/yangpu.zip \
  --dem-json raw-sources/yangpu/raster/dem.json \
  --ground-json raw-sources/yangpu/raster/ground.json \
  --landcover-json raw-sources/yangpu/raster/landcover.json

npm run provenance:sync -- --region-dir "$r"
npm run export:engines -- --region-dir "$r"
npm run validate -- "$r"
```

引擎索引为 [engine-manifest.json](engine-manifest.json) 与 [tileset.json](tileset.json)，模型 SHA-256 在 [building/index.json](building/index.json)。
