# 像素小屋

| 主题 | 动态效果设置 | 素材 |
| --- | --- | --- |
| 浅色 | 默认 | [room-day.gif](./room-day.gif) |
| 浅色 | 减少动态效果 | [room-day-still.svg](./room-day-still.svg) |
| 深色 | 默认 | [room-night.gif](./room-night.gif) |
| 深色 | 减少动态效果 | [room-night-still.svg](./room-night-still.svg) |

四张素材均为 1056 × 288 像素。两张 GIF 各有 150 帧，每 12 秒循环一次。

## 更新后检查

1. 在[主页 README](../README.md) 的 `<picture>` 中，把同时匹配深色和减少动态效果的 `<source>` 放在最前面。浏览器会选择第一个匹配项。如果通用静态图排在前面，夜间会出现晚霞。如果深色动图排在前面，减少动态效果就不会生效。
2. 在浏览器中分别预览表里的四种组合。用开发者工具选中小屋的 `<img>`，在控制台查看 `$0.currentSrc`，确认文件名与表格一致，并检查静态图和动图切换时画面尺寸是否稳定。
