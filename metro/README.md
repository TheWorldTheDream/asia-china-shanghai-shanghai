# 上海中心城区与虹桥机场连片地图

[城市清单](../metro.json)覆盖东经 121.303959°–121.541°、北纬 31.161°–31.265°，从虹桥国际机场和虹桥铁路客运站向东连贯穿过上海西部城区，抵达苏州河、黄浦江、外滩、陆家嘴和杨浦滨江。该矩形约 22.6 × 11.5 km，地图覆盖核心城区及相互连接的交通走廊。

## 地图层级

城市使用三行六列共十八个连续瓦片，西北角为 `r0c0`。瓦片局部坐标采用 WGS84 原点及 Y 向上 ENU 米制坐标，同城加载时按每经纬度米数之比缩放 X、Z 轴，并换算至统一城市原点。

| 图层 | 建筑与交通 |
| --- | --- |
| 低 | 43,403 个有效 OSM 建筑轮廓、连续地形和水体；机场铺装面独立呈现 |
| 中、高 | 41,418 个重点区外背景轮廓；九个重点区共 1,902 个 LoD2 背景建筑、28 个登记地标（27 个独立建筑计数） |
| 虹桥机场 | 21 个实际功能区建筑轮廓，独立航站楼、铁路客运站及塔台；两条在用跑道、滑行道、机坪和分层机场道路 |

原地图的 35,954 个原始建筑轮廓键全部包含于新 OSM 源。向西实际增加 7,468 个，合计 43,422 个。编译有效轮廓 43,403 个，另有 19 条面积或地面实体类型排除记录。原八区之间仍按已验收的优先级消除 48 个重复身份，原区独立资产保留。虹桥根据实际机场周界、航站楼、铁路用地和客运交通设施确认 21 个功能区建筑轮廓，矩形内其余 304 个背景建筑继续由城市层呈现。详见 [来源档案](provenance.json) 和 [机场功能区范围](../hongqiao-airport/building/references/functional-site.geojson)。

## 地形、跑道、水系和道路

- [Geofabrik 上海 OSM 快照](https://download.geofabrik.de/asia/china/shanghai/shanghai-261230.osm.pbf)，2026-12-30T21:21:26Z，© OpenStreetMap contributors，ODbL-1.0。原始城市范围有 19,814 段道路源记录和 293 个水面多边形。
- [Copernicus DEM GLO-30](https://doi.org/10.5270/ESA-c5d3d65) 与 [ESA WorldCover 2021 v200](https://doi.org/10.5281/zenodo.7254221) 编译一套 853 × 374 格心对齐的 EGM2008 地表估计。原东区 184,382 个格心的值逐个保留。新增西区沿旧城市边缘采用 200 m 平滑过渡。虹桥区域使用同一套机场局部地面及铺装坡面。
- 虹桥的铺装坡面由 OSM 两条跑道的 200 个地面采样拟合，实测输入范围 1.10–1.68 m，拟合 RMSE 约 0.051 m。跑道/机坪核心向外 75 m 施加同一平面，再沿 85 m 过渡回真实估计地面。两档城市地形均逐三角面复核 600 个跑道采样点，最大高程误差 0.0000001 m，铺装面净空至少 0.0999999 m。机场垂直标高是 DEM 约束的可视化近似，缺少经统一垂直基准确认的机场工程测量资料。
- 机场精细道路覆盖 1,063 个源 OSM 道路 ID。城市背景剔除这些 ID 的实际重复线段，保留机场外道路，沿约 600 m 过渡带使用真实 OSM 节点拓扑及机场道路既有端点高度拟合。132 个机场边界锚点和 122 个外过渡带交接点的模型目标高程误差均为 0 m；共 15,272 个外部道路高程样本，2,798 个真实 OSM 节点，估计最大纵坡 7%。背景桥面、机场道路纵坡及车道宽度均为公开数据约束的仿真近似。机场运行道路与航空道面使用各自的独立资产。
- 黄浦江和苏州河等水面保持原地图 0 m 参考面，真实岸线和水域孔洞采用 OSM 多边形。水下渲染面为人工下沉的地表，未模拟实测水深、潮汐或内陆各池塘的独立水位。

## 建筑与照片

背景高度优先使用源 OSM 高度及楼层，其余按地表高差和建筑用途推算。西部连接带另列 39 个百米高度来源候选，其中 38 个为楼层估计、1 个为 OSM 显式 120 m 高度（漕河泾宝石园20号楼），独立资料尚未确认其实际总高度。候选及来源详见 [连接带高楼待考档案](context-height-candidates.json)。建筑精模照片、日期和细部证据见各区 `building/`。机场塔台外观待近期实拍确认，登记为独立附属模型。全部模型署名、源 SHA-256、机场道路接续约束及几何验收数据见 [来源档案](provenance.json)。

## 复建

从主仓根目录运行。需要 NumPy、Shapely ≥ 2.1、osmium、Rasterio，地图源为上述历史 OSM 快照。若上游已轮换历史文件，请使用来源档案中散列一致的缓存。先按[虹桥区复建文档](../hongqiao-airport/README.md)生成机场功能区源、局部地面、铺装坡面及精模。旧八区及其原始栅格由原上海中心城区构建流程产生。

```sh
python pipeline/prepare_shanghai_osm.py --bounds 121.404 31.161 121.541 31.265 \
  --channel 黄浦江 --channel 苏州河 --out raw-sources/shanghai/metro/osm.zip
python pipeline/prepare_shanghai_metro_raster.py
python pipeline/prepare_shanghai_osm.py --bounds 121.30395943204867 31.161 121.541 31.265 \
  --channel 黄浦江 --channel 苏州河 --out raw-sources/shanghai/metro-hongqiao/osm.zip
python pipeline/prepare_shanghai_metro_airport_raster.py
python pipeline/build_hongqiao_airfield.py --apply-grade \
  raw-sources/shanghai/metro-hongqiao/raster/ground.json \
  raw-sources/shanghai/metro-hongqiao/raster/ground-airfield.json
python pipeline/build_shanghai_metro_airport_context.py --plan-roads
python pipeline/build_shanghai_metro_airport_context.py --jobs 6
python pipeline/build_shanghai_metro_airport_context.py --verify
```

跑道坡面及机场道路边界约束见区块 `roads/boundary-minimums.json`，机场道路编译时使用这些实际同源路网约束。若已独立验收城瓦片并最终冻结机场注册表或道面哈希，可用 `--publish-staged` 更新城级索引与原生引擎清单。

`--verify` 从实际 GLB 重读顶点、索引、法线、材质与 SHA-256，核查低/中档及跨档的 135 组公共边缘，最大差为 0.1640 mm。该误差仅表示网格接缝连续性，不表示地图测绘精度。UE5 / Unity 清单及 OGC 3D Tiles 引擎包也须通过只读一致性检查。机场专用地表及道路的完整资产和材料门禁由区级校验执行。
