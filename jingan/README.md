# 上海市静安区 · 静安寺与南京西路

本区块以静安寺为中心，覆盖百乐门、会德丰国际广场、静安公园及南京西路一带，东西约 1.33 公里、南北约 0.72 公里。地表、路网及楼群均由开源地理数据编译为 Y-up ENU 米制 GLB。

- 207 栋 LoD1 建筑，184 栋 LoD2 建筑，23 个重叠轮廓由地标模型替换。
- 167 段地面及高架道路和三处 OSM 水域，水面标高采用近似 +2.8 米 EGM2008。无可航行江河。
- 静安寺、会德丰国际广场和百乐门拥有独立 LoD3 模型和四模式夜景灯光。
- 普通建筑按语义标签、DSM 与类型推算高度。实际街区六类 LoD2 建筑风格出现于编译统计；地标模型不计入这批 LoD2 统计。
- 建筑考证、参考照片出处、模型简化假设与 SHA-256 摘要见 [建筑档案](building/index.json)。

## 开源输入和复建

OSM 数据采用 Geofabrik Shanghai 2026-12-30 21:21:26 UTC 快照（ODbL 1.0）。原始 PBF SHA-256 为 `e5c0866591d107b3bfdf1f715cb6f7e56296a475a469b834c5cd6acc40701b2b`。原始数据下载 URL 和署名见 manifest attribution。高程采用 Copernicus GLO-30，地表覆盖采用 ESA WorldCover 2021 CC BY 4.0，地面高程由 DSM 去除建筑表面后近似求得。参考开放照片仅用于观察建筑结构和灯光，纹理与模型均为自主生成。

在仓库根目录运行 Python 3.11，并安装 numpy、osmium、Shapely ≥ 2.1、rasterio：

```bash
p=asia/china/shanghai/shanghai/jingan
r=raw-sources/jingan
python3 pipeline/prepare_shanghai_osm.py --bounds 121.436 31.2215 121.45 31.228 --out "$r/osm.zip"
python3 pipeline/prepare_shanghai_raster.py --district jingan --bounds 121.436 31.2215 121.45 31.228
python3 pipeline/build_shanghai_jingan.py
python3 pipeline/scout_building_references.py --region-dir "$p" --osm-zip "$r/osm.zip" --online
python3 pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm.zip" --dem-json "$r/raster/dem.json" --ground-json "$r/raster/ground.json" --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run catalog:sync
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```

原始 PBF 缓存路径默认为 `raw-sources/pudong/osm/shanghai.osm.pbf`，也可通过 `--pbf` 指定同一快照位置。在下载历史快照失效时应从已保存的快照复建。共享程序生成 PBR 材质由仓库全局材料库提供。
