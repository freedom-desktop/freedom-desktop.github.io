# 在线壁纸源（GitHub Pages）

把本目录整个推到官网仓库 `freedom-desktop/freedom-desktop.github.io` 根目录，
源地址即：https://freedom-desktop.github.io/wallpapers/index.json

## 加新壁纸
1. 图片放进本目录（建议 1920×1200 左右、单张 <2MB，jpg/webp）。
2. 缩略图放 `thumbs/`（宽 440px 左右 jpg）。
3. 在 `index.json` 的 `wallpapers` 数组加一条：
   `{"id":"唯一英文id","title":"名字","category":"分类","thumb":"thumbs/xx.jpg","url":"xx.jpg","width":1920,"height":1200,"size":字节数}`
4. 推仓库，等 Pages 生效（一般 1 分钟左右）。

桌面端以后读这个 index.json 显示列表，点选下载原图缓存后设为壁纸。
