---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 46 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [SGLang 发布 v1.0.0：升级规则收紧并引入 Rust 服务栈](#item-tech-news-1) ⭐️ 8.0/10
2. [Weavon 展示 9.3 MB Rust 版 Pandoc 替代品](#item-tech-news-2) ⭐️ 8.0/10
3. [eMudhra 证书 d=4 弱私钥调查复盘](#item-tech-news-3) ⭐️ 8.0/10
4. [报告称美国银行向 Reddit 和 X 发送可反推的 SSN 哈希](#item-tech-news-4) ⭐️ 8.0/10
5. [亚马逊拟对外销售 Trainium3，SemiAnalysis 称其每美元性能胜 GB300](#item-tech-news-5) ⭐️ 8.0/10
6. [AI 是否重现 NSA 可能早知的椭圆曲线攻击？](#item-tech-news-6) ⭐️ 7.0/10
7. [生成式 AI 之后的智力债务](#item-tech-news-7) ⭐️ 7.0/10
8. [无线程操作系统：以 Actor 模型取代线程的 dbgOS 设计](#item-tech-news-8) ⭐️ 7.0/10
9. [Tarides 提出 Wax：更友好的 WebAssembly 文本语法](#item-tech-news-9) ⭐️ 7.0/10
10. [千问开源 Qwen4-35B-A3B 多模态模型](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic 公测 Terraform provider，可用代码管理 Claude 智能体与工作区](#item-tech-news-11) ⭐️ 7.0/10
12. [Chrome 计划 2027 年停信 ECDSA P-256 CA 密钥](#item-tech-news-12) ⭐️ 7.0/10

**科技博客**
1. [Qwen4-35B-A3B 的 vLLM 首日支持与优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学并非依赖暴力搜索](#item-tech-blog-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang 发布 v1.0.0：升级规则收紧并引入 Rust 服务栈](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang 发布 v1.0.0，开始 1.x 系列并收紧从 0.5 升级的兼容规则：0.5 中被调整或忽略的设置现在会在启动或请求时被拒绝，已弃用选项被移除，管理路由需要单独的 \`--admin-api-key\`，升级可能需要修改启动命令。新版本用 sgl-router 0.1.0 取代 sgl-model-gateway，并提供默认关闭的实验性 Rust 前端服务器 \`sglang-server\`，覆盖几乎全部 HTTP API。发布说明称，在 GB300 上 DeepSeek-V4.1-Flash PD 的每 GPU 吞吐最高提升 59%，长共享前缀下首 token 最快提前 49%；同时新增 12 个模型和 Cambricon MLU 支持，并可通过 Paged Experts 在单张 16 GB RTX 5070 Ti 加 62 GB 内存上运行 DeepSeek-V4-Flash。

github · Fridge003 · 12月4日 22:25

**「背景」** 在 1.0 之前，SGLang 的能力主要通过 0.5 系列迭代积累；该系列中部分选项被标记为废弃，而一些无法支持的配置只会被调整或忽略并给出警告。1.0 将这些积累收束为 1.x 的起点，并明确后续兼容规则：无法支持的设置应被拒绝，废弃接口需先警告再移除，实验特性必须标注。

**「升级影响」** 升级前需要先改启动命令：0.5 期间弃用的 flag、取值和环境变量在 1.0 中已移除，使用时会直接导致启动失败并提示替代项；只配置 --api-key 的部署也不再有管理路由权限，必须额外提供 --admin-api-key。使用旧 sgl-model-gateway 的部署需迁移到替代它的 sgl-router 0.1.0（已上 PyPI 与 Docker Hub，官方镜像自带）；同时 FA3 与 FlashMLA 拆成独立 wheel（sgl-fa3、sgl-flash-mla），flash-attn-4 不再默认安装，依赖默认安装获得这些内核的环境需要补装。

**标签**: `#SGLang`, `#LLM serving`, `#major release`, `#Rust`, `#inference performance`

---

<a id="item-tech-news-2"></a>
### [Weavon 展示 9.3 MB Rust 版 Pandoc 替代品](https://github.com/weavon/weavon) ⭐️ 8.0/10

Weavon 作者在 Show HN 介绍了这一自称可直接替换 Pandoc 3.13 的 safe Rust 实现：macOS ARM64 上是 9.3 MB 的 stripped 单二进制，支持 52 种输入和 77 种输出格式，并在 65,937 个 Pandoc 基线测试中匹配 65,891 个（99.93%），其余 46 个为有意差异。作者在 Apple Silicon 的 1 MB 基准上报告其速度为 Pandoc 3.13 的 15.3 至 49.7 倍、峰值内存低 5.6 至 19.2 倍；这些性能与兼容性数字均为项目自报，尚未独立验证。v0.2.0 还加入纯 Rust 嵌入式 PDF 引擎（Unicode 字体子集化、TeX 数学、SVG、PDF/A 与 PDF/UA 标签，无需 TeX Live），以及 DOCX/PPTX 无损往返、WASM 过滤器、LSP/MCP 服务、Python/Node 绑定等。

hackernews · deyvium · 12月4日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50762625)

**「背景」** Pandoc 是一个以 Haskell 编写、同时提供库和命令行程序的全能文档转换工具，并以 GPL 许可证发布。它通常借助外部 TeX/LaTeX 工具链生成 PDF，因此 Weavon 将“无需 TeX Live 的内置 PDF 引擎”和 GPL 项目的独立重写同时作为卖点。

**「迁移影响」** 对依赖 Pandoc 的文档转换流水线，Weavon 若按描述可直接替换 3.13，部署时就不再需要约 195 MB 的 Pandoc 二进制和 TeX Live，镜像体积与峰值内存可明显缩小。但在生产迁移前，应先用自有文档验证那 46 个有意差异，因为 99.93% 的测试兼容率并不等于所有输入输出行为完全一致。

**「社区讨论」** 评论者主要围绕清洁室重写 GPL 项目 Pandoc 的许可与伦理影响展开争论：有人认为这暴露了软件许可证在 LLM 时代难以执行，也有人表示更愿意继续支持原维护者；另有评论询问其与 Typst 在 PDF 生成速度和便利性上的比较。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pandoc.org/">Pandoc - index</a></li>
<li><a href="https://github.com/jgm/pandoc/blob/main/COPYRIGHT">pandoc /COPYRIGHT at main · jgm/ pandoc · GitHub</a></li>

</ul>
</details>

**标签**: `#Rust`, `#Pandoc`, `#document-conversion`, `#PDF-generation`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [eMudhra 证书 d=4 弱私钥调查复盘](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 8.0/10

一名安全研究人员在博客中复盘了对 eMudhra 一张证书的调查：该证书对应的 ECDSA 私钥取值仅为 d=4，属于可被极低成本穷举的弱密钥，研究过程显示恢复该私钥已非常接近。文章重点讨论这一极弱密钥所反映的密钥生成失败及其影响。现有摘要未说明受影响证书的数量、具体域名或是否已被吊销。

hackernews · hannob · 12月4日 09:15 · [社区讨论](https://news.ycombinator.com/item?id=50758376)

**「背景」** 在 ECDSA 中，私钥 d 只是一个标量，公钥为 Q=dG；如果 d 小到可以枚举，即使证书使用 P-384 曲线，攻击者也能通过检查 G 的小倍数恢复私钥，曲线的位数并不能提供保护。据 The Register 2026 年 10 月 20 日报道，eMudhra 此前已有相关曝光：安全研究者 Scott Helme 检查其证书时发现一个私钥就是数字 4，而 Hanno Böck 的 badkeys 工具据报在问题公开前约 11 个月就接近检出这些弱密钥。

**「证书链信任受影响」** 这次事件的实际影响集中在证书链信任：八个 eMudhra 中间 CA 的弱 ECDSA 私钥可从公开证书中恢复，eMudhra 已将它们全部吊销。依赖这些中间证书的站点和客户端需要更新信任列表或重新签发证书，否则旧证书链可能无法通过基于吊销状态的 TLS 验证。

**「社区讨论」** 评论中有人提出，能否用爬虫对互联网上所有 HTTPS 端点做每次几秒的私钥暴力尝试，甚至让浏览器在连接时分担尝试并共享已试密钥的记录；这是可行性设想，并非已实现的结果。另有人追问，使用 d=4 这样小的私钥究竟只是配置失误，还是能带来速度上的好处。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/10/20/indian-certification-authority-emudhras-private-keys-compromised-one-of-them-was-the-number-4/5304312">Indian certification authority eMudhra’s private keys ...</a></li>
<li><a href="https://news.lavx.hu/article/badkeys-almost-caught-the-emudhra-d-4-private-key">badkeys almost caught the eMudhra d=4 private key | LavX News</a></li>
<li><a href="https://www.offsec.com/blog/emudhra-certificate-compromise/">Keys to the Kingdom: The eMudhra Weak-Key Compromise</a></li>
<li><a href="https://www.keyfactor.com/blog/emudhra-ca-key-compromise-how-to-respond-when-your-ca-loses-trust-overnight/">eMudhra CA Key Compromise: How to Respond When Your CA Loses ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#ECDSA`, `#TLS`, `#certificate-authorities`, `#security-research`

---

<a id="item-tech-news-4"></a>
### [报告称美国银行向 Reddit 和 X 发送可反推的 SSN 哈希](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) ⭐️ 8.0/10

一份报告称，多家美国银行会把用户社会保障号（SSN）的哈希值发送给 Reddit 和 X 的广告系统，而且可能在用户点击提交在线表单之前就已发送。由于美国 SSN 的可能取值仅约 10 亿个，报道援引 FTC 的说法指出，这些哈希可借助预计算表快速反推出原始号码；目前相关细节来自单一来源，尚未获得独立验证，也不清楚是否使用了随机盐。对使用受影响银行在线表单的客户而言，这意味着敏感身份信息可能经由广告追踪链路外泄。

hackernews · DeepLogin · 12月4日 12:37 · [社区讨论](https://news.ycombinator.com/item?id=50759957)

**「为什么哈希不等于匿名」** 这类追踪通常把表单字段做哈希后随广告请求发送，本意是在不直接传明文的情况下匹配用户；但美国社会安全号码的取值空间很小，约 10 亿种，未加盐的哈希可被预计算表快速反查，因而并不具备真正的匿名性。MELURNA 的测试显示，数据甚至在用户点击提交前就会被发出；另有报道指出，一家银行在研究人发现其向科技和广告公司共享申请人 SSN 等个人信息后移除了相关代码。

**「影响」** 受影响银行的客户应把这批哈希值当作实际暴露的社保号来处理，而不是当作匿名分析数据：FTC 的立场是哈希并不能让数据真正匿名，而社保号只有约十亿种可能，有评论者估算在现代 CPU 上约两分钟就能生成全部 SHA-256 映射，反向还原几乎没有门槛。由于传输据称发生在用户点击提交之前，即使用户中途放弃申请，数据也可能已经被送出。对银行而言，这类字段在合规评估中很难主张为“去标识化”数据，应按敏感个人信息对待。

**「社区讨论」** 评论者质疑银行为何要把 SSN 哈希交给 Reddit 或 X，认为在 SSN 空间如此小的情况下，哈希几乎起不到保护作用；有人估算，在现代 CPU 上生成约 10 亿个 SSN 的 SHA-256 哈希只需约两分钟。也有评论者点名 CIT Bank 和 Northwest Bank 疑似涉事，并追问报道为何不公开完整的银行名单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/us-banks-sharing-social-security-221001482.html">US banks are sharing Social Security numbers with advertising ...</a></li>
<li><a href="https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/">Bank Forms Sent Hashed Email Addresses, SSNs We Never Submitted</a></li>
<li>&#x27;Hashing Does Not Anonymize Personal Data.&#x27; Is the FTC Right?</li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#web-tracking`, `#data-leakage`, `#financial-tech`

---

<a id="item-tech-news-5"></a>
### [亚马逊拟对外销售 Trainium3，SemiAnalysis 称其每美元性能胜 GB300](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

亚马逊正推动 Annapurna 自研芯片对外商用销售，而不再只通过 AWS 出租；CEO Andy Jassy 在 2026 年第三季度财报电话会上表示，Trainium3 将从明年开始对外销售。SemiAnalysis 称，Trainium3 已上线 InferenceX，并在每美元性能上优于 GB300，其微基准测试也支持 Annapurna 为机器学习负载从底层设计 Trainium 微架构的思路。在 Re:Invent 2026 上，亚马逊还披露了基于 SRAM、面向低延迟解码的 Trainium3SR，加入 Cerebras 和 Nvidia Groq 所在的快速推理芯片阵营。同场发布的开放权重模型 Amazon Ergo 总参数 1.1 万亿、激活 55B，采用 256 个路由专家中激活 8 个再加 1 个共享专家的 MoE 配置。

rss · Semianalysis · 12月4日 04:01

**「背景」** 2025 年 12 月的重组将 Annapurna 置于 Peter DeSantis 领导的独立组织之下，直接向亚马逊 CEO Andy Jassy 汇报，而不是向 AWS CEO Matt Garman 汇报，并拥有独立于 AWS 的损益表。SemiAnalysis 此前在 Trainium2 深度分析中判断，亚马逊正逐步在芯片、系统和软件栈层面提供有竞争力的定制硅；这一早先判断为理解 Trainium3 的后续进展提供了参照。

**「采购影响」** 对计划在 2027 年部署 AI 基础设施的企业而言，Annapurna 成为独立于 AWS、拥有单独损益的组织，意味着 Trainium3 将新增一种在 AWS 之外直接采购芯片、而不只是租用 AWS 实例的选项；不过 SemiAnalysis 所称每美元性能优于 GB300 来自其 InferenceX 与微基准测试，采购方仍需按自身模型和软件栈验证实际收益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techtimes.com/articles/329735/20261030/amazon-commits-selling-trainium-chips-outside-aws-late-2027-target-set.htm">Amazon Commits to Selling Trainium Chips Outside AWS; Late ...</a></li>
<li><a href="https://cryptobriefing.com/amazon-annapurna-trainium3-external-chip-sales/">Amazon prepares to sell Annapurna’s Trainium chips to outside ...</a></li>

</ul>
</details>

**标签**: `#Amazon Trainium`, `#custom silicon`, `#AI hardware`, `#benchmarking`, `#semiconductors`

---

<a id="item-tech-news-6"></a>
### [AI 是否重现 NSA 可能早知的椭圆曲线攻击？](https://an.dywa.ng/ecc.html) ⭐️ 7.0/10

目前没有可验证证据表明 AI 独立重现了针对椭圆曲线的密码分析攻击，尽管一篇博客文章提出了这一可能性，并将其与美国国家安全局（NSA）可能自 2015 年起就已知情联系起来。Hacker News 的讨论没有提供攻击细节、复现结果或独立确认，标题也以问句形式呈现；因此“AI 发现”和“NSA 早知”都仍属未经证实的说法。

hackernews · cbeuw · 12月4日 16:00 · [社区讨论](https://news.ycombinator.com/item?id=50762585)

**「背景」** 这场讨论的直接前提是美国国家安全局（NSA）在 2026 年 12 月 1 日发布公开公告，称存在“影响当前部分在用密码系统安全性的近期发现”，并呼吁加快向后量子密码迁移（tool-3-3）。密码学家 Alfred Menezes 指出，NSA 的相关表述优先要求移除 P-256 与 Curve25519（但未直接点名），同时仍允许 P-384 和 3072 位 RSA，这为“256 位曲线可能已被实际攻破、384 位仍安全”的推测提供了参照（tool-3-1）。博客文章还把线索追溯到 2015 年 P-256 悄然从批准清单中消失、RSA 被重新加入这一变化（tool-2-3）。

**「社区讨论」** 评论中，adrian\_b 转述椭圆曲线专家 Alfred Menezes 的一种推测：若存在计算量约为 2^\(N/3\) 的攻击，256 位曲线可能被富裕国家攻破，而 384 位曲线仍安全；这被作为解释性假设提出，而非已证实结果。dathinab 对从保密等级反推突破的说法表示怀疑，Kotlopou 也质疑原文关于 LLM 数学能力的断言。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zeli.app/story/50762585">The NSA Has Known About a Weakness · 94 HN comments | Zeli</a></li>
<li><a href="https://www.linkedin.com/feed/update/urn:li:activity:7534562438206275584/">Alfred Menezes’ Post - LinkedIn</a></li>
<li><a href="https://explainx.ai/blog/ai-ecc-nsa-rediscovery-claimed-vs-verified-december-2026">AI ECC Attack Rediscovery: What Is Verified? | explainx.ai Blog</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curve-cryptography`, `#cryptanalysis`, `#AI`, `#NSA`

---

<a id="item-tech-news-7"></a>
### [生成式 AI 之后的智力债务](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

这篇题为《Intellectual Debt After Generative AI》的文章讨论生成式 AI 如何制造“智力债务”和“技术债务”：人们可以借模型产出代码或论证，却未必具备理解、维护和纠错所需的知识，认知依赖由此带来后续成本。文章将这种债务与软件工程中的维护负担联系起来，并追问写作和思考在其中的作用。它属于哲学性分析，没有公布新系统、实验数据或可独立验证的量化结果。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「背景」** “智识债务”（intellectual debt）借用了软件工程中“技术债”的比喻：为了眼前效率而接受未经充分理解的产出，会把重新理解、验证和维护的负担留给未来。生成式 AI 让这种债务更容易累积，因为代码、文本或结论可以快速生成，但使用者未必掌握其依据、边界和失效条件。Noema 的这篇文章正是围绕这一风险展开，并追问当个人和机构不再培养真正的专业能力时，代价最终由谁承担。

**「社区讨论」** Hacker News 的讨论中，有评论者提出一个相反角度：如果未来软件维护和演进由 AI 代理承担，这笔技术债是否仍必须由人类偿还；也有人报告，一旦把编程交给 AI，就很难停止，甚至原本热爱写代码的人也会完全停止手写代码。这些是评论者的个人观点和经验，不是文章结论或独立验证。

<details><summary>参考链接</summary>
<ul>
<li>Intellectual Debt After Generative AI - Noema Magazine</li>

</ul>
</details>

**标签**: `#generative AI`, `#intellectual debt`, `#software engineering`, `#AI and society`, `#epistemics`

---

<a id="item-tech-news-8"></a>
### [无线程操作系统：以 Actor 模型取代线程的 dbgOS 设计](https://www.timdbg.com/posts/dbgos-actor-model/) ⭐️ 7.0/10

博主 timdbg 于 12 月 4 日发表文章，介绍其 dbgOS 项目中一个不设线程、改以 Actor 模型承载并发的操作系统设计：并发单元之间通过消息传递交互，而非共享内存加锁。文章属于该系列的设计阐述，而非已发布的产品或可下载的内核；由于原文正文未随条目提供，其调度方式、消息传递实现以及任何性能数据都无法在本文中核实。读者应把它当作一份设计思路说明，而非经过独立验证的能力声明。

hackernews · ingve · 12月4日 09:34 · [社区讨论](https://news.ycombinator.com/item?id=50758542)

**「背景」** Actor 模型把 Actor 及其之间的消息传递作为并发原语，共享队列等机制则由应用层实现，而不是像线程模型那样直接依赖共享内存。该模型常与 Erlang 联系在一起；文章指出，Erlang 设计者并未明确以相关论文为参考，但 Erlang 表明大规模系统可以采用 Actor 风格的并发运行。

**「社区讨论」** 有评论者指出，Actor 式设计并不新鲜：zoom6628 表示 1970 年代 COBOL 标准中的队列式程序已具备类似雏形，并靠队列积压（back pressure）监控来决定增加读取进程。torginus 则对“非阻塞”的说法持怀疑，认为最简单的 Actor 系统只支持单向消息、能力有限，一旦在其上叠加 RPC 式请求—响应，阻塞问题就会以另一种形式回来；tancop 补充建议用线性类型传递消息所有权，从而避免内存拷贝并强制单写者约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.timdbg.com/posts/dbgos-actor-model/">An OS with no threads - The Actor Model // TimDbg</a></li>
<li><a href="https://news.ycombinator.com/item?id=50758542">An OS with no threads : The Actor Model | Hacker News</a></li>

</ul>
</details>

**标签**: `#actor model`, `#operating systems`, `#concurrency`, `#message passing`, `#systems design`

---

<a id="item-tech-news-9"></a>
### [Tarides 提出 Wax：更友好的 WebAssembly 文本语法](https://tarides.com/blog/2026-11-26-wax/) ⭐️ 7.0/10

Tarides 公布了 Wax，一种为 WebAssembly 文本格式（WAT）设计的更易读、更易手写的语法，面向需要直接阅读或编写 WebAssembly 的开发者。现有材料没有给出 Wax 的正式版本、采用范围或与现有 WAT 工具链的兼容性细节，因此它目前应被视为一项语法提案，而不是已确立的标准。

hackernews · theanonymousone · 12月4日 15:12 · [社区讨论](https://news.ycombinator.com/item?id=50761885)

**「背景」** WebAssembly 现有的文本表示 WAT 主要用作二进制模块的可读中间表示，而非面向人直接编写的高层语言。Tarides 的 Wax 提供类似 Rust 的语法，并配有 OCaml 工具链，可在 Wax、WAT 和二进制 Wasm 之间互相转换。

**「社区讨论」** 有评论者认为 Wax 更像 Rust 或 GCC 的 GIMPLE，并质疑 WAT 本就是编译器 IR、并非为手写设计；其中 gavinray 认为真正有价值的用途是从 WAT 反向生成高级语言。另有开发者批评现有括号语法难用，认为简化解析器带来的收益有限。

<details><summary>参考链接</summary>
<ul>
<li>Wax: A User-Friendly Syntax for WebAssembly - Reddit</li>
<li>Wax: A User-Friendly Syntax for WebAssembly | Hacker News</li>

</ul>
</details>

**标签**: `#WebAssembly`, `#compilers`, `#programming languages`, `#developer tools`, `#syntax design`

---

<a id="item-tech-news-10"></a>
### [千问开源 Qwen4-35B-A3B 多模态模型](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 7.0/10

12 月 4 日，千问团队在魔搭社区和 Hugging Face 开源了 Qwen4-35B-A3B 的模型权重，采用 Apache 2.0 协议，开发者可免费下载、部署和商用。该模型被描述为原生多模态混合专家模型，总参数 35B，每次推理激活 3B，支持 100 万词元上下文；团队称量化版本可在单张显卡上运行。目前披露的信息未包含基准测试结果或独立验证，实际性能与单卡部署条件仍待确认。

telegram · zaihuapd · 12月4日 02:50

**「背景」** 混合专家（MoE）架构将参数分配到多个专家，每次推理只激活其中一部分，因此总参数与单次计算量可以分开衡量。Apache 2.0 许可允许免费下载、修改和商用模型权重，但再分发时通常需保留版权与许可声明。

**「影响」** 对希望本地部署或商用的开发者而言，Apache 2.0 许可和 3B 激活参数降低了授权与算力门槛；但单卡运行依赖团队所称的量化版本，实际显存占用、吞吐和模型效果仍需自行验证。

<details><summary>参考链接</summary>
<ul>
<li>Qwen on X: &quot;Qwen4-35B-A3B is open-weight under Apache 2.0 ...</li>

</ul>
</details>

**标签**: `#Qwen`, `#multimodal models`, `#open source AI`, `#mixture-of-experts`, `#model release`

---

<a id="item-tech-news-11"></a>
### [Anthropic 公测 Terraform provider，可用代码管理 Claude 智能体与工作区](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 7.0/10

Anthropic 宣布其 Terraform provider 进入公开测试阶段，开发者只需编写一份配置代码，就能创建和管理 Claude 托管智能体、工作区与成员。配置可与其他基础设施一起纳入版本管理，改动生效前能先预览和审查；演示中执行一次命令就建好了工作区、成员和智能体。使用时需将 \`anthropics/anthropic\` 设为 provider。该消息经聚合渠道转述 Anthropic 开发者账号的发布，目前为公测，尚无独立验证或版本号等细节。

telegram · zaihuapd · 12月4日 04:35

**「背景」** Terraform 通过 provider 插件对接外部服务，把资源声明写进配置文件，再由 Terraform 规划并应用变更。Anthropic 此次提供的 \`anthropics/anthropic\` provider，就是让 Claude 的托管智能体、工作区和成员可以作为这类可声明资源来管理。

**「对使用方的影响」** 对已在用 Terraform 管理基础设施的团队来说，Claude 的工作区、成员和托管智能体可以纳入现有的 plan/apply 审查流程，成员与权限变更也能像其他基础设施改动一样先预览、后生效。不过该 provider 仍处于公测阶段，实际采用时建议固定 provider 版本并在 CI 中保留 plan 预览环节，以便应对后续可能的配置结构或行为调整。

**标签**: `#Terraform`, `#Anthropic`, `#Claude`, `#Infrastructure as Code`, `#AI agents`

---

<a id="item-tech-news-12"></a>
### [Chrome 计划 2027 年停信 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 7.0/10

Chrome 安全团队 12 月 3 日宣布，计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256 密钥的 CA；证书链挂在这类 CA 下的网站需要换证，否则会看到全屏警告。限制对象是相关 CA 的密钥类型，并不等同于所有使用 P-256 证书的网站都会自动受影响。同日 Mozilla 表示，因美国国安局建议立即迁移后量子密码，Firefox 将调整密钥共享配置，在无法使用混合后量子方案时优先 P-384 而非 P-256。

telegram · zaihuapd · 12月4日 06:27

**「背景」** 要理解这项调整，先要区分网站证书与签发它的 CA 密钥：Chrome 针对的是使用 ECDSA P-256（secp256r1）的 CA 签名密钥，证书链挂在这类 CA 下的网站需要换证，而不是所有使用 P-256 的终端实体证书都一概失效。P-256 是被广泛部署的椭圆曲线算法，Google 把 2027 年 3 月 15 日设为迁移节点；CircleID 将其描述为浏览器向后量子密码过渡的一部分。Mozilla 同日的说明则显示，Firefox 在无法采用混合后量子方案时正评估以 P-384 等更强经典算法过渡，并会先与受影响的 CA 协调。

**「影响」** 网站运营方应在截止日期前核对证书链中各级 CA 的密钥，并向不受该政策影响的 CA 重新签发；只更换终端证书而不改变签发链，可能仍会触发 Chrome 的全屏警告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://circleid.com/posts/chrome-plans-to-end-trust-in-p-256-ca-keys-in-march-2027">Chrome Plans to End Trust in P-256 CA Keys in March 2027</a></li>
<li><a href="https://blog.mozilla.org/en/mozilla/post-quantum-transition/">Accelerating Mozilla&#x27;s post-quantum cryptography transition</a></li>
<li><a href="https://www.ghacks.net/2026/12/03/firefox-speeds-up-post-quantum-plans-after-nsa-and-tech-giants-warn-about-ai-code-breaking/">Firefox Speeds Up Post-Quantum Plans After NSA and Tech ...</a></li>

</ul>
</details>

**标签**: `#Chrome`, `#TLS certificates`, `#post-quantum cryptography`, `#browser security`, `#PKI`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Qwen4-35B-A3B 的 vLLM 首日支持与优化](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是 Qwen4 系列首个开源模型：35B 总参、3B 激活，另配 20B N-gram 嵌入表、2B MTP 模块和原生 1M token 上下文。vLLM 的首日适配需要把百万级上下文装进单卡，并压住小模型解码时格外显眼的周边开销。

**「方案」** 关键在架构与系统两侧。40 层分成 10 个块，每块三层 Gated DeltaNet 加一层 QSA，只有 10 个 QSA 层保留 KV cache，且模型按 NVFP4 训练，1M 上下文只需 8 GiB；若 40 层都用 BF16 全注意力则要 80 GiB。20B N-gram 表放在主机内存，逐 token 少量取行并在前一层计算时走侧流搬运，使模型与满长上下文落在单卡。针对 3B 激活带来的短解码步，vLLM 把 MTP 第 2、3 步的索引器元数据改成 GPU 原地更新，使两步合并为一个 CUDA graph；把 top-k/top-p 掩码按词表切分到更多程序，避免 4 位置验证只占用 4 个 SM；并用 PDL 让门控残差链与 Gated DeltaNet 链的依赖内核提前预取、重叠执行。作者测得单 B300、FP8 检查点下单请求 514 tokens/s、P50 TPOT 1.91 ms。开启批次不变性后，10 步 DAPO RL 的 rollout 与 Megatron-LM 训练 logprob 位级不一致为 0/682,536（关闭时 97.8% token 分歧），rollout 吞吐为标准模式的 92.7%。

**「启示」** 作者认为，这一量级的 MoE 瓶颈已从矩阵算力转向调度、采样与批处理一致性，而付出约 7–10% 的吞吐代价，就能让开启全部服务特性的 RL rollout 与训练位级对齐。

**标签**: `#vLLM`, `#LLM inference`, `#MoE architecture`, `#batch invariance`, `#kernel optimization`

---

<a id="item-tech-blog-2"></a>
### [AI 数学并非依赖暴力搜索](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 常见观点认为，AI 的“创造力”只是暴力搜索：生成海量候选证明，再交给 Lean 检查。若如此，Claude 证明黎曼猜想就像 GPU 碰巧算出比特币哈希，谈不上创造性。

**「方案」** 作者认为并非如此。尽管多数过程在实验室内部、证据多为二手转述，他仍指出头条成果遵循“自然语言发现证明，之后 Lean 形式化”的顺序：OpenAI 八月成果先写成手稿再形式化，十月 ETH 反例据称 10 月 16 日以自然语言发现、17 日形式化；Kevin Buzzard 转述五月单位距离猜想反例由另一团队一周后形式化，其同事 Akhil Mathew 也是先用 Sol 得到反例、再用 Fable 生成 Lean 证明；Anthropic 公开的子代理记录满是自然语言推理，没有 Lean 代码。AlphaProof 等形式搜索和 Aristotle 式混合方法确实存在，但作者认为它们不是主流，也不是头条成果的来源。他承认 AI 可能在大量人类式思路中试错，且尚未提出全新数学思想，但这更像数学家组合已有思想，而非暴力求解器。

**「启示」** 作者的核心结论是，把 AI 数学突破解释成暴力枚举加 Lean 筛选，既不符合现有证据，也是在维护“AI 不可能有创造性洞见”的既有信念。

**标签**: `#AI mathematics`, `#Lean formal verification`, `#LLM reasoning`, `#AI capabilities debate`, `#proof discovery`

---