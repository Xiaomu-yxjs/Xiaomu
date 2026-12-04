# 小苜-游戏测评站

按《游戏网站 AI 提示词库》落地的一套可运行站点：Astro 静态站 + JSON 数据驱动，零服务器成本，部署在 GitHub Pages。

> 站内只收录**真实游戏**（共 8 款）：传奇盛世移动版-3D点卡、小小屠龙-冰雪传奇、机战：钢铁巨舰、决战破晓、墨香情、武林外传：十年之约、龙之谷启程、桃园：将帅录。封面、玩法截图、图标与下载链接均取自 3975（三九互娱 / 39 游戏官网）及各游戏官方站：`https://<子域>.3975.com/download/sao`。评分统一在 8.0 以上，未在数据中指定的按 slug 稳定生成，不显示「待定」，也不编造人数、价格等未公开信息。
>
> 新增两款的素材说明：`cqss3d`（传奇盛世移动版-3D点卡）与 `xxtl`（小小屠龙-冰雪传奇）的方形图标取自 3975 游戏详情页（id=389 / id=454），但 39 官网这两款的「游戏截图」区块为空、3D 点卡版也没有独立详情页，因此封面与 4 张玩法图取自各自官网（3D 点卡服官网 / 小小屠龙冰雪官网）。两款 `downloads` 暂为空数组——下载地址等用户提供，届时详情页下载区会自动出现。

## 快速开始

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # 产物在 dist/，应为 0 error
npm run preview  # 本地预览构建产物
```

Node 版本要求：`>=22.23.4` 对应 Astro 7；本项目锁定 **Astro 5.18**，Node 18.17+ / 22.x 都能跑（本机 22.22.2 已验证）。

## 目录结构

```
src/
├─ data/games.json         # 唯一数据源，改这里就够
├─ assets/covers/*.jpg     # 官方封面 / 主视觉
├─ assets/shots/*.jpg      # 官方游戏截图
├─ assets/icons/*.png      # 官方方形 App 图标
├─ lib/games.ts            # 类型 + picks / categories / 评分格式化与随机生成
├─ lib/images.ts           # glob 解析图片 → ImageMetadata，交给 <Image> 优化
├─ styles/global.css       # design tokens，单点定义
├─ components/
│  ├─ SiteHeader.astro
│  ├─ SiteFooter.astro     # 含数据免责声明
│  ├─ PickCard.astro       # 首页精选（扁横幅 + 2 行截断）
│  └─ GameCard.astro       # 游戏库卡片（带 data-* 供前端筛选）
├─ layouts/BaseLayout.astro # title/description/canonical/OG 全在这里
└─ pages/
   ├─ index.astro          # 首页：Hero + 精品推荐 + 最近测评
   ├─ library.astro        # 游戏库：纯前端筛选（类别/标记/关键词 + URL 同步 + 下滑收起筛选条）
   ├─ me.astro             # 个人主页：登录占位（即将开放）+ 收藏 / 浏览占位
   ├─ guides.astro         # 攻略广场：投稿表单 + 列表（localStorage 本地演示）
   ├─ support.astro        # 联系客服：微信二维码 + 微信号一键复制
   ├─ games/[slug].astro   # 详情页：双栏 + 截图画廊 + JSON-LD VideoGame
   └─ 404.astro
public/images/wechat-qr.webp  # 客服微信二维码（687×687，87KB，高画质 WebP）
```

## 加一款游戏（3 步）

1. 在 `src/data/games.json` 追加一条记录（字段见下）。
2. 从游戏官网取素材，按 `cover` / `icon` / `screenshots` 里的文件名放进 `src/assets/{covers,icons,shots}/`。封面与截图用 `.jpg`，图标支持 `.png` / `.jpg`。
3. `npm run build`。详情页 `/games/<slug>/`、首页、游戏库、sitemap 全部自动更新。

> 缺失的截图会被跳过、图标会自动隐藏；但 `cover` 必须有对应文件，否则构建报错。

### 数据字段

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | ✅ | 内部唯一 ID |
| `slug` | string | ✅ | URL 片段，同时是图片文件名 |
| `title` | string | ✅ | 游戏名 |
| `category` | string | ✅ | 决定筛选分类 |
| `badge` | `pick` \| `new` \| `hot` | ✅ | `pick` 会进首页精品推荐（最多 3 款） |
| `cover` | string | ✅ | 封面文件名（不含扩展名） |
| `icon` | string |  | 方形 App 图标文件名，缺省时卡片与详情页不显示图标 |
| `description` | string | ✅ | 简介，卡片上 2 行截断，详情页全文 |
| `platform` | string[] | ✅ | 如 `["Android","iOS","PC"]` |
| `tags` | string[] | ✅ | 玩法标签，卡片取前 3 |
| `rating` | number | ✅ | 评分，统一在 8.0 以上；缺填或低于 8.0 时 `lib/games.ts` 按 slug 随机生成 8.1~9.8 |
| `externalUrl` | string | ✅ | 官方下载页地址，仅作资料备用，不直接渲染 |
| `downloads` | `{ label, url }[]` | ✅ | 详情页下载按钮列表，按顺序渲染、数量不限（如龙之谷 / 墨香情各有 3 个包）；空数组时整块下载区连同说明文字都不显示（决战破晓）。链接统一 `target="_blank" rel="noopener noreferrer nofollow"` |
| `screenshots` | string[] | ✅ | 空数组时详情页整段画廊自动隐藏 |

> 不展示在玩人数、价格与「免费」字样，也不再提供微信小程序入口；`players` / `price` / `originalPrice` 字段已从 schema 移除。

## 设计约定

- **卡片用线不用阴影**：`1px solid var(--line)`，hover 时 `translateY(-3px)` + 封面 `scale(1.04)`，无 box-shadow。
- **按钮文案 / 无箭头**：全站 CTA 统一去掉「→」装饰，文案收短为「全部游戏 / 精选 / 逛攻略 / 全部精选 / 进入游戏库 / 去游戏库 / 回首页」；「精品推荐」副文案改为「每周精心挑选的三款游戏，建议游玩。」。首页 hero 两个胶囊 `padding-inline` 收到 20px（移动端 18px），并取消移动端 `flex:1 + min-width:150px`，让外框贴合缩短后的文字，不留空旷大胶囊。
- **断点**：360 / 768 / 1280；网格 3 列 → 2 列 → 1 列。
- **图片**：全部走 `astro:assets`，构建时转 WebP（统一 `quality={68}`，原先走 sharp 默认 q80）并按 `widths` 出多档 srcset。`sizes` 必须写实测渲染宽度，不能用偏大的 `vw` 估值——否则浏览器会误选大一档图片白下几十 KB。
- **无 JS 也能用**：除筛选与攻略投稿外，全部静态可读。
- **攻略广场（本地演示投稿）**：右上角 CTA 原为「逛游戏库」，与导航里的「游戏库」重复，现改为「逛攻略」指向 `/guides/`；手机上收成「攻略」短胶囊，页脚「浏览」列也补了入口。页面左侧是发布表单（关联游戏、类型、标题、正文、可选署名），右侧是列表：3 条标「示例」的栏目示范 + 用户投稿（按时间倒序置顶，可删除）。投稿存 `localStorage['clover-guides-v1']`（最多 50 条），刷新保留，**只在本机可见**；字段读取时逐项做类型与长度校验，渲染一律 `textContent`，不拼 HTML，避免注入。表单自带标题 ≥2 字、正文 ≥10 字的校验与字数计数；存储不可用（隐私模式）时给明确报错。列表卡片由 JS 动态创建，**不带 Astro scoped 属性**，所以相关 CSS 必须写成 `.g-list :global(.g-item)` 形式，否则边框底色全部失效；日间栏头另垫一层从左往右淡出的暗绿渐变，保证亮草地上的小字可读。
- **客服入口**：页头最右侧（主题按钮之后）是带耳机图标的「客服」胶囊，指向 `/support/`，当前页高亮；页脚「说明」列也有入口。客服页展示微信二维码（`public/images/wechat-qr.webp`，白底卡片保证扫码对比度）、微信号 `alOwOjo` 与一键复制（`navigator.clipboard`，非安全上下文降级到 `execCommand('copy')`，失败时提示手动复制），右侧是联系步骤与可咨询事项；纯静态，无后端、无在线聊天。**窄屏适配**：≤767px 客服收成 32px 圆形图标、页头间距收到 10px，≤430px 再隐藏「关于」导航项（首页锚点，页脚仍有），否则五个控件会把「首页 / 游戏库」压成竖排；`.nav-link` 统一 `white-space: nowrap`。
- **日间 / 夜间主题**：右上角的切换按钮默认夜间（暗绿发光背景 + 荧光团），点一下切到日间（明亮四叶草草地背景、无荧光团）。选择存在 `localStorage['clover-theme']`，`<head>` 内联脚本在解析阶段就写好 `<html data-theme>`，刷新不回退也不会闪；`src/scripts/theme.ts` 广播 `clover:theme` 让荧光团脚本启停。日间保留深色玻璃卡片与浅色文字，靠文字暗影和首屏左侧暗渐变保证亮草地上的可读性。
- 游戏库筛选项由当前数据动态生成，不会出现点了必定零结果的类别 / 标记。
- **筛选条下滑收起**（仅 ≥960px，即 sticky 生效时）：桌面端往下滚动约 12px，大筛选面板就收成一条 42px 的「搜索 / 筛选」细条，避免半透明面板一直盖住卡片；细条上同步显示当前条件摘要与结果数，点击细条即展开（**不自动聚焦搜索框**），滚回页面顶部也会自动展开。展开后再次下滑仍会收起：展开时同步重置滚动锚点，且只有「刚输入过 1.2 秒内」才暂缓收起，单纯焦点停在输入框不再让收起永久失效；游戏库页面较短（桌面可滚约 400px），原来的 80px 阈值会让二次收起看起来完全失效，故改为 12px。收起态用 `visibility: hidden` 保留占位高度 + `inert` 屏蔽焦点，卡片位置与滚动位置都不跳动；收起后不会因上滑自动弹回。移动端不启用，避免留下大片空白。**收起是原子切换**：主体 `visibility:hidden` + `opacity:0`、细条同一帧 `display:flex`，细条没有入场动画、chip 不用 `transition: all`，放大镜图标、搜索框、标签一起消失，滚动中不会再出现「细条已出现、标签还留着」的叠影；面板也去掉了 `backdrop-filter`，少一层实时模糊合成。
- **个人主页 / 登录占位**：左上角四叶草标识指向 `/me/`（导航里的「首页」仍回首页，避免重复入口），页面 `noindex` 且由 `astro.config.mjs` 的 sitemap `filter` 排除。按用户选择「先只做页面」：`登录 / 注册` 按钮 `disabled` 并标「即将开放」，另有「我的收藏 / 最近浏览」占位骨架；**未接入后端，也没有做本地演示登录**，账号功能待定。
- **环境荧光团**：`src/scripts/fireflies.ts` 全局注入。光团是「白芯 → 黄绿 → 荧光绿」的朦胧光球，像呼吸一样渐明渐暗；不附着任何卡片 / 标签框，而是固定在视口内、以每秒约 2.5~7px 极缓慢地随机漂移，靠近屏幕边缘会缓缓转身。每个光团带一圈大范围极淡柔光，微微照亮周围。没有点击飞行动画、也不绘制任何轨迹（避免断续光带），点击卡片链接不再延迟跳转。`prefers-reduced-motion` 下静止；切到后台暂停动画；**切到日间模式时整层隐藏、光团节点清空并停掉 rAF**，只有夜间才会出现。
- **光团性能**：光团不是实时 `radial-gradient`，而是 `public/images/firefly.webp` 的预渲染位图（约 4KB，另有 `firefly.png` 无损母版），浏览器只需贴图合成；位移更新节流到约 30fps；数量按视口面积限制在 8~14 个。原先 21 个渐变 + `mix-blend-mode: screen` 每帧要与整页重新混合，是滚动掉帧的主因。滚动期间连漂移 rAF 与呼吸动画一起暂停，滚动停止 180ms 后续上。
- **加载体验**（`src/scripts/loading.ts`）：未加载完的图片先显示会呼吸的绿色四叶草占位，`load` / `error` 后淡入真实图片；点站内链接时后台预取目标页 HTML 并解码首屏前 2 张图（**必须带目标页的 `srcset` / `sizes` 让浏览器自己选档位**；以前直接取 `img.src` 是最大档 fallback 图，既浪费带宽又命中不了缓存），超过 120ms 才盖一层旋转四叶草加载层，取完或 2.2s 超时再跳转，避免「点进去一片空白等图」。鼠标悬停 / 键盘聚焦 / 页面 load 后空闲时还会预取主要站内页 HTML（最多 4 个），移动端没有 hover 也能受益。外链、锚点、下载、新窗口一律不拦截。

## 性能约定

- **背景图**：夜间 `public/images/site-bg.webp`（1440×809，约 34KB），日间 `public/images/site-bg-day.webp`（1440×811，约 96KB）；两张都由原始 1600px 母版单次编码到 WebP q62（背景是虚化草地，肉眼无差，合计从 197KB 降到 130KB）。`BaseLayout.astro` 的 head 内联脚本按当前主题动态插入 `<link rel="preload" as="image" fetchpriority="high">`，只预载会用到的那张，不等 CSS 下载。**另一张绝不参与首屏**：原先 `requestIdleCallback(timeout 4000)` 会让日夜两张图在首屏一起下载（白下 34~96KB），现改为主题按钮 `pointerenter` / `pointerdown` / `focus` 时立即备图，另在 `load` + 15s 后静默兜底。`global.css` 的第三层背景分别内联了夜间 84 字节、日间 196 字节的模糊占位图，高清图未到达或刚切换主题时不会空白。`public/images/site-bg.jpg` 保留为夜间原始母版。
- **背景晃动**：`BaseLayout.astro` 里背景单独成层（`.clover-bg` 固定视口 + `.clover-bg-art` 比视口大 4%），夜间 30s、日间 36s 的 `clover-sway` 关键帧只改 `transform`（位移约 1%、缩放 1.055→1.062、微旋 ±0.14deg），像草地被风轻轻推了一下。只动画 transform 且层已 `will-change`，由合成线程完成；同时去掉了原来的 `background-attachment: fixed`（滚动时每帧重绘整屏背景的主因），滚动实测平均帧间隔 16.7ms、0 掉帧。`prefers-reduced-motion` 下背景静止。
- **图片加载**：首页只有 3 张 hero 叠层封面用 `loading="eager"`，第一张 `fetchpriority="high"`、其余 `low`；卡片封面/图标按需加载；详情页首屏封面 `fetchpriority="high"`，画廊只有第 1 张 `eager`，其余 `lazy`。首页与详情页的 LCP 主视觉另在 `<head>` 加 `<link rel=preload imagesrcset=... imagesizes=... type="image/webp" fetchpriority="high">`，**`getImage()` 参数必须与对应 `<Image>` 完全一致**，否则会重复下载；构建后核对过两者 srcset URL 逐字相同。首页三处封面共用同一组 `widths={[400, 800, 1200]}`，让同一张封面生成相同 URL、浏览器只下载一次。详情页画廊 `sizes` 从 `33vw`（=475px，会误选 840w）改为实测的 `(max-width: 639px) 82vw, (max-width: 1023px) 32vw, 380px`，档位改 `[320, 420, 640, 840]`（桌面 3 列实测每张 376px，DPR1 命中 420w）；原来写死的 1280w 档实际永远用不上。所有预取都排在首屏之后，不抢背景与封面的带宽。
- **实测基线**（Fast 3G 1.6Mbps / 150ms RTT，冷缓存，1440×900）：首屏总传输 530KB → 164KB，`load` 事件 3025ms → 1150ms，背景图 2635ms → 980ms；连续滚动 115 帧中超过 32ms 的掉帧 42 → 5，平均帧间隔 23.6ms → 17.4ms。
- **本轮图片专项实测**（CDP 冷缓存、固定日间主题、1440×900、无节流）：首页图片 383KB / 17 个请求 / LCP 260ms → **245KB / 15 个 / 212ms**；详情页 690KB / 13 个 / LCP 240ms → **272KB / 11 个 / 192ms**（传输量 -36% / -61%）。4G 节流下 LCP 约 560ms。`dist` 内图片总体积 8560KB → 7826KB（画廊从 3 档加到 4 档让构建产物略增，但单次下载更小）。首页图片请求 URL 无重复，360 / 390 / 768 / 1024 / 1440px 均无横向溢出。

## 部署（GitHub Pages）

`.github/workflows/deploy.yml` 已配好：推到 `main` 自动构建发布。仓库 Settings → Pages → Source 选 **GitHub Actions**。线上地址：`https://xiaomu-yxjs.github.io/Xiaomu/`。

`astro.config.mjs` 的 `site` / `base` 与 `public/robots.txt` 里的 Sitemap 地址已按项目页路径配置；手写链接统一走 `withBase()`，避免 Pages 子路径 404。

### 域名红线（顺序不能错）

`ICP 备案完成 → DNS 解析生效 → 再挂自定义域名并强制 HTTPS`。
备案/DNS 没就绪就挂域名，等于全站 502 或证书错误。

另外：**GitHub Pages 属于境外托管，本身不需要 ICP 备案**，但国内访问速度不稳定，且自定义域名走国内 CDN/服务器时才需要备案 —— 原提示词库那句「先备案」默认的是国内主机场景，别混用。

## 还没做的（下一步）

- 攻略 / 测评长文页（`/guides/[slug]`，MDX 或 Markdown 内容集）；现在 `/guides/` 只是投稿列表页
- 真实云端投稿 + 评论：当前攻略投稿只存浏览器本地，若要让所有访客共享，需要接云服务并改用 WorkBuddy 托管域名发布（GitHub Pages 纯静态无后端），再建 `guides` / `comments` 表 + RLS，见提示词库第八节
- 百度主动推送脚本、图片 CDN 托管
