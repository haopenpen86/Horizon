---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 39 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Astral 发布 Ty 1.0 并推荐生产使用](#item-tech-news-1) ⭐️ 8.0/10
2. [亚马逊 Ergo：开放权重但限改安全对齐](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol Spaces 公测上线，支持私密与选择性共享数据](#item-tech-news-3) ⭐️ 8.0/10
4. [英伟达发布太空计算平台，与 SpaceX 共设计 Kyber Galaxy](#item-tech-news-4) ⭐️ 8.0/10
5. [DeepMind 公布 CellGemma 细胞反应预测模型](#item-tech-news-5) ⭐️ 7.0/10
6. [L3Harris 称已查明全美航班停飞的 FAA 系统故障原因](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepSeek 开源华为升腾 DeepInfer 推理代码](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [沃伦·巴菲特去世，享年 96 岁](#item-finance-news-1) ⭐️ 8.0/10
2. [Nscale 与腾讯、字节跳动签署算力租约，FT 估算价值约 30 亿美元](#item-finance-news-2) ⭐️ 8.0/10
3. [中国将限制大型人形机器人及相关技术出口](#item-finance-news-3) ⭐️ 7.0/10
4. [中国将 49 国单方面免签政策延长至 2028 年 12 月 31 日](#item-finance-news-4) ⭐️ 7.0/10
5. [广电总局部署微短剧专项治理 要求新上线作品“凡播必审”](#item-finance-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Astral 发布 Ty 1.0 并推荐生产使用](https://astral.sh/blog/ty-1.0) ⭐️ 8.0/10

Astral 发布 Ty 1.0，并称这款 Python 类型检查器和语言服务器已达到可供生产使用的程度，推荐在生产环境中采用。Astral 称 OpenAI 已将 ty 作为默认且部署最广的类型检查器，覆盖数百万行关键 Python 代码；其内部迁移到 ty 后，中位速度提升 24 倍，峰值内存占用降低 73%。这些性能数据来自 Astral 的自述，并非独立复测。Ty 内置 Django 支持，但前提是同时安装 django-types 包。

hackernews · burntsushi · 12月1日 16:55 · [社区讨论](https://news.ycombinator.com/item?id=50717444)

**「背景」** Python 类型检查器用于在运行前核对类型标注，语言服务器则为编辑器提供跳转定义、补全等能力；常见替代工具包括 mypy 和 Pyright。Ty 在发布 1.0 前处于 beta 阶段，已有团队在早期 beta 中从 Pyright 迁移并报告速度提升，也有用户将其与 Pyrefly 进行对比。

**「影响」** 对于看重类型检查和跳转速度的大型 Python 代码库，Ty 提供了一个可试迁移的选项；但 Django 项目需额外安装 django-types，复杂元编程代码仍可能产生大量误报，团队在迁移前应按自身代码库做基准验证。

**「社区讨论」** 评论中有人称在早期测试版从 Pyright 迁到 Ty 后速度明显提升、遇到的问题已修复，也有人表示曾因效果不如 Pyrefly 而换回。另有用户批评发布文章的基准图标注不清，并指出 Django 类型检查需要调整代码写法，复杂元编程项目仍可能产生大量误报。

**标签**: `#Python`, `#type-checking`, `#developer-tools`, `#language-server`, `#Astral`

---

<a id="item-tech-news-2"></a>
### [亚马逊 Ergo：开放权重但限改安全对齐](https://www.aboutamazon.com/amazon-ergo) ⭐️ 8.0/10

亚马逊发布了其首个开放权重模型 Ergo，并称在 Amazon Bedrock 上按每百万输入 token 1 美元、缓存输入 token 0.03 美元、输出 token 3 美元计费，运行于 Trainium3，输出速度超过每秒 400 个 token。亚马逊还报告该模型基准表现强劲，但所给材料主要指向外部链接，这些基准与吞吐数据尚未经独立验证。其许可证禁止使用或协助他人使用 Ergo 故意绕过亚马逊设置的安全措施或模型对齐，因此“开放权重”附带明显限制。

hackernews · mtw14 · 12月1日 17:52 · [社区讨论](https://news.ycombinator.com/item?id=50718402)

**「背景」** 开放权重（open weights）指训练后的模型权重可下载并自行部署，Amazon 将 Ergo 权重发布在 Hugging Face，同时通过 Bedrock 提供托管版本；这不等同于开源，具体权利由 2026 年 12 月 1 日生效的 Ergo 许可证界定。Ergo 采用混合专家（MoE）架构，总参数 1.1 万亿、每个 token 激活 550 亿，这种设计用较大的总容量换取较低的推理成本。

**「影响」** 对开发者而言，Ergo 既可在 Bedrock 上按每百万输入/输出 token 1/3 美元调用，也可从 Hugging Face 下载权重，在自有硬件上运行并用自有数据定制。不过，社区引述的许可证条款禁止利用该模型故意绕过或关闭 Amazon 的安全对齐，因此若微调目标是去除拒答行为，就会面临合规风险，部署前应先审查该条款。

**「社区讨论」** 评论者对“开放权重”的定性存在分歧：有人援引许可证的禁用条款，认为禁止修改权重以关闭拒答并不符合开放权重；也有人认为其架构虽常规，但预训练与后训练强化学习带来了出色表现。还有用户体验后指出，不同 reasoning effort 档位与实际耗时和 token 用量并未清晰对应，并对低价与高速表示期待。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html">Amazon Ergo Open-Weights License - Amazon Bedrock</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Open-Weight LLM - Amazon Ergo - AWS</a></li>
<li><a href="https://explainx.ai/blog/amazon-ergo-open-weight-bedrock-trainium3-december-2026">Amazon Ergo Open Weights: Price, Speed, How to Try - explainx.ai</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html">Amazon Ergo-1.0 - Amazon Bedrock - docs.aws.amazon.com</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#Amazon`, `#LLM licensing`, `#AWS Trainium`, `#model performance`

---

<a id="item-tech-news-3"></a>
### [AT Protocol Spaces 公测上线，支持私密与选择性共享数据](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol 已上线 Spaces 公测，为这个此前只能公开发布数据的网络引入私密和选择性共享模型。用户数据仍存放在自己的 PDS（个人数据服务器）中，并可关联到一个“空间”；其他用户加入该空间后，即获得从该 PDS 读取相关数据的权限。空间规模可从个人日记扩展到数千甚至数百万人的社区，官方将其定位为供开发者构建应用的平台，而非现成的终端用户功能。当前仍是公测而非最终版本，所给材料也未展开完整的权限与兼容性细节。

rss · Simon Willison · 12月1日 20:48

**「背景」** AT Protocol 是 Bluesky 使用的开放协议和网络，用户数据存放在各自的 PDS（个人数据服务器）上，其中免费的 bsky.social 是最主流的托管选择。在 Spaces 之前，发布到该协议上的内容都是公开的，并会被广泛镜像到公共网络中，因此引入私密和选择性共享数据属于协议层面的结构性扩展。

**「影响」** 对基于 AT Protocol 的开发者而言，现在可以把私密或群组数据保留在用户自己的 PDS 上，并围绕空间成员关系构建应用；这也意味着应用需要处理此前公开网络不需要的空间访问模型。由于目前只是公测，依赖 Spaces 的产品应把接口和权限行为可能变化视为上线风险。

**「社区讨论」** Hacker News 评论者整体表现出兴奋：有人询问哪些过去难以实现的项目现在可行，也有人称已在 alpha 阶段与朋友用 Spaces 搭建小应用。另有评论提出具体用途，例如让 Tangled 支持私有仓库，或把加密后的数据存到 ATProto 或任意服务器上。

**标签**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#data portability`

---

<a id="item-tech-news-4"></a>
### [英伟达发布太空计算平台，与 SpaceX 共设计 Kyber Galaxy](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex) ⭐️ 8.0/10

英伟达发布面向太空数据中心的计算平台，核心是与 SpaceX 共同设计的 Kyber Galaxy 系统；该系统基于 Vera Rubin NVL72，体积为地面版本的三分之一。英伟达称，该系统计划由 SpaceX 的太阳能卫星送入近地轨道，用于处理卫星观测数据，并承接来自地面的 AI 推理任务。目前公布的是产品与合作计划，尚无发射时间、部署规模或独立验证信息。

telegram · zaihuapd · 12月1日 13:46

**「背景」** 英伟达把 Kyber Galaxy 定位为面向轨道数据中心的加速计算基础设施：它采用紧凑、高密度的太空级设计，把 Vera Rubin NVL72 级别的算力带入近地轨道，并利用太空充足的太阳能和辐射散热。相比地面数据中心，这类系统还需满足体积、供电和散热等部署约束。

**「影响」** 对卫星运营方和 AI 开发者而言，若该方案按其所述目标实现，观测数据处理和部分地面推理任务可转到近地轨道执行；现阶段应将其视为尚待发射和在轨验证的合作计划，而不是已经可采购的服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/edge-computing/space-computing/">Space Computing: On-Orbit AI &amp; Accelerated Computing | NVIDIA</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#SpaceX`, `#space data centers`, `#AI infrastructure`, `#orbital computing`

---

<a id="item-tech-news-5"></a>
### [DeepMind 公布 CellGemma 细胞反应预测模型](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) ⭐️ 7.0/10

Google DeepMind 公布 CellGemma，这是一个用于预测细胞反应、目标是加速癌症研究的模型。现有材料只说明这是其官方研究博客中的公告，未给出模型规模、训练数据、基准分数、许可证或开放范围等细节。因此目前只能确认其研究方向，尚不能判断实际预测能力或是否可供外部使用。

hackernews · carlesonielfa · 12月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=50717614)

**「背景：基于 Gemma 的开放细胞模型」** CellGemma 建立在 Gemma 4 E4B 架构之上，是一个轻量级开放模型，输入基线基因表达和扰动信息，用来预测细胞对药物或基因扰动的反应。Google DeepMind 将其定位为面向候选疗法细胞反应预测的开放基础模型，延续了用 Gemma 系列开放模型处理专业科学任务的路线。

**「对研究团队的实际影响」** 对药物发现团队来说，具体影响是可以在投入湿实验之前，用这个模型对成千上万个候选药物和基因靶点做虚拟筛选，据此决定优先验证哪些方案。由于它是以开放权重形式发布的，研究机构还能在自己的细胞数据上部署和微调，而不必依赖 Google 的托管服务；不过公告并未提供独立复现的基准结果，这一筛选价值在多大程度上成立，仍取决于模型在自有细胞系上的预测可靠性。

**「社区讨论」** 评论区对该模型的实际价值看法不一：有人期待 AI 能扩大癌症研究规模，也有人追问其相对“预测平均响应”这一基线的提升幅度、训练突破和新颖性。另有评论者关注模型规模、许可证和方法，并质疑它与常规基因表达通路搜索的区别。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>
<li><a href="https://huggingface.co/google/cellgemma-e4b">google / cellgemma -e4b · Hugging Face</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>
<li><a href="https://www.zdnet.com/innovation/google-cellgemma-cancer-research-advance-ai-public-benefit/">How Google’s CellGemma model could improve cancer research ...</a></li>

</ul>
</details>

**标签**: `#AI for science`, `#cancer research`, `#cell response prediction`, `#Google DeepMind`, `#machine learning`

---

<a id="item-tech-news-6"></a>
### [L3Harris 称已查明全美航班停飞的 FAA 系统故障原因](https://www.local3news.com/regional-national/cause-of-faa-systems-failure-that-grounded-flights-nationwide-identified-contractor-says/article_194bc6e5-67cd-57e0-9cf9-ee66f381e067.html) ⭐️ 7.0/10

L3Harris 表示已查明一起导致全美航班停飞的 FAA 系统故障的原因，相关信息来自该公司发布的新闻稿。但目前可获得的材料没有给出具体技术细节，包括受影响的系统、故障发生与恢复的时间、涉及的设备或版本，也没有说明该结论是否得到 FAA 独立确认或相关修复是否完成。因此现阶段能确认的只是承包商单方面给出了原因归属，事件的影响范围与根因仍缺乏公开、可核实的说明。

hackernews · firesteelrain · 12月1日 02:45 · [社区讨论](https://news.ycombinator.com/item?id=50710127)

**「背景」** 此次全国性停飞发生在 11 月 13 日，当时 FAA 系统出现大范围故障；L3Harris 是 FAA 的主要电信承包商。Masslive 指出，这是过去 25 年来第三次全国性停飞，事后已采取临时措施。

**「影响」** 对航空公司和旅客而言，直接后果已经发生：美国联邦航空管理局（FAA）在 11 月 13 日因设备故障下令全国停飞，持续近四小时，这是自 2001 年 9 月 11 日以来第二次全国停飞。L3Harris 现在将故障指向新接入的网络设备向系统其他部分泛洪数据；但在原因被独立验证、修复措施落实之前，“已找到原因”并不等于风险解除。后续网络割接前，应先用流量基线确认新设备不会冲击既有系统。

**「社区讨论」** 评论者普遍认为现有解释过于笼统：有人追问这在网络工程或航空业老化铜线系统升级的背景下是否可信，认为信息模糊到无法判断是真因还是推诿。一位评论者结合工业网络经验指出，在割接前通过 SPAN 端口配合 Zeek 或 Wireshark 做数周的被动流量基线，成本远低于一次地面停飞，而缺少基线正是遗留设备隐藏依赖常被忽略的原因；另有评论对 500 亿美元的空管重建费用表示惊讶。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnn.com/2026/11/30/us/cause-faa-systems-failure">Cause of FAA systems failure that grounded flights nationwide ...</a></li>
<li><a href="https://www.masslive.com/news/2026/12/faa-contractor-reveals-likely-cause-of-system-failure-before-nationwide-ground-stop.html">FAA contractor reveals likely cause of system failure before ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/11/16/after-a-nationwide-ground-stop-us-faces-aviation-infrastructure-questions">After a nationwide ground stop, US faces aviation ... | Al Jazeera</a></li>
<li><a href="https://edition.cnn.com/2026/11/30/us/cause-faa-systems-failure">Cause of FAA systems failure that grounded flights nationwide ...</a></li>
<li><a href="https://www.nytimes.com/2026/11/15/us/router-network-faa-airline-ground-stop.html">What to Know About the Cause of the FAA ’s Nationwide Ground Stop...</a></li>

</ul>
</details>

**标签**: `#FAA`, `#air traffic control`, `#network outage`, `#legacy systems`, `#infrastructure reliability`

---

<a id="item-tech-news-7"></a>
### [DeepSeek 开源华为升腾 DeepInfer 推理代码](https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg) ⭐️ 7.0/10

12 月 1 日的 Telegram 帖子称，DeepSeek 已开源面向华为升腾平台的 DeepInfer 生产级推理代码，优化覆盖核心算子、通信与内存管理、推理流程和任务调度；该系统据称已承接 DeepSeek V4.1 Flash 的大规模线上流量。帖子给出的升腾 950DT-PC16 UBL128 数据为：线上平均输入 98K Tokens、P50 首字时延 277 ms、单流输出 138 Tokens/s，按闲时价格折算单卡每小时收入 118 元。上述模型名称、机型、性能和收入数字均未附原始来源或独立复现，帖文也未给出代码仓库和许可证，应视为待核实信息。

telegram · zaihuapd · 12月1日 12:34

**「背景」** DeepInfer 是 DeepSeek 自用的高性能推理框架，官方 GitHub 仓库称其支撑 DeepSeek 的大规模生产服务，本次开源版本提供的是面向规模化部署的离线推理能力，目前支持的模型为 DeepSeek-V4.1-Flash。据开发者社区解读，该引擎既不是托管 API 也不是模型本身，同时支持 Nvidia SM100 GPU 与华为升腾 950 NPU，因此这次发布也把升腾这条非英伟达加速路径纳入了同一套推理栈。

**「影响」** 对使用升腾平台的推理团队，最直接的用途是参照其算子、通信、内存和调度实现来评估自有部署；但在采用前需要确认代码仓库、许可证、升腾软件栈版本以及上述基准的测试条件，因为现有帖文没有提供这些信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/deepseek-ai/DeepInfer">GitHub - deepseek -ai/ DeepInfer : DeepInfer : High-performance...</a></li>
<li><a href="https://dev.to/cognitalk/deepseek-deepinfer-insane-engine-not-a-full-service-491i">DeepSeek DeepInfer : INSANE Engine, NOT a Full... - DEV Community</a></li>

</ul>
</details>

**标签**: `#LLM inference`, `#Huawei Ascend`, `#open source`, `#AI infrastructure`, `#hardware acceleration`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [沃伦·巴菲特去世，享年 96 岁](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 8.0/10

伯克希尔·哈撒韦宣布，沃伦·巴菲特于周二去世，享年 96 岁。他执掌公司约六十年，实现近 20%的年复合回报，约为标普 500 指数的两倍；CEO 和董事长职务已分别交给格雷格·阿贝尔和霍华德·巴菲特。

rss · CNBC Finance · 12月2日 00:04

**「背景」** 伯克希尔·哈撒韦最初是一家陷入困境的纺织公司，巴菲特从 1962 年开始买入，后来将其用作收购其他企业和股票的控股平台。

**标签**: `#Warren Buffett`, `#Berkshire Hathaway`, `#executive succession`, `#philanthropy`, `#investing`

---

<a id="item-finance-news-2"></a>
### [Nscale 与腾讯、字节跳动签署算力租约，FT 估算价值约 30 亿美元](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 8.0/10

英国算力租赁商 Nscale 与腾讯、字节跳动签署了未公开条款的算力租约，容量至少 30MW；英国《金融时报》估算其价值约 30 亿美元。腾讯将在其印尼站点获得 6000 张英伟达 GB300，占该站初始 24MW 容量的一半，并于 2027 年初交付；美国 11 月 19 日生效的新规要求此类向中国客户出租芯片算力的交易申请许可证，这批租约已进入审查范围。

telegram · zaihuapd · 12月1日 09:18

**「背景」** 美国商务部工业与安全局（BIS）的一项临时最终规则已于 2026 年 11 月 19 日生效。该规则把针对先进计算芯片的出口管制延伸到远程访问，因此，向中国客户出租海外芯片算力的交易同样需要申请许可证，并且不设延迟合规期。

**「影响」** 美国商务部工业与安全局的新规把向总部位于中国的企业出租芯片算力的数据中心纳入许可范围，Nscale 需就腾讯、字节跳动（以及阿里巴巴）的相关租约申请许可证，因此这批原定 2027 年初交付的算力能否按期落地，取决于美方是否放行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.govinfo.gov/content/pkg/FR-2026-11-19/pdf/2026-23529.pdf">74970 Federal Register /Vol. 91, No. 222/Thursday, November ...</a></li>
<li><a href="https://www.mayerbrown.com/en/insights/publications/2026/11/bis-extends-chip-controls-to-remote-access-and-tightens-license-requirements">BIS Extends Chip Controls to Remote Access and Tightens ...</a></li>
<li><a href="https://www.cnbc.com/2026/11/26/neoclouds-nvidia-china-ai.html">Nvidia chip buyers told to rule out Chinese renters to ... - CNBC</a></li>
<li><a href="https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f?syn-25a6b1a6=1">Nscale ’s Chinese AI deals face scrutiny amid new US chip controls</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-19/nscale-s-bytedance-deal-faces-scrutiny-under-us-chip-curbs">Nscale ’s ByteDance Agreement Faces US Scrutiny Over AI Chip...</a></li>

</ul>
</details>

**标签**: `#AI compute`, `#export controls`, `#Tencent`, `#ByteDance`, `#data centers`

---

<a id="item-finance-news-3"></a>
### [中国将限制大型人形机器人及相关技术出口](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

中国商务部和海关总署宣布，自 12 月 29 日起，对带腿或轮式移动、重量至少 80 公斤（含电池）或 65 公斤（不含电池）的大型人形机器人及相关软件和技术实施出口限制，理由是国家安全，出口需向商务部申请许可证。

rss · CNBC Finance · 12月1日 15:37

**「背景」** 这是中国近期一系列旨在防止技术外流的技术出口管制措施中的最新一项。此前 9 月生效的规定允许对违反技术出口管制的人员实施出境限制；官方一年前还警告，国内人形机器人行业已有逾 150 家企业。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and underlying tech</a></li>

</ul>
</details>

**标签**: `#China export controls`, `#humanoid robots`, `#technology policy`, `#national security`, `#robotics industry`

---

<a id="item-finance-news-4"></a>
### [中国将 49 国单方面免签政策延长至 2028 年 12 月 31 日](https://cs.mfa.gov.cn/zyxx/202612/t20261201_12070696.html) ⭐️ 7.0/10

中国外交部 12 月 1 日宣布，对法国、德国、日本、俄罗斯、英国等 49 国的单方面免签政策延长至 2028 年 12 月 31 日 24 时；外交部发言人毛宁称，此举意在进一步扩大高水平对外开放、便利中外人员往来。

telegram · zaihuapd · 12月1日 11:10

**「背景」** 这一单方面免签政策允许 49 国普通护照持有人以商务、旅游、探亲或过境为目的免签入境中国，停留不超过 30 天。

**「影响」** 据中国国家移民管理局，这 49 国普通护照持有者以商务、旅游、探亲或过境为目的可免签在华停留最多 30 天；此次将免签延长至 2028 年底，使航空公司、酒店和入境旅游企业能够按此安排未来两年的航线运力与产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dw.com/en/china-extends-visa-free-policy-for-49-countries-including-germany/a-80103191">China extends visa - free policy for 49 countries</a></li>
<li><a href="https://www.reuters.com/world/asia-pacific/china-extends-visa-free-policy-end-2028-2026-12-01/">China extends visa-free policy to end-2028 - reuters.com</a></li>
<li><a href="https://en.nia.gov.cn/n147418/n147463/c183390/content.html">List of Countries Covered by Unilateral Visa Exemption Policies</a></li>

</ul>
</details>

**标签**: `#China visa policy`, `#inbound travel`, `#tourism`, `#policy extension`, `#international business travel`

---

<a id="item-finance-news-5"></a>
### [广电总局部署微短剧专项治理 要求新上线作品“凡播必审”](https://content-static.cctvnews.cctv.com/snow-book/index.html?toc_style_id=feeds_default&amp;amp;item_id=5963897379788121646&amp;amp;channelId=1119) ⭐️ 7.0/10

国家广播电视总局 12 月 1 日召开微短剧专项治理推进会，称今年以来全网下线有害低俗微短剧 19.5 万部次。会议部署八方面举措，要求大幅降低“霸总”“重生”等题材占比、年底前全量取消“看剧送现金”，新上线微短剧须“凡播必审”。

telegram · zaihuapd · 12月1日 16:12

**「背景」** 今年 6 月，国家广播电视总局已部署开展微短剧有害低俗内容和侵权盗版专项治理，此次会议是在前期治理基础上的进一步部署。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fanta-21.com/manyvoices/read/news_cctv_com_2026_06_03_artirazrzldko3uhjfzkwrc1260603_shtml_d6b9e0cc">fanta-21.com/manyvoices/read/news_cctv_com_ 2026 _06_03...</a></li>

</ul>
</details>

**标签**: `#China media regulation`, `#micro-drama industry`, `#content moderation`, `#online platforms`

---