# 视频作品集

公开静态视频画廊，使用 GitHub Pages 发布。

## 本地预览

```bash
python3 -m http.server 8000
```

打开 <http://localhost:8000>。

## 目录说明

- `index.html`：画廊页面（样式与脚本均内联）
- `videos/`：网页播放版 MP4
- `posters/`：视频封面
- `originals/`：原始上传文件，供下载
- `media.json`：视频时长、分辨率和文件大小等元数据

## 更新作品

替换或新增 `videos/`、`posters/`、`originals/` 中的文件，并修改 `index.html` 内的 `videos` 数据数组，然后提交推送：

```bash
git add .
git commit -m "Update video portfolio"
git push
```

GitHub Pages 会在推送后自动更新。
