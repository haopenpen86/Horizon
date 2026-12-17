---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 40 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [iOS 相机权限绕过：点“不允许”仍可访问摄像头](#item-tech-news-1) ⭐️ 8.0/10
2. [Oracle 修复 Oracle24Shell 未认证远程代码执行漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [吉林大学两团队实现 270K 以上高压超导](#item-tech-news-3) ⭐️ 8.0/10
4. [加拿大通过 Bill C-22，Windscribe 宣布退出](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis 确认 26 个客户数据库的 8.4 MB 备份遭取走](#item-tech-news-5) ⭐️ 7.0/10
6. [谷歌推出 Gemini Live 1 与 Gemini Live Duplex 1 语音模型](#item-tech-news-6) ⭐️ 7.0/10
7. [谷歌推出网络安全模型 Gemini Titanium，访问需审核](#item-tech-news-7) ⭐️ 7.0/10
8. [美国四州总检察长起诉中美 AI 公司，寻求强制安全监管](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [苹果与美光达成 85 亿美元内存供应协议](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [iOS 相机权限绕过：点“不允许”仍可访问摄像头](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

Apple 已修复一个 iOS 相机权限绕过漏洞（CVE-2026-86990）：应用在用户点击“不允许”后仍可访问摄像头。根据讨论中引用的文章内容，修复于 2026 年 10 月 26 日随 iOS/iPadOS 27.2、26.7.2、18.7.11、macOS 27.2、26.7.2 及 visionOS 27.2 发布。现有材料未包含文章正文，因此触发条件和完整受影响范围仍不明确。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** iOS 的相机权限机制要求应用在访问相机前获得用户授权，用户点按“不允许”后系统应阻止其访问。Apple 在 iOS 27.2 安全公告中将 CVE-2026-86990 描述为恶意应用可能在未经用户许可的情况下访问相机，并以改进访问限制的方式修复；NVD 列出的修复版本包括 iOS/iPadOS 27.2、26.7.2 和 18.7.11 等，另有报道指出缺陷位于 CoreMedia 框架。

**「影响与应对」** 尚未安装上述修复版本的设备仍可能受到该绕过影响，用户应检查并升级到对应版本；现有材料不足以判断哪些具体操作会触发绕过。

**「社区讨论」** 评论者 jrmg 认为文章应更醒目地列出修复版本，并引用了文中给出的版本与日期；neuralkoi 结合其在 Apple FaceTime 团队的经历称，绿色摄像头指示灯并非独立的权限执行机制，hnburnsy 也称指示灯并非硬件强制，并称仅 iPhone 18 和 Duo 做到了这一点。另有评论者报告了类似的“不允许仍打开”体验，包括从 Instagram 广告跳转到 Amazon 应用，但这些属于个人观察，不能证明与 CVE-2026-86990 同源。

<details><summary>参考链接</summary>
<ul>
<li>NVD-CVE-2026-86990 - NIST</li>
<li>About the security content of iOS 27.2 and iPadOS 27.2 - Apple Support</li>
<li>iPhone Camera Security Bypass Patch: Update to iOS 27.2 Now</li>

</ul>
</details>

**标签**: `#iOS security`, `#camera privacy`, `#permission bypass`, `#vulnerability disclosure`, `#CVE`

---

<a id="item-tech-news-2"></a>
### [Oracle 修复 Oracle24Shell 未认证远程代码执行漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了潜伏约 24 年的高危漏洞 CVE-2026-127507（代号 Oracle24Shell），其 CVSS 评分为 9.8。漏洞位于 Oracle XML DB 组件，解析 HTTP 认证头时因整数下溢引发越界写，攻击者无需账号即可通过 Web 接口或默认 1521 端口的数据库监听器在服务器执行系统命令，且不会留下常规登录失败审计记录。受影响版本包括 19.3 至 19.32、21.3 至 21.24 以及 23.4.0 至 23.26.3（含 Free 版）；19c 和 23ai 分别需升级至 19.33 和 23.26.4 及以上，21c 需安装 12 月补丁。目前暂未发现明确的在野利用，但已有技术分析与第三方利用代码流出，管理员应尽快更新并收紧 1521 端口访问范围；已停止支持的 9.2、10.2 等旧版本同样存在同源底层缺陷且不再提供常规补丁，应升级至受支持版本或严格限制网络访问。

telegram · zaihuapd · 12月16日 16:25

**「背景」** Oracle XML DB 是 Oracle Database 的内置组件，随数据库一同部署，既提供常规 HTTP 接口，也可通过数据库监听器默认使用的 1521 端口访问。此次缺陷源自解析 HTTP 认证头时的整数下溢和越界写，因此只要相关接口网络可达，未持有数据库账号的攻击者也可能触发该缺陷；公告因此要求在修补的同时收紧 1521 端口的访问范围。

**「影响与应对」** 由于该漏洞可通过默认 1521 端口监听器和 HTTPS 接口在未认证的情况下触发，且不会留下常规登录失败审计记录，依赖登录日志发现入侵的团队可能无法察觉利用行为；安全团队应尽快将 19c 升至 19.33、23ai 升至 23.26.4 及以上，或为 21c 安装 12 月补丁，并收紧 1521 端口的访问范围。已停止支持的 9.2、10.2 等旧版本同样存在同源底层缺陷却无法获得常规补丁，只能升级到受支持版本或严格限制网络访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution">Oracle24Shell (CVE-2026-127507): Oracle DB FAQ | Tenable®</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127507">NVD-CVE-2026-127507</a></li>
<li><a href="https://blog.previdian.com/oracle24shell-cve-2026-127507/">Oracle24Shell (CVE-2026-127507): Oracle Database RCE FAQ</a></li>

</ul>
</details>

**标签**: `#Oracle Database`, `#Security Vulnerability`, `#Remote Code Execution`, `#CVE`, `#Patching`

---

<a id="item-tech-news-3"></a>
### [吉林大学两团队实现 270K 以上高压超导](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬和黄晓丽两个团队分别独立在高压富氢化合物中观测到 270K 及以上超导转变，两项论文同期发表于《自然》，报道称这刷新了此前的超导转变温度纪录。刘广韬团队依据马琰铭的设计思路和刘寒雨的理论预测，制备出笼型 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上转变；黄晓丽团队则在立方结构 La-Sc-H 体系中确认了同样温区的超导，并通过氢氘同位素替换使转变温度降低约 72K，验证了氢原子振动在配对中的关键作用。上述结果均在高压条件下获得，并非常压超导。

telegram · zaihuapd · 12月17日 00:46

**「背景」** 富氢化合物被视为提高超导转变温度的重要路线：在高压下将氢原子压入笼状晶格，可利用氢原子高频振动产生的强电子—声子耦合来促成电子配对。此次《自然》论文中的 LaSc₂H₂₄ 超导转变出现在 195–268 GPa 的高压区间，表明该路线目前仍以极端高压为前提。

**「影响」** 对后续材料设计而言，约 72K 的同位素位移为按氢振动机制筛选更高转变温度的富氢化合物提供了直接约束；但两团队的结果都依赖高压，常压条件下的可行性尚未得到证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41586-026-11438-y">Evidence for superconductivity above 270 K in ... - Nature</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#materials science`, `#high-pressure physics`, `#research papers`, `#Nature`

---

<a id="item-tech-news-4"></a>
### [加拿大通过 Bill C-22，Windscribe 宣布退出](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Hacker News 上的一则帖子称，加拿大已通过 Bill C-22；加拿大公民自由协会（CCLA）等批评者认为，该法案允许政府在无需司法授权的情况下秘密命令任何数字服务——包括即时通讯应用、智能家居设备、笔记本电脑和手机——在产品中构建监控能力，并可要求其追踪每个人的位置、联系对象和应用使用情况，保存最长 6 个月。帖子还称，加拿大所有反对党均反对该法案，VPN 服务商 Windscribe 已宣布不遵守相关要求并撤出加拿大。上述监控权力及其影响主要来自帖子转述的批评方说法，而非独立的法律分析。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** Bill C-22 又被称为《合法访问法》（Lawful Access Act），其核心内容是要求电话和互联网服务商以及大型科技公司延长元数据保留时间，并维持可供政府访问私人数据的技术能力。据此前报道，该法案已在众议院通过，随后送交参议院审议。

**「对加拿大用户与本土服务商的影响」** Windscribe 已宣布不配合该法案并撤出加拿大；据 HyperSinc 报道，在加拿大注册的公司无法只把服务器搬到别处，还必须迁移法定注册地，因此依赖加拿大本土 VPN 的用户可能面临服务归属、服务器位置或法律管辖的变化。评论者预计该法案最严厉的部分会因《权利与自由宪章》第 8 条关于“免于不合理搜查或扣押”的保护而遭到司法挑战，但这一诉讼结果目前尚未发生。

**「社区讨论」** Windscribe 的 Yegor 在评论中表示，C-22 自 3 月提出后经众议院和参议院推进时几乎没有引起媒体和公众关注，人们直到为时已晚才警觉，并呼吁尽早关注政府立法。也有评论者认为强制服务商提供接入会把监听系统变成攻击面，并以 Salt Typhoon 利用美国 CALEA 系统为例；另一名评论者预计，法案最严厉的部分将面临加拿大《权利与自由宪章》第 8 条的司法挑战。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.junonews.com/p/what-you-should-know-about-carneys">What you should know about Carney’s surveillance plan</a></li>
<li><a href="https://id-times.com/news/canadians-are-running-out-of-time-to-oppose-bill-c-22/">Canadians Are Running Out Of Time To Oppose Bill C - 22 - ID Times</a></li>
<li><a href="https://hypersinc.com/article/canadas-tech-exodus-vpn-giants-join-signal-in-threatening-to-leave-1779447689375">Canada &#x27;s Tech Exodus: VPN Giants Join Signal in... — HyperSinc</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#technology policy`, `#civil liberties`, `#VPN`

---

<a id="item-tech-news-5"></a>
### [Redis 确认 26 个客户数据库的 8.4 MB 备份遭取走](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 已确认发生安全事件，26 个客户数据库的备份共 8.4 MB 被取走。现有信息只给出了备份受损范围和数据量，没有说明入侵的具体技术细节或进一步的影响范围。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「事故背景」** Redis 是广泛部署的内存数据库，客户数据库常以备份形式保存在云端或第三方服务中，因此备份访问权限和凭据管理是关键暴露面。Redis 官方说明将此次事件描述为 12 月 14 日影响其开发系统的事件，并称攻击者使用了被盗的 GitHub 令牌，使技术焦点落在开发与发布链路的凭据控制上。

**「影响与应对」** 受影响数据库的备份被取走，意味着泄露范围不限于线上查询返回的键值，而可能包含某一时刻的完整数据快照；这 26 家客户应按备份中可能存有的凭据、会话或业务数据已经外泄来处理，并轮换其中的密钥。此次外泄总量为 8.4 MB，也说明备份访问权限缺少对可读数据范围或数量的限制，使用托管 Redis 的团队需要复核其访问密钥的权限边界。

**「社区讨论」** 评论中，koolba 提出访问密钥除读写权限外还可能需要按可读取的数据量加以限制，并认为这种控制会更复杂；Lucasoato 则称赞此次披露的清晰和透明程度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>

</ul>
</details>

**标签**: `#Redis`, `#security incident`, `#data breach`, `#cloud security`, `#access control`

---

<a id="item-tech-news-6"></a>
### [谷歌推出 Gemini Live 1 与 Gemini Live Duplex 1 语音模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

谷歌推出 Gemini Live 1 和 Gemini Live Duplex 1 两款语音模型，分别面向生产环境语音代理和实时交互实验。Gemini Live 1 可在 Google AI Studio 和 Gemini API 中使用；Gemini Live Duplex 1 可在 AI Studio 中测试，并通过 WebRTC 和 WebSocket 接入 Live Interactions API，支持异步工具调用与 Google 搜索 grounding。谷歌同时提供了开发者文档、模型对比指南和定价信息。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「全双工与实时语音模型的差别」** 所谓全双工，是指模型可以边听边说，而不是像传统语音助手那样等用户说完再回答；Google 在官方博客中将 Gemini Live Duplex 1 称为其首个可在看、听的同时说话的全双工模型，定位是实时协作而非轮流问答，并通过 Live Interactions API 提供。第三方模型目录则把 Gemini Live 1 描述为面向生产环境的实时语音与视频对话模型，是早期 Gemini Live 代际的推荐升级选项。

**「影响」** 对构建语音代理的团队而言，Gemini Live 1 提供了在 Google AI Studio 和 Gemini API 中接入生产路径的选项；在正式部署前，应针对实际麦克风、扬声器和较长会话验证实时延迟与回声反馈表现。

**「社区反馈」** 在 Hacker News 评论中，有试用者报告 Gemini Live Duplex 1 对话数分钟后，AI Studio 音频开始滞后而文本转录仍保持最新；另有用户称在未戴耳机且音量最大时，Gemini Live 1 会与自己的声音互动，并称模型无法隔离自身语音。也有试用者表示 Gemini Live 1 初步体验良好，但这些均是个别试用反馈，并非系统性测试结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://theresanaiforthat.com/model/gemini-live-1/">Gemini Live 1 | AI Model | There&#x27;s An AI For That</a></li>

</ul>
</details>

**标签**: `#voice-ai`, `#realtime-api`, `#gemini`, `#llm-agents`, `#model-release`

---

<a id="item-tech-news-7"></a>
### [谷歌推出网络安全模型 Gemini Titanium，访问需审核](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

谷歌发布网络安全模型 Gemini Titanium，宣称在网络防御方面具备业界领先性能。该模型通过 Fairwind Program 新增的 Fairwind Beacon 层级，仅向经过额外审查的获批合作伙伴开放；谷歌表示已开始在部分内部团队部署，并与 Wiz、Mandiant 及谷歌安全运营团队开展测试。谷歌还称，在早期测试中，五组安全研究人员于 48 小时内发现并报告了 100 多个零日漏洞，相关发现正按负责任披露流程处理；上述性能与测试结果均来自谷歌方面的披露。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「Fairwind 计划的受限访问层级」** Fairwind Program 是 Google 面向防御者提供 Gemini 网络模型的受限访问计划，申请者需经过审核，模型也会配套专门保障措施。Gemini Titanium 所在的 Fairwind Beacon 是在该计划内单独划出的治理更严格层级，要求额外审查，并明确覆盖恶意软件与二进制逆向工程及专门安全测试等用途。

**「准入限制决定实际可用范围」** 对多数用户而言，最直接的影响是准入门槛：Gemini Titanium 只通过 Fairwind Program 新增的 Fairwind Beacon 层级开放，该层级要求额外审查和安全控制，外部报道称目前主要面向经过审查的关键基础设施与政府合作伙伴。因此，未获批准的团队和企业无法直接调用这个防御模型，即便其自身系统同样面临安全需求。

**「社区讨论」** 有评论者质疑这类网络安全模型普遍设有申请与审查门槛，担心其只面向大型企业、情报机构或执法部门，并追问小型创业团队及非企业开发者如何获得日常可用场景；也有人认为将逆向工程视为比渗透测试更危险并不合理，因为防御方需要快速解析恶意脚本和可执行文件。这些均为评论者个人观点，讨论并未形成共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models for Defenders ...</a></li>
<li><a href="https://www.unite.ai/google-restricts-gemini-titanium-access-to-vetted-cyber-defenders/">Google Restricts Gemini Titanium Access to Vetted Cyber Defenders</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Gemini`, `#cybersecurity`, `#model access`, `#Google`

---

<a id="item-tech-news-8"></a>
### [美国四州总检察长起诉中美 AI 公司，寻求强制安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长周三在罗德岛联邦地区法院起诉 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及阿里巴巴、DeepSeek、月之暗面、智谱，指控这些公司在竞争开发更先进模型时未妥善处理既有安全问题。四州请求法院强制实施独立安全监管、认定公司须为模型造成的损害担责并保护举报人；他们还申请初步禁令，要求在美国公司“证明其系统足够安全”前，禁止其训练或发布前沿模型。现有摘要未提供案号、起诉书具体内容或涉事公司回应。

telegram · zaihuapd · 12月16日 15:33

**「诉讼背景」** 初步禁令是法院在案件审理期间作出的临时性命令，并非对实体争议的最终裁决；四州此次请求的正是这种在诉讼期间暂停美国公司训练或发布前沿模型的救济。据《卫报》报道，四州总检察长在罗德岛联邦地区法院提起诉讼，且不寻求金钱赔偿，相关主张仍待法院审理。

**「潜在影响」** 若法院批准初步禁令，被点名的美国 AI 公司可能在前沿模型的训练和发布安排上面临直接合规限制；四州同时寻求的独立监管和损害责任主张，也可能影响相关企业的安全披露、内部举报与风险控制做法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety">Four states sue US and Chinese AI giants in demand for safety ...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#AI industry`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [苹果与美光达成 85 亿美元内存供应协议](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 8.0/10

据 MacRumors 报道，苹果与美光已同意达成一项 85 亿美元协议，由美光从 2028 年起在弗吉尼亚州马纳萨斯工厂生产用于移动设备的低功耗内存 LPDDR5X，供应苹果未来的 5G 调制解调器，生产预计持续至下个十年。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 美光与苹果此前已有长期合作关系，双方称此次协议是对这一合作的扩展，其中美光位于弗吉尼亚州马纳萨斯工厂的内存产品将配套苹果自研的 5G 蜂窝调制解调器。

**「影响」** 美光将额外投入至少 10 亿美元扩建该工厂，使其在弗吉尼亚州的投资总额超过 35 亿美元，项目预计支持逾 3100 个岗位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://investors.micron.com/news/press-release/2026/Micron-and-Apple-Expand-Partnership-with-American-made-Memory/default.aspx">Micron Technology, Inc. - Micron and Apple Expand Partnership ...</a></li>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American‑made memory</a></li>

</ul>
</details>

**标签**: `#Apple`, `#Micron`, `#semiconductors`, `#US manufacturing`, `#supply agreements`

---