# Zhifeng Wang · Personal Homepage

这是一个无需构建的静态网站，使用原生 HTML、CSS 和 JavaScript。直接打开 `index.html` 即可预览，也可以把整个目录放到任意静态网站托管服务。

| 页面 | 文件 |
| --- | --- |
| 主页 | `index.html` |
| 摄影 | `photo.html` |
| VasTSD | `projects/VasTSD/index.html` |

`assets/css/` 保存主页样式，`assets/js/` 保存浏览器脚本，`images/` 保存主页和摄影页的图片。要修改简介、新闻、研究方向、论文或联系方式，直接编辑 `index.html`。摄影片和项目页的内容可在各自 HTML 更新。

如需按网站路由预览，可在此目录运行 `python3 -m http.server 8000`，并打开 `http://127.0.0.1:8000/`。这只是本地静态文件服务，正式站点无需 Python、Ruby、Jekyll 或 Node.js。GitHub Pages 可以直接从仓库根目录发布。站外链接和原有第三方互动组件需要联网。
