# Humanizer 语义层命中清单

> 用途：humanizer-lite 全站改写的工作清单（仅语义层 R1/R2/R3/R5/R7）。
> 生成日期：2026-11-29
> 统计口径：仅 `<article class="article-content">` 正文，排除卡片/导航/列表页。

## 摘要

- **总命中：81 处 / 51 文件**
- 分布：R2（AI 词汇）59 / R3（三段式/not just）18 / R5（聊天痕迹）2 / R1（夸大）2
- 语言：全部命中在 **EN 文章**；JA/KO 各 9 处是英文词残留，多为合法专有名词/标题（如 "landscape" 出现在英文引用标题里），需人工判定，**不自动替换**
- **豁免规则**：R6 的标题 emoji（→ SVG 方案）、弯引号、破折号（站点排版规范），一律不改
- 命中率极低：528 篇文章仅 81 处，平均每 6.5 篇才 1 处

## 改写规则（本次采用）

| 规则 | 命中数 | 处理方式 |
|---|---|---|
| R2 AI 词汇 | 59 | 按 skill 替换表：`landscape`→field/area、`leverage`→use、`enhance`→improve、`showcase`→show 等；**上下文判断**，标题性用法保留 |
| R3 三段式 / "not just...but" | 18 | 删掉 not just 结构，直接陈述后半句 |
| R5 聊天痕迹 | 2 | 删除 `Here is a` 等套话 |
| R1 夸大重要性 | 2 | 换为平实事实 |

## 命中最多文件（前 15）

| 次数 | 文件 |
|---|---|
| 4 | `blog/baidu-invalid-click-protection.html` |
| 4 | `blog/china-internet-numbers-2025.html` |
| 3 | `blog/ai-assistants-vs-baidu.html` |
| 3 | `blog/baidu-user-data-targeting.html` |
| 3 | `blog/baidu-vs-google-ppc-differences.html` |
| 3 | `blog/baidu-wenxin-ai-search-upgrade-2026.html` |
| 3 | `blog/china-ad-industry-2-trillion-policy-2026.html` |
| 3 | `blog/china-geo-red-book-2026-governance.html` |
| 3 | `blog/geo-four-stage-framework-2026.html` |
| 3 | `blog/waic-2026-preview-china-ai-direction.html` |
| 2 | `blog/2020-baidu-b2b-industry-insights.html` |
| 2 | `blog/ai-marketing-whitepapers-2026-baidu-insights.html` |
| 2 | `blog/can-i-do-baidu-ppc.html` |
| 2 | `blog/china-advertising-open-door-policy-2026.html` |
| 2 | `blog/china-digital-marketing-trends-2026.html` |

## 逐条命中样本（前 20）

| 规则 | 文件 | 命中词 | 上下文 |
|---|---|---|---|
| R2 | 2020-baidu-b2b-insights | Landscape | The B2B Platform Landscape: Who Is Winning |
| R3 | 2020-baidu-b2b-insights | not just on the marketplace, but | products show up not just on the marketplace, but in search |
| R3 | aeo-vs-seo-vs-geo-china | not just on Baidu, but | citations inside AI answers — not just on Baidu, but on ChatGPT |
| R2 | ai-anthropomorphism-regulation | landscape | BPP's ongoing coverage of China's AI regulatory landscape |
| R2 | ai-assistants-vs-baidu | landscape | The landscape is shifting rapidly |
| R2 | ai-assistants-vs-baidu | landscape | the competitive landscape gets denser |
| R2 | ai-assistants-vs-baidu | landscape | navigate China's advertising landscape |
| R2 | ai-marketing-whitepapers | landscape | It is reshaping the landscape around it |
| R2 | ai-marketing-whitepapers | landscape | The Chinese digital marketing landscape evolves rapidly |
| R3 | ai-search-3-geo-systematization | not just what the content says, but | AI is now evaluating not just what the content says, but... |
| R2 | apple-samsung-cac-filing | landscape | reshapes the competitive landscape for AI visibility |
| R2 | baidu-2025-earnings-geo | Landscape | The Competitive Landscape Beyond Baidu |
| R2 | baidu-2026-new-opportunities | Leverage | Full-funnel content seeding: Leverage Baidu's big data |
| R2 | baidu-ad-display-name-update | certainly | it certainly does not look like a recommendation |
| R3 | baidu-ads-b2b-manufacturers | not just translated, but | content — not just translated, but localized |
| R2 | baidu-ai-cloud-h1-14b | Leverage | Leverage Baidu's AI Infrastructure for Your Ads |
| R2 | baidu-brand-info-account | landscape | the Chinese search landscape |
| R5 | baidu-brand-protection-guide | here is a | here is a scenario you have probably faced |
| R3 | baidu-ecosystem-numbers | not just a search engine anymore — it's | It's not just a search engine anymore |
| R2 | baidu-feed-ads-explained | leverage | Feed ads leverage this to show your brand |

> 完整 81 条（含全部上下文）见 `.hits_raw.json`。

## 注意事项

1. **`landscape` 占 R2 大头**，但许多是标题性用法（如 "The Competitive Landscape Beyond Baidu"）——这类是文章小标题，替换需谨慎，避免破坏三语标题对等。
2. **`Leverage` 出现在行动号召/小标题**（"Leverage Baidu's AI Infrastructure"）——改成 "Use" 更自然，但需确认是否满足客户文案语气。
3. **不动**：emoji、破折号、弯引号、数字、纪律句（hypothetical/仮定/가정）、视觉组件 class、HTML 标签。
4. 每处改写只在 `<article class="article-content">` 正文内，且用字节级精确替换 + 写盘前断言。

## 验收结论（2026-12-29）

按「仅改正文语义层、不动标题与站点结构」原则复核剩余命中，实际改写 5 处 / 4 文件：

- `baidu-2025-earnings-geo`：`the entire optimization paradigm shifts` → `the whole way you optimize changes`
- `baidu-geo-targeting-2026-white-paper`：`is the game-changer for B2B advertisers` → `district-level targeting is the part that matters`
- `baidu-url-wildcard-guide`：`they unlock insights` → `they show you details`
- `waic-2026-preview-china-ai-direction`：`new application paradigm` ×2 → 具体表述（main way AI applications are used）

其余命中**豁免保留**：① H2/H3 标题性 `landscape` / `Leverage`（三语标题已 0 差异，不动以免破坏对等）；② 引文里的反面示例 `cutting-edge` / `leverages` / `best-in-class`（故意引用禁用措辞）；③ 普通副词 `certainly` / `absolutely`（非聊天腔）；④ 技术词 `seamless steel pipes`、`no paid unlock tier`、`highest-leverage`。
