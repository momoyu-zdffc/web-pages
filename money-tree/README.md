# Hello Kitty 圣诞树

透明背景 Hello Kitty 挂件组成的 three.js 互动树，支持拖动旋转、缩放和点击互动。
使用同一张正面图片显示挂件两面，不是真实背面模型。

## 文件与访问

- `index.html`：主页面和互动逻辑。
- `assets/hello-kitty.png`：本地透明 PNG，461 × 553，无需图片外链。
- `vendor/`：three.js、彩纸及可选 MediaPipe 手势依赖。
- `LICENSE`：原代码 MIT 许可，图片另见下文。

访问地址：https://momoyu-zdffc.github.io/web-pages/money-tree/

保留 `money-tree/` 目录以兼容已分享链接。无需构建；手势需要摄像头授权和安全访问环境。
本次仅静态检查，未编译、运行测试或 lint。

## 来源与许可

代码基于 [chong1113/mochi-tree](https://github.com/chong1113/mochi-tree) 和 [xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree)，保留原 MIT 许可。

Hello Kitty 图片来源：[PNGimg #113062](https://pngimg.com/image/113062)。
[原图](https://pngimg.com/uploads/hello_kitty/hello_kitty_PNG2.png)，图片文件未修改。
来源页面标注 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)，非商业使用并需署名。
Hello Kitty 角色属于 Sanrio，代码 MIT 许可不涵盖图片和商标权。
