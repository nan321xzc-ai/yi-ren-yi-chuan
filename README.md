# 一人一串 · Yi Ren Yi Chuan

为生日与心愿生成一串只属于你的手串设计礼物包——好看、好送、照着就能配齐。

一个可复用的手串定制模板：纯静态单文件页面，无需构建，改价格与联系方式后即可部署到任意静态托管。

## 在线演示

**https://nan321xzc-ai.github.io/yi-ren-yi-chuan/**（GitHub Pages 演示，价格与联系方式为脱敏占位）

> A reusable custom crystal-bracelet design template: pure static single-file page with 3D bead preview, zodiac designs and wish-based customization. MIT, co-authored by 麝月 & 大力.

## 功能

- 样品展示：多款固定设计，模特佩戴图与整串图对应，横滑筛选
- 十二星座固定款与专属壁纸海报，左右滑动查看
- 石种图鉴与配件图鉴，支持搜索筛选
- 定制区：星座默认款、心愿与结构选择，预览随选择实时变化，吸顶实时预览
- 手围颗数估算
- 专属预览卡 / 幸运卡与套餐说明
- 购买页：先选形态（只要设计 / 要一串真的）再选档位，一键复制订单信息联系店主

## 模板使用说明（部署前必改）

本仓库为开源模板版，以下内容已脱敏移除，部署者请自行填写：

1. **价格**：页面中价格均为占位（`¥--` / 价格待设置），在 `index.html` 中搜索替换为自己的价格；套餐逻辑在 `PLANS` 与 `BUY_FORMS`。
2. **联系方式**：在 `index.html` 的 `CONTACT` 对象中填自己的微信号、二维码图路径、闲鱼 / 小红书链接；留空则对应入口不启用。
3. **付费交付物**：逐珠准确配方、高清设计图与高清壁纸等付费成品不在本仓库中，请按自己的交付方式单独提供，不要把付费配方写回前端页面。

## 本地运行

```bash
cd yi-ren-yi-chuan
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

## 部署

将 `index.html`、`assets/`、`icon.webp` 上传到任意静态托管即可，例如腾讯云 CloudBase 静态托管、GitHub Pages、Cloudflare Pages。

## 作者与许可证

- 作者：麝月、大力（共同作者）
- 代码：MIT License（见 `LICENSE`）
- 矿物贴图（`assets/textures/`）及 3D 预览思路参考 VitoKOK-lab/crystal（MIT License），署名见 `NOTICE.md`
- `assets/three.min.js` 为 three.js 库文件（MIT License）
- 页面其余图片为 AI 生成或项目自制素材，随仓库一同提供；壁纸为页面预览图，高清付费成品不在仓库内

## 免责声明

本项目以传统文化灵感与祝福象征为定位，石材寓意为文化象征与美好祝愿，不承诺招财、转运、开光、改运等任何功效，也不构成医疗、投资或人生决策建议。真正让日子变好的，始终是你自己的行动。
