---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 33 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Gravity Linux 为 M4 Mac 带来 Vulkan 1.4 支持](#item-tech-news-1) ⭐️ 8.0/10
2. [开源项目记录 OnePlus Pad 2 Pro 运行原生 macOS](#item-tech-news-2) ⭐️ 7.0/10

**科技博客**
1. [Atlas 950 SuperPoD 上的 DeepSeek-V4.1-Flash 解码优化](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [三部门：2027 年起小汽车、摩托车等消费税改在零售环节征收](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Gravity Linux 为 M4 Mac 带来 Vulkan 1.4 支持](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.0/10

Gravity Linux 发布了面向 M4 Mac 的版本，并包含 Vulkan 1.4 支持，为这些 Apple Silicon 设备提供了一条新的 Linux 运行路径。该发布在 Hacker News 上引发讨论，焦点集中在音频架构与向 Linux 主线合入的可能性。来源标题还提到 M5 即将发布，但所给材料未提供可核实细节，因此不能视为已确认信息。

hackernews · ADevWithAnIdea · 12月13日 19:39 · [社区讨论](https://news.ycombinator.com/item?id=50880229)

**「背景」** Gravity Linux 为 Apple Silicon Mac 提供 Linux 支持，需要自行补齐引导、内核与音频等底层组件；据其发布材料，该版本引入用户态音频守护进程 beatdropd，该守护进程通过黑盒逆向 macOS 音频栈构建，并配合重新设计的内核驱动和配套引导程序。相关介绍称，beatdropd 采用逐台设备的扬声器校准和自定义 DSP，并以 fail-closed 方式处理扬声器保护。

**「影响」** 对 M4 Mac 用户而言，这一版本增加了运行 Linux 并使用 Vulkan 1.4 的选择；不过有评论者称目前仍无法完全移除 macOS，且相关支持能否进入上游主线尚不明确，用户可能仍需依赖项目自身的发行版与维护。

**「社区讨论」** 社区讨论中，amluto 认为 Gravity 的 beatdropd 采用内联 DSP，处理输出样本并监测 sense 数据，停止转发样本即可阻断输出，因此比 Asahi 依赖带外监测的 speakersafetyd 更优；这是对两种音频安全设计的比较意见。多名用户希望相关 Mac 支持能合入上游，以便在任意 Linux 发行版上运行，其中有人提到希望在最新一代 MacBook 上完整运行 NixOS。

<details><summary>参考链接</summary>
<ul>
<li>Support for M4 Class Macs with Vulkan 1.4; Significant M5 Progress; Release/Progress Update — Gravity Linux</li>
<li>Gravity Linux M4 Vulkan 1.4: Inside Its GPU Architecture | CodeSource</li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#Vulkan`, `#Open Source`, `#Hardware`

---

<a id="item-tech-news-2"></a>
### [开源项目记录 OnePlus Pad 2 Pro 运行原生 macOS](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 7.0/10

GitHub 项目 yzddmr6/onepluspad-2pro-macos 通过英文 README 记录如何在 OnePlus Pad 2 Pro 这款非苹果 ARM 平板上运行原生 macOS，并在 Hacker News 上引起关注。现有材料将其定位为实验性的操作系统移植（bring-up）工作，可供有兴趣在非苹果 ARM 硬件上进行系统适配的开发者参考。

hackernews · subtlemuffins · 12月13日 21:00 · [社区讨论](https://news.ycombinator.com/item?id=50881180)

**「背景」** macOS 只由 Apple 面向自家设备提供；即便 Apple Silicon 与这类平板同属 ARM 架构，其引导链、固件接口和驱动仍依赖 Apple 平台。要把原生 macOS 移植到 OnePlus Pad 2 Pro（OPD2413，平台代号 erhai，基于高通 SM8750P）这样的非 Apple ARM 平板，需要针对具体硬件适配引导和驱动支持；该项目当前列出的支持范围是 256 GB 和 512 GB 存储、12 GB 或 16 GB 内存的 OPD2413 机型。

**「实际影响」** 该项目目前仅针对 OnePlus Pad 2 Pro，README 列出的可用输入为触摸、压感手写笔和磁吸键盘，并需自行准备 macOS 授权许可，因此它并非可移植到其他骁龙平板的通用安装方案。希望尝试的用户应把外设兼容性和授权前提视为当前实验性部署的实际限制。

**「社区讨论」** 评论者重点讨论了这类移植在 AI 辅助下的工作方式：Wowfunhappy 询问代理如何在操作系统 bring-up 期间于目标硬件上自主测试，mortenjorck 则指出 README 中的安装片段是代理提示词而非 shell 命令。提交者 subtlemuffins 在评论中补充说该平板也能运行 Linux，并给出了 JohnTheFarm3r/erhai-distro 项目链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md">onepluspad - 2 pro - macos /README.en.md at main...</a></li>
<li><a href="https://reporank.net/en/repo/yzddmr6-onepluspad-2pro-mainline.html">Ubuntu Desktop for OnePlus Pad 2 Pro - Open Source Project Profile...</a></li>
<li><a href="https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md">onepluspad- 2 pro - macos /README.en.md at main...</a></li>

</ul>
</details>

**标签**: `#macOS`, `#OS porting`, `#ARM hardware`, `#hardware hacking`, `#OnePlus`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Atlas 950 SuperPoD 上的 DeepSeek-V4.1-Flash 解码优化](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · 12月14日 00:00

**「背景」** 在 64 卡 Atlas 950 SuperPoD 上推理含 384 个路由专家的 DeepSeek-V4.1-Flash 时，宽专家并行（wide EP）既能摊薄每卡专家数，也会放大通信、调度与主机提交开销；作者希望量化这些因素的净影响。

**「方案」** 作者在 vLLM Ascend 上以 DEP64（8 节点 64 NPU、每卡 7 个专家）运行 128K/1K、Mock KV 的合成负载。每 NPU 32 并发时，DEP8 到 DEP64 的单卡输出从 3,409.63 增至 6,604.65 tok/s（+93.7%），平均步时由 30.13 降至 15.80 ms；不过 DEP8 将 Engram 放在 CPU，其余配置在 HBM，因此不能全部归因于 EP。在均为 HBM 的 EP16–64 区间，步时缩短 5.66 ms，其中目标 MegaMoE 减少 5.39 ms；DEP32→64 吞吐仅再增 10.29%，收益递减。高 batch 下其结果略高于从官方图表近似读取的 DeepInfer，例如每 NPU 256 请求时 43.21 对 38.8 tok/s/user。框架优化包括合并并共享注意力元数据、将索引器准备放进并行流、按 NUMA 绑定 CPU 线程，以及用细粒度 TP 分片注意力输出投影和 LM head。MegaMoE 则用 MegaMHC 直写 MXFP4、AIV 融合 SwiGLU 与重量化、URMA 直写接收槽和 BF16 哨兵完成检测，使 W4A4 相对 W4A8 的核内加速从 batch 128 的 1.065× 升至 1,024 的 1.276×。作者说明这些结果来自合成负载、强制均衡路由和厂商自测，DeepInfer 对比也只是近似读图，仍需独立验证。

**「启示」** 作者认为，宽 EP 的收益主要来自每卡专家数下降带来的 MoE 阶段缩短，而后续解码优化将越来越受非 MoE 部分和主机侧调度制约；这些机制对大规模 MoE 服务有迁移价值，但当前证据仍属厂商自报。

**标签**: `#LLM serving`, `#expert parallelism`, `#MoE optimization`, `#Ascend NPU`, `#vLLM`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [三部门：2027 年起小汽车、摩托车等消费税改在零售环节征收](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 8.0/10

财政部、海关总署、税务总局 12 月 14 日联合发布公告，自 2027 年 1 月 1 日起，小汽车、摩托车、游艇、其他贵重首饰和珠宝玉石消费税由生产（进口）环节改至零售环节征收，消费者无需办理消费税纳税申报。公告同时将烟花爆竹消费税改为在生产（进口）环节按 10%、批发环节按 5%征收，合计税率仍为 15%。

telegram · zaihuapd · 12月14日 09:34

**「背景」** 消费税此前主要在小汽车、摩托车、游艇、贵重首饰和珠宝玉石的生产（进口）环节征收，税款由生产企业或进口商缴纳并计入价格，消费者购买时无需另行申报。此次公告后移上述 5 个品目的征收环节，同时将“鞭炮焰火”税目调整改称为“烟花爆竹”。

**「影响」** 征收环节后移后，小汽车、摩托车、游艇及珠宝玉石零售商将成为消费税纳税人；消费者仍从卖家处购买含税商品，且无需办理消费税纳税申报。

<details><summary>参考链接</summary>
<ul>
<li>明年1月1日起 我国调整部分消费税征收环节、税目、税率 · Nvdium</li>
<li>明年起消费税部分应税消费品征收环节后移 提供者 智通财经</li>
<li>明年1月1日起实施！小汽车等5个品目消费税征收环节后移，一文看懂→_新浪科技_新浪网</li>
<li>明年起我国调整小汽车、摩托车等消费税征收，征税环节从生产、进口后移至零售_凤凰网</li>

</ul>
</details>

**标签**: `#消费税改革`, `#中国财政政策`, `#汽车行业`, `#零售环节`, `#税收征管`

---