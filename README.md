# 网页作品集

集中存放可通过 GitHub Pages 对外分享的静态网页，每个项目使用独立文件夹。

## 网页目录

| 项目 | 目录 | 发布后的访问地址 |
| --- | --- | --- |
| Hello Kitty 圣诞树 | [money-tree](money-tree/) | https://momoyu-zdffc.github.io/web-pages/money-tree/ |

站点首页（启用 Pages 后）：https://momoyu-zdffc.github.io/web-pages/

## 目录约定

```text
index.html          # 网页导航入口
.nojekyll           # 静态文件直接发布
README.md           # 项目总目录和维护说明
money-tree/         # Hello Kitty 圣诞树
  index.html
  README.md
  LICENSE
  vendor/           # 本项目依赖
```

## 添加网页

1. 创建独立目录，采用小写英文和短横线，例如 `photo-gallery/`。
2. 将网页入口命名为 `index.html`，图片、脚本、样式放在项目目录内。
3. 使用相对路径（如 `./assets/photo.png`），避免以 `/` 开头导致仓库子路径下资源丢失。
4. 在项目内编写 README，说明用途、操作、资源来源及依赖。
5. 更新本文件的项目目录，以及根目录 `index.html` 的导航链接。
6. 提交到 `main` 后，由 GitHub Pages 发布；分享对应目录地址。

## GitHub Pages 设置

在仓库 Settings → Pages 中选择 Deploy from a branch，分支 `main`，目录 `/(root)`，保存。
本仓库为静态网页，无需运行构建命令。首次发布需要等待 GitHub 部署完成。

## 资源和授权

各网页的授权和来源在各自目录中说明。请保留第三方依赖自带的许可信息。
