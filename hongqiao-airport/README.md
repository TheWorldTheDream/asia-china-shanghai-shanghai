# 上海虹桥国际机场与虹桥交通枢纽

Shanghai Hongqiao International Airport and Transport Hub

本区块以虹桥机场和铁路站场构成的交通功能区为范围，跨上海市长宁区（310105）与闵行区（310112）。行政编码 310100 为上海市编码；功能区没有独立的行政区划代码。

- WGS84 矩形范围 `[121.3125,31.1740,121.3490,31.2210]`。
- 本地 ENU 原点 `[121.33075,31.1975,0]`，东向 +X、北向 −Z、Y 轴向上，米制，EGM2008 近似正高。
- [功能区实际地块](building/references/functional-site.geojson) 由 OSM 的机场边界 relation 21913346、虹桥站与市域铁路站、客运站、铁路用地和交通设施用地的真实多边形并集组成。完整建筑轮廓有超过一半面积落在此区的，归属本区块。矩形边界内剩余建筑由上海整城背景负责。
- [足迹审计](building/references/footprint-inventory.json) 记录 325 个矩形内候选建筑，其中 21 个独立机场及枢纽建筑、304 个周边城区建筑。直接复扫原始 PBF 建筑面，未发现被共享 18 m² 门槛遗漏的独立封闭小建筑。最小独立建筑 23.54 m²（简化后）。四个开敞棚顶和二号航站楼两个内部 building:part 单列，站台棚顶与航站楼内部构件归入对应建筑模型；两处机坪开敞棚顶保留独立来源几何，暂未取得足够现场构造照片。所有独立建筑保持完整来源轮廓，5% 门槛为至少 2 个符合照片验证标准的独立建筑。
- 低层次建筑按真实用途采用交通站房、工业机库、停车和低层办事设施四类。本功能区没有商业金融高层等其他建筑类型。高度在来源或档案中说明，包括 DSM 残差和保守的类型估计。现代改建建筑的 DSM 回波不足以确认屋脊高度。

## 独立建筑精模

T1、T2 和虹桥火车站三座为近两年实拍照片核查的独立建筑，保留原建筑轮廓并由精模替换普通 LoD2。附属空管塔台具有近期远景照片和历史近照，外形与位置仍为近似，暂不计入已验证独立建筑。

## 地形、航空及道路

地形取 Copernicus GLO-30 DSM，结合 ESA WorldCover 2021 v200 估算地面。地面格网不是实测裸地。跑道与停机坪采用 DSM 地面样本拟合的近似场坪坡度，75 m 内场坪平整、85 m 过渡；与整城地形共用同一参数。跑道拟合与道路桥面均为仿真估算。静态水面使用上海已有的 0 m EGM2008 参考面，实际水位随时间变化。

航空面依据 OSM 真实运行跑道、滑行道、停机坪及停机位要素构建，18L/36R 与 18R/36L 长度分别为 3400 m 和 3300 m。道路网保留 OSM 源节点与方向、限制、上下层和隧道关系。具体来源、尺寸、估算范围以及 GLB SHA-256 见 `airfield/network.json` 与 `roads/network.json`。

## 来源与重建

- OpenStreetMap contributors（ODbL-1.0）、Geofabrik 上海 2026-12-30T21:21:26Z 快照，[PBF](https://download.geofabrik.de/asia/china/shanghai/shanghai-261230.osm.pbf)，SHA-256 `e5c0866591d107b3bfdf1f715cb6f7e56296a475a469b834c5cd6acc40701b2b`。
- [Copernicus GLO-30](https://doi.org/10.5270/ESA-c5d3d65)，COP-DEM-GLO-30-F。Produced using Copernicus WorldDEM-30 © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018 provided under COPERNICUS by the European Union and ESA; all rights reserved。
- [ESA WorldCover 2021 v200](https://doi.org/10.5281/zenodo.7254221)，CC BY 4.0，© ESA WorldCover project 2021。
- [机场运营方 2025 年披露资料](https://static.sse.com.cn/bond/bridge2/disclosure/announcement/c/202509/bf16f4_20250911_FJL4.pdf#page=59)及[公务机业务介绍](https://www.shanghaiairport.com/gwhk/index.html)用于核对双跑道、航站楼、机场运行功能。
- [建筑采风](building/references/airport-photo-scout.json)仅保留可追溯照片链接、拍摄时段及观察。旧于 2025 年的航拍只用于历史布局与普通建筑类别，不计入近两年照片验证。

运行 `pipeline/prepare_shanghai_hongqiao_airport.py` 准备机场 OSM 输入，使用 `pipeline/prepare_shanghai_hongqiao_raster.py` 生成原始栅格，随后 `pipeline/build_hongqiao_airfield.py`、`pipeline/build_hongqiao_roads.py` 生成场坪与道路。使用 `pipeline/build_shanghai_hongqiao_airport.py` 按注册表重建区域和合并交通层。各独立建筑生成脚本见其 registry 与 provenance 档案。

分发内容是原创模型与符合署名要求的地理数据衍生资产。照片用于建筑参考，未经许可的照片原件不作为材质或可下载资产分发。
