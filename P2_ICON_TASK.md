# BPP 站点 SVG 图标出图任务 — P2（top11-20）

> 交付对象：独立出图 agent
> 主 AI 职责：只验收 SVG、落盘 `assets/icons/`、替换引用、全站复核；不调用任何生图工具。
> 生成日期：2026-11-29

## 一、任务

产出 **10 个** BPP 风格 SVG 图标，命名如下（全小写 kebab-case，各一个独立文件）：

| # | emoji | 文件名 | 语义 |
|---|---|---|---|
| 11 | 💰 | `coins.svg` | 预算 / 成本 / 资金 |
| 12 | 📱 | `smartphone.svg` | 移动端 / 手机 / 设备 |
| 13 | ⚖ | `scale.svg` | 合规 / 法律 / 平衡 |
| 14 | 🏢 | `building.svg` | 企业 / 公司 / 机构 |
| 15 | 📅 | `calendar.svg` | 日期 / 时间 / 计划 |
| 16 | 📉 | `trending-down.svg` | 下降 / 衰退 / 趋势 |
| 17 | 🧠 | `brain.svg` | 推理 / AI / 智能 |
| 18 | 📚 | `books.svg` | 资源 / 知识 / 文档 |
| 19 | 🚫 | `ban.svg` | 禁止 / 屏蔽 / 风险 |
| 20 | 🌐 | `globe.svg` | 全球 / 网络 / 多平台 |

## 二、视觉规范（与 P1 完全一致，必须遵守）

| 项 | 规范 |
|---|---|
| 格式 | 纯 SVG，`<svg viewBox="0 0 24 24">`，无外部依赖 |
| 风格 | 线性图标（stroke-based），`stroke-linecap="round" stroke-linejoin="round"` |
| 线宽 | `stroke-width="1.8"`（24×24 基准） |
| 主色 | `stroke="currentColor"`（自动适配 dark mode），不要写死颜色 |
| 填充 | `fill="none"`；如需强调可用 `#2932E1` 半透明 |
| 尺寸 | 24×24 基准，可 CSS 缩放 |
| 背景 | 透明，无 rect 铺底、无边框 |
| 文字 | 禁止任何文字/字母/数字/水印/签名 |
| 一致性 | **必须与已交付的 P1（chart-bar/check-circle 等）风格完全一致**：同一套线宽、圆角、视觉重量，对齐 Lucide / Feather 克制线性风 |

## 三、验收标准（主 AI 将逐条执行）

1. `viewBox="0 0 24 24"` 存在
2. XML 合法，无 `<text>`、无水印
3. `stroke="currentColor"` + `fill="none"` + `stroke-width="1.8"` + 圆角圆头
4. 透明背景、无铺底 rect
5. 与 P1 视觉风格一致（主 AI 目视比对）
6. 语义与文件名匹配

## 四、落盘与交付

- 交付目录：`E:\AI出图\BPP\assets\icons\`（与 P1 同目录）
- 命名：`{文件名}.svg`，例如 `coins.svg`
- 交付物：10 个 SVG + 预览 PNG（含 24/32/20px 三种尺寸 + 深/浅底）
- 主 AI 验收后复制到站点 `assets/icons/`，再批量替换

## 五、背景说明

P1（top10）已交付并通过验收，站点试点替换已完成。P2 属第二批，累计覆盖全站 emoji 命中的 **64.4%**。P3（top50，覆盖 85.1%）与 P4（全部 183 种）待后续确认。
