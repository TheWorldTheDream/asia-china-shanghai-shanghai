# 上海市普陀区 · 苏州河长寿湾

区块行政区划代码为 `310107`。WGS84 边界 `[121.430,31.246,121.447,31.256]` 覆盖宜昌路消防站、梦清园、天安千树一期与莫干山路 M50 创意园，包含相邻苏州河两岸城市环境。此为普陀区连续代表性片区。

- LoD1 共 235 个 OSM 建筑轮廓。
- LoD2 共 225 个背景建筑，登记的 10 个轮廓由 LoD3 替换。类型包括住宅、现代幕墙、教育与医疗、江南风貌、工业、商业、公共场馆和科技总部。此片区尚未确认可对应金色金融总部的建筑。
- 3 个地标含独立 GLB 和 SHA-256 资料。其中天安千树采用 9 米网格和 185 个可见混凝土花坛，表现一期西区。M50 复原入口旁 7 个代表性旧厂房轮廓。宜昌路消防站保留 42 米收分瞭望塔与八角敞亭。
- 高程与水系基于 Copernicus DSM、ESA WorldCover 和 OSM 矢量。地面为经过滤波的估算网格，水面取 0 米，航路沿 OSM 苏州河中心线。数据适用于三维场景与模拟。
- [建筑档案](building/index.json)提供公开照片、结构资料与模型校验摘要。照片用于目视参考，照片本身均未纳入资产。未知普通楼高通过程序推算。

## 重建方法

从仓库根目录准备 Python 3.11 环境（NumPy、osmium、Shapely 2.2、rasterio）及 Node.js。原始矢量采用 [Geofabrik 上海 2026-12-30 快照](https://download.geofabrik.de/asia/china/shanghai/shanghai-261230.osm.pbf)，保存至任务缓存。SHA-256 见 `manifest.json`，栅格数据来源见清单及共享提取器的参数。

```bash
p=asia/china/shanghai/shanghai/putuo
r=raw-sources/putuo
python3 pipeline/prepare_shanghai_osm.py \
  --pbf raw-sources/pudong/osm/shanghai.osm.pbf \
  --bounds 121.430 31.246 121.447 31.256 \
  --channel 苏州河 --channel 吴淞江 --out "$r/osm/putuo.zip"
python3 pipeline/prepare_shanghai_raster.py --district putuo \
  --bounds 121.430 31.246 121.447 31.256
python3 pipeline/build_shanghai_putuo_landmarks.py
python3 pipeline/build_shanghai_putuo_fire_station.py
python3 pipeline/scout_building_references.py \
  --region-dir "$p" --osm-zip "$r/osm/putuo.zip"
python3 pipeline/build_region.py --region-dir "$p" \
  --osm-zip "$r/osm/putuo.zip" --dem-json "$r/raster/dem.json" \
  --ground-json "$r/raster/ground.json" --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run export:engines -- --region-dir "$p"
npm run catalog:sync
npm run validate -- "$p"
```

导出文件为 `engine-manifest.json` 和 `tileset.json`，使用共享材质库的相对资源路径。
