# 上海虹口 · 北外滩与苏州河口

行政区代码 310109。此区块覆盖北外滩和苏州河口的代表性连续街区（约 1.52 × 0.81 km），同时包含对岸少量背景，供江面与岸边观景。清单中有 WGS84 边界及六个场景出发点。该区块独立加载。

- 上海大厦（76.7 m），保留有时代特征的褐色砖面、阶梯退台、底层石材和三维内凹窗洞。
- 上海邮政总局大楼（51.16 m，不含旗杆），保留经典古典柱廊、角部钟楼及铜绿冠顶。
- 白玉兰广场金光中心办公主塔（319.5 m），采用逐层曲面截面、三维遮阳横肋和花形冠顶，邻近 W 酒店及商业裙房随 LoD2 生成。

详细建筑结构资料、实际目视检查的照片来源、灯光观察、模型近似情况和 SHA-256 值在 [building/index.json](building/index.json) 及单体档案内。照片不随 GLB 分发。背景建筑的材质和高度来源不同，在缺少实测记录时使用地表高差、OSM 标签与建筑类型推断。该区块使用九类生成形制，其中有资料证明金融办公功能的宝矿国际大厦使用蓝灰玻璃近似，未将金融建筑用途等同于金色外墙。

## 在仓库根目录复建

需 Python、NumPy、Shapely 2.1+、osmium、rasterio 及 Node.js。项目使用共享材质文件。将 Geofabrik 2026-12-30 上海快照（SHA-256 见清单）下载至忽略目录，再生成本区的栅格和矢量缓存。以下命令使用系统 Python 环境中已安装的依赖。

```bash
p=asia/china/shanghai/shanghai/hongkou
r=raw-sources/hongkou
python3 pipeline/prepare_shanghai_osm.py --pbf raw-sources/pudong/osm/shanghai.osm.pbf \
  --bounds 121.4795 31.2445 121.4955 31.2518 --channel 黄浦江 --out "$r/osm/hongkou.zip"
python3 pipeline/prepare_shanghai_raster.py --district hongkou \
  --bounds 121.4795 31.2445 121.4955 31.2518
python3 pipeline/build_shanghai_hongkou_landmarks.py
python3 pipeline/scout_building_references.py --region-dir "$p" --osm-zip "$r/osm/hongkou.zip" --online
python3 pipeline/build_shanghai_hongkou_styles.py
python3 pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm/hongkou.zip" \
  --dem-json "$r/raster/dem.json" --ground-json "$r/raster/ground.json" \
  --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```

地理数据采用 OpenStreetMap（ODbL 1.0）、Copernicus DEM GLO-30 及 ESA WorldCover 2021。岸线按 OSM 矢量裁切，水面统一设为 0 m；地面是由 DSM 与地类数据滤波推估所得，非测绘实测地形。详细许可、出处见 manifest.json。三座地标均使用自主 3D 参数化几何与项目共享 PBR 材质，照片仅供比对形态。
