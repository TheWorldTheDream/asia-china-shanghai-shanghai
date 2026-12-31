# 上海市徐汇区 · 徐汇滨江（西岸美术馆大道）

本区块沿龙腾大道及黄浦江两岸截取连续的约 1.81 × 2.66 km 地理窗口。经纬度边界为 121.452°E–121.471°E、31.164°N–31.188°N。使用 WGS84、局部 Y-up ENU 米制坐标，东为 +X，北为 −Z。

| 资产 | 数量 |
| --- | --- |
| OSM 建筑足迹 | 287（LoD2 保留 276 栋，精模替换 11 处足迹） |
| 地面及高架道路 | 195 段 |
| 水面 | 17 处，包括黄浦江及局部支流、河池 |
| 地标 | 龙美术馆（西岸馆）、西岸美术馆、上海油罐艺术中心 |

三座地标采用独立生成的 LoD3 建筑模型并绑定公共 PBR 材质，配合 SDK 的昼夜和灯光预设。龙美术馆有可见的半拱悬臂和旧煤料斗框架，西岸美术馆有三个风车状展厅、凹入的玻璃分格和台阶，油罐艺术中心有五个白色圆罐及连廊、地景平台。照片仅用于外观和比例确认。场景尺寸细节、灯位、覆土与罐体部分尺寸采用合理估计，地下层和展品未建模。见 [建筑考证档案](building/index.json) 和 [开放照片观察记录](building/references/reviewed.json)。

地面根据 Copernicus DEM GLO-30 DSM 与 ESA WorldCover 2021 估算，滤除建筑、树木和水域样本，按 OSM 岸线构建水陆网格。场景黄浦江水位取 0 m 作为可视化基准。LoD2 依据 OSM 标签、尺寸、DSM 高差、地表覆盖和已记录的建筑风貌在九种规范类型内分类，未逐栋进行实景测量。

## 原始数据与复建

OSM 快照为 2026-12-30 21:21:26 UTC。详见 [区块清单](manifest.json) 的来源、许可和 PBF SHA-256。原始 PBF、DEM/地类栅格与参考照片均位于 Git 忽略目录。

在仓库根目录创建 Python venv，安装 NumPy、osmium、Shapely（≥2.1）、rasterio。获取上海快照并保存为 `raw-sources/pudong/osm/shanghai.osm.pbf`，可选 `--pbf` 指向同摘要的缓存。执行以下步骤：

```bash
p=asia/china/shanghai/shanghai/xuhui
r=raw-sources/xuhui
python3 pipeline/prepare_shanghai_osm.py --bounds 121.452 31.164 121.471 31.188 \
    --channel 黄浦江 --out "$r/osm/xuhui.zip"
python3 pipeline/prepare_shanghai_raster.py --district xuhui \
    --bounds 121.452 31.164 121.471 31.188
python3 pipeline/build_shanghai_xuhui_metadata.py
python3 pipeline/build_shanghai_xuhui_landmarks.py
python3 pipeline/scout_building_references.py --region-dir "$p" --osm-zip "$r/osm/xuhui.zip" --online
python3 pipeline/build_shanghai_xuhui_metadata.py --styles
python3 pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm/xuhui.zip" \
    --dem-json "$r/raster/dem.json" --landcover-json "$r/raster/landcover.json" \
    --ground-json "$r/raster/ground.json"
npm run provenance:sync -- --region-dir "$p"
npm run catalog:sync
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```

[UE5 / Unity 引擎清单](engine-manifest.json) · [3D Tiles 1.1](tileset.json)
