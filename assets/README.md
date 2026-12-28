# 像素小屋

窗外的天色跟随北京时间（Asia/Shanghai），不受访客的系统主题影响。开启「减少动态效果」时，主页显示同一时段的静态图。

| 北京时间 | 场景 | 动画 | 静态图 |
| --- | --- | --- | --- |
| 06:00–10:00 | 清晨 · 趁热喝口咖啡 | [GIF](./rooms/06-10-morning.gif) | [PNG](./rooms/06-10-morning.png) |
| 10:00–17:00 | 白天 · 写代码的好天气 | [GIF](./rooms/10-17-day.gif) | [PNG](./rooms/10-17-day.png) |
| 17:00–19:00 | 黄昏 · 等一群飞鸟经过 | [GIF](./rooms/17-19-sunset.gif) | [PNG](./rooms/17-19-sunset.png) |
| 19:00–24:00 | 夜晚 · 再听一首 | [GIF](./rooms/19-24-evening.gif) | [PNG](./rooms/19-24-evening.png) |
| 00:00–06:00 | 深夜 · 电脑和我都休眠了 | [GIF](./rooms/00-06-midnight.gif) | [PNG](./rooms/00-06-midnight.png) |

画面为 1056 × 288 像素。每张 GIF 有 150 帧，12 秒循环一次。

## 切换与更新

[工作流](../.github/workflows/room.yml) 在每个时段开始时运行，13 分钟后补查一次。它按实际运行时的北京时间选择素材，仅在文件有变化时把 `room.gif` 和 `still.png` 一起提交到 [room-live 分支](https://github.com/kiko-love/kiko-love/tree/room-live)。定时任务排队和图片缓存可能让切换稍晚生效。

替换 `rooms/` 中的同名文件并推送到 `main` 会自动刷新当前时段。也可以在 [Actions](https://github.com/kiko-love/kiko-love/actions/workflows/room.yml) 中选择 `main` 并点击 **Run workflow** 手动同步。

旧版按明暗主题切换的两张 GIF 和两张 SVG 保留在此目录，方便原有链接继续使用。
