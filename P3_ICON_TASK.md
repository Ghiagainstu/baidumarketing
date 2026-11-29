# BPP 站点 SVG 图标出图任务 — P3（top21-50）

> 交付对象：独立出图 agent
> 主 AI 职责：只验收 SVG、落盘 `assets/icons/`、替换引用、全站复核；不调用任何生图工具。
> 生成日期：2026-11-29
> 前置：P1（10 个）+ P2（10 个）已交付、验收通过并上线；P3 完成后累计覆盖全站 emoji 命中的 **85.1%**。

## 一、任务

产出 **30 个** BPP 风格 SVG 图标，命名如下（全小写 kebab-case，各一个独立文件）：

| # | emoji | 文件名 | 语义 |
|---|---|---|---|
| 21 | 🤝 | `handshake.svg` | 合作 / 伙伴 / 信任 |
| 22 | 🧭 | `compass.svg` | 导航 / 指南 / 方向 |
| 23 | 🔗 | `link.svg` | 链接 / 生态 / 关联 |
| 24 | ⚙ | `settings.svg` | 设置 / 机制 / 配置 |
| 25 | 📰 | `newspaper.svg` | 新闻 / 媒体 / 资讯 |
| 26 | 🔄 | `refresh-cw.svg` | 更新 / 循环 / 变化 |
| 27 | 🛡 | `shield.svg` | 保护 / 防御 / 安全 |
| 28 | 📜 | `scroll.svg` | 政策 / 法规 / 历史 |
| 29 | 📝 | `file-text.svg` | 记录 / 文档 / 笔记 |
| 30 | ⚡ | `zap.svg` | 快速 / 能量 / 效率 |
| 31 | 🏛 | `landmark.svg` | 政府 / 机构 / 官方 |
| 32 | 👥 | `users.svg` | 用户 / 团队 / 人群 |
| 33 | 💬 | `message-circle.svg` | 对话 / 评论 / 沟通 |
| 34 | 🖥 | `monitor.svg` | 桌面 / PC / 屏幕 |
| 35 | 📖 | `book-open.svg` | 指南 / 阅读 / 百科 |
| 36 | 🔑 | `key.svg` | 关键 / 访问 / 密钥 |
| 37 | 🌏 | `earth.svg` | 亚洲 / 地区 / 全球 |
| 38 | 📌 | `pin.svg` | 固定 / 重点 / 标记 |
| 39 | 🚧 | `construction.svg` | 进行中 / 施工 / 注意 |
| 40 | 🔧 | `wrench.svg` | 工具 / 修复 / 设置 |
| 41 | ✍ | `pen-line.svg` | 撰写 / 编辑 / 签署 |
| 42 | 🌍 | `globe-2.svg` | 全球 / 世界 / 国际 |
| 43 | 🔢 | `hash.svg` | 数字 / 编号 / 统计 |
| 44 | 🏷 | `tag.svg` | 标签 / 分类 / 价格 |
| 45 | 🛒 | `shopping-cart.svg` | 电商 / 购物 |
| 46 | 🗂 | `folder-archive.svg` | 归档 / 文件夹 / 分类 |
| 47 | 🤔 | `thought-bubble.svg` | 思考 / 疑问 / 决策 |
| 48 | 🔒 | `lock.svg` | 安全 / 隐私 / 锁定 |
| 49 | 🏗 | `building-2.svg` | 建设 / 架构 / 重组 |
| 50 | 🗺 | `map.svg` | 地图 / 规划 / 路线 |

> 注：🌏 与 🌍 语义接近，分别用 `earth`（亚洲视角）与 `globe-2`（全球视角）区分；🏢 已用于 P2 `building`，本批 🏛 / 🏗 用 `landmark` / `building-2` 避免重名。

## 二、视觉规范（与 P1/P2 完全一致，必须遵守）

| 项 | 规范 |
|---|---|
| 格式 | 纯 SVG，`<svg viewBox="0 0 24 24">`，无外部依赖 |
| 风格 | 线性图标（stroke-based），`stroke-linecap="round" stroke-linejoin="round"` |
| 线宽 | `stroke-width="1.8"`（24×24 基准） |
| 主色 | `stroke="currentColor"`（自动适配 dark mode），不要写死颜色 |
| 填充 | `fill="none"` |
| 尺寸 | 24×24，可 CSS 缩放 |
| 背景 | 透明，无 rect 铺底、无边框 |
| 文字 | 禁止任何文字/字母/数字/水印/签名 |
| 一致性 | **必须与 P1/P2 完全一致**：同线宽、圆角、视觉重量，Lucide / Feather 克制线性风 |

**根属性模板**（P1/P2 每个文件的根 `<svg>` 都精确如下，请照抄）：
```xml
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
```

## 三、验收标准（主 AI 将逐条执行）

1. 30 个文件齐全、命名准确
2. XML 合法，`viewBox="0 0 24 24"`、无 `<text>`、无水印
3. 根属性集与 P1/P2 完全一致
4. 无铺底 rect、透明背景
5. 语义与文件名匹配（主 AI 目视预览 PNG）
6. 风格与 P1/P2 一致

## 四、落盘与交付

- 交付目录：`E:\AI出图\BPP\assets\icons\`（与 P1/P2 同目录，届时该目录应有 50 个 SVG）
- 命名：`{文件名}.svg`
- 交付物：30 个 SVG + 预览 PNG（含 24/32/20px 三种尺寸 + 深/浅底）
- 主 AI 验收后复制到站点 `assets/icons/`，再批量替换

## 五、背景说明

P1+P2 共 20 种图标已上线（试点三语页面验证通过）；P3 属第三批，完成后累计覆盖 85.1%。剩余 P4（长尾 133 种，100%）按需。
