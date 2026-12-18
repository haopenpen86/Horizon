---
layout: default
title: "Horizon Summary: 2026-12-18 (ZH)"
date: 2026-12-18
lang: zh
---

> 从 43 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Mistral 5 Nano 与 Flash 发布：基准提升但未达前沿](#item-tech-news-1) ⭐️ 8.0/10
2. [Keycloak 曝认证绕过与账户接管漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Go 1.28 发布候选版：vetfiles 与 gofmt 调整](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux kTLS“Dirty Wrap”漏洞可本地提权至 root](#item-tech-news-4) ⭐️ 8.0/10
5. [1Password 自动填充被指泄露姓名、邮箱和部分卡号](#item-tech-news-5) ⭐️ 7.0/10
6. [Magnolia 推出免费欧洲运营后量子 CA](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 公布 Claude Conjectures 科研猜想资助计划](#item-tech-news-7) ⭐️ 7.0/10
8. [PHP 旧字符集绕过 Shell 转义致命令注入](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenCode v2.6.0 用 Rust 原生 Rune 替换 Electron](#item-tech-news-9) ⭐️ 7.0/10
10. [AMD 披露 Radeon vBIOS 漏洞，RX 5000/6000 无修复](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [互联网没有变糟，只是你老了](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [欧盟因成瘾性设计对 TikTok 罚款 19.1 亿欧元](#item-finance-news-1) ⭐️ 8.0/10
2. [美参议院通过网联汽车安全法案修正版，拟限制中国车企进入美国市场至 2042 年](#item-finance-news-2) ⭐️ 7.0/10
3. [快手因未审查 3740 家餐饮店铺资质被罚没 4.17 亿元](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Mistral 5 Nano 与 Flash 发布：基准提升但未达前沿](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral 发布了 Mistral 5 Nano 和 Flash 两款模型，社区讨论主要围绕其基准成绩、参数效率和竞争位置。评论者报告，Flash 在一项数据分析测试中答对 43 题中的 41 题并进入该测试的帕累托前沿，Nano 在 AA 网络安全指数上得分 64，且可在 DGX Spark 或 Strix Halo 上以 5 至 6 位量化本地运行。多位评论者认为这代模型在参数效率上较前代有明显突破，但整体仍距帕累托前沿较远；上述数字来自社区评论，不能视为独立验证的结果。

hackernews · terramex · 12月17日 18:33 · [社区讨论](https://news.ycombinator.com/item?id=50940325)

**「背景」** Mistral 5 系列的两个型号均以开放权重形式发布，并支持 100 万 token 上下文；公开规格显示，Flash 为 4221 亿总参数、241 亿激活参数，Nano 为 952 亿总参数、67 亿激活参数，这种“大总参数、小激活参数”的设计是其参数效率讨论的基础。Mistral 还宣称，950 亿参数的 Nano 性能超过较早的 Mistral Large 4，且运行速度达到后者的 15 倍以上，为衡量此次发布的提升提供了参照。

**「对开源模型选型的影响」** 对于需要在非中国产开源权重模型中做选型的团队，Mistral 5 Flash 已成为可直接纳入候选的选项：Artificial Analysis 给出的智能指数为 40，在其统计的开源权重模型中仅低于 DeepSeek V4.1 Flash 1214 和 Kimi K3.1 Pro。

**「社区讨论」** SwellJoe 认为 Nano 的网络安全表现使其适合在每次提交时执行常驻安全扫描，并可在相对普通的硬件上本地部署；chriddyp 称 Flash 在数据分析测试中略优于同价位的 Haiku 5.5、DeepSeek V4.1 Flash 和 Muse Ember 1.1。ttul 则指出，尽管 Mistral 在参数效率上取得突破，gpt-6.2-sol 完成相同基准所需输出 token 少约 65%，即便每输出 token 价格高 16.7 倍，单基准成本也只高约 22%，因此 Mistral 5 仍明显落后于帕累托前沿；bsboxe 也提醒基准成绩未必反映实际使用。

<details><summary>参考链接</summary>
<ul>
<li>Mistral 5 Flash and Nano: Specs, Benchmarks, License | CellCog</li>
<li>Mistral releases open-weight Mistral 5 Flash and Nano with 1M-token context | MLQ.ai</li>
<li>Mistral 5. Nano and Flash</li>
<li>Mistral 5 Flash scores 40 on the Intelligence Index, the leading open weights model developed outside China | Artificial Analysis</li>

</ul>
</details>

**标签**: `#Mistral`, `#LLMs`, `#model release`, `#benchmarks`, `#parameter efficiency`

---

<a id="item-tech-news-2"></a>
### [Keycloak 曝认证绕过与账户接管漏洞](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

Keycloak 被报告存在认证绕过与账户接管漏洞，编号为 CVE-2026-127227，影响将其用作身份提供方的部署。现有材料没有列出受影响版本、修复版本或完整触发条件；社区评论称该问题可能涉及 passkey 和联合登录，并可能让攻击者切换到其他账户，但无法从所给公告内容核实具体范围。管理员在升级前应确认自身版本和所用登录方式，并留意 CERT-EU 公告的后续更新。

hackernews · mahmoudimus · 12月17日 20:44 · [社区讨论](https://news.ycombinator.com/item?id=50942394)

**「身份代理与 post-broker 登录状态」** Keycloak 支持通过外部身份提供商完成登录，这一机制称为身份代理（identity brokering）；用户经外部 IdP 验证后，Keycloak 会保存并校验一个 post-broker 登录完成状态，以衔接后续的本地会话。Red Hat 的 CVE 记录将 CVE-2026-127227 描述为身份代理中“可重复使用的 post-broker 登录完成状态”问题，归类为 CWE-841（行为工作流执行不当），Keycloak 的 GitHub issue 也以 26.8.2 的 post-broker 登录标志为题跟踪该问题。

**「影响与处置」** 受影响的 Keycloak 部署应升级到包含修复的支持版本；若无法立即升级，应按公告评估是否存在可用缓解措施。鉴于该漏洞涉及认证绕过和账户接管，未修复实例的登录流程会继续暴露在风险中。

**「社区讨论」** 有用户报告从较旧版本升级时，过大的 EVENT\_ENTITY 表会阻塞索引创建并锁住数据库，建议先清理事件表并设置过期策略；也有人认为 Keycloak 功能繁多，复杂度和攻击面随之增大，使近期反复出现的安全问题更难向客户解释。另有评论者对 passkey 与联合登录是否都受影响以及严重性评级提出疑问，这些判断仍需完整公告确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE - 2026 - 127227 - Red Hat Customer Portal</a></li>
<li><a href="https://github.com/keycloak/keycloak/issues/56244">[ CVE - 2026 - 127227 ] Account takeover in 26.8.2: post-broker login flag...</a></li>
<li>CVE-2026-127227 - Red Hat Customer Portal</li>
<li>CERT-EU - Critical Vulnerability in Keycloak</li>

</ul>
</details>

**标签**: `#Keycloak`, `#security vulnerability`, `#authentication`, `#account takeover`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Go 1.28 发布候选版：vetfiles 与 gofmt 调整](https://go.dev/doc/go1.28) ⭐️ 8.0/10

Go 1.28 已进入发布候选（RC）阶段，目前还不是正式版。该版本的工具链有两项值得注意的变化：引入 vetfiles，使 vet 分析器可以共享；同时 gofmt 和 go fmt 不再把文档注释中的 ASCII 引号序列（&\#x27;&\#x27;、\`\`）改写为 Unicode 引号。分析摘要称这是一个较大的版本，但除上述工具变化外没有展开更多功能细节。

hackernews · typical182 · 12月17日 17:08 · [社区讨论](https://news.ycombinator.com/item?id=50938897)

**「背景」** Go 的文档注释并不只是给人看的文本：标准的 go/doc 与 go/doc/comment 包会从中提取文档并生成格式化输出，go doc 等工具也依赖这一机制，而 gofmt 会对文档注释做规范化重排。此前 gofmt 会把文档注释里的 ASCII 引号序列（如 &\#x27;&\#x27; 和 \`\`）改写成 Unicode 引号，因此 Go 1.28 取消这一改写会直接影响既有注释的格式化结果。

**「影响」** 对 Go 库作者而言，vetfiles 提供了一种随库分发 vet 分析器的途径，使用户不必为单项静态检查维护额外的二进制或重复配置 lint 步骤；依赖文档注释中 ASCII 引号原样保留的项目，也可减少 gofmt 带来的格式化差异。

**「社区讨论」** 评论中，Groxx 认为 vetfiles 填补了库可用性缺口，使 Analysis 框架真正便于共享，而不必围绕每次检查构建独立二进制；cherryteastain 则质疑新的初始化语法，认为它类似 C++ 初始化机制的复杂化。另有用户称赞 Go 的并发模型，以及较快的构建和测试速度对代理式工程有帮助。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/doc/comment">Go Doc Comments - The Go Programming Language</a></li>

</ul>
</details>

**标签**: `#Go`, `#programming languages`, `#release candidate`, `#toolchain`, `#static analysis`

---

<a id="item-tech-news-4"></a>
### [Linux kTLS“Dirty Wrap”漏洞可本地提权至 root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

安全研究员 Juan Agustin Niccolini 公开了 Linux 内核 TLS 子系统（kTLS）漏洞“Dirty Wrap”（CVE-2026-145930）的利用代码，本地普通用户可修改页缓存中的只读文件并提权至 root。该漏洞波及 Linux v4.20 至 v7.4-rc6 的未修复版本及部分向后移植内核（如 RHEL 8.10），受影响系统包括 RHEL、AlmaLinux、Rocky、Oracle 和 CloudLinux 8–10、Debian 12/13 以及 Ubuntu 24.04，并已在 6 个主要发行版系列的默认配置下验证成功。RHEL/CentOS 6、7 不受影响；Ubuntu 26.04 因默认限制加载 tls 模块通常难以利用。漏洞无法直接远程利用，但需要本机代码执行权限和已加载的 tls 模块，若宿主机加载该模块，还存在从默认 Docker 容器逃逸的风险。

telegram · zaihuapd · 12月17日 03:32

**「背景」** kTLS 是 Linux 内核中的 TLS 子系统：程序可为某个 TCP 套接字启用 kTLS，把 TLS 加密交由内核完成，并向内核提供密钥。此次编号 CVE-2026-145930 的“Dirty Wrap”漏洞就位于这一子系统中，研究者已在 oss-security 邮件列表公开披露。

**「缓解措施与兼容性取舍」** 受影响发行版的管理员需要在更新修复内核与禁用 tls 模块之间做选择：两种路径都能阻断利用，但禁用模块会使依赖 kTLS 加速的 TLS 工作负载失去该能力。此外，若攻击者已获得本机代码执行权限且宿主机加载了 tls 模块，默认 Docker 容器中的进程也可能借此逃逸到宿主机，因此运行容器的多租户主机应优先打补丁而非仅依赖容器隔离。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE - 2026 - 145930 &quot; Dirty Wrap &quot;: Linux privilege...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap : any user becomes root through kTLS</a></li>
<li><a href="https://computingforgeeks.com/dirty-wrap-cve-2026-145930/">Dirty Wrap CVE-2026-145930: Check and Patch the Linux kTLS ...</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27;Dirty Wrap&#x27; Exploit Lets Unprivileged Users Gain ...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#privilege escalation`, `#kTLS`, `#CVE`

---

<a id="item-tech-news-5"></a>
### [1Password 自动填充被指泄露姓名、邮箱和部分卡号](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

安全厂商 Terra Security 的博客称，1Password 的浏览器自动填充功能会泄露姓名、电子邮箱和部分银行卡号等个人及支付信息。该报道未说明受影响版本、是否已修复或 1Password 的回应，也未明确问题是否适用于所有浏览器；其演示页面注明检查仅在 Chrome、Edge、Brave 等 Chromium 浏览器中运行。在受影响范围和触发机制得到确认前，用户无法仅凭现有公开信息判断自己是否暴露。

hackernews · mkmk · 12月17日 17:43 · [社区讨论](https://news.ycombinator.com/item?id=50939439)

**「背景」** 1Password 提供浏览器扩展，用户可在不打开桌面应用的情况下自动填充登录信息、一次性验证码和信用卡数据。扩展需要读取保险库中的已保存条目并与网页表单交互，因此浏览器扩展权限和浏览器自身的隔离机制共同构成这类自动填充功能的安全边界。

**「影响与应对」** 由于该问题可在保险库解锁期间被网页利用，仍开启默认邮箱和用户名建议的用户除更新外，还需手动关闭该选项才能阻止邮箱泄露；名称和卡号泄露已分别在 8.12.50.20 和 8.12.48.25 中修复。

**「社区讨论」** 评论者对责任归属看法不一：有人主张弃用浏览器扩展、改用原生自动填充，认为把密码管理器注入不受信任的沙箱本身就是风险；也有人认为 1Password 从调用原生程序转为让整个密码库驻留扩展，是 Manifest V2 弃用所迫，并称这更像浏览器安全模型的问题而非 1Password 独有。另有读者追问是否所有浏览器都受影响，因为演示页只检查 Chromium 浏览器，还有人回忆 Bitwarden 也曾在保险库打开时出现类似泄露，并建议用自动锁定和剪贴板清空来缓解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://1password.com/downloads/browser-extension">Browser Password Manager: Download | 1 Password</a></li>
<li><a href="https://tldr.tech/story/f57d45b8-e9ac-4c21-89b5-d1a140505e74">1Password Autofill Leaked Name, Email &amp; Card Digits | TLDR</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#password-managers`, `#browser-extensions`, `#autofill`, `#privacy`

---

<a id="item-tech-news-6"></a>
### [Magnolia 推出免费欧洲运营后量子 CA](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia 宣布推出一个免费的、在欧洲运营的后量子证书颁发机构（CA）。当前可见材料没有说明其采用的具体签名算法、根证书信任计划、支持的域名范围或正式可用时间，因此目前只能确认其定位以及免费、欧洲运营这两项公开主张。项目能否用于实际 TLS 部署，还取决于浏览器和客户端是否信任其根证书并支持相应的签发流程。

hackernews · toomuchtodo · 12月17日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50942178)

**「背景」** 现有 Web PKI 主要依赖 RSA 和 ECC 等公钥算法，面向未来量子计算威胁的后量子 CA 旨在改用抗量子签名方案签发证书。评论中提到的 Merkle Tree Certificates（MTC）与 ACME 是批量签发和自动化的相关概念，但这些讨论并未构成 Magnolia 已公开的技术规格。

**「影响」** 对希望提前测试后量子 TLS 的网站运营者而言，免费 CA 可降低试点证书成本，但真正上线仍受根证书是否进入主流信任存储、客户端是否支持所用后量子签名算法以及 ACME 流程如何适配等条件约束；项目当前未公布这些兼容性细节。

**「社区讨论」** 评论者 DoctorOetker 提醒，“后量子”通常只表示目前没有公开的经典或量子攻击，并不等于已证明量子计算没有优势；mrojas7 则追问，若证书按 Merkle 树批量签发，ACME 客户端是否必须轮询到下一个树头发布才能取得证书。phillipseamore 建议让 ccTLD 运营者以中间证书的方式参与签发，以分散负载并增强主权与韧性，另有评论者对参与团队的资历表示肯定。

**标签**: `#post-quantum cryptography`, `#public key infrastructure`, `#Merkle Tree Certificates`, `#ACME`, `#European digital sovereignty`

---

<a id="item-tech-news-7"></a>
### [Anthropic 公布 Claude Conjectures 科研猜想资助计划](https://www.anthropic.com/conjectures) ⭐️ 7.0/10

Anthropic 公布 Claude Conjectures 计划，将 Claude 生成的科研猜想与学术验证资助配对，面向需要经费检验这些假设的研究者。由于所给条目没有官方页面正文，目前只能确认该计划的定位；评论中引用的条款称，每条猜想可获得 12 万美元现金和 10 万美元 Claude 额度，但尚无独立证据表明这些猜想已经过实验验证。

hackernews · acossta · 12月17日 17:05 · [社区讨论](https://news.ycombinator.com/item?id=50938868)

**「项目背景」** Claude Conjectures 依托 Anthropic 的「AI for Science」计划运作，本次资助中的 Claude 使用额度也通过该计划发放。据路透社报道，Anthropic 同时上线了这一公开目录，其中收录了数百条由 AI 筛选出的生物学研究候选方向。根据项目页面，学术机构与非营利机构的研究者可以从每条尚在接受申请的条目页面提交申请；每个获选项目可得到 12 万美元的初始现金资助（其中最多 2 万美元用于间接成本），外加 10 万美元的 Claude 额度。

**「对申请实验室的实际影响」** Nature 报道称，Anthropic 为每条猜想提供 12 万美元现金和 10 万美元 Claude 额度，总额达 1 亿美元，接受资助的外部研究者保留自己研究结果的所有权。由于验证这类生物实验必须在真实的湿实验室里完成，准备申请的实验室需要据此核算这笔现金能否覆盖耗材和实验开销，再决定是否投入。

**「社区讨论」** 评论主要质疑该计划的执行瓶颈与激励结构：skybrian 认为数据中心无法完成生物实验，真正的限制在外部实验室；6thbit 担心资助可能被用来为 Anthropic 的模型能力提供学术背书；rbartelme 则引用每项猜想的资助额度，认为其不足以覆盖湿实验室的耗材成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://www.reuters.com/science/anthropic-offers-scientists-up-100-million-grants-test-biology-conjectures-2026-12-17/">Anthropic offers scientists up to $100 million in grants to ...</a></li>
<li><a href="https://conjectures.claude.com/about">About Claude Conjectures</a></li>
<li>Anthropic releases hundreds of AI biology ‘conjectures’ — and offers $100 million for testing them | Nature</li>

</ul>
</details>

**标签**: `#AI for science`, `#Anthropic Claude`, `#scientific discovery`, `#research funding`, `#AI-generated hypotheses`

---

<a id="item-tech-news-8"></a>
### [PHP 旧字符集绕过 Shell 转义致命令注入](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 7.0/10

PHP 项目发布安全公告，披露 CVE-2026-128988：在旧字符集场景下，Shell 转义机制可能被绕过，进而导致命令注入。该问题影响依赖 PHP Shell 转义处理命令参数的环境，但现有材料未提供具体受影响版本、修复版本或完整利用条件。

hackernews · petecooper · 12月17日 14:22 · [社区讨论](https://news.ycombinator.com/item?id=50936130)

**「背景」** PHP 的 shell 转义函数需要与进程 locale 及实际解析命令的 shell 使用一致的字符集。Red Hat 对该漏洞的说明指出，当进程 locale 采用 GBK、GB18030 等多字节字符集，或 shell 解析命令行所用字符集与 PHP 不同，PHP 可能无法转义字节值落在多字节字符内部的 shell 元字符。

**「影响」** 对仍使用旧字符集的 PHP 部署而言，不能假定 Shell 转义能够安全处理不可信参数；相关维护者需要确认自身配置是否满足公告所述条件，并采取隔离或迁移等缓解措施。

**「社区讨论」** 评论区中，numpad0 指出旧编码在 2026 年仍存在于直接处理 CJK 字符串的二进制程序和运行时中，因此不能假定非 UTF-8 环境已经消失；cpriest 则报告更新 6 台服务器约用了 5 分钟，认为修补成本不高。knuckleheads 注意到该漏洞有 7 名看似互不相关的报告者，并推测可能由自动化模型发现，但这只是个人猜测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-128988">CVE-2026-128988 - Red Hat Customer Portal</a></li>

</ul>
</details>

**标签**: `#PHP`, `#security vulnerability`, `#command injection`, `#character encoding`, `#open source`

---

<a id="item-tech-news-9"></a>
### [OpenCode v2.6.0 用 Rust 原生 Rune 替换 Electron](https://opencode.ai/changelog/v2.6.0) ⭐️ 7.0/10

OpenCode 在 v2.6.0 变更日志中宣布，桌面端与 Web 端转向基于 Rust 的原生实现 Rune，取代此前的 Electron 方案。社区评论引用的 Windows 热启动对比数据显示，首次绘制从 556 ms 降至 38.1 ms（约 14.6 倍），输入就绪从 597 ms 降至 40.0 ms（约 14.9 倍）；评论者据此表示，未找到支持“100 倍提速”说法的证据。上述数字仅覆盖 Windows 热启动场景，且来自社区引用的 PR，并非独立基准测试。

hackernews · wondersky · 12月17日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=50936753)

**「背景」** OpenCode 桌面端此前基于 Electron 构建，而 Electron 依赖内置 Chromium 来渲染界面。v2.6.0 改用的 Rune 是该项目用 Rust 从零重写的桌面实现，据其仓库介绍，可原生运行于 macOS、Windows 和 Linux，并能在浏览器中通过 WebGPU 提供同一应用。

**「影响」** 已使用 OpenCode 桌面端的用户在 Windows 热启动下可能看到明显更快的首帧和输入就绪，但这些数据不能直接推断冷启动、macOS 或 Linux 的表现。

**「社区讨论」** 有评论者欢迎减少内存占用的方向，另有开发者以自身 Rust 项目为例指出编译速度慢、磁盘占用高，并称增加缓存会进一步推高磁盘需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anomalyco/opencode-rune">GitHub - anomalyco/opencode-rune: OpenCode (Rune) desktop ...</a></li>

</ul>
</details>

**标签**: `#Rust`, `#Electron`, `#desktop applications`, `#AI coding tools`, `#performance`

---

<a id="item-tech-news-10"></a>
### [AMD 披露 Radeon vBIOS 漏洞，RX 5000/6000 无修复](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 7.0/10

AMD 于 2026 年 12 月 8 日发布两份安全公告，披露 Radeon 显卡 vBIOS 等固件漏洞。其中最严重的 CVE-2023-20502 按 CVSS 4.0 评分为 8.5，利用主要需要本地访问权限。AMD 表示，RX 5000 和 RX 6000 系列因硬件限制无法更新固件，没有修复计划；RX 7000 系列已有修复固件，RX 9000 系列不受影响。现有材料未说明具体利用方式或受影响固件版本。

telegram · zaihuapd · 12月17日 15:02

**「vBIOS 与固件修复前提」** vBIOS 是固化在显卡上的底层固件，负责在操作系统加载驱动前初始化 GPU。与可通过驱动或系统补丁修复的软件漏洞不同，vBIOS 漏洞通常需要厂商发布并刷新新的固件镜像；AMD 的安全公告页也把 RX 5000 系列上的 CVE-2023-20502 标注为“No fix planned”。

**「修复路径与暴露风险」** 对于 RX 7000 系列用户，修复需要安装 AMD 固件更新工具或显卡厂商（AIB）提供的更新；RX 5000 和 RX 6000 系列则没有厂商固件修复路径，仍将处于未修补状态。由于相关漏洞的利用需要本地特权访问，风险主要限于攻击者已取得本地高权限的场景。

<details><summary>参考链接</summary>
<ul>
<li>AMD Video BIOS Vulnerabilities</li>
<li>Generations of AMD Radeon GPUs have a potentially nasty vBIOS vulnerability but only a handful of cards will actually get a fix for it | PC Gamer</li>
<li>AMD discloses Radeon RX 7000 vBIOS security flaws, leaves RX 5000 and RX 6000 unpatched</li>

</ul>
</details>

**标签**: `#GPU security`, `#AMD Radeon`, `#vBIOS vulnerability`, `#firmware updates`, `#CVE-2023-20502`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [互联网没有变糟，只是你老了](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 5.0/10

rss · Sean Goedecke · 12月18日 00:00

**「背景」** 作者从 xkcd 漫画《Internet Friends》引发的怀旧潮谈起，质疑“2005 年前的论坛与 IRC 互联网更好”的失落叙事。

**「方案」** 他认为，那种新鲜感、空闲时间和对圈内梗的痴迷，更像青少年阶段的特质，而非旧互联网独有的属性；回忆中的初恋、怪朋友和新思想都是正常成长体验，只是载体从 phpBB、IRC 换成 Reddit、YouTube，再到 Discord、Twitch。怀旧的危险在于美化过去的排他文化：当时“互联网上没有女孩”既是常见说法也是自我实现的预言，小圈子靠守门维持并滋生蔑视文化，被排除者只能自认倒霉。他指出旧互联网并未消失，4chan 自 2003 年以来基本未变，仍提供匿名小圈子和严格亚文化，但多数人不愿靠近其中的倒退倾向和辱骂风险，且别处讨论质量更好。针对“如今更难找到小众社区”或“被算法信息流支配”的说法，他认为 Discord、小型 subreddit、Bluesky 等让发现小社区前所未有地容易，自己不再投入只是兴趣转移。作者承认怀旧情绪可以理解，但认为真正该做的不是哀叹失去，而是保持童真般的好奇心，而非打造 PGP 签名、密码学信任的社交平台。

**「启示」** 在作者看来，对旧互联网的怀念本质上是对青春期初次体验世界的怀念，而非对某种更优平台形态的怀念；与其用技术重建被美化的过去，不如让好奇心延续下去。

**标签**: `#internet-culture`, `#online-communities`, `#nostalgia`, `#moderation`, `#gatekeeping`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [欧盟因成瘾性设计对 TikTok 罚款 19.1 亿欧元](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 8.0/10

欧盟委员会 12 月 17 日依据《数字服务法案》对 TikTok 处以 19.1 亿欧元罚款，指其无限滚动、自动播放和个性化推荐等“成瘾性设计”对未成年人等用户构成风险且缓解不足，这是该法案生效以来最高罚款。欧委会要求 TikTok 在 2027 年 5 月底前提交整改计划；TikTok 称该决定出于政治动机而非客观证据，并表示将上诉。

telegram · zaihuapd · 12月17日 14:32

**「背景」** 《数字服务法案》是欧盟约束大型网络平台的法规，要求其评估并减轻服务风险，欧委会可对措施不足的平台处以罚款。

**标签**: `#EU Digital Services Act`, `#TikTok`, `#regulatory fine`, `#platform design`, `#minor protection`

---

<a id="item-finance-news-2"></a>
### [美参议院通过网联汽车安全法案修正版，拟限制中国车企进入美国市场至 2042 年](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

美国参议院 12 月 16 日一致通过《2026 年网联汽车安全法案》修正版，拟禁止中国、俄罗斯、伊朗和朝鲜车企的整车在美进口、销售或制造至至少 2042 年，并对网联汽车通信软硬件分阶段设限；修正版将中资持股适用门槛定为 2029 年前 25%、2030 年起 20%。该法案尚未成法，已退回众议院重新表决并需总统签署，中国外交部发言人郭嘉昆 17 日敦促美方停止泛化国家安全概念、停止将经贸问题政治化，并表示将坚决维护中国企业正当合法权益。

telegram · zaihuapd · 12月17日 07:50

**「背景」** 该法案由两党议员共同推动，参议院版本编号为 S.4429，众议院有配套法案 H.R.8730；此前披露的妥协文本曾将中资持股门槛设为 2029 年前 20%、2030 年起 15%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnii.com.cn/qc/202612/t20261207_773139.html">美国国会拟立法长期封堵中国网联汽车 中方回应：停止将经贸问题政治化...</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#auto industry`, `#connected vehicles`, `#regulation`, `#foreign ministry`

---

<a id="item-finance-news-3"></a>
### [快手因未审查 3740 家餐饮店铺资质被罚没 4.17 亿元](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 7.0/10

市场监管总局称，快手因对 3740 家入网餐饮店铺未依法履行资质审查义务，被责令暂停新增网络餐饮外卖店铺业务 3 个月，并被罚没合计 4.17 亿元。

telegram · zaihuapd · 12月17日 10:30

**「背景」** 所谓“幽灵外卖”，是指无资质、无固定场所的经营者靠资质造假、套用许可、虚构地址，在外卖平台伪装成正规商家；今年 4 月，市场监管总局已就同类问题对拼多多、美团、京东等 7 家平台罚没合计 35.97 亿元，并出台新规要求平台以实地核查等方式对商家资质进行实质审查。

**「影响」** 在暂停新增店铺的 3 个月内，计划入驻快手的餐饮商家无法新增上线，涉案的 3740 家店铺则已被全部下架。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260226A076WW00">如何整治“幽灵外卖”？市场监管总局详解网络餐饮新规_腾讯新闻</a></li>
<li><a href="https://www.cfsn.cn/news/detail/22/345590.html">平台“幽灵外卖”案深度解读——35.97亿罚单背后的法律适用与执法要点</a></li>

</ul>
</details>

**标签**: `#平台监管`, `#食品安全`, `#行政处罚`, `#快手`, `#外卖行业`

---