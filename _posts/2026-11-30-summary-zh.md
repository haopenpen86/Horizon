---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 35 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [nginx 调试揭示 Linux cgroup 内存回收引发 TCP 限速](#item-tech-news-1) ⭐️ 8.0/10
2. [阿斯麦与台积电拟扩大 EUV 光掩模尺寸](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 限制新模型 14 天内用于下一代研发并推迟预训练](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 发布四篇格密码论文，称未威胁 ML-KEM 与 ML-DSA](#item-tech-news-4) ⭐️ 7.0/10
5. [Nvdriver：洁净室开源 Rust Nvidia Linux 内核驱动](#item-tech-news-5) ⭐️ 7.0/10
6. [Roc 0.1.0 发布：历经八年开发](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepSeek 单模型周调用量破百万亿 Token，中国模型合计达美国 9 倍](#item-tech-news-7) ⭐️ 7.0/10
8. [微步在线永久下架开源 AI 渗透测试平台 CyberStrikeAI](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vLLM 的 GPU 原生后缀解码](#item-tech-blog-1) ⭐️ 9.0/10

**财经新闻**
1. [中国对部分腿式机器人相关物项实施出口管制](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [nginx 调试揭示 Linux cgroup 内存回收引发 TCP 限速](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

这篇技术文章以 nginx 的调试过程为例，指出 Linux 内核中的 TCP 限速可能由 cgroup 内存回收触发：内核按 cgroup 统计扫描和成功回收的页面，并在判定内存压力时限制该 cgroup 内的套接字。评论中引用文章称，扫描约 2MB 页面后若回收比例低于约 40%，该 cgroup 的所有套接字会被限速一秒，而判定公式并不考虑机器整体空闲内存。文章面向需要排查 nginx 等 systemd 服务吞吐异常的系统和网络工程师。

hackernews · josefinaspidlen · 11月30日 13:15 · [社区讨论](https://news.ycombinator.com/item?id=50699391)

**「背景」** Linux 内核在判断 TCP 是否处于内存压力时，除了检查全局 TCP 内存用量，还会检查 socket 所属 cgroup 的页面回收结果：若一次约 2 MB 的扫描窗口中回收比例低于约 40%，memcg 就会把该 cgroup 标记为 socket 内存压力状态，并在约一秒内压缩其中所有 socket 的接收窗口。这个判断不包含机器当前空闲内存这一项，因此缓存占用较高但物理内存充足的服务器也可能被限速，而常规 SNMP 计数器不一定能反映出来。

**「影响」** 对在 systemd cgroup 下运行 nginx 等服务的团队，套接字延迟或吞吐下降可能在网络配置层面找不到原因，排查时需要同时检查 cgroup 内存回收指标；评论提到的规避方式是启动参数 cgroup.memory=nosocket，但它会改变套接字内存是否计入 cgroup 限额，采用前需确认这一取舍可接受。

**「社区讨论」** 评论区的实质性讨论集中在判定逻辑：有读者追问，为何内存压力按回收扫描效率计算却不考虑机器整体空闲内存；也有人指出 cgroup 内存控制器还会把文件系统缓存和 tmpfs 计入用量，容易在应用因内存超限被杀死前就先拖慢性能。另有读者给出 cgroup.memory=nosocket 作为当前规避手段，并提醒这等于不让套接字内存计入 cgroup 限额。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zeli.app/story/50699391">Linux Kernel&#x27;s Hidden TCP Throttling Bug · Hacker News | Zeli</a></li>
<li><a href="https://daily.dev/posts/uncovering-hidden-tcp-throttling-in-the-linux-kernel-ppabkwjje">Uncovering Hidden TCP Throttling in the Linux Kernel</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#TCP`, `#cgroup memory controller`, `#network debugging`, `#nginx`

---

<a id="item-tech-news-2"></a>
### [阿斯麦与台积电拟扩大 EUV 光掩模尺寸](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

阿斯麦与台积电正推动把 EUV 光刻所用光掩模从 6 英寸见方扩大到 6 英寸×12 英寸。按尺寸简单推算，曝光工序的生产效率可达到原来的 2 倍；这将是光掩模尺寸规格 30 多年来的首次更新，预计用于 2 纳米之后的制程。两家公司计划在 2031 年前设立大型光掩模试制线，并在 2033 年前实现新型曝光设备实用化。上述目标仍是中长期计划，报道未给出量产良率或成本数据。

telegram · zaihuapd · 11月30日 06:42

**「背景」** 光掩模是光刻时承载电路图形的母版，芯片图形通过它转印到晶圆上。现行 6 英寸见方规格已沿用 30 多年，此次调整针对的正是这一长期未变的规格，目标是用更大的掩模提升 EUV 曝光效率。

**「影响」** 若计划落地，台积电等采用该规格的制造商在后 2nm 制程中按尺寸简单推算可获得约 2 倍的曝光工序效率；但实际部署取决于 2031 年试制线和 2033 年设备实用化能否按期实现。

**标签**: `#EUV lithography`, `#semiconductor manufacturing`, `#ASML`, `#TSMC`, `#photomask`

---

<a id="item-tech-news-3"></a>
### [Anthropic 限制新模型 14 天内用于下一代研发并推迟预训练](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

Anthropic 首席执行官达里奥·阿莫迪在 11 月 30 日的博客文章中表示，公司每训练出一个推进前沿的模型，头 14 天内不会将其用于开发后续模型的研究，以此给“递归自我改进”设限。他还称，下一代模型的预训练已从 11 月推迟到 1 月，至少延后六周，以加强安全防护；这不是因为发生了安全事件，而是主动提高标准，若到 1 月进展不理想还会继续推迟。公司同时推迟了一款前沿模型的全面内部部署，并暂停了新前沿模型的公开发布。

telegram · zaihuapd · 11月30日 15:15

**「背景」** 阿莫迪这篇文章是《We Must Pace the Frontier》系列的第二部分，延续其以公司自愿措施为前沿模型开发“定速”的主张。所谓“递归自我改进”，指模型能力提升后又被用于改进下一代模型、形成自我加速循环；Anthropic 对新模型设 14 天限制，针对的正是这一环节。外部报道称公司把推迟归因于安全优先，但也有批评者质疑相关防护是否同时服务于其竞争利益。

**「社区讨论」** 在 Hacker News 讨论中，多位评论者怀疑这种自愿限速能否在激烈竞争中维持，认为“宣布暂停后很快又发新模型”的先例降低了可信度；也有人主张不应跟随美国实验室放慢，而应让其他地区实验室继续加速。还有评论者质疑究竟是谁在设定前沿模型的节奏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://gizmodo.com/anthropic-delays-next-ai-model-training-as-sabotage-allegations-swirl-2000846921">Anthropic Delays AI Model Training Amid Sabotage Claims</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#frontier models`, `#AI governance`, `#recursive self-improvement`

---

<a id="item-tech-news-4"></a>
### [Anthropic 发布四篇格密码论文，称未威胁 ML-KEM 与 ML-DSA](https://twitter.com/justalexoki/status/2127397764250456277) ⭐️ 7.0/10

Anthropic 发布了四篇格密码理论论文，其中一篇提出的量子算法在理论上能以更快的渐近速度求解 ML-KEM 和 ML-DSA 所依赖的部分数学问题。Anthropic 称该结果只在密钥长度远超现实使用条件时成立，在实际密钥长度下比现有方法慢得多，未能扩展为现实威胁，因此仍将这两项后量子标准视为最强的公钥算法之一。相关结果由未发布的 Claude 模型发现；草稿已交给外部密码学家和美国政府审阅，Anthropic 表示这对当今安全系统没有实际后果，并建议继续采用混合方案和可快速切换的系统向后量子密码迁移。

hackernews · aklein · 11月30日 15:41 · [社区讨论](https://news.ycombinator.com/item?id=50701252)

**「背景」** ML-KEM 和 ML-DSA 是两项基于格问题的后量子公钥标准，其安全性依赖相关格问题难以求解；任何声称在这些问题上取得渐近加速的结果，都会直接触及后量子迁移所依赖的安全假设。CIRG 的初步评估将 Anthropic 最突出的主张概括为一种量子准多项式时间算法，可攻击某些 module-lattice 问题，包括部分 Ring-LWE 和 Module-LWE 版本。

**「影响」** 对使用 ML-KEM 和 ML-DSA 的组织而言，目前没有证据要求更换算法或紧急升级；Anthropic 的建议是继续向后量子密码迁移，并采用混合方案及可快速切换的部署，以保留算法被替换时的操作空间。

**「社区讨论」** 评论者尝试厘清威胁范围：一人把标准采用较小密钥的格方案类比为只允许使用梅森素数的 RSA，并质疑这是否削弱了安全性；另一人则怀疑仅靠猜测就能还原 127 字符的论文标题。这些是讨论中的推测和质疑，并非已确认的技术结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic ’s Findings on Lattice Cryptography</a></li>
<li><a href="https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/">Relax, Anthropic Probably Didn’t Break Encryption. | WIRED</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum cryptography`, `#lattice cryptography`, `#AI-assisted cryptanalysis`

---

<a id="item-tech-news-5"></a>
### [Nvdriver：洁净室开源 Rust Nvidia Linux 内核驱动](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

GitHub 上出现了名为 nvdriver 的项目，定位为面向 Nvidia GPU 的洁净室、开源 Rust Linux 内核驱动，并在 Hacker News 上引发讨论。现有公开材料没有给出已支持的 GPU 型号、内核版本、性能数据或可安装版本，也未说明它与 Nvidia 官方开源内核模块的关系，因此尚不能视为经过验证的替代驱动。对希望以开源方式支持 Nvidia 硬件的 Linux 用户而言，它目前只是一个待检验的候选实现。

hackernews · rreyes1979 · 11月30日 12:24 · [社区讨论](https://news.ycombinator.com/item?id=50698903)

**「背景」** NVIDIA 在 Linux 上长期以闭源内核模块提供 GPU 驱动，而官方其实已在 GitHub 发布 open-gpu-kernel-modules 开源内核模块仓库；正因如此，讨论中有读者直接追问 nvdriver 与官方开源内核模块究竟有何不同，并认为剩余的专有部分主要在用户态而非内核驱动（tool-2-2 中的评论）。nvdriver 仓库自述为「净室」（clean-room）、\`\#\!\[no\_std\]\` 的 Rust Linux 内核驱动，目标是成为 NVIDIA 专有内核驱动的直接替代品，把硬件控制权交还用户（tool-2-1）。不过据同一讨论，仓库本身并未说明「净室」具体指哪种做法，这也是社区围绕其合法性与实际定位展开争论的由来（tool-2-2）。

**「社区讨论」** 有评论者结合曾参与 AMD GPU 驱动开发的经验指出，厂商代码中包含大量未公开的微缓存使能、chicken bits 和内存访问基数等设置，洁净室项目很难仅凭外部信息复现这些细节。另有人期待该驱动能缓解 GV100 等显卡的支持限制，也有人追问它与 Nvidia 官方 open-gpu-kernel-modules 的区别，并讨论洁净室实现的法律边界。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/QuixiAI/nvdriver">GitHub - QuixiAI / nvdriver · GitHub</a></li>
<li><a href="https://news.ycombinator.com/item?id=50698903">Nvdriver is a clean - room , open-source Rust Linux kernel driver for...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Linux kernel`, `#Rust`, `#open-source`, `#GPU drivers`

---

<a id="item-tech-news-6"></a>
### [Roc 0.1.0 发布：历经八年开发](https://rtfeldman.com/roc-0.1.0) ⭐️ 7.0/10

Roc 语言发布 0.1.0 版本，发布信息称该项目已历经八年开发。现有材料未列出完整功能清单或兼容性说明，社区讨论主要集中在其编译速度、热重载和错误处理体验。对语言与工具链开发者而言，这是一个可供评估的早期版本，而非已广泛采用的成熟平台。

hackernews · DrDeadCrash · 11月30日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=50698834)

**「背景」** Roc 是一门以“快、友好、函数式”为口号的编程语言，设计目标是编译速度快于 Go、生成程序的运行速度接近 Rust，并配套易用的工具链。该项目由 Richard Feldman 等人以较小团队推进，官网列出的募资目标是每月 4000 美元，用于支持一名长期贡献者全职开发。历经八年开发后到达 0.1.0，这些背景说明它是长期投入后的阶段性版本节点，而非突然出现的新项目。

**「影响」** 对考虑采用 Roc 的开发者，已有评论者称用其构建了 Joy Web 框架和 Bliss Writer 剧本软件，可作为实际使用参考；但 0.1.0 的早期状态意味着稳定性和生态支持仍应视为待验证项。

**「社区讨论」** 有评论者表示已用 Roc 两年，称赞编译速度快、热重载改善开发体验，并认为错误处理设计出色；另一位评论者则对早期语言能否支撑 Web 服务器、GUI 等复杂软件表示犹豫。关于错误处理，评论特别提到可只处理想处理的错误、其余向上游传播的联合错误机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rtfeldman.com/roc-0.1.0">Roc version 0 . 1 . 0 , eight years in the making</a></li>
<li><a href="https://www.roc-lang.org/">The Roc Programming Language</a></li>

</ul>
</details>

**标签**: `#programming languages`, `#Roc`, `#error handling`, `#developer tooling`, `#software releases`

---

<a id="item-tech-news-7"></a>
### [DeepSeek 单模型周调用量破百万亿 Token，中国模型合计达美国 9 倍](https://www.yicai.com/news/103459685.html) ⭐️ 7.0/10

OpenRouter 11 月 23 日至 29 日的数据显示，DeepSeek 的 V4.1-Flash-1017 单周调用量达到 100 万亿 Token，环比增长 54%，刷新该平台单模型纪录，并占平台当周调用量近四成。同期调用量前十中，中国模型占 7 席、合计 165.94 万亿 Token；美国模型占 3 席、合计 18.27 万亿 Token，中国模型约为美国模型的 9 倍，且前者已连续 31 周居首。OpenRouter 说明，这些数字只统计经其平台的流量，不等同于全球市场份额。

telegram · zaihuapd · 11月30日 09:31

**「背景」** OpenRouter 是一个汇集多家大模型 API 的调用平台；这里所说的周调用量，是按经该平台转发和计量的输入、输出 Token 规模统计的。由于统计范围仅限 OpenRouter 自身流量，这些数字可用于观察平台内各模型的使用热度，但不能直接等同于全球市场份额。

**标签**: `#DeepSeek`, `#OpenRouter`, `#LLM usage`, `#China AI`, `#token volume`

---

<a id="item-tech-news-8"></a>
### [微步在线永久下架开源 AI 渗透测试平台 CyberStrikeAI](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html) ⭐️ 7.0/10

微步在线（ThreatBook）宣布立即停止开源 AI 渗透测试平台 CyberStrikeAI，并将平台及相关项目从 GitHub 等开源社区永久移除；该公司今年 9 月底刚完成对该平台的收购。微步在线称该工具被威胁行为者滥用于自动化攻击，并提醒用户警惕其他地方出现的分支版本，不要轻信其安全性和可靠性。下架前，该项目在 GitHub 上有超过 1300 个分支和 7400 个星标，目前仍有独立分支可以访问。Infrawatch 报告显示，CyberStrikeAI 占其追踪的 AI 攻击框架检测量的 19.7%，仅次于 ARTEX 的 51.4%。

telegram · zaihuapd · 11月30日 13:44

**「背景」** CyberStrikeAI 是微步在线在 2026 年 9 月底完成收购的开源 AI 渗透测试框架，下架前在 GitHub 上有超过 7400 个星标和 1300 个分支。此次永久移除发生在收购约两个月后，公司称该工具被威胁行为者滥用于自动化攻击。

**「影响」** 对仍依赖 CyberStrikeAI 或其分支的安全团队来说，原项目下架意味着不再有该项目官方仓库作为上游来源，而微步在线又提醒分支版本的安全性和可靠性不可轻信；继续使用现有分支的组织需要自行审计代码，若需要明确支持则应评估替代工具。

**标签**: `#AI security`, `#open source`, `#penetration testing`, `#cybersecurity`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 的 GPU 原生后缀解码](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2) ⭐️ 9.0/10

rss · vLLM Blog · 11月30日 00:00

**「背景」** 此前 vLLM 的 suffix 解码依赖 Arctic Inference 的 CPU 后缀树，每步都得把最新采样 token 取回主机，因此只能跑在 V1 runner 且无法启用异步调度；v0.34.0 移除 V1 后，需要一套完全驻留 GPU 的实现。

**「方案」** 作者把推测器搬进 Model Runner V2：每步用 Triton 在请求自身历史中找最长匹配，同时从仅收录已完成响应的 GPU 环形语料库中，用 2/4-token 哈希索引取候选，再逐 token 回验、按匹配长度投票并择长生成固定 k 个草稿。固定宽度便于 CUDA 图，但空槽填充会浪费验证，因此自适应验证用按来源、匹配长度和位置统计的整数置信度，按批决定验证多少槽；排序摄入与 atomic\_max 使各 TP rank 无需通信即得到一致草稿。哈希索引相对精确搜索损失约 1% 接受率，且不索引进行中的响应；默认语料和索引占 36 MB，并影响种子可复现性。厂商报告显示，v0.34.0 在 1–64 并发离线吞吐较旧实现快 1.05–1.22 倍，128–256 同后端快 1.19–1.33 倍，高负载下仍快于无推测；自适应验证从约 32 并发起成为必需，单请求 TTFT 为 126 ms 对 73 ms，GSM8K 准确率保持 82.6–83.2%。

**「启示」** 其核心论点是：无需草稿模型的后缀推测只要做到设备驻留，并用自适应验证控制高并发下的验证成本，就能把重复性负载转化为稳定吞吐收益；但它并非通用加速器，收益取决于输出重复度、并发和配置。

**标签**: `#speculative decoding`, `#suffix decoding`, `#GPU kernels`, `#vLLM`, `#LLM inference`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国对部分腿式机器人相关物项实施出口管制](https://www.news.cn/fortune/20261130/b5e6ada4ad54476bb917581e872cefb8/c.html) ⭐️ 7.0/10

中国商务部 11 月 30 日宣布，以维护国家安全为由，对部分先进腿式机器人及相关零部件和软件实施出口管制，出口商向海外销售前须申请许可证。

telegram · zaihuapd · 11月30日 15:45

**「背景」** 腿式机器人可执行侦察、排爆等任务；新规针对这类军事用途产品，以及同时具有军事和民用用途的物项。

**标签**: `#export controls`, `#robotics`, `#China trade policy`, `#dual-use technology`, `#national security`

---