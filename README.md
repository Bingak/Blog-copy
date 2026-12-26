# Blog

基于 [Firefly](https://github.com/CuteLeaf/Firefly) 深度魔改的 Astro 7 个人博客，运行在 Cloudflare Workers（静态资源 + Worker API），无需 D1 / KV 等数据库。

- 前端：Astro 7 + Svelte 5 + Tailwind CSS 4 + Pagefind 搜索
- 部署：Cloudflare Workers（`worker/index.js` + `dist/` 静态资源绑定）
- 后台：墨驿 InkPost（`public/ink-studio/`，纯静态页面，登录凭据保存在 Worker Secrets）

## 环境要求

- Node.js >= 22
- pnpm（`preinstall` 已锁定，使用 npm/yarn 会被拦截）

## 常用命令

| 用途 | 命令 |
|------|------|
| 安装依赖 | `pnpm install` |
| 本地开发 | `pnpm dev` |
| 构建 | `pnpm build`（纯静态产物，供 Cloudflare Assets 使用） |
| 预览构建产物 | `pnpm preview` |
| 新建文章 | `pnpm new-post <filename>` |

`pnpm build` 会依次生成 GitHub 卡片数据、LQIP 占位、Astro 产物、字体子集与 Pagefind 索引，输出到 `dist/`（`dist/index.html` 位于根目录，供 `wrangler.jsonc` 的 `assets.directory: "./dist"` 直接使用）。

> `CF_WORKERS=1 pnpm build` 会启用 `@astrojs/cloudflare` 适配器，产物变为 `dist/client` + `dist/server`，仅用于需要 Astro SSR 的场景；本站使用自定义 `worker/index.js` + 纯静态产物，部署时不要设置 `CF_WORKERS`。

## 目录结构

```
├── src/
│   ├── config/            # 全站配置（站点信息、导航、侧边栏、评论、打赏等）
│   ├── content/           # 内容集合：posts / dynamic / projects / gallery / spec
│   ├── data/friends.json  # 友链数据
│   ├── pages/             # 页面路由
│   ├── components/        # 组件
│   └── layouts/           # 布局
├── public/                # 原样拷贝的静态资源（含墨驿后台 ink-studio）
├── worker/index.js        # Cloudflare Worker API
├── wrangler.jsonc         # Workers 部署配置
└── scripts/               # 构建期脚本
```

## 主要配置入口

| 文件 | 作用 |
|------|------|
| `src/config/siteConfig.ts` | 站点标题、URL、导航、页面开关、时间等 |
| `src/config/profileConfig.ts` | 头像、昵称、签名、社交链接 |
| `src/config/navBarConfig.ts` | 顶部导航栏 |
| `src/config/backgroundWallpaper.ts` | 壁纸与首页横幅文案 |
| `src/config/commentConfig.ts` | 评论系统（默认 `none`，按需接入 Twikoo / Waline / Giscus） |
| `src/config/analyticsConfig.ts` | Umami 等统计（默认关闭） |
| `src/config/friendApplyConfig.ts` | 友链自动申请（Turnstile Site Key） |
| `src/config/changelogConfig.ts` | 更新日志拉取的 GitHub 仓库 |
| `src/config/sponsorConfig.ts` | 打赏页与打赏列表 |

## Cloudflare 部署

```bash
pnpm install
pnpm build
npx wrangler deploy
```

`wrangler.jsonc` 中 `assets.directory` 指向 `./dist`，`main` 指向 `./worker/index.js`。

### Worker 运行时变量与密钥

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `GITHUB_TOKEN` | Secret | 建议 | 更新日志读取 GitHub commits（只读即可，未配置时匿名限流 60 次/小时） |
| `GITHUB_REPO` | Variable | 是 | 站点仓库，格式 `owner/repo`（更新日志、友链 PR 目标） |
| `GITHUB_BRANCH` | Variable | 否 | 分支，默认 `main` |
| `FRIEND_APPLY_GITHUB_TOKEN` | Secret | 可选 | 友链申请专用 Token，需 Contents 读写 + Pull requests 读写 |
| `TURNSTILE_SECRET_KEY` | Secret | 可选 | Cloudflare Turnstile Secret Key（后台登录、友链申请人机验证） |
| `ADMIN_USER` | Secret | 是 | 墨驿后台用户名 |
| `ADMIN_PASS` | Secret | 是 | 墨驿后台密码 |
| `ADMIN_SESSION_SECRET` | Secret | 建议 | 后台会话签名密钥，未配置时退化为 `ADMIN_PASS` |
| `UMAMI_UPSTREAM` | Variable | 否 | Umami 反代上游，默认 `https://cloud.umami.is` |
| `VERCOUNT_UPSTREAM` | Variable | 否 | Vercount 反代上游，默认 `https://events.vercount.one` |

构建期变量：

| 名称 | 说明 |
|------|------|
| `CF_WORKERS=1` | 启用 `@astrojs/cloudflare` 适配器 |
| `PUBLIC_TURNSTILE_SITE_KEY` | Turnstile Site Key（公开值，写入 `.env` 后构建） |

> `CF_WORKERS` 仅为可选的 Astro 适配器开关，正常部署不需要设置。

一条命令写入全部密钥（示例）：

```bash
npx wrangler secret put GITHUB_TOKEN
npx wrangler secret put ADMIN_USER
npx wrangler secret put ADMIN_PASS
npx wrangler secret put ADMIN_SESSION_SECRET
npx wrangler secret put TURNSTILE_SECRET_KEY
npx wrangler secret put FRIEND_APPLY_GITHUB_TOKEN
```

## 一键部署脚本

见桌面整合目录 `网站部署`：

- `01-deploy-blog.bat`：Cloudflare 授权、Worker 创建、密钥写入、域名与 DNS 绑定、GitHub 仓库推送
- `02-deploy-imgbed.bat`：Cloudflare ImgBed 图床部署
- `03-apk-domain-build.bat`：APK 域名替换、重签名并输出 `Blog+域名.apk`

## 许可证

主题 Firefly 使用 MIT 许可证；本仓库在此基础上二次修改，保留原仓库的 MIT 许可与署名。
