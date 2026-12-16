---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 42 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [谷歌发布 Gemini Decision 2 决策模型与 Lyria 4 音乐模型](#item-tech-news-1) ⭐️ 8.0/10
2. [Comma.ai 发布 OpenPilot 1.0](#item-tech-news-2) ⭐️ 8.0/10
3. [Go 项目要求 LLM 辅助贡献先自审并理解代码](#item-tech-news-3) ⭐️ 8.0/10
4. [Rtings 发现电视固件引用其名称并改变评测行为](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 与 OpenAI 的 Go SDK 令二进制膨胀 75 MB](#item-tech-news-5) ⭐️ 7.0/10
6. [ZRuby：用 Zig 编写的实验性 Ruby 实现](#item-tech-news-6) ⭐️ 7.0/10
7. [研究员在苹果未回应后公开 iOS 零日漏洞](#item-tech-news-7) ⭐️ 7.0/10
8. [Krebs 分析：AI 攻击工具加速利用技术债务](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 称内部平台并发运行约 4.3 万个 Claude 智能体](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [MI355X 多节点分离式推理扩展 Kimi K3.1 Pro](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [英伟达股价 49 个交易日跌去一半，市值蒸发约 2.9 万亿美元](#item-finance-news-1) ⭐️ 9.0/10
2. [纽约联储主席威廉姆斯：明年可能需进一步加息](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌发布 Gemini Decision 2 决策模型与 Lyria 4 音乐模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 8.0/10

谷歌发布 Gemini Decision 2 决策模型和 Lyria 4 音乐模型，前者面向多模态与长文本判断，后者支持分段规划与局部编辑。公告称，Gemini Decision 2 在 Artificial Analysis 决策指数上的得分从上一代的 66 分升至 79 分，API 端到端延迟为 120 至 170 毫秒；单次请求可针对同一份材料评估数百个问题，共享输入只计费一次，输入价格为每百万 Token 0.10 美元，输出免费。谷歌称 Lyria 4 解决了早期模型修改局部就得重新生成整首歌的问题，可先按时间轴规划各段速度、配器和歌词，再生成 45 秒至 5 分钟的 48 kHz 歌曲。用户可通过对话指令改写一段歌词、替换单件乐器或保留原唱重编伴奏，也能把 15 秒的哼唱扩展成一首完整的歌。

hackernews · ravenical · 12月15日 22:07 · [社区讨论](https://news.ycombinator.com/item?id=50911482)

**「背景」** Gemini Decision 2 接替 Gemini Decision 1，是谷歌用于 Decisions API 的决策模型；OpenRouter 的条目称其面向推理、工具路由、聚类、排序和长上下文评估。谷歌发布页还列出其支持 256K 上下文，这一容量对在同一份长材料上批量评估多个问题尤为相关。

**「影响」** 开发者若要在同一份材料上评估大量问题，应把问题合并进单次请求，以利用“共享输入只计费一次”的定价；逐题独立调用无法享受这一计费方式。

**「社区讨论」** 有开发者认为决策模型需要匹配适合决策模型处理的问题，并称 Gemini Decision 2 在其实际测试中仅略更准确，而 Jev 快 3.3 倍、便宜 60%。另有开发者报告，该模型在硬币年份与类型识别任务上约有 93% 准确率，优于其他同等成本模型，但成本约为 gemini-2.5-flash-lite 的两倍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/google/gemini-decision-2">Gemini Decision 2 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2 : A frontier decision model</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#AI models`, `#model evaluation`, `#benchmarking`, `#Google`

---

<a id="item-tech-news-2"></a>
### [Comma.ai 发布 OpenPilot 1.0](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

Comma.ai 发布了 OpenPilot 1.0，这是其开源驾驶辅助软件的 1.0 版本。提供的材料未包含发布说明正文，因此无法确认该版本新增了哪些功能、适配哪些车型或何时可用。来源摘要指出，此次发布同时伴随对系统安全记录和端到端训练数据规模的讨论。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「从 0.1 alpha 到 1.0」** 据 comma.ai 博客介绍，OpenPilot 的 0.1 alpha 版本发布于十年前，此后该项目一直处于 1.0 之前的迭代阶段。1.0 版本是首次让转向、油门和刹车全部由同一个驾驶模型给出，该模型基于 1000 万分钟人类驾驶数据端到端学成；它的定位是升级用户已有车辆上的驾驶辅助能力，而非新硬件。

**「监管与安全影响」** 对 OpenPilot 用户和集成开发者而言，直接风险来自尚未结案的联邦安全调查：NHTSA 已于 2026 年 9 月 21 日就五起搭载 comma 设备的车辆撞击本车道慢速或静止车辆的事故启动初步调查，事故造成 3 人死亡、11 人受伤，且多起事故中系统处于通电或启用状态。调查结论尚未公布，但初步数据认为 openpilot “可能未能充分探测或响应车道内车辆”，采用 1.0 的用户应把这一限制纳入风险评估。

**「社区讨论」** 评论者中，长期用户报告了在走走停停的通勤和多年多代硬件上的实际使用收益，认为它显著改善了驾驶体验；另一些人则质疑其安全记录，并认为“1000 万分钟人类驾驶数据”不足以覆盖端到端训练所需的极端场景。还有评论者建议将其作为提醒行人和路况的驾驶教练，而不是直接让系统控制车辆。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://electrek.co/2026/09/24/comma-ai-openpilot-nhtsa-investigation-crashes/">NHTSA investigates comma.ai’s openpilot over 5 crashes that ...</a></li>
<li><a href="https://riviantrackr.com/news/nhtsa-comma-ai-openpilot-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>
<li><a href="https://www.hotcars.com/comma-ai-openpilot-nhtsa-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>

</ul>
</details>

**标签**: `#OpenPilot`, `#autonomous driving`, `#ADAS`, `#open source`, `#end-to-end learning`

---

<a id="item-tech-news-3"></a>
### [Go 项目要求 LLM 辅助贡献先自审并理解代码](https://go.dev/blog/llm-era) ⭐️ 8.0/10

Go 项目在其 LLM 辅助贡献指引中表示，今后将期望贡献者在请维护者审查代码或缺陷报告之前，已经自行审查并充分理解自己的贡献。该要求适用于使用 LLM 辅助的提交，重点是提高贡献者的理解和自审标准；现有信息并未说明这是强制禁令，也没有给出识别或执行该期望的具体机制。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** 2026 年 12 月 14 日，Go 团队在官方博客发布《Go Contributions in the LLM Era》，说明 Go 项目对 LLM 生成贡献的期望与政策。文章提出，贡献者在请项目维护者评审代码或问题报告前，应先自行评审并充分理解自己的贡献，且责任由人而非 AI 或其他工具承担。

**「实际影响」** 贡献者需要先完成自审并能够理解、解释自己的改动，维护者才会被期望投入审查。在项目说明如何核查自审之前，贡献者尚无法确定这一期望会通过何种流程落实。

**「社区讨论」** 评论普遍认为方向合理，但质疑其可执行性：有评论者指出，在假定善意的审查文化下，维护者往往要先花时间审查，才能判断提交是否为低质量 AI 生成内容；也有人认为开源项目可能需要声誉机制来约束。另有评论者观察到，基础开源基础设施与面向用户的应用团队在 AI 代码审查上正出现明显分化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>
<li><a href="https://go.dev/blog/">The Go Blog - The Go Programming Language</a></li>

</ul>
</details>

**标签**: `#Go`, `#open source governance`, `#LLM-assisted coding`, `#code review`, `#AI policy`

---

<a id="item-tech-news-4"></a>
### [Rtings 发现电视固件引用其名称并改变评测行为](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

Rtings 发现电视固件中包含其名称，并会在测试时改变行为。评论区引用的 Rtings 更新称，LG 已于 12 月 1 日发布 43.22.38 版固件，修复播放真实内容时的 judder（抖动）问题，固件中的 judder 功能也不再引用 RTINGS。Rtings 表示将重新测试受影响的电视并相应更新评测，但 SDR 亮度和白平衡功能在固件中仍会引用 RTINGS。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**「背景」** Rtings 以标准化测试流程评测电视，并会随固件更新复测和修改评分：2026 年 6 月，它曾复测 LG G6 的 43.11.67 固件，称镜头平移时的抖动明显减轻，评分升至 9.2。由于这类评测依赖固定的测试片源和信号，电视固件若识别出评测内容并切换处理策略，就会直接影响成绩；这也是此次固件中出现 Rtings 字样引发争议的技术背景。

**「用户与评测影响」** 对消费者而言，这意味着现有评测分数可能基于厂商针对测试模式优化的固件，而不一定反映日常观看表现；受影响 LG 电视的用户应确认是否已收到 43.22.38 更新，并等待 Rtings 对抖动项目的重测结果，因为该更新虽修复了真实内容抖动并移除抖动功能中的 RTINGS 引用，SDR 亮度和白平衡功能仍保留 RTINGS 引用。

**「社区讨论」** 部分评论者质疑相关评测本身是否合理，认为判定 judder 的测试要求电视识别被放大到 4K 的 480p 内容、降回 480p 再用不同算法放大，这种预期并不现实，尽管他们并不认同厂商针对测试改变行为。另有评论者提出，这类针对第三方基准的定制行为是否可能构成欺诈，但讨论中并未形成一致结论。

<details><summary>参考链接</summary>
<ul>
<li>RTINGS retested the LG G6 on Firmware 43.11.67 - [ Now rated 9.2 ]</li>
<li><a href="https://videocardz.com/newz/rtings-discovers-tv-firmware-designed-to-recognize-its-review-test-patterns">RTINGS discovers TV firmware designed to recognize its review ...</a></li>
<li><a href="https://cybernews.com/tech/tv-firmware-gaming-rtings-performance-benchmarks/">TV firmware benchmark tweaks found by RTINGS | Cybernews</a></li>

</ul>
</details>

**标签**: `#benchmark-gaming`, `#firmware`, `#TV-hardware`, `#product-testing`, `#consumer-electronics`

---

<a id="item-tech-news-5"></a>
### [Anthropic 与 OpenAI 的 Go SDK 令二进制膨胀 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

一位 Go 开发者排查发现，在其项目中引入 Anthropic 与 OpenAI 的 Go SDK 会让二进制增大约 75 MB，原因是相关依赖阻止了死代码和方法裁剪。OpenAI API 团队工程师在文章评论中确认了该问题，称已在文章发布后检查并立即将二进制体积削减 20%，同时正在评估更多缩减方案，包括仅提供 Responses API 端点的精简包。上述 20% 是 OpenAI 工程师的说法，尚非独立测量；公开评论中尚无 Anthropic 工程师的回应。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「背景」** Go 编译器通常会在链接阶段进行死代码消除和方法裁剪，只保留被引用到的函数与方法，因此普通 Go 二进制的体积相对可控。但如果依赖链引入大量使用反射、模板渲染（如 \`html/template\`）或类似运行时分发机制的包，链接器就无法可靠判断哪些方法会被动态调用，方法裁剪随之失效，最终把大量未直接使用的 SDK 代码和依赖带入二进制。理解这一机制是理解本文所诊断的 SDK 体积膨胀问题的前提。

**「影响与应对」** 对把 SDK 打包进 Go 桌面应用或 CLI 的团队，这类体积膨胀会直接增加下载与分发负担；在等待 OpenAI 进一步缩减方案时，可检查阻塞方法裁剪的传递依赖，或参考评论改用直接 HTTP 调用。

**「社区讨论」** 一位开发同类 Go 桌面应用的评论者报告，其项目同时包含 Anthropic、OpenAI、Gemini 等 SDK，仍将各平台下载体积控制在约 30 MB，并指出 html/template 只是四个阻塞方法裁剪的因素之一，另包括 gRPC 的 x/net/trace 等。另有多名评论者主张直接用 HTTP 客户端调用 REST API 而非使用 SDK，分别称其 Go 实现仅增加约 0.2 MB、OpenAI 的 Python 包因大量文件拖慢安装（尤其在 Windows），以及 .NET SDK 功能落后于最新产品。

**标签**: `#Go`, `#SDK bloat`, `#binary size`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-6"></a>
### [ZRuby：用 Zig 编写的实验性 Ruby 实现](https://github.com/tenderlove/zruby) ⭐️ 7.0/10

Ruby 开发者 Aaron Patterson（tenderlove）公开了实验性 Ruby 实现 ZRuby，主体使用 Zig，并混用 C 解析器和 Rust 垃圾回收器。作者在讨论中明确称其为业余项目，并表示已在 Zig 论坛发布路线图，之后会补充更详细的说明。目前没有材料显示该项目已有性能基准或兼容性结果，现阶段更适合视为语言运行时设计上的早期探索。

hackernews · ksec · 12月15日 15:31 · [社区讨论](https://news.ycombinator.com/item?id=50906148)

**「背景」** Ruby 长期以来主要由官方 CRuby/MRI 以及 JRuby、TruffleRuby 等少数替代实现支撑，新实现的难点通常集中在解析器与垃圾回收这两块基础设施上。据仓库说明，ZRuby 直接复用了 Ruby 的 Prism 解析器和 MMTk 垃圾回收器，自己只负责用 Zig 编写运行时部分。项目作者 Aaron Patterson（tenderlove）表示，他现在的目标是在 Zig 里实现 Ruby，并接受“以语言特性换速度或实现难度”的取舍，该项目目前定位为业余项目。

**「影响」** 由于项目仍处于早期且缺乏公开的兼容性与性能数据，关注 Ruby 替代实现的团队目前宜将其作为架构样本观察，而不应视为可替换 CRuby 的生产方案。

**「社区讨论」** 评论者 dahrkael 特别指出 Zig、C 解析器与 Rust 垃圾回收器的组合，并分享自己正在参与纯 Rust 的 mruby/edge；hoten 则对仓库中的 .github/VOUCHER 文件表示好奇。iagooar 提出先覆盖约 95%–99% 的 Ruby 特性、为被舍弃的慢特性提供替代方案，再用 AI 代理迁移代码，但这只是其个人设想。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/tenderlove/zruby">GitHub - tenderlove/zruby: A Ruby implementation in Zig</a></li>
<li><a href="https://www.indiekings.com/2026/12/zruby-tenderlove-explained.html">zruby: Aaron Patterson&#x27;s Ruby Implementation in Zig, Explained</a></li>

</ul>
</details>

**标签**: `#Ruby`, `#Zig`, `#language runtimes`, `#compiler implementation`, `#open source`

---

<a id="item-tech-news-7"></a>
### [研究员在苹果未回应后公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

一名研究员在 GitHub 上公开了一个他称为 iOS 零日漏洞的项目，原因是未收到苹果回应。现有材料未提供该项目的技术细节，因此受影响版本、触发方式和实际影响尚无法独立确认。相关讨论将其描述为可跨应用读取数据的沙箱问题，但这一描述来自评论者的解读，而非已提供的漏洞分析。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景：沙盒逃逸与上报停滞」** 据 MacRumors 和 Cybernews 的报道，lostfnm 公开的 hotd0g 被描述为影响 iOS 15 及后续版本的沙盒逃逸，使应用能够绕过 iOS 系统限制并获取其他应用可用的信息。研究者此前已将漏洞报告给 Apple，但在报告流程停滞、未获回应后选择公开。

**「对用户与开发者的直接影响」** 苹果尚未发布修复，公开的 PoC 使 iOS 15.0 至 iOS 27.3 候选版上的普通应用可能读取和改写其他应用的数据（包括照片和文件），因此用户与开发者暂时不能把系统沙盒当作敏感数据的可靠隔离边界。处理隐私数据的开发者在补丁发布前应将此漏洞视为实际可利用风险，用户则应避免安装不可信应用。

**「社区讨论」** 发布者在评论中表示，他没有义务反复催问苹果，并认为苹果有足够资源保障漏洞赏金流程运转；另有评论者主张苹果应支付赏金并道歉。一名评论者担心，任意应用都可能无需权限或授权读取其他应用及照片、文件等数据，且锁定模式、卸载快捷指令或关闭 Siri 都无法缓解，但该评论者也指出尚不清楚 App Store 审核能否拦截此类应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.macrumors.com/2026/12/15/ios-zero-day-exploit-shared/">Frustrated Researcher Shares iOS Exploit Apple Hasn&#x27;t Fixed</a></li>
<li><a href="https://cybernews.com/security/apple-zero-day-vulnerability-ios-apps/">iOS zero-day vulnerability hotd0g lets apps bypass Apple ...</a></li>
<li><a href="https://cyberinsider.com/hotd0g-ios-sandbox-escape-zero-day-exploit/">iOS zero-day lets apps escape sandbox and access private data</a></li>
<li><a href="https://securityonline.info/hotd0g-ios-sandbox-escape-zero-day/">Hotd0g: iOS Sandbox Escape Zero-Day PoC Exploit Released</a></li>
<li><a href="https://appdevelopermagazine.com/iOS-Sandbox-Escape-Hotd0g-Goes-Public/">iOS Sandbox Escape Hotd0g Goes Public | App Developer Magazine</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-day`, `#vulnerability disclosure`, `#Apple`, `#app sandboxing`

---

<a id="item-tech-news-8"></a>
### [Krebs 分析：AI 攻击工具加速利用技术债务](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

Krebs on Security 发表分析文章认为，AI 驱动的攻击工具正在暴露并利用长期积累的技术债务，其自动化推进速度超过了仍以人工为主的安全响应流程。文章重点讨论互联网暴露面和自动化防御的局限，但现有材料未提供新的技术细节、量化数据或独立验证结果。

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**「背景：技术债与易用 AI 攻击平台」** Krebs on Security 这篇文章借用信息安全领域已有的“技术债”一词，指长期未修补的旧漏洞、遗留系统和配置弱点，而不是全新的零日漏洞。据该文及转载摘要，近期涌现出一批易用的 AI 攻击平台，安全专家认为这些平台之所以在针对美国企业和政府机构的入侵中频频得手，正是因为它们针对上述既有弱点进行攻击（tool-1-1、tool-1-2）。

**「影响」** 对仍依赖人工修复和响应的安全团队来说，这些被快速利用的技术债会压缩从发现到处置的窗口，可能迫使其优先减少不必要的互联网暴露，并重新评估哪些响应流程需要自动化。

**「社区讨论」** 评论者就长期出路展开争论：有人认为在保持互联网开放连接的前提下，减少暴露甚至隔离敏感系统可能是唯一可行方向；也有人追问为何缺少与攻击工具对等的自动化防御，并猜测闭源前沿安全模型限制了相关研究。另有评论者报告，其所在组织曾花费大量时间处置此类事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt – Krebs ...</a></li>
<li><a href="https://www.computer-center.com/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#tech debt`, `#automated defense`, `#vulnerability exploitation`

---

<a id="item-tech-news-9"></a>
### [Anthropic 称内部平台并发运行约 4.3 万个 Claude 智能体](https://www.anthropic.com/institute/scaling-agents) ⭐️ 7.0/10

Anthropic 12 月 15 日发布报告称，截至 2026 年 10 月，其最常用的内部智能体平台上约有 4.3 万个 Claude 智能体同时运行，约为同期约 5300 名员工的 8 倍；其中约四分之三以至少 10 个为一组协同工作。报告还称，3 月至 10 月，这些智能体成功处理复杂开放性工作的比例从 5% 升至 41%，并称其“仅用一个下午”就能完成相当于整个 3 月的工作量。在一项模拟 AI 研发的测试中，20 个智能体组成的团队用约一半时间达到了 5 个智能体团队对模型训练步骤的加速效果。上述规模和效率数字均为 Anthropic 自报，本次材料未提供独立验证或统计方法细节，应视为方向性数据。

telegram · zaihuapd · 12月16日 03:55

**「背景」** 多智能体编排是指让多个 Claude 智能体分组协作、共同完成单个智能体难以处理的长周期任务，这区别于一次只运行一个对话式助手的用法。据外部报道，Anthropic 内部平台的并发智能体数量在 2026 年 8 月约为 3 万个，到 10 月增至约 4.3 万个。

**「影响」** 对构建智能体系统的团队而言，这份报告提示评估重点应放在 10 个以上智能体的协同编排及复杂开放任务的成功率上，而非只比较单智能体能力；但由于 Anthropic 的内部数字缺少独立验证和公开方法，团队在据此设计系统前应以自有任务做基准测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/anthropic-43000-internal-agents-outnumber-5300-employees">Anthropic: 43,000 internal agents outnumber 5,300 employees</a></li>

</ul>
</details>

**标签**: `#multi-agent systems`, `#AI agents`, `#Anthropic`, `#AI R&amp;D automation`, `#agent orchestration`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MI355X 多节点分离式推理扩展 Kimi K3.1 Pro](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** Kimi K3.1 Pro 是 2.8T 参数（约 104B 激活）、1M 上下文的混合 MoE，交错 KDA 线性循环层与 DSA 稀疏注意力层；作者指出，其 Day-0 单节点 MI355X 部署让 prefill 和 decode 共享同一 8 卡节点的并行布局与 HBM 池，导致低并发时算力闲置、多轮负载下 KV 容量紧张。

**「方案」** AMD 与 vLLM 作者将推理拆成 1P1D–2P3D 多节点分离池：prefill 用 TP8/DCP8 加 MegaMoE EP8 保长上下文容量，decode 在低 ITL 时切到 DCP1、K=7，经同 rail MoRI-IO 交接，在高吞吐时用 DCP8、K=4。吞吐配方把约 1.8 TB/节点主机 DRAM 汇成共享 KV 层，在 c264 供应 62.2% 的查询 prefill token，并以最短未缓存后缀优先准入和负载感知路由减少排队。prefill 侧把共享专家与潜在投影权重复制到各卡，以消除 MegaMoE 周围的 TP 集合通信，并启用 Large-M 4-bit MXFP4，把 128K 基准上 11% 的退化扭转为中位墙钟时间下降 14.7%；内存回收则在 0.95 GPU 利用率下保住每 GPU 44.73 GiB（P）/72.60 GiB（D）可用 KV。结果，2P3D c264 达 63.1M tokens/$，1P2D c64 达 38.0M，1P1D c8 达 335.3 tok/s/user；重叠交互点较单节点高 21.9%–48.4%，比 Day-0 峰值高 40.4%。这些是每点一次 3,600 秒 InferenceX 运行的结果，真实权重 GSM8K 五配方严格匹配率为 97.88%–98.33%。

**「启示」** 作者总结，TCO 收益来自按阶段匹配并行度、以主机内存和调度替代 GPU 重算，并同步回收 HBM、专门化内核；分离式推理使这些取舍可分别优化，而非在单节点内互相挤压。

**标签**: `#disaggregated inference`, `#vLLM`, `#AMD MI355X`, `#LLM serving optimization`, `#MoE inference`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英伟达股价 49 个交易日跌去一半，市值蒸发约 2.9 万亿美元](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 9.0/10

据道琼斯市场数据，美东时间 12 月 15 日收盘，英伟达股价下跌 3.56% 至 119.22 美元，较 10 月 6 日 239.24 美元的历史收盘高点累计下跌 50.17%，仅用 49 个交易日就跌去一半。期间公司市值累计蒸发约 2.9 万亿美元，股价创 2025 年 5 月 9 日以来新低。

telegram · zaihuapd · 12月16日 01:46

**「背景」** 据市场报道，这轮下跌发生在 AI 相关股票遭抛售的背景下，投资者关注对华出货暂停及客户付款周期拉长等消息。

**「影响」** 这次抛售不止波及英伟达股东：据 TheStreet，芯片股曾在数周内蒸发约三分之一市值，费城半导体指数较 10 月 6 日高点一度下跌 34.3%，持有半导体行业基金的投资者也同步承压。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.swiftpenguin.com/blogs/why-is-nvidia-stock-down-dec-2026">Why Is Nvidia Stock Down? The Dec 2026 AI Selloff Explained</a></li>
<li><a href="https://pro.thestreet.com/market-commentary/asian-markets-rally-as-chip-stocks-ai-plays-find-bottom">Asian Markets Rally as Chip Stocks , AI Plays Find Bottom</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#semiconductor sector`, `#equity selloff`, `#market capitalization`, `#AI trade`

---

<a id="item-finance-news-2"></a>
### [纽约联储主席威廉姆斯：明年可能需进一步加息](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 7.0/10

纽约联储主席约翰·威廉姆斯表示，明年可能有必要进一步收紧货币政策，并预计在关税和能源价格影响消退后，人工智能热潮带来的通胀压力仍将持续，通胀要到 2029 年才会回到美联储 2%的目标。此前不到一周，美联储联邦公开市场委员会刚加息 0.25 个百分点，将基准隔夜利率上调至 4%至 4.25%区间；威廉姆斯未说明他认为还需加息多少次。

rss · CNBC Finance · 12月15日 20:34

**「背景」** 美联储上周刚刚加息 0.25 个百分点，将基准隔夜利率区间上调至 4%–4.25%，联邦公开市场委员会官员同时预计 2027 年还将至少加息两次。此前在 10 月，威廉姆斯还表示他认为 2027 年无需再加息，与交易员的预期存在分歧。

**「影响」** 市场目前预计美联储在 1 月 26-27 日会议上再加息 25 个基点的概率较高；若如此，信用卡、浮动利率企业贷款等与政策利率挂钩的借款成本将进一步上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://political.org/2026/10/13/new-york-feds-john-williams-sees-one-more-rate-hike-in-2026-none-planned-for-2027-diverging-from-traders/">New York Fed ’s John Williams Sees One More Rate Hike in 2026...</a></li>
<li><a href="https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm">Federal Reserve issues FOMC statement</a></li>

</ul>
</details>

**标签**: `#monetary policy`, `#Federal Reserve`, `#interest rates`, `#inflation`, `#AI`

---