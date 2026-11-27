# 中国徒步战略地图 (China Hiking Map)

323 条徒步路线 · 真实 DEM 山体阴影 · 点击省份下钻 · 7 日天气（Open-Meteo 实时）

单文件交互地图，灵感参考 [usaciv](https://karpathy.ai/usaciv/) 的 4X 策略游戏风格。

**在线访问**: https://programmer-zx.github.io/china-hiking-map/

## 数据

- 路线库： hiking-weather skill（34 个省级区域，含坐标/海拔/路线描述/出行方式）
- 地形： AWS Terrain Tiles (Terrarium DEM) 离线烘焙山体阴影
- 天气： Open-Meteo（实时，免密钥）
- 边界： DataV.GeoAtlas 省级 GeoJSON

## 本地使用

直接双击 `index.html` 即可离线使用（天气功能需联网）。
