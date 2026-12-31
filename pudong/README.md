# 上海市浦东新区 · 陆家嘴与黄浦江岸

[认领记录 #1](https://github.com/TheWorldTheDream/TheWorldTheDream.github.io/issues/1) · [区块清单](manifest.json) · [建筑档案](building/index.json) · [UE5 / Unity](engine-manifest.json) · [3D Tiles 1.1](tileset.json)

区划代码为 310115，覆盖范围以清单中的 `bounds` 为准。模型采用 WGS84 局部坐标，单位为米，东为 +X，上为 +Y，北为 −Z。解压离线包时保留 `asia/` 与 `materials/` 的相对位置。在仓库根目录运行 `npm run dev` 后，可打开[陆家嘴三维预览](http://localhost:8090/viewer.html?region=asia/china/shanghai/shanghai/pudong&lod=high&lang=zh)。

## 地标与街景

| 建筑档案 | 建模重点 |
| --- | --- |
| [上海中心大厦](building/shanghai-tower.json) | 旋转收分的圆角三角形外幕墙、内筒、斜向塔冠和分区灯带 |
| [上海环球金融中心](building/shanghai-world-financial-center.json) | 对角收分的塔身、贯通的梯形开口、观光廊和发光棱线 |
| [金茂大厦](building/jin-mao-tower.json) | 八角核心筒、逐层退台的密檐、立面金属构件和尖顶照明 |

[实景照片及观察记录](building/references/reviewed.json)涵盖地面、环岛、俯瞰、江岸和夜景。照片只用于核对外形和配色。相机方位是建议观察点，未采集 Mapillary 影像。三座地标采用参数化外观模型，幕墙间距、裙房与灯光效果有简化。四种夜景模式由查看器控制。另见随街区合批的[东方明珠轮廓](building/oriental-pearl.json)。

[批量建筑](building/batch-lod2-buildings.json)按 OSM 标签、地表高差或建筑类型依次推算楼高。[风格表](building/references/style-overrides.json)中带 `reference` 的条目可追溯到对应照片，其余为分类推断。LoD1 保留完整楼群，LoD2 按地标登记表剔除重叠轮廓。高精度视图叠加三座独立地标。

## 数据与授权

- [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) 提供建筑、道路、岸线与航道，派生数据库采用 ODbL 1.0。使用 Geofabrik 上海快照，时间为 2026-12-30 21:21:26 UTC。路网只提取地面及高架道路。
- [Copernicus GLO-30](https://doi.org/10.5270/ESA-c5d3d65) 提供地表高程。[ESA WorldCover 2021](https://doi.org/10.5281/zenodo.7254221) 提供地类。对陆地高程做局部分位数滤波和平滑，按矢量岸线切分水陆。模型将水面固定在 0 米，地形只供场景可视化。
- 完整数据声明、下载地址与 PBF 摘要见 [manifest.json](manifest.json) 的 `attribution`。原创模型采用 CC BY 4.0，使用项目共享材质。各 GLB 的 SHA-256 见建筑档案。

## 在仓库根目录重建

使用 Python 3.11、Node.js 和 Bash。保留清单、登记表、照片观察记录和三座地标的 `architecturalAudit`。若上游已轮换历史文件，可将同摘要的 PBF 放在下列缓存路径。

```bash
set -eu
p=asia/china/shanghai/shanghai/pudong
r=raw-sources/pudong
mkdir -p "$r/osm"
python3 -m venv "$r/venv"
source "$r/venv/bin/activate"
python3 -m pip install numpy 'osmium>=4.4' 'shapely>=2.1' rasterio
read -r w s e n < <(node -p "require('./$p/manifest.json').bounds.join(' ')")
pbf="$r/osm/shanghai.osm.pbf"
test -f "$pbf" || curl -fL "$(node -p "require('./$p/manifest.json').attribution[0].source")" -o "$pbf"
echo "$(node -p "require('./$p/manifest.json').attribution[0].sha256")  $pbf" | shasum -a 256 -c -
python3 pipeline/prepare_pudong_osm.py --bounds "$w" "$s" "$e" "$n"
python3 pipeline/prepare_pudong_raster.py --bounds "$w" "$s" "$e" "$n"
python3 pipeline/scout_building_references.py --region-dir "$p" --osm-zip "$r/osm/pudong.zip"
npm run build:pudong:landmarks
python3 pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm/pudong.zip" \
  --dem-json "$r/raster/dem.json" --ground-json "$r/raster/ground.json" \
  --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run catalog:sync
npm run export:engines -- --region-dir "$p" --zip "$r/pudong.zip"
npm run validate -- "$p"
```
