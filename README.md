# 上海诚镕科技官网

上海诚镕科技（化工原料及精细化学品贸易）的公司官网。纯静态网站，不需要构建，用浏览器直接打开 `public/index.html` 即可预览。

## 目录结构

```
public/          网站文件（部署时只发布这个目录）
  index.html     首页（单页）
  img/           页面照片（WebP 格式）
  logo.svg       页头、页脚使用的标志
  favicon.ico    浏览器标签页图标
wrangler.jsonc   Cloudflare 部署配置（指定发布 public/ 目录）
brand/           标志源文件（不随网站发布）
  logo.svg / logo.png               彩色横版
  logo-white.svg / logo-white.png   反白版，用于深色背景
  logo-mark.svg / logo-mark.png     单独图标
```

标志中的文字已转为矢量路径，SVG 文件可无损放大，适合印刷；PNG 为透明背景。

## 部署（Cloudflare Workers）

网站部署在境外，不需要 ICP 备案。根目录的 `wrangler.jsonc` 已配置为只发布 `public/` 目录。

1. 登录 Cloudflare 控制台，依次进入 Workers & Pages → 创建应用（Create application）→ 导入 GitHub 仓库，选择本仓库。
2. 项目名（Project name）填 `chengrong-website`，必须与 `wrangler.jsonc` 中的 `name` 一致。构建命令（Build command）留空，部署命令（Deploy command）保留默认的 `npx wrangler deploy`。
3. 点击 Deploy。之后每次推送到 `main` 分支，网站会自动更新。
4. 在项目的设置（Settings）→ 域名和路由（Domains & Routes）中添加自定义域名（Custom domain）。这个域名需要使用 Cloudflare 的 DNS：在域名注册商处把 DNS 服务器改成 Cloudflare 提供的地址。Cloudflare 自带的 `*.workers.dev` 地址在中国大陆访问不稳定，对外请使用自己的域名。

如果以后迁移到中国大陆的服务器，需要先完成 ICP 备案，并在页脚加上备案号。

## 修改内容

页面文字和联系方式都在 `public/index.html` 里。目前还需要补充：

- 联系人、电话 / 微信、邮箱、详细地址（页面上标为「待补充」）
- 主营产品品类请按实际经营范围核对

## 图片来源

页面照片来自 [Unsplash](https://unsplash.com)，适用 [Unsplash License](https://unsplash.com/license)：可免费商用，无需署名。建议日后逐步换成公司自己的车队、仓库和货物实拍照片。

| 文件 | Unsplash 图片 | 说明 |
|---|---|---|
| `hero.webp` | photo-1494412574643-ff11b0a5c1c3 | 集装箱码头航拍 |
| `port.webp` | photo-1578575437130-527eed3abbec | 码头桥吊与集装箱船 |
| `truck.webp` | photo-1601584115197-04ecc0da31d7 | 公路卡车；已去除驾驶室上的第三方公司字样，并模糊车牌 |
| `ship.webp` | photo-1605745341112-85968b19335b | 海上集装箱船 |
| `warehouse.webp` | photo-1586528116311-ad8dd3c8310d | 仓库 |
| `dock.webp` | photo-1565891741441-64926e441838 | 物流园装货月台航拍 |
| `handover.webp` | photo-1566576721346-d4a3b4eaeb55 | 货物交接（已裁切） |
| `containers.webp` | photo-1494961104209-3c223057bd26 | 堆叠的集装箱 |
| `lab.webp` | photo-1532094349884-543bc11b234d | 实验室玻璃器皿 |

原图地址格式：`https://images.unsplash.com/<表中图片编号>`。
