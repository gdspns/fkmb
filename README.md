# fkmb — 发卡网站导航页

发卡站（djs / 异次元）的导航首页静态源码，纯静态（nginx），无构建步骤。

- 线上：`https://www.smile520.top`（MiniPaaS 应用「发卡网站导航」，git 模式 / buildType=static）
- 入口：`index.html`；二维码：`img/qq-kefu.png`

## 改内容

改完直接推 main，MiniPaaS 每 2 分钟检查一次仓库（AutoDeploy），自动重新部署：

```bash
git add -A && git commit -m "update" && git push
```

## 结构

```
index.html        单页（内联样式，无外部依赖）
img/qq-kefu.png   QQ 客服二维码
```

## 注意

- 模板链接指向 `d.92fk.top`、`d1.92fk.top`、`y.92fk.top`，改域名时三处一起改。
- 二维码引用带 `?v=20261202` 版本号，换图时同步改版本，避免被缓存。
