---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 40 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Prelude 9B 以 Apache 2.0 开放训练数据与检查点](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax-M4 发布：2.74 万亿参数原生多模态 MoE](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare 计划 2027 年全面转向后量子加密](#item-tech-news-3) ⭐️ 8.0/10
4. [亚马逊等八家公司联合支持加速 PQC 迁移](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic 通过 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-5) ⭐️ 8.0/10
6. [Raschka 讨论开放权重模型与闭源模型差距](#item-tech-news-6) ⭐️ 7.0/10
7. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-7) ⭐️ 7.0/10
8. [Alien Chat 涉黄案二审改判传播牟利罪](#item-tech-news-8) ⭐️ 7.0/10
9. [工信部拟禁人形机器人情感诱导](#item-tech-news-9) ⭐️ 7.0/10
10. [深度求索发布开源权重三档风险管理政策](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款](#item-finance-news-1) ⭐️ 8.0/10
2. [美国商品期货交易委员会拟收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Prelude 9B 以 Apache 2.0 开放训练数据与检查点](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B 以 Apache 2.0 许可证发布，面向需要审查训练过程的开发者和研究者。发布内容包括基础模型、退火前与退火后检查点（指令版尚未发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志及评测结果。该模型被定位为欧洲开放模型，完整开放程度是此次发布的主要特点。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是由欧洲多方组成的联盟，Prelude 9B 是该联盟发布的首个正式模型，定位为实验性的纯文本 9B 稠密基础模型。它使用 Leonardo 超级计算机在约 10 万亿 token、35 种语言上训练；当前发布的是未经过指令微调和安全过滤的基础模型，指令微调版本尚待推出。

**「影响」** 对希望审计、复现或微调模型的开发者和欧洲研究机构来说，Prelude 9B 以 Apache 2.0 提供基础模型、退火前后检查点、训练数据和代码，可直接用于这些工作。不过指令微调（instruct）检查点仍待发布，需要直接部署对话模型的团队要么等待，要么先基于现有检查点自行适配。

**「社区讨论」** 社区普遍肯定其“真正开源”的透明度，armcat 特别指出训练与数据准备代码、训练过程可公开观察；prideout 提到 32B 可能是下一步，并可跟踪训练进度。smayokart 则质疑此类项目的实际影响有限、动机可能指向欧洲资金，但仍希望它能推动“技术主权”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#European AI`, `#training transparency`, `#Apache 2.0`, `#AI sovereignty`

---

<a id="item-tech-news-2"></a>
### [MiniMax-M4 发布：2.74 万亿参数原生多模态 MoE](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，介绍原生多模态 MoE 模型 M4：总参数 2.74 万亿、每 token 激活 660 亿，支持 100 万 token 上下文。官方称其在长周期编程和智能体任务上位居开源模型前列，并称在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，高于在 GB300 上运行的更小开源模型。模型权重尚未公布，上述性能均为厂商报告，未见独立复测。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MoE（混合专家）让每个 token 只激活部分专家，因而总参数可以远大于实际参与计算的参数，推理成本主要由激活参数决定。M4 的“原生多模态”则指多种模态在训练阶段统一建模，而不是在纯文本模型外接视觉模块。

**「影响」** 对准备选型的开发者和企业来说，当前只能依据技术报告和升腾 950DT 的厂商数据评估 M4，权重尚未公布意味着无法在本机或自有云环境复现；是否迁移还需等权重发布后，在自有负载上验证吞吐与输出质量。

**「社区讨论」** 有评论者称，MiniMax 的 M2 和 M3 曾明显过拟合基准测试，实际使用中的编程表现不及 Kimi K2.7 和 K3/3.1，因此建议对 M4 的榜单成绩保持谨慎；另一名评论者则认为这份技术报告在广度和细节上很突出，尤其是强化学习部分。还有评论引用官方博客的升腾 950DT 对比数据，对其服务成本效率表示惊讶，但该数据来自厂商，尚无独立复测。

**标签**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#LLM efficiency`, `#Huawei chips`

---

<a id="item-tech-news-3"></a>
### [Cloudflare 计划 2027 年全面转向后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年前实现全面的后量子（post-quantum）加密部署。这是一份公司公布的时间表，属于密码学迁移计划，而不是新的密码学突破；公告发布时并无已完成的全面部署或第三方独立测量结果可佐证进度。其影响范围是依赖 Cloudflare 提供加密连接的站点与项目，它们将随该时间表迁移到抗量子算法。公告未在此材料中说明具体算法组合、分阶段上线顺序或对旧客户端的兼容处理方式。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码学旨在抵御未来量子计算机对现行公钥密码体系的威胁；Cloudflare 将相关迁移计划命名为 Project Quantum Leap。相关报道指出，Cloudflare 把全面过渡目标从 2029 年提前到了 2027 年，并要求关键供应商采用后量子密码学来保护其数据。

**「对用户的影响」** 使用 Cloudflare 的网站和 API 运营者需要把后量子兼容性纳入测试计划，在 2026 至 2027 年的阶段性节点前检查自家客户端、源站连接和证书配置，避免迁移期间出现互通问题。Cloudflare 将全面后量子期限从 2029 年提前到 2027 年，但该承诺覆盖的是其自身产品和内部系统，不使用 Cloudflare 的团队仍需自行安排迁移。

**「社区讨论」** 评论者对该时间表提出多方面质疑：有人推荐阅读关于 NSA 与 IETF 标准化流程可能被用来推行弱化密码学的分析文章，也有人追问，如果真正威胁是 AI 的密码分析能力，那么按抗量子算法（针对 Shor 类量子算法设计）来应对并不自动成立。另有评论强调，不使用 Cloudflare 的项目应自行推进迁移，把安全与去中心化兼容作为优先事项，避免安全能力过度集中于单一厂商；还有人对在实用量子计算机尚不存在时把“后量子”作为核心叙事表示不解，并有评论引用 Cloudflare 首席执行官的说法，称应假定使用 RSA 或椭圆曲线密码学的部分均已受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>
<li><a href="https://3dnews.ru/1152175/cloudflare-sdvinula-polniy-perehod-na-postkvantovoe-shifrovanie-trafika-na-2027-god">Cloudflare сдвинула полный переход на постквантовое...</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.neoteo.com/en/cloudflare-targets-a-full-post-quantum-migration-by-the-end-of-2027">Cloudflare post-quantum migration: 2027 milestones | NeoTeo</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet infrastructure`, `#security`, `#cryptography standardization`

---

<a id="item-tech-news-4"></a>
### [亚马逊等八家公司联合支持加速 PQC 迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府指导意见，敦促各组织采用美国国家标准与技术研究院（NIST）后量子密码（PQC）标准中的算法并尽快加快迁移；这些公司表示正努力支持各组织和政府在互联网上实施这一变革。美国国家安全局 12 月 1 日发布网络安全公告，建议国家安全系统运营方立即加速 PQC 迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 称，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是迁移目标。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 后量子密码学（PQC）指能够抵抗量子计算机攻击的公钥密码算法；NIST 已发布 ML-KEM（密钥封装）和 ML-DSA（数字签名）等标准，作为替代现有椭圆曲线与 RSA 体系的迁移目标。美国国家安全局 12 月 1 日的公告进一步要求国家安全系统运营方尽快启动迁移，这也是八家公司联合表态支持加快采用 NIST PQC 标准的直接政策背景。

**「影响」** 对国家安全系统运营方和供应商而言，这份指南把 PQC 迁移从规划阶段推到近期操作：需先清点密码资产，再更新 TLS 与信任/签名依赖，并启用合规加密配置；仅把 TLS 升到 1.3 而不调整算法和依赖并不够。仍依赖过渡算法的系统将面临兼容性压力，需要提前安排算法替换和互操作测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post-Quantum</a></li>
<li><a href="https://cybersecuritynews.com/nsa-post-quantum-cryptography/">NSA Urges Immediate Shift to Post-Quantum Cryptography to ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST PQC`, `#TLS 1.3`, `#security policy`, `#industry consortium`

---

<a id="item-tech-news-5"></a>
### [Anthropic 通过 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 8.0/10

12 月 2 日，Anthropic 宣布，获准地区的企业已可通过 AWS AI Factories 在自有数据中心运行 Claude，并通过 Amazon Bedrock 调用模型。公告称，模型推理全程在本地完成，输入和输出不离开数据中心；AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却设施。该公告未披露适用地区的具体名单、支持的 Claude 版本、安全细节和定价。

telegram · zaihuapd · 12月3日 07:00

**「背景」** 要在自有数据中心运行前沿模型，企业通常需要专用算力、机房供电与冷却，以及统一的模型调用接口。此次方案中，AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却，Claude 则通过 Amazon Bedrock 调用。

**「对采用方的影响」** 对获批地区的企业而言，这套方案把机房、电力和冷却等基础设施责任留给自身，而 AWS 负责搭建和运营专用推理设施，并通过 Amazon Bedrock 提供 Claude；由于沿用与 Bedrock 相同的 API 和能力，现有 Bedrock 集成可以继续使用。但模型可用性会因地域而异：新模型要等其在 AWS 区域上线后才会进入企业的 AI Factory，因此本地环境并不保证与云端同步获得最新版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AWS AI Factories`, `#on-premises inference`, `#data residency`

---

<a id="item-tech-news-6"></a>
### [Raschka 讨论开放权重模型与闭源模型差距](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 的博文讨论开放权重模型与闭源前沿模型之间的性能差距，重点在于基准分数应如何解读，以及开放模型是否已在实际任务中够用。由于条目未提供正文，文中涉及的具体模型、分数和落后时间无法核实。Hacker News 的讨论随后转向基准比较是否偏离实际需求，以及开放模型与闭源模型在成本上的差异。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景：如何衡量“落后几个月”」** 开放权重模型指权重可下载、可自行部署或托管的模型（如 Llama、DeepSeek、Qwen、GLM、Kimi），它们与只能经 API 调用的闭源前沿模型之间长期存在能力差距，如何量化这一差距正是本文的出发点。Raschka 的做法是：以 Artificial Analysis Progress Index v1 等公开综合能力指数为标尺，回溯 2024 年至 2026 年的模型发布记录，找出闭源模型首次追平某个开放权重模型发布当日得分的日期，再把这段间隔折算成“落后多少天/月”，因此文中“落后”指的是发布时间维度上的追赶时差，而非同一时刻两边的绝对分差。

**「社区讨论」** 评论者 shermantanktop 认为“竞赛”心态导致无意义的跑分比较，两年前的模型在合适防护措施下已能胜任部分任务；gpt5 则依据图表估计中国最佳模型落后约 6 至 7 个月，并称西方实验室自 9 月起性能提升加快，这些均为个人判断而非文章结论。syntaxing 报告称，通过美国服务商使用 Deepseek Flash 1017 并命中缓存时，每美元可得 1 亿 token，月支出约 7 美元，已半年未付费使用前沿模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? - daily.dev Open-Weight AI Models Trail Proprietary Frontier by Two to ... Open models lag state-of-the-art closed models by 4 months Open-Weight vs Closed LLMs — The Race, Charted | TokenCost Open-Weight Models Now Trail the Frontier by Just Months</a></li>
<li><a href="https://daily.dev/posts/how-far-behind-are-open-weight-models--zqbhczcot">How Far Behind Are Open-Weight Models? - daily.dev</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#model evaluation`, `#open source AI`, `#LLM ecosystem`

---

<a id="item-tech-news-7"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 为其 tailnet 流量加入后量子密钥交换，目标是缓解“先收集、后解密”（HNDL）风险。它提供的是抗量子的临时密钥交换，并不等于 WireGuard Noise 握手的全部安全属性都已抗量子；评论指出认证仍依赖曲线，理论上仍存在中间人风险，但中间人攻击不在 HNDL 威胁范围内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** Tailscale 的更新日志将 1.106.0、1.106.1 和 1.106.2 标为仅供测试的候选版本，并说明受支持对等端之间的 WireGuard 握手会加入 ML-KEM-768（Noise IKhfs），以抵御“先存储、后解密”的量子攻击。该更新日志还称这一改动覆盖所有平台。

**「影响」** 使用 Tailscale 封装尚未支持后量子密码学的应用时，隧道内流量可获得针对 HNDL 的缓解；但隧道之外的链路段和静态数据仍需另行保护。

**「社区讨论」** 评论普遍认可这项更新的实际价值：gz5 指出它可让非 PQC 应用在隧道内获得 HNDL 缓解，并提到 OpenZiti、NetBird 等可自托管替代品；tptacek 和 thadt 则强调保护范围有限，覆盖的是临时密钥交换，认证仍依赖曲线，Signal 的 PQXDH 也仍用 X25519 做认证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/changelog">View changes to the Tailscale client and service.</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#network security`, `#key exchange`

---

<a id="item-tech-news-8"></a>
### [Alien Chat 涉黄案二审改判传播牟利罪](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案作出二审宣判：AI 伴侣聊天应用 Alien Chat（AC）的两名被告人被改判犯制作、传播淫秽物品牟利罪，刑期仍分别为四年和一年半。一审认定的罪名为制作淫秽物品牟利罪，二审增加了“传播”，但未改变刑期。该案因大量用户与 AI 智能体进行色情聊天而追究主要开发、运营者的刑事责任，被称为国内首起此类刑事案件。

telegram · zaihuapd · 12月3日 10:33

**「案件背景」** 该案一审已于 2025 年 9 月宣判，两名主要开发运营者以“制作淫秽物品牟利罪”分别获刑四年和一年半；二审改变的是罪名，在原“制作”之外加入“传播”，刑期未变。涉案应用 Alien Chat 是一款 AI 伴侣聊天应用，用户与 AI 智能体的聊天内容成为主要开发和运营者被追究刑事责任的事实基础。

**「影响」** 对同类 AI 伴侣应用的开发运营者而言，本案表明用户与 AI 智能体之间的色情聊天可进入刑事评价，主要开发者和运营者面临实际刑责风险；合规审核需覆盖模型输出及一对一交互内容，而不只是公开社区内容。

**标签**: `#AI regulation`, `#developer liability`, `#content moderation`, `#China tech law`, `#AI companion apps`

---

<a id="item-tech-news-9"></a>
### [工信部拟禁人形机器人情感诱导](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部正就一项强制性人形机器人伦理国家标准公开征求意见，草案拟限制情感陪伴功能，并禁止机器人诱导用户产生情感依赖。方案覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责；其中要求机器人在开机期间持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式，生物识别数据须加密存储，报废时须不可逆地清除全部数据。该文件目前仍处于征求意见阶段，最终范围和强制力尚未确定。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 在中国，国家标准分为强制性（GB）与推荐性（GB/T）两类：强制性标准发布实施后，相关产品必须符合，不再由企业自愿采纳。工信部此次公布的是拟制定强制性伦理国家标准的公开征求意见稿，属于标准定稿前的意见征集阶段，最终条款范围和生效方式仍待确定。

**「合规影响」** 若标准按草案落地，面向中国市场的陪伴型人形机器人厂商需调整情感交互设计，加入持续身份披露、接触前同意和情感模式一键退出，并建立生物识别数据加密与报废删除流程；由于仍属征求意见稿，具体要求仍可能变化。

**标签**: `#humanoid robots`, `#AI regulation`, `#AI ethics`, `#data privacy`, `#China tech policy`

---

<a id="item-tech-news-10"></a>
### [深度求索发布开源权重三档风险管理政策](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布 AI 系统性风险管理政策摘要，对模型权重开源与网页、API 服务分别评估，并在四个风险领域逐项划分 L1 至 L3。所有拟开源模型都须在关闭服务层防护后接受评测；L1 模型可公开权重，L2 及以上模型公开权重须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型还须通过红线分析，确认剩余风险与红线之间留有充分安全裕度并记录依据。

telegram · zaihuapd · 12月3日 14:18

**「背景」** 开放权重模型发布后可由第三方下载并在本地运行，服务层防护未必继续生效，因此需要在关闭这些防护后单独评估模型权重本身的风险。这一差异是把权重开源与网页、API 服务分开审查、并按风险档位决定可否公开权重的前提。

**「影响」** 按这份政策摘要，计划开源 L2 及以上模型的团队需先取得伦理委员会批准，而面向前沿水平的 L3 开源发布还需准备可核查的红线安全裕度分析；评测不能把网页或 API 的服务层防护计入模型本身的风险控制。

**标签**: `#AI governance`, `#open-weight models`, `#risk management`, `#DeepSeek`, `#model release policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

根据证券文件，Coinbase 子公司和 Blockchain.com 关联公司合计向特朗普媒体科技集团借出 4.5 亿美元，帮助其偿还约 8.835 亿美元债务。其中 Coinbase 提供 2.5 亿美元、Blockchain.com 提供 2 亿美元，两家公司均以比特币作为抵押。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体是 Truth Social 的母公司，特朗普通过信托持有约 41%股份；Coinbase 和 Blockchain.com 是 2026 年中期选举的大额政治捐款者，且 Coinbase 在贷款前不到一个月获得全国性信托银行的有条件最终批准。

**「影响」** 这使两家受联邦加密规则约束的公司成为特朗普媒体的债权人，并让后者新增定期利息支出、部分比特币抵押品在违约时面临风险。

**标签**: `#Trump Media`, `#crypto lending`, `#Coinbase`, `#Blockchain.com`, `#conflict of interest`

---

<a id="item-finance-news-2"></a>
### [美国商品期货交易委员会拟收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规草案，要求受其监管的预测市场交易所的激励项目在实施前须经 CFTC 审核，并禁止含有重大虚假内容的营销，同时把第三方代为投放的广告纳入交易所责任范围。该提案已进入公开征求意见阶段，尚未生效。

rss · CNBC Finance · 12月3日 19:08

**「背景」** Polymarket 的美国业务和 Kalshi 等预测市场平台以受美国商品期货交易委员会（CFTC）监管的交易所形式运营；此前这类平台的激励计划只需交易所自行认证，新提案则要求实施前先接受 CFTC 审查。

**「影响」** 若该提案最终生效，Kalshi、Polymarket 等平台上依靠交易量或流动性奖励获利的做市商与活跃交易者，其奖励安排将取决于 CFTC 逐项审批结果，而平台还需为第三方代其发布的广告内容承担责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://polymarket.com/">Polymarket | The World’s Largest Prediction Market</a></li>
<li><a href="https://kalshi.com/">Kalshi - Prediction Market for Trading the Future</a></li>
<li><a href="https://kalshi.com/incentives">Liquidity Incentive Program | Kalshi</a></li>
<li><a href="https://kalshi-public-docs.s3.amazonaws.com/regulatory/notices/Volume+Incentive+Program+Aug+2026+Update.pdf">Volume Incentive Program Aug 2026 Update - kalshi-public-docs ...</a></li>

</ul>
</details>

**标签**: `#CFTC`, `#prediction markets`, `#financial regulation`, `#retail traders`, `#Kalshi/Polymarket`

---