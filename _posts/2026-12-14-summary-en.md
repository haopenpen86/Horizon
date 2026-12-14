---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 33 items, 4 important content pieces were selected

---

**Technology News**
1. [Gravity Linux Adds M4 Mac Support With Vulkan 1.4](#item-tech-news-1) ⭐️ 8.0/10
2. [Native macOS bring-up on OnePlus Pad 2 Pro](#item-tech-news-2) ⭐️ 7.0/10

**Technology Blog**
1. [DeepSeek-V4.1-Flash Decode on Atlas 950 SuperPoD](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [中国将小汽车、摩托车等消费税改至零售环节征收](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Gravity Linux Adds M4 Mac Support With Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.0/10

Gravity Linux has released support for M4 Macs with Vulkan 1.4, according to the project&\#x27;s announcement. This gives M4 Mac users a Linux option from Gravity Linux, though the supplied material does not specify supported distributions, installation requirements, or hardware coverage. The item title also mentions an imminent M5 launch, but no details are provided.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**「Audio stack context」** Apple Silicon Macs have no public documentation for their audio hardware, so Linux support has depended on reverse-engineering the macOS audio stack. Gravity Linux&\#x27;s beatdropd is a userspace audio daemon built by black-box reverse-engineering macOS, shipped alongside a redesigned kernel driver and bootloader, and release coverage describes it as a fail-closed speaker-protection stack that applies per-unit speaker calibration and custom DSP rather than relying solely on monitoring.

**「Impact」** M4 Mac owners gain a Gravity Linux release rather than support from a mainstream distribution; the supplied material does not show that this support has been upstreamed.

**「Community Discussion」** One commenter argued that Gravity&\#x27;s audio path is &quot;dramatically superior&quot; to Asahi&\#x27;s because beatdropd acts as an inline DSP that processes output samples and monitors sense data, whereas Asahi&\#x27;s speakersafetyd is an out-of-band monitor. Others said they hoped the Mac support would be upstreamed so arbitrary Linux distributions or NixOS could run with full feature support.

<details><summary>References</summary>
<ul>
<li>Support for M4 Class Macs with Vulkan 1.4; Significant M5 Progress; Release/Progress Update — Gravity Linux</li>
<li>Gravity Linux M4 Vulkan 1.4: Inside Its GPU Architecture | CodeSource</li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#Vulkan`, `#Open Source`, `#Hardware`

---

<a id="item-tech-news-2"></a>
### [Native macOS bring-up on OnePlus Pad 2 Pro](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 7.0/10

A GitHub project documents running native macOS on a OnePlus Pad 2 Pro, a non-Apple ARM tablet, and includes setup documentation in its README. The work is an experimental OS port rather than a supported configuration, and the Hacker News attention centers on the unusual bring-up effort. A separate Linux port for the same tablet is also linked in the discussion.

hackernews · subtlemuffins · Dec 13, 21:00 · [Discussion](https://news.ycombinator.com/item?id=50881180)

**「Hardware scope」** The project targets the OnePlus Pad 2 Pro \(OPD2413\); its README lists current support for 12 GB or 16 GB RAM configurations with 256 GB or 512 GB storage. A separate mainline Linux project also documents Ubuntu Desktop for the same OPD2413 hardware.

**「Practical implications」** Users considering this port should treat it as a community, non-Apple-supported setup: the project documents working touch, pressure-sensitive stylus, and magnetic-keyboard input, and requires running device-side commands such as \`erhai -torch\` in Terminal while also flagging a macOS licensing requirement.

**「Community discussion」** Commenters focused on the practicalities of AI-assisted bring-up: Wowfunhappy asked how an agent could autonomously test during an OS port, while mortenjorck noted that the README&\#x27;s install snippet is an agent prompt rather than a shell command. subtlemuffins also linked a separate project for running Linux on the tablet.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md">onepluspad - 2 pro - macos /README.en.md at main...</a></li>
<li><a href="https://reporank.net/en/repo/yzddmr6-onepluspad-2pro-mainline.html">Ubuntu Desktop for OnePlus Pad 2 Pro - Open Source Project Profile...</a></li>
<li><a href="https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md">onepluspad- 2 pro - macos /README.en.md at main...</a></li>

</ul>
</details>

**Tags**: `#macOS`, `#OS porting`, `#ARM hardware`, `#hardware hacking`, `#OnePlus`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [DeepSeek-V4.1-Flash Decode on Atlas 950 SuperPoD](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · Dec 14, 00:00

**「Background」** MoE decode serving is constrained by how much expert computation each device must perform and by host-side scheduling overhead. Widening expert parallelism spreads experts across more NPUs, but increases dispatch and combine communication, so the balance is not obvious.

**「Solution」** In a vendor-reported benchmark on a 64-NPU Atlas 950 SuperPoD, the authors served DeepSeek-V4.1-Flash with DEP64, meaning DP64, EP64, and TP1, placing seven of its 384 routed experts on each rank. Under a 128K/1K workload with Mock KV, forced balanced routing, and 32 requests per NPU, scaling from DEP8 to DEP64 raised output throughput from 3,409.63 to 6,604.65 tok/s/NPU, a 93.7% gain, and cut mean decode step time from 30.13 ms to 15.80 ms. Target MegaMoE time fell from 18.16 ms to 5.06 ms per step. The authors note diminishing returns by EP64 because the rest of the target model still takes 8.22 ms. Their optimizations include sharing attention metadata across compatible KV cache groups, replacing small launches with two batched kernels, overlapping indexer metadata preparation on a separate stream, pinning each rank&\#x27;s EngineCore and worker to a dedicated NUMA-local CPU pool, and sharding attention output projections and the LM head across DP subgroups. On the MegaMoE path, they describe direct MXFP4 handoff from MegaMHC, a fused SwiGLU, routing-weight, and requantization epilogue on vector cores, URMA-based combine writes, and Data-as-Flag completion checks. A W4A4 versus W4A8 kernel benchmark reports speedups from 1.065× at batch 128 to 1.276× at batch 1,024.

**「Takeaway」** The authors present wide expert parallelism, host-affinity tuning, and tighter MegaMoE dataflow as complementary levers for decode latency and throughput at scale. The results are promising but remain vendor self-reported on a synthetic workload with forced balanced routing, so they are not independently established.

**Tags**: `#LLM serving`, `#expert parallelism`, `#MoE optimization`, `#Ascend NPU`, `#vLLM`

---

## Financial News

<a id="item-finance-news-1"></a>
### [中国将小汽车、摩托车等消费税改至零售环节征收](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 8.0/10

财政部、海关总署和税务总局12月14日联合公告，自2027年1月1日起，小汽车、摩托车、游艇、其他贵重首饰和珠宝玉石消费税由生产（进口）环节改至零售环节征收，消费者无需办理消费税纳税申报；烟花爆竹改为在生产（进口）环节和批发环节分别按10%和5%征收，合计税率仍为15%。

telegram · zaihuapd · Dec 14, 09:34

**「Background」** Consumption tax is levied on selected goods at a chosen stage of the supply chain; for these products, it had previously been collected from producers or importers rather than at the retail sale.

**「受影响范围」** 调整后，汽车、摩托车、游艇和贵重首饰珠宝的经销商将成为零售环节的消费税纳税主体，需由销售方申报缴纳；中国财政科学研究院研究人员指出，消费者此前购买这些商品时支付的已是含税价格，且公告明确消费者无需自行办理消费税申报。

<details><summary>References</summary>
<ul>
<li>明年起消费税部分应税消费品征收环节后移 提供者 智通财经</li>
<li>明年1月1日起实施！小汽车等5个品目消费税征收环节后移，一文看懂→_新浪科技_新浪网</li>

</ul>
</details>

**Tags**: `#消费税改革`, `#中国财政政策`, `#汽车行业`, `#零售环节`, `#税收征管`

---