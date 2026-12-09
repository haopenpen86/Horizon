---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 37 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [HashiCorp 披露 HCP Terraform 遭未授权访问](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌发布 Anneal：用 Lean 4 验证 Rust 程序的 alpha 框架](#item-tech-news-2) ⭐️ 8.0/10
3. [欧盟将 AWS 与 Azure 列为 DMA 守门人，限六个月合规](#item-tech-news-3) ⭐️ 8.0/10
4. [评论文章：互联网需要新加密标准，但不应由 NSA 挑选](#item-tech-news-4) ⭐️ 7.0/10
5. [诉讼文件据称指 Dario Amodei 批准下载 500 万本 LibGen 图书](#item-tech-news-5) ⭐️ 7.0/10
6. [AISI 网络靶场评测：Kimi K3.1 Pro 与 Claude Mythos 5 表现相当](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [vLLM 与 NVIDIA NIM 的推理配置协作](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [美联储加息 25 个基点并暗示 2027 年进一步加息](#item-finance-news-1) ⭐️ 8.0/10
2. [分析称美中科技竞争焦点不止英伟达](#item-finance-news-2) ⭐️ 8.0/10
3. [彭博社：11 月手机 NAND 合约价近两年来首次下跌](#item-finance-news-3) ⭐️ 7.0/10
4. [苹果就欧盟 18.4 亿欧元反垄断罚款出庭上诉](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [HashiCorp 披露 HCP Terraform 遭未授权访问](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) ⭐️ 8.0/10

HashiCorp 披露其 CI 系统发生未授权访问，问题涉及 HCP Terraform；现有公告摘录没有说明被访问的具体数据、凭据范围或事件时间线。社区用户称 Terraform Cloud 已被暂停，导致无法执行 terraform apply，并有人表示正紧急迁往 Spacelift 和 AWS Secrets Manager 等替代方案。官方披露与用户报告之间仍有信息缺口，受影响范围尚不能从现有材料完整确认。

hackernews · jbrunclik · 12月9日 17:01 · [社区讨论](https://news.ycombinator.com/item?id=50825254)

**「事件背景」** HCP Terraform 是 HashiCorp 提供的托管式 Terraform 服务，原名 Terraform Cloud（Terraform SaaS）。根据 HCSEC-2026-64 公告，HashiCorp 于 2026 年 12 月 5 日发现其持续集成（CI）系统存在可疑恶意活动，并开始调查构建、签名和分发环节所用凭证是否遭未授权访问；12 月 9 日的更新将调查范围扩大到 HCP Terraform 环境本身，并暂停了相关服务。

**「对用户的实际影响」** 对依赖 HCP Terraform 托管执行环境的团队而言，服务暂停直接意味着无法运行 terraform apply：评论者 peterldowns 称其团队已退回手工点击控制台操作（&quot;emergency clickops&quot;），并正把 Vault 迁往 AWS Secrets Manager、把 Terraform Cloud 迁往 Spacelift。公告未说明 Terraform 变量中的密钥与 OIDC 信任连接是否受影响，评论者 mnahkies 因此提出是否应暂时删除 OIDC provider 与 assume-role 策略；在官方澄清前，这些凭据的暴露范围仍是未决问题。

**「社区讨论」** 评论中最具体的疑问是：公告未说明以 Terraform 变量保存的密钥或 OIDC 信任连接是否可能暴露，用户因此询问是否应暂时撤销 OIDC 提供方和 assume role 策略。另有用户借此主张自托管、减少对 HCP 的依赖，但这属于个人经验与偏好，而非已证实的事故结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844">HCSEC-2026-64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844">HCSEC-2026-64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://status.hashicorp.com/">HashiCorp Services Status</a></li>

</ul>
</details>

**标签**: `#HashiCorp`, `#Terraform`, `#security breach`, `#cloud infrastructure`, `#incident response`

---

<a id="item-tech-news-2"></a>
### [谷歌发布 Anneal：用 Lean 4 验证 Rust 程序的 alpha 框架](https://github.com/google/anneal) ⭐️ 8.0/10

谷歌发布 Anneal 的 alpha 版，这是一个用 Lean 4 对 Rust 程序做形式化验证的框架，面向需要机器检查证明的 Rust 开发者。当前 alpha 的规格写在 Lean 模块中，与 Rust 代码分离；tools/anneal-spec/ 中的 Rust 语法 lowering 工具被明确标为不受信任，而一等公民式的内联 Rust 规格语法仍只是路线图工作。

hackernews · droidjj · 12月9日 03:30 · [社区讨论](https://news.ycombinator.com/item?id=50818064)

**「背景」** Lean 4 是 Rust 形式化验证中常用的证明助手；此前的代表性路线是 Aeneas，它把安全的 Rust 代码经类型化中间表示降为纯函数式 Lean 4 模型，再让开发者针对该模型写证明。Anneal 则瞄准另一块空白：按项目说明，它要证明 unsafe Rust 不存在未定义行为，并遵守显式契约。

**「影响」** 对采用者而言，验证工作流目前要求同时维护 Rust 实现和独立的 Lean 规格与证明，并且不能把 tools/anneal-spec 的转换结果当作可信基础；在路线图的内联语法落地前，规格与代码的同步是实际的工作流约束。

**「社区讨论」** 有评论者直接询问它与 Aeneas 的差异，并称自己正在试用 Aeneas；另有开发者设想把 Anneal 与一个用 Lean 4 写的 SQL 验证原型结合，以验证有状态 Rust 应用，这属于个人构想而非已实现能力。还有讨论集中在内联规格语言的设计：评论者找不到其定义，并追问入口与出口条件、循环不变量和结构体不变量等应由程序员写什么。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google / anneal : Formal verification for Rust programs in...</a></li>
<li>A Rust-to-Lean Verification Pipeline with AI Provers:An Experience Report</li>

</ul>
</details>

**标签**: `#formal-verification`, `#rust`, `#lean4`, `#program-verification`, `#google-open-source`

---

<a id="item-tech-news-3"></a>
### [欧盟将 AWS 与 Azure 列为 DMA 守门人，限六个月合规](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

欧盟委员会 12 月 8 日正式将亚马逊 AWS 和微软 Azure 指定为《数字市场法》（DMA）下的“守门人”，要求两家在六个月内完成合规。此前 6 月的初步认定已认为这两家云平台应受该法约束。亚马逊称这一认定在事实和法律上均错误，并表示将向欧盟法院上诉；微软则称监管机构忽视了谷歌云和 Gemini 日益增强的实力。欧盟委员会表示，这两家是欧洲最大的云服务商，企业依赖度高且难以转向其他供应商。

telegram · zaihuapd · 12月9日 02:53

**「背景：《数字市场法》的“守门人”认定机制」** 《数字市场法》（DMA）的做法是先由欧盟委员会把符合标准的大型平台认定为“守门人”，被认定方须在六个月的过渡期内完成相应义务。就本次决定而言，委员会此前已在 6 月作出初步认定，认为 AWS 和 Azure 应受该法约束，12 月 8 日则是正式指定。这一指定前，已有 Alphabet、苹果、亚马逊、微软、Meta、字节跳动和 Booking 等企业被列入“守门人”名单，各自的被要求事项涉及搜索、应用分发、云服务迁移和跨平台数据等不同领域。

**「企业云采购须重审迁移条款」** 对在欧盟使用 AWS 或 Azure 的企业客户而言，最直接的后果是未来六个月的续约与架构决策必须把“可迁移性”列为硬性条件：核查数据迁出费用、跨云迁移限制，以及 Azure 与微软软件许可的捆绑条款，因为这些正是欧盟要求两家整改、以降低锁定效应的领域。开发团队也应预留迁移和兼容性测试时间，避免在合规安排明确前签署难以退出的长期合约。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/news/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act">Commission designates Amazon&#x27;s and Microsoft&#x27;s cloud services ...</a></li>
<li><a href="https://www.computerweekly.com/news/366655687/EU-names-AWS-and-Azure-as-DMA-cloud-gatekeepers-in-six-month-push">EU names AWS and Azure as DMA cloud gatekeepers in six-month ...</a></li>

</ul>
</details>

**标签**: `#欧盟DMA`, `#云计算`, `#AWS`, `#Azure`, `#科技监管`

---

<a id="item-tech-news-4"></a>
### [评论文章：互联网需要新加密标准，但不应由 NSA 挑选](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 7.0/10

Hacker News 用户 charlieok 提交、发布于 soghoian.net 的一篇评论文章主张：互联网需要新的密码学“锁”，但不应让 NSA 参与挑选标准，而应转向独立密码学家最信任的方案，而不是把 NSA 的推荐清单当作默认选项。文章属于观点与倡导，并未发布新算法、新版本，也未披露具体漏洞。由于条目未提供原文正文，文中具体点名了哪些算法、给出了哪些部署建议，均无法从现有材料核实；可以确认的只有其核心论点本身。

hackernews · charlieok · 12月9日 18:16 · [社区讨论](https://news.ycombinator.com/item?id=50826306)

**「后量子标准与 NSA 推荐」** 美国 NIST 已完成后量子密码标准化，ML-KEM（FIPS 203）负责密钥封装、ML-DSA（FIPS 204）负责数字签名，而 NSA 的 CNSA 2.0 推荐套件也直接采用这两项标准。NIST 在 IR 8547 中建议以 ML-KEM-768 作为默认参数集，理由是其安全裕度较大而性能成本可控。这两项标准因此成为“应由谁来选择密码锁”这一争论的具体对象。

**「实际影响」** 对正在向后量子密码迁移的团队来说，这场争论最终会落实为一个选型问题：是采用 NIST 标准化算法（评论中提到的 ML-KEM、ML-DSA、SLH-DSA），还是转向 FrodoKEM 等独立方案。社区评论指出。替代方案的文档与工具支持并不齐备：Arch Linux wiki 能检索到 ML-KEM 与 ML-DSA 相关条目，却搜不到 SLH-DSA 和 FrodoKEM 的页面。因此评估时不仅要看抗量子强度，还要看相关库与运维文档的成熟度。

**「社区讨论」** pooriamokhtari 质疑“独立验证”到底是否可行：密码学本应是可公开检验的数学，为什么无法独立验证一个已发布的标准中是否藏有后门？spindump8930 则反驳文章作者的立场，称其所见的学术声音都建议认真对待 NIST 的推荐，并质疑作者本人是否算得上独立密码学家。andix 提出把 Bitcoin 依赖的 secp256k1 当作“金丝雀”，希望看到 ML-DSA 与 secp256k1 的混合算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gate.com/blog/nsa-post-quantum-cryptography-transition-quantum-computing-threat-bitcoin">NSA Accelerates the Transition to Post - Quantum Cryptography : How...</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post - Quantum Cryptography Standards</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum`, `#NIST/NSA`, `#security standards`, `#open source`

---

<a id="item-tech-news-5"></a>
### [诉讼文件据称指 Dario Amodei 批准下载 500 万本 LibGen 图书](https://twitter.com/i/trending/2130681329087906197) ⭐️ 7.0/10

据该 Hacker News 条目转述的诉讼文件，Dario Amodei 被指批准通过 BitTorrent 从 LibGen 获取约 500 万本书。条目只链接到一条社交媒体趋势页，没有提供法院文件、案件名称或时间线，因此这些内容目前仍是未经法院认定的指控。

hackernews · bigwheels · 12月9日 18:43 · [社区讨论](https://news.ycombinator.com/item?id=50826766)

**「背景」** 这项指控出现在音乐出版商针对 Anthropic 的版权诉讼中：据 Digital Music News 和 Entangled Text 报道，出版商在 12 月 4 日的修订起诉书中称，Amodei 在 OpenAI 任职期间亲自参与下载 LibGen 书籍，涉及约 500 万本。ExplainX 指出，更具体的依据是 Amodei 与联合创始人 Benjamin Mann 在“请求承认”中的回答，即承认“Amodei 博士批准通过 torrenting 获取 LibGen”；但相关报道同时提到，法官已在 11 月 4 日驳回了针对 Amodei 的 torrenting 指控，被告方的回应期限在拟议日程中为 2027 年 1 月 11 日。

**「社区讨论」** 评论者 jrflo 指出，若事件发生在其任职 OpenAI 期间，称其为“Anthropic CEO”并不准确，认为应写成“OpenAI 安全研究员 Dario Amodei”。另有评论质疑当年是否存在可行的授权替代方案，并讨论使用盗版书籍训练模型是否会带来“毒树之果”式的法律风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.explainx.ai/blog/anthropic-amodei-approved-libgen-torrenting-request-for-admission-music-publishers-claimed-vs-verified-december-2026">Amodei LibGen Torrenting Admission: Claimed vs Verified ...</a></li>
<li><a href="https://www.entangledtext.com/news/music-publishers-say-anthropic-ceo-dario-amodei-personally-helped-torrent-pirated-libgen-b">Music publishers say Anthropic CEO Dario Amodei personally</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#copyright litigation`, `#Anthropic`, `#OpenAI`, `#LibGen`

---

<a id="item-tech-news-6"></a>
### [AISI 网络靶场评测：Kimi K3.1 Pro 与 Claude Mythos 5 表现相当](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) ⭐️ 7.0/10

AI 安全研究所（AISI）报告称，Kimi K3.1 Pro 在其新网络靶场评测中的表现与 Claude Mythos 5 相当。该结果针对的是机构内部靶场中的网络能力测试，而非一般知识问答；目前公开信息尚不足以判断它能否推广到其他任务和环境。它也不是对两款模型整体能力的独立验证，因此“表现相当”应限定在这一评测范围内理解。

hackernews · giuliomagnifico · 12月9日 18:24 · [社区讨论](https://news.ycombinator.com/item?id=50826435)

**「背景」** 英国 AI 安全研究所（AISI）用“网络靶场”让模型在模拟环境中执行多步攻击任务，并在此次评测中给两个模型相同的尝试次数与 token 预算：Doing Life 靶场各 10 次、Zero Energy 靶场各 12 次，单次预算分别为 2 亿和 4 亿 token（tool-1-1）。Kimi K3.1 Pro 是 Kimi K3 的后续版本；第三方基准汇总站 benchlm 的记录显示，Kimi K3 在 216 个模型中排第 35 位（65.5/100），并注明已有更新的 K3.1 Pro（tool-1-2）。

**「对防御方选型的实际影响」** 对安全团队和模型使用方而言，实际含义是：在 AISI 的 cyber range 任务上（该机构称其测试包括识别代码中的漏洞），Kimi K3.1 Pro 与 Claude Mythos 5 表现相当，因此挑选用于漏洞排查等防御性工作的模型时，不能再默认前沿闭源模型能力领先，而应按具体任务分别验证。由于结论来自单一机构的单一评测任务，将其外推到真实攻防环境或其他能力维度并不成立；AISI 也表示会与政府 AI 安全机构扩大合作，以测试先进能力并改进评测方法，后续任务或模型版本变化可能改变这一对比结果。

**「社区讨论」** 有评论者对 LLM 基准的可信度表示怀疑，认为这类内部评测虽值得关注，却很难独立验证，也难以据此判断模型的真实水平。另有评论提到可在 Cerebras 上以约 1500 t/s 运行该模型，并担心推理速度会压缩防御方拦截攻击的时间窗口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges">Kimi K 3 . 1 Pro performs comparably to Claude Mythos ... | AISI Work</a></li>
<li><a href="https://benchlm.ai/models/kimi-k3">Kimi K 3 Benchmarks, Pricing &amp; Speed (November 2026)</a></li>
<li><a href="https://www.aisi.gov.uk/frontier-ai-trends-report">Frontier AI Trends Report by The AI Security Institute (AISI)</a></li>
<li><a href="https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf">AI Safety Can&#x27;t Wait</a></li>

</ul>
</details>

**标签**: `#AI safety evaluations`, `#cybersecurity benchmarks`, `#LLM benchmarking`, `#frontier models`, `#AI cyber capabilities`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 与 NVIDIA NIM 的推理配置协作](https://vllm.ai/blog/2026-12-09-vllm-nvidia-nim-open-model-inference) ⭐️ 4.0/10

rss · vLLM Blog · 12月9日 00:00

**「背景」** 开源模型权重发布后，团队往往要回答如何在自有硬件和工作负载上高效部署的问题；过去只能读模型卡、猜引擎参数并反复做基准测试。vLLM 与 NVIDIA 因而尝试把经过验证的 serving 配置产品化，减少从模型发布到可服务之间的摸索。

**「方案」** 作者称，vLLM Recipes 把每个模型的可用 serving 配置写成结构化指南：针对 H100、H200、B200、B300 和 Grace Blackwell，明确量化格式、并行策略、上下文长度、是否启用投机解码以及是否分离 prefill 与 decode，并同时提供机器可读 JSON 和运行时抓取配方、启动引擎的脚本。作者将这些配置的性能基础归因于 vLLM 与 NVIDIA 的联合工程，例如 Blackwell 支持涉及百余个 PR，包括 FlashInfer 的 FP8 注意力、NVFP4 GEMM、MoE 后端、FP8 KV cache、异步调度和分离式 serving。NVIDIA NIM 则把引擎默认值、既有 profile 和公开配方作为输入自动调优，按检测到的硬件选择已验证配置；面对不同负载，Dynamo 可在 Kubernetes 上编排并扩缩 prefill/decode worker，model-free 容器也允许用户用自己的权重。文章还强调生产镜像的安全修复和企业支持，但没有给出基准、实测结果或配置取舍分析。

**「启示」** 这篇文章的核心主张是：把社区验证的配置与联合工程优化固化为可复用、硬件感知的部署路径，能显著降低开放模型上线前的试错成本。不过其实际性能收益仍缺少独立基准和取舍证据，读者应将其视为厂商描述的可用路径，而非已验证的普遍结论。

**标签**: `#vLLM`, `#NVIDIA NIM`, `#LLM inference`, `#model serving`, `#deployment`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储加息 25 个基点并暗示 2027 年进一步加息](https://www.cnbc.com/2026/12/09/fed-rate-decision-warshs-press-conference-takeaways.html) ⭐️ 8.0/10

美联储周三如期将利率上调 25 个基点，但主席凯文·沃什释放出偏鹰派指引，暗示 2027 年可能再加息两次、甚至第三次。

rss · CNBC Finance · 12月9日 22:10

**「背景」** 凯文·沃什于 2026 年 5 月 22 日就任美联储主席，任期四年，并兼任联邦公开市场委员会主席；该委员会是美联储主要的货币政策制定机构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.federalreserve.gov/aboutthefed/bios/board/warsh.htm">Federal Reserve Board - Kevin Warsh, Chairman</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#Kevin Warsh`

---

<a id="item-finance-news-2"></a>
### [分析称美中科技竞争焦点不止英伟达](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 8.0/10

CNBC 的一篇分析指出，围绕英伟达对华芯片销售和黄仁勋的关注，掩盖了更广泛的美中科技竞争；战略与国际研究中心（CSIS）报告估算，2019 至 2024 年中国产业政策支出超过 5 万亿美元，美国为 9896 亿美元，前者是后者的五倍多。

rss · CNBC Finance · 12月9日 02:19

**「背景」** 产业政策指政府以补贴、低于市场利率的信贷和协调投资等方式扶持特定行业；中国把战略技术列为国家优先事项，并围绕这些目标协调投资、高校和企业。

**「影响」** 德国工商大会表示，部分德国企业正寻求与中国科技公司合作，以接入后者与高校相连的研究生态。

**标签**: `#US-China tech rivalry`, `#industrial policy`, `#semiconductors`, `#China economy`, `#technology policy`

---

<a id="item-finance-news-3"></a>
### [彭博社：11 月手机 NAND 合约价近两年来首次下跌](https://www.bloomberg.com/news/articles/2026-12-08/cracks-emerge-in-memory-supercycle-after-threats-to-ai-demand) ⭐️ 7.0/10

彭博社报道，11 月智能手机用 NAND 闪存合约价近两年来首次下跌，服务器内存价格也趋平，AI 推动的内存“超级周期”出现裂痕。三星、SK 海力士和美光自 10 月以来合计市值蒸发近 9600 亿美元；伯恩斯坦分析师预计，内存价格可能在一年内见顶、NAND 价格半年内开始下跌。

telegram · zaihuapd · 12月9日 13:37

**「背景」** 存储芯片行业长期随供需变化呈涨跌循环，市场此前预期 AI 需求能让行业摆脱这一循环，这一预期支撑了亚洲股市上涨和硬件投资。

**标签**: `#存储芯片`, `#NAND`, `#AI需求`, `#半导体`, `#科技股`

---

<a id="item-finance-news-4"></a>
### [苹果就欧盟 18.4 亿欧元反垄断罚款出庭上诉](https://www.wsj.com/tech/apple-challenges-eus-2-billion-antitrust-fine-7fb20883?st=Yjzs9h&amp;amp;reflink=desktopwebshare_permalink) ⭐️ 7.0/10

苹果律师 12 月 9 日在欧盟第二高等法院出庭，就欧盟委员会因其 App Store 对音乐流媒体服务的处理方式所开出的 18.4 亿欧元（约 20 亿美元）反垄断罚款提出上诉。苹果称，监管官员未找到可信证据证明音乐流媒体应用或用户受到损害。

telegram · zaihuapd · 12月9日 15:21

**「背景」** 这笔 18.4 亿欧元罚款由欧盟委员会于 2024 年 3 月开出，起因是流媒体平台 Spotify 投诉苹果 App Store 的相关限制构成不公平交易条件（tool-1-1、tool-1-2）。苹果此次出庭是就该处罚提出上诉，法院尚未作出裁决。

**「影响」** 若法院维持裁决，这项包含 18 亿欧元威慑性罚款的处罚将成为欧盟竞争执法先例，并直接影响音乐流媒体服务商能否引导 App Store 用户选择更便宜的外部订阅；若裁决被推翻，则可能削弱欧盟对类似“反引导”规则的执法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theglobeandmail.com/business/technology/article-apple-hit-with-over-18-billion-eu-antitrust-fine-in-spotify-case/?ref=biztoc.com">Apple hit with € 1 . 84 - billion EU antitrust fine in Spotify case, will...</a></li>
<li><a href="https://www.theverge.com/2024/3/4/24005938/european-commission-antitrust-apple-investigation-anti-steering-rules-app-developers">Apple hit with a nearly $2 billion fine following Spotify complaint</a></li>
<li><a href="https://gazewire.com/economy/capital-markets/apple-appeals-1-84-billion-eu-antitrust-fine-over-app-store-music-streaming-rules">Apple Appeals €1.84B EU Fine Over App Store Music Streaming ...</a></li>

</ul>
</details>

**标签**: `#Apple`, `#EU antitrust`, `#App Store`, `#music streaming`, `#regulatory appeal`

---