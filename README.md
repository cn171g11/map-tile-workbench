# map-tile-workbench

多源地图瓦片工具箱，托管在 GitHub Pages：**<https://cn171g11.github.io/map-tile-workbench/>**

| 页面 | 链接 | 说明 |
|------|------|------|
| 多源瓦片叠加工作台 | [`leaflet.html`](https://cn171g11.github.io/map-tile-workbench/leaflet.html) | Leaflet 实现的瓦片精准叠加、测距、路线与坐标转换工作台，支持高德 / 腾讯 / 百度与 OSM 自动纠偏 |
| 瓦片 URL 参考教程 | [`key-url.html`](https://cn171g11.github.io/map-tile-workbench/key-url.html) | 免费免 Key 瓦片 URL 全量参考与部署教程（7 大服务商、38+ 底图、17 叠加层） |

两个页面右上角 / 顶部互相有跳转按钮，可直接互通。

## 仓库文件

| 文件 | 说明 |
|------|------|
| `leaflet.html` | 工作台（单文件，Leaflet 1.9.4 + Lucide 图标走 unpkg CDN）|
| `key-url.html` | 瓦片 URL 参考教程（单文件，字体走 Google Fonts）|
| `index.html` | 入口页，自动跳转到 `leaflet.html` |
| `.nojekyll` | 关闭 Jekyll 构建，按原样发布静态文件 |

## 更新方式

直接替换对应 `.html` 文件后提交推送即可，GitHub Pages 约 1 分钟内生效：

```bash
git add leaflet.html
git commit -m "更新工作台"
git push
```

## 注意事项

- 两个页面均为纯前端静态页，不含任何 API Key 或密钥；全部瓦片地址为公开免 Key 地址
- OSM 官方瓦片服务器会校验 `Referer`，在 GitHub Pages 域名下可正常访问；自建反代时请按教程配置
- 页面依赖 unpkg 与 Google Fonts CDN，离线或内网环境下样式与图标可能无法加载
