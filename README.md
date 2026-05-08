# 白板记账

这是一个给 iPhone Safari 使用的麻将记录 PWA。它记录每把四位玩家的白板数量、输赢分、大牌和有趣事件，并自动汇总整场。

把数按“有人胡牌或流局，本把结束”累计；局数按“有人输光，本局结束”累计。

本把计分按庄闲自动计算：

- 庄家赢：庄家赢每个闲家 `8 * n`，庄家继续当庄。
- 闲家赢：赢家赢庄家 `8 * n`，赢另外两个闲家各 `1 * n`，赢家成为新庄。
- 趣味玩法、罚分、奖励等低频玩法放在“额外加减分”里单独记。

## iOS 打开方式

iOS 不适合直接打开本地 `file://` HTML。推荐把这个仓库发布成 GitHub Pages，然后用 Safari 打开网页地址。

1. 推送到 GitHub 的 `main` 分支。
2. 到仓库 `Settings -> Pages`，把 Source 设为 `Deploy from a branch`，分支选择 `main`，目录选择 `/root`。
3. 打开发布后的地址，一般是 `https://maxgzli.github.io/baibancount/`。
4. 在 iPhone Safari 里点分享按钮，选择“添加到主屏幕”。

第一次从 HTTPS 打开后，页面会缓存必要文件。之后从主屏幕打开时，即使网络不好也可以继续记录；数据保存在本机 Safari 的本地存储里。

## 临时本地测试

电脑和 iPhone 连同一个 Wi-Fi 时，可以在项目目录运行：

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

再查看电脑局域网 IP：

```bash
ipconfig getifaddr en0
```

iPhone Safari 打开 `http://电脑IP:8080/` 即可临时使用。这个方式不是 HTTPS，离线缓存能力不如 GitHub Pages。
