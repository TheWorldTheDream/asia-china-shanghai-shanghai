# 上海三维城市资产

TheWorld 城市子仓，挂载于主仓 `asia/china/shanghai/shanghai/`。覆盖浦东、黄浦、徐汇、静安、长宁、普陀、虹口、杨浦八个重点片区以及虹桥国际机场与铁路客运枢纽，保留各区之间连续的真实城市地表、道路、水系和建筑。

- [在线三维地图](https://theworldthedream.github.io/viewer.html?region=asia/china/shanghai/shanghai&lod=high&theme=dusk&lang=zh)
- [城市清单](metro.json)：18 个连续瓦片，43,403 个有效建筑轮廓，28 个登记地标（27 个建筑计数）。
- [区块目录](index.json) · [照片考证](photo-audit.json) · [复建和验收](metro/README.md)
- [UE5 / Unity 清单](metro/engine-manifest.json) · [OGC 3D Tiles](metro/tileset.json)

构建管线、共享 PBR 材质和全局数据目录位于 [TheWorld 主仓](https://github.com/TheWorldTheDream/TheWorldTheDream.github.io)。各区源数据、模型许可与署名见区块的 `manifest.json`、`landmarks/registry.json` 和 `building/` 溯源档案。

## 近期照片验收状态

本次统一清查按实际拍摄日期距验收不超过两年的标准分级。历史照片来源和原有模型保留在建筑档案，历史核心区近期日期证据待逐栋复审；新增虹桥三座建筑已核查近期照片，塔台为附属待核模型。原模型几何与百米楼宇名录、历史照片记录见 `photo-audit.json`，登记数量与近期实景核验数量独立统计。
