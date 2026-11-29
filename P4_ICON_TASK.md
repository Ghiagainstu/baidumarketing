# BPP 站点 SVG 图标出图任务 — P4（top51-183，长尾 133 种）

> 交付对象：独立出图 agent  
> 主 AI 职责：只验收 SVG、落盘 `assets/icons/`、替换引用、全站复核；**不调用任何生图工具**。  
> 生成日期：2026-11-29  
> 前置：P1+P2+P3 共 50 个图标已交付验收并上线，累计覆盖 **85.1%**；P4 完成后覆盖 **100%**。

---

## 一、任务总览

- 清单共 **133 种** emoji，累计命中 **1165 次**（占全站 7817 次的 14.9%）
- **建议出图 121 个**：其中 12 个建议跳过（见下方）
- 单个 emoji 命中多为 1–9 次，属长尾；命名按语义拟定，可按需调整

## 二、建议跳过的 12 种（请出图 agent 不出）

| emoji | 建议名 | 跳过理由 |
|---|---|---|
| 🔵 | `blue-circle` | 纯色块/几何，线性 stroke 无法表达颜色语义 |
| 🟢 | `green-circle` | 纯色块/几何，线性 stroke 无法表达颜色语义 |
| 🟡 | `yellow-circle` | 纯色块/几何，线性 stroke 无法表达颜色语义 |
| 🟠 | `orange-circle` | 纯色块/几何，线性 stroke 无法表达颜色语义 |
| 🔴 | `red-circle` | 纯色块/几何，线性 stroke 无法表达颜色语义 |
| 🥇 | `gold-medal` | 排名标记，平台卡已用 emoji，SVG 化会重复 |
| 🥈 | `silver-medal` | 排名标记，平台卡已用 emoji，SVG 化会重复 |
| 🥉 | `bronze-medal` | 排名标记，平台卡已用 emoji，SVG 化会重复 |
| 🔷 | `blue-diamond` | 纯色块/几何，线性 stroke 无法表达颜色语义 |
| 🔶 | `orange-diamond` | 纯色块/几何，线性 stroke 无法表达颜色语义 |
| 🔲 | `square` | 纯色块/几何，线性 stroke 无法表达颜色语义 |
| 🟣 | `purple-circle` | 纯色块/几何，线性 stroke 无法表达颜色语义 |

> 若你决定仍要出这 12 个，可照常产出；主 AI 验收标准不变。

---

## 三、视觉规范（与 P1/P2/P3 完全一致）

| 项 | 规范 |
|---|---|
| 格式 | 纯 SVG，`<svg viewBox="0 0 24 24">`，无外部依赖 |
| 风格 | 线性图标（stroke-based），圆头圆角 |
| 线宽 | `stroke-width="1.8"`（24×24 基准） |
| 主色 | `stroke="currentColor"`，自动适配 dark mode |
| 填充 | `fill="none"` |
| 背景 | 透明，无 rect 铺底、无边框 |
| 文字 | 禁止任何文字/字母/数字/水印/签名 |
| 一致性 | 与 P1/P2/P3 同线宽、圆角、视觉重量，Lucide/Feather 克制线性风 |

**根属性模板**（照抄，确保属性集与前 50 个完全一致）：
```xml
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
```

---

## 四、完整清单（133 种，按频次排序）

| # | emoji | 文件名 | 次数 | 语义线索 | 备注 |
|---|---|---|---|---|---|
| 51 | 📦 | `package.svg` | 32 | Fortwoyears,onequestio |  |
| 52 | 🏭 | `factory.svg` | 30 | FromZeroto400LeadsPerM |  |
| 53 | 🎬 | `film.svg` | 28 | BaiduPaidSearchVideoAd |  |
| 54 | ✓ | `check.svg` | 28 | DigitalMarketingRuns24 |  |
| 55 | 👁 | `eye.svg` | 27 | ChineseSearchEnginesAr |  |
| 56 | 💳 | `credit-card.svg` | 27 | Whatistheminimumtop-up |  |
| 57 | 📐 | `ruler.svg` | 25 | TheNewStructure |  |
| 58 | 💸 | `money-with-wings.svg` | 24 | DeepSeekJustRaisedAPIP |  |
| 59 | ❓ | `question.svg` | 24 | FrequentlyAskedQuestio |  |
| 60 | 🔵 | `blue-circle.svg` | 24 | IfyouhaveseenaBaiduPPC | **建议跳过** |
| 61 | 🏆 | `trophy.svg` | 23 | 25+ |  |
| 62 | 📏 | `measure.svg` | 23 | GEOEntersItsMeasurable |  |
| 63 | 📄 | `file.svg` | 23 | ReportPages |  |
| 64 | 📢 | `megaphone.svg` | 22 | RelatedArticlesSearchA |  |
| 65 | 🚗 | `car.svg` | 21 | TeslaPutDoubaoinItsChi |  |
| 66 | 🔀 | `shuffle.svg` | 20 | Baidumovedonemoremanua |  |
| 67 | 🔎 | `zoom-in.svg` | 20 | SeededonDouyin,Verifie |  |
| 68 | 🧪 | `flask.svg` | 20 | TheGEOStressTest—WhoSu |  |
| 69 | 🧩 | `puzzle.svg` | 19 | BaiduSearchDe-Prioriti |  |
| 70 | ⚔ | `swords.svg` | 18 | China'sAISearchWarHasS |  |
| 71 | 🎓 | `graduation-cap.svg` | 18 | RelatedArticlesStrateg |  |
| 72 | 🛠 | `tools.svg` | 17 | We'veneverrunBrandZone |  |
| 73 | 🟢 | `green-circle.svg` | 17 | Organicwindowisstillop | **建议跳过** |
| 74 | 🟡 | `yellow-circle.svg` | 16 | Experiment(AI-native)2 | **建议跳过** |
| 75 | ❌ | `x.svg` | 16 | No |  |
| 76 | 🧰 | `toolbox.svg` | 16 | SearchMini-Toolsisthem |  |
| 77 | 🎫 | `ticket.svg` | 15 | BaiduPutaFlightCardinI |  |
| 78 | 🍎 | `apple.svg` | 15 | BaiduBecomesAppleIntel |  |
| 79 | 🔁 | `repeat.svg` | 15 | BaikeEntryICP-Register |  |
| 80 | 📍 | `map-pin.svg` | 14 | WhichregionsofChinasho |  |
| 81 | 🔤 | `type.svg` | 14 | BaiduBaikeBaijiahaoChi |  |
| 82 | 🗓 | `calendar-clock.svg` | 12 | July15IsChina'sAISuper |  |
| 83 | 🔬 | `microscope.svg` | 12 | Doubao(ByteDance)—300M |  |
| 84 | 🎵 | `music.svg` | 12 | BaiduWenxinDeepSeekDou |  |
| 85 | 💻 | `laptop.svg` | 11 | Baidu's$50BillionAIChi |  |
| 86 | ☁ | `cloud.svg` | 11 | HowSaaSCompaniesUseBai |  |
| 87 | 🎨 | `palette.svg` | 10 | HowdoIoptimizefeedadcr |  |
| 88 | 📆 | `calendar-week.svg` | 10 | Phase1:AccountSetupand |  |
| 89 | 🟠 | `orange-circle.svg` | 10 | CorePhrase | **建议跳过** |
| 90 | 🚨 | `siren.svg` | 10 | RedFlagstoWatch |  |
| 91 | 🪞 | `mirror.svg` | 9 | AStateMediaOutletJustE |  |
| 92 | 🔟 | `ten.svg` | 9 | WenxinYiyan's10-TierSo |  |
| 93 | 🧮 | `calculator.svg` | 9 | HowtoCalculateBaiduPPC |  |
| 94 | ⛔ | `no-entry.svg` | 9 | Prohibited |  |
| 95 | 🔴 | `red-circle.svg` | 9 | Broad | **建议跳过** |
| 96 | 🖼 | `image.svg` | 9 | Creativederivationbeca |  |
| 97 | 🧱 | `brick-wall.svg` | 9 | Whythiswallishigherfor |  |
| 98 | 🎙 | `microphone.svg` | 9 | DigitalHumanAnchors |  |
| 99 | 🧗 | `climbing.svg` | 9 | 障壁——そして誰がそれを越えられるか |  |
| 100 | 🏠 | `home.svg` | 9 | Trend3:PrivateDomainTr |  |
| 101 | 💵 | `banknote.svg` | 9 | Formostof2026,theGEOin |  |
| 102 | 🖱 | `mouse.svg` | 8 | NewBaiduadvertisersoft |  |
| 103 | 🔓 | `unlock.svg` | 7 | ActiveCampaignsBrandKe |  |
| 104 | 💪 | `strength.svg` | 7 | MonthsforSEOBaseline |  |
| 105 | 🎤 | `mic.svg` | 6 | WAIC2026:WhatChina'sLa | 可选 |
| 106 | 🗑 | `trash.svg` | 6 | BaiduRetiresCustomForm |  |
| 107 | 🥇 | `gold-medal.svg` | 6 | ERNIEBot(yiyan.baidu.c | **建议跳过** |
| 108 | 📧 | `mail.svg` | 6 | EmailUs |  |
| 109 | 🚩 | `flag.svg` | 6 | Whatarethecommonreason |  |
| 110 | 📡 | `antenna.svg` | 6 | StillonTraditionalSear |  |
| 111 | 🕵 | `user-search.svg` | 6 | WhattheHiddenAdRevenue |  |
| 112 | 🛑 | `stop.svg` | 6 | AI-nativeMarketing,YoY |  |
| 113 | 🎮 | `gamepad.svg` | 6 | GameCategoriesCasualpu |  |
| 114 | 🏎 | `sports-car.svg` | 6 | Mostinternationaladver |  |
| 115 | 🎥 | `video.svg` | 6 | RelatedArticlesPlatfor |  |
| 116 | 🥕 | `carrot.svg` | 6 | Ifyourbrandleansonphra |  |
| 117 | 🗞 | `newspaper-roll.svg` | 6 | Fortwoyears,gettingabr |  |
| 118 | 🔘 | `toggle.svg` | 6 | Aone-clickopt-outfromt |  |
| 119 | 🔪 | `knife.svg` | 6 | Yesterdayweexplainedwh |  |
| 120 | 🪜 | `ladder.svg` | 6 | Formostof2026,theconve |  |
| 121 | 🦅 | `eagle.svg` | 5 | Doubao(ByteDance)—300M |  |
| 122 | 🌙 | `moon.svg` | 5 | Doubao(ByteDance)—300M |  |
| 123 | 💎 | `gem.svg` | 5 | GEO/AI-OptimizedBuilda |  |
| 124 | 📞 | `phone.svg` | 5 | Fortwoquarters,theexpl |  |
| 125 | ➕ | `plus.svg` | 5 | NewAccount |  |
| 126 | ✈ | `plane.svg` | 5 | Alldomesticcarriersonb |  |
| 127 | 📺 | `tv.svg` | 5 | Unboxingandexperiencev |  |
| 128 | 🧹 | `broom.svg` | 5 | プラットフォームのメンテナンス告知は、めった |  |
| 129 | 🥈 | `silver-medal.svg` | 4 | ERNIEBot(yiyan.baidu.c | **建议跳过** |
| 130 | 🥉 | `bronze-medal.svg` | 4 | ERNIEBot(yiyan.baidu.c | **建议跳过** |
| 131 | 💲 | `dollar-sign.svg` | 4 | WhatIsCPC(CostPerClick | 可选 |
| 132 | ✨ | `sparkles.svg` | 4 | VideoBestPracticesforB |  |
| 133 | 👤 | `user.svg` | 4 | Realuserreviews |  |
| 134 | ✗ | `x-mark.svg` | 4 | TraditionalChannelsLim | 可选 |
| 135 | 🕸 | `web.svg` | 3 | BaiduKnowledgeGraphand |  |
| 136 | 📬 | `mailbox.svg` | 3 | GetinTouch |  |
| 137 | 🧾 | `receipt.svg` | 3 | Howmuchdoesitcosttoope |  |
| 138 | 🚷 | `no-pedestrian.svg` | 3 | Whatarecommonprohibite |  |
| 139 | 🏥 | `hospital.svg` | 3 | Dohealthcare/financein |  |
| 140 | 😊 | `smile.svg` | 3 | Dofeedadsfeelintrusive |  |
| 141 | ✏ | `pencil.svg` | 3 | Canwedecidewhatgoesint |  |
| 142 | 🧲 | `magnet.svg` | 3 | Myfeedadsarespendingth |  |
| 143 | 🙋 | `raised-hand.svg` | 3 | Stillhavequestions? |  |
| 144 | 🔐 | `key-round.svg` | 3 | TheWindowIsClosing |  |
| 145 | 🪟 | `window.svg` | 3 | TheTwo-WindowMoment |  |
| 146 | 💥 | `impact.svg` | 3 | Tooktheadinterfaceitse |  |
| 147 | 🌊 | `waves.svg` | 3 | TheTwoWavesThatKilledT |  |
| 148 | 🔮 | `crystal-ball.svg` | 3 | ReadingtheTeaLeavesonA |  |
| 149 | 🥊 | `boxing-glove.svg` | 3 | WhyBaiduBeatsSocialfor |  |
| 150 | 🎛 | `sliders.svg` | 3 | One-clickvolumenowexis |  |
| 151 | 🕐 | `clock.svg` | 3 |  |  |
| 152 | 📥 | `inbox.svg` | 3 | 블로그다른글피드광고바이두ServiceDi |  |
| 153 | 🔷 | `blue-diamond.svg` | 3 | ExactPhrase | **建议跳过** |
| 154 | 🔶 | `orange-diamond.svg` | 3 | Phrase | **建议跳过** |
| 155 | 👀 | `eyes.svg` | 3 | WhatOverseasAdvertiser |  |
| 156 | 📂 | `folder-open.svg` | 3 |  |  |
| 157 | 🔻 | `triangle-down.svg` | 3 | WhyAdsAreShrinking—Thr |  |
| 158 | 💾 | `save.svg` | 3 |  |  |
| 159 | 🔲 | `square.svg` | 3 |  | **建议跳过** |
| 160 | 🪥 | `toothbrush.svg` | 3 | Toothpastebrandsallcla |  |
| 161 | 📣 | `announcer.svg` | 3 | KOLrecommendation | 可选 |
| 162 | 🏋 | `dumbbell.svg` | 3 | Fitness,classes |  |
| 163 | 💄 | `lipstick.svg` | 3 | Skincare,aesthetics |  |
| 164 | 🏩 | `hotel.svg` | 3 | Collectibles |  |
| 165 | 📎 | `paperclip.svg` | 3 | Notesonthesource |  |
| 166 | 📕 | `book-closed.svg` | 3 | BaiduSearch—high-inten |  |
| 167 | 💙 | `blue-heart.svg` | 3 | WeChatPayAlipay |  |
| 168 | 🚪 | `door.svg` | 3 | Theclausesthatreadasan |  |
| 169 | 🟣 | `purple-circle.svg` | 3 | oCPM:YourConversationW | **建议跳过** |
| 170 | 💹 | `trending-circle.svg` | 3 | PeakOutputPriceHike |  |
| 171 | 📑 | `document-stack.svg` | 3 | OwnContentorLicensedSo |  |
| 172 | 🪆 | `matryoshka.svg` | 3 | The"Matryoshka"Busines |  |
| 173 | ♻ | `recycle.svg` | 3 | TheRecovery—WhoCameBac |  |
| 174 | 👟 | `shoe.svg` | 3 | Footwearshare |  |
| 175 | 🚙 | `jeep.svg` | 3 | VehicleModelsCovered |  |
| 176 | 📲 | `mobile-ring.svg` | 2 | Phase2:LandingPageandC |  |
| 177 | 🏪 | `shop.svg` | 2 | 1.로컬비즈니스의"순풍"—고객의검색에서시 |  |
| 178 | 🎞 | `film-strip.svg` | 2 |  |  |
| 179 | 🤫 | `mute.svg` | 2 | 아무도말하지않는B2B트래픽문제BPP에서만 |  |
| 180 | 💼 | `briefcase.svg` | 1 | 代理店を利用するとスケジュールはどう変わるか |  |
| 181 | 📘 | `textbook.svg` | 1 | 관련기사플랫폼바이두MCC계정:여러바이두P |  |
| 182 | 🏦 | `bank.svg` | 1 |  |  |
| 183 | 🌟 | `star.svg` | 1 | 들어가며 |  |

---

## 五、交付与验收

- 交付目录：`E:\AI出图\BPP\assets\icons\`（届时该目录应有 `50 + 121 = 171` 个 SVG，若含跳过项则 183 个）
- 交付物：SVG 文件 + 预览 PNG（24/32/20px + 深/浅底），按 133 种分 4 张预览图便于目视
- 主 AI 验收：文件齐全、XML 合法、viewBox 正确、无 text/铺底、**根属性集与 P1/P2/P3 一致**、语义目视
- 验收通过后复制到站点 `assets/icons/`，再做全站 emoji→SVG 批量替换

## 六、背景

P1（10）+ P2（10）+ P3（30）共 50 个图标已上线。P4 为长尾 133 种，覆盖剩余 14.9%。完成后全站 emoji 可 100% SVG 化。
