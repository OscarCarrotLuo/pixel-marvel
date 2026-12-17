# Manhattan — Marvel

漫威电影和剧集里的曼哈顿，一张可以拖动、放大的像素插画地图。

**打开网页：<https://oscarcarrotluo.github.io/pixel-marvel/>**

[![Park Avenue](preview.png)](https://oscarcarrotluo.github.io/pixel-marvel/)

## 怎么看

- 点左侧页签去不同的地方。当前页签每 8 秒换一个场景，再点一次立刻换。
- 在画面里拖动可以移动，滚轮或双指可以缩放。停手 40 秒后继续自动换场景。
- 点大标题打开[图鉴](https://oscarcarrotluo.github.io/pixel-marvel/atlas.html)，按影片、剧集、角色和地点查找，再跳回地图。图鉴内容涉及剧透。
- 首次打开约下载 20 MB，之后浏览器会使用缓存。看新的街区时再下载那一带的数据。

## 在自己的电脑上运行

页面需要经由网页服务器打开，直接双击文件不行。在本文件夹里运行：

```
python -m http.server 8000
```

然后打开 <http://localhost:8000/>。

## 文件

| 位置 | 内容 |
| --- | --- |
| `index.html` | 页签和外框 |
| `map/` | 地图页面、漫威场景和它们的远景 |
| `city/` | 曼哈顿底图：远景图块、绘图程序和城市数据 |
| `atlas.html`、`pictures/`、`places/` | 图鉴和配图 |
| `credits.html` | 资料与版权 |

近景由浏览器现场绘制，远景使用预先画好的图块。这里放的是生成后的网页，没有构建步骤。

## 版权

这是非商业的影迷作品，与 Marvel、Disney、Sony Pictures 等公司没有隶属或授权关系。角色、作品名称和商标归各自的权利人所有。画面全部重新绘制，没有使用原片画面或剧照。

插画、绘图程序和其他原创部分由作者保留权利。地图含 © OpenStreetMap contributors 的资料，`city/detail` 里的地图数据按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 提供。其他资料、素材和字体的许可见[资料与版权](https://oscarcarrotluo.github.io/pixel-marvel/credits.html)。

---

**In English.** A pixel-art map of Manhattan with scenes from the Marvel films and series drawn into it. Pick a folder tab to travel, drag and zoom to explore, click the title for the scene atlas (in Chinese, with spoilers). Serve the folder over HTTP to run it locally. This is a non-commercial fan work with no affiliation to Marvel, Disney, Sony Pictures or any other rights holder. Original artwork and code: all rights reserved. Map data © OpenStreetMap contributors, ODbL 1.0. See `credits.html` for all sources.