# WanliuStudios 博客

组织主页：<https://wanliustudios.github.io/>

用 GitHub Pages 托管，纯静态 HTML，无构建步骤。

## 结构

```
index.html                     首页
posts/                         文章
  legend-bios-imd.html         LEGEND BIOS 的 IMD$ 封装
  first-legacy-machine.html    第一台跑起来的 LEGEND 机型
assets/                        图片（banner、头像）
404.html                       自定义 404
.nojekyll                      跳过 Jekyll 处理
```

## 部署

推送到 `main` 分支，GitHub Pages 自动构建。

## 写新文章

1. 复制 `posts/legend-bios-imd.html` 当模板
2. 改标题、日期、正文
3. 在 `index.html` 的 `#posts` 区块加一条 `<a class="post">` 链接
4. 提交推送
