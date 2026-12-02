---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 39 items, 12 important content pieces were selected

---

**Technology News**
1. [Astral Releases Ty 1.0 Python Type Checker and Language Server](#item-tech-news-1) ⭐️ 8.0/10
2. [Amazon Ergo released as open-weights model with license limits](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol launches Spaces public beta for private group-shared data](#item-tech-news-3) ⭐️ 8.0/10
4. [NVIDIA Announces Space Data Center Platform Co-Designed With SpaceX](#item-tech-news-4) ⭐️ 8.0/10
5. [Google DeepMind announces CellGemma to predict cell responses](#item-tech-news-5) ⭐️ 7.0/10
6. [L3Harris Says It Identified Cause of FAA Flight-Grounding Failure](#item-tech-news-6) ⭐️ 7.0/10
7. [Report: DeepSeek open-sources DeepInfer for Huawei Ascend](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Warren Buffett, Berkshire Hathaway&\#x27;s longtime leader, dies at 96](#item-finance-news-1) ⭐️ 8.0/10
2. [Nscale Reportedly Signs Compute Leases With Tencent, ByteDance; FT Estimates $3 Billion](#item-finance-news-2) ⭐️ 8.0/10
3. [China to require export licenses for large humanoid robots from Dec. 29](#item-finance-news-3) ⭐️ 7.0/10
4. [China extends visa-free entry for 49 countries through end-2028](#item-finance-news-4) ⭐️ 7.0/10
5. [China regulator tightens micro-drama rules after 195,000 removals](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Astral Releases Ty 1.0 Python Type Checker and Language Server](https://astral.sh/blog/ty-1.0) ⭐️ 8.0/10

Astral has released Ty 1.0, a Python type checker and language server, and now recommends it for production use. Astral says Ty is the default and most widely deployed type checker at OpenAI, where migration produced a median 24x speedup and a 73% reduction in peak memory usage internally. Ty includes built-in Django support when the django-types package is installed.

hackernews · burntsushi · Dec 1, 16:55 · [Discussion](https://news.ycombinator.com/item?id=50717444)

**「Context」** Python&\#x27;s type hints are optional metadata that the interpreter does not enforce, so developers rely on separate static checkers such as mypy and Pyright. Ty is Astral&\#x27;s type checker and language server for that role, and its 1.0 release follows a beta period in which some teams had already adopted it. The release includes built-in Django support when the django-types package is installed.

**「Impact」** For Python teams considering a switch, Ty is now a production-recommended option, but Django projects need django-types installed for the built-in framework support to apply.

**「Community discussion」** Commenters reported mixed migration experiences: one team said it moved from Pyright to Ty during beta and saw a clear speed win with bugs resolved, while another user said they had switched away from Ty to Pyrefly because Ty compared poorly at the time and now wants a fresh comparison. Others noted that Django and SQLAlchemy-style code often needs to be written differently to be type-friendly, and criticized the release&\#x27;s benchmark charts as hard to interpret.

**Tags**: `#Python`, `#type-checking`, `#developer-tools`, `#language-server`, `#Astral`

---

<a id="item-tech-news-2"></a>
### [Amazon Ergo released as open-weights model with license limits](https://www.aboutamazon.com/amazon-ergo) ⭐️ 8.0/10

Amazon has released Ergo, an open-weights model served on Bedrock&\#x27;s Trainium3 at a quoted $1 per million input tokens, $0.03 per million cached input tokens, and $3 per million output tokens, with a claim of more than 400 output tokens per second. Amazon reports strong benchmark results, including beating GLM 5.3 in most comparisons, but the supplied source provides no independent verification. The Hugging Face license prohibits using Ergo to circumvent safety measures or model alignment, a restriction that makes the &quot;open-weights&quot; label contested rather than fully open.

hackernews · mtw14 · Dec 1, 17:52 · [Discussion](https://news.ycombinator.com/item?id=50718402)

**「What “open weights” and MoE mean here」** Ergo is a mixture-of-experts model, with 1.1 trillion total parameters but only 55 billion active per token; that design is why serving cost and output speed are central to its Bedrock pitch. “Open weights” is narrower than open source: AWS defines it as making a model’s trained weights downloadable so it can run on Bedrock or be self-deployed from Hugging Face, and Ergo ships under a separate Amazon Ergo Open-Weights License effective December 1, 2026.

**「What developers can do with it」** Developers can serve Ergo either through Amazon Bedrock at $1.00 per million input tokens and $3.00 per million output tokens with over 400 output tokens per second \(Turbo mode, in limited preview, claims 2,200\), or download the open weights from Hugging Face to run on their own hardware and customize with their own data. Teams planning to fine-tune should read the license first: it prohibits using the model to intentionally circumvent its safety measures or alignment, so removing refusals is off the table even for self-hosted deployments.

**「Community Discussion」** Commenters disputed the open-weight label because the license forbids modifying the weights to disable refusals, while others focused on the low price and the reported benchmark lead over GLM 5.3. One commenter noted that Ergo&\#x27;s architecture looks conventional and credited pretraining and post-training methods for its reported performance.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html">Amazon Ergo Open-Weights License - Amazon Bedrock</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Open-Weight LLM - Amazon Ergo - AWS</a></li>
<li><a href="https://explainx.ai/blog/amazon-ergo-open-weight-bedrock-trainium3-december-2026">Amazon Ergo Open Weights: Price, Speed, How to Try - explainx.ai</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html">Amazon Ergo-1.0 - Amazon Bedrock - docs.aws.amazon.com</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Open-Weight LLM - Amazon Ergo - AWS</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#Amazon`, `#LLM licensing`, `#AWS Trainium`, `#model performance`

---

<a id="item-tech-news-3"></a>
### [AT Protocol launches Spaces public beta for private group-shared data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol has launched a public beta of Spaces, adding private and selectively shared data to a network that previously published everything publicly. Under the model, a user&\#x27;s data remains on their Personal Data Server \(PDS\), including the popular free Bluesky-hosted bsky.social, and a space is a group whose members receive permission to read data attached to that space from the PDS. The project describes Spaces as a platform for developers to build applications on rather than an end-user feature. The supplied announcement excerpt does not detail APIs, client support, or how existing public data would interact with Spaces.

rss · Simon Willison · Dec 1, 20:48

**「Why Spaces is a departure for AT Protocol」** AT Protocol, the open standard behind Bluesky, keeps each user&\#x27;s posts and other records in a repository on a Personal Data Server \(PDS\) — for most people the free bsky.social host — and that repository is public and extensively mirrored across the network. Spaces adds a permissioned layer on top: private data stays on the same PDS but is readable only by members of a designated group, which can range from a single person&\#x27;s journal to a community of thousands or millions. Willison describes the beta as a platform for developers to build on rather than an end-user feature, so what it enables in practice depends on the applications built with it.

**「Impact」** Developers can now design applications in which a journal or a community of thousands reads data from members&\#x27; PDSs without publishing it to the entire network, but the excerpt provides no API or compatibility details needed to assess implementation or migration.

**「Community discussion」** Several commenters expressed enthusiasm, with one reporting use of the Spaces alpha to build small apps for a friend group and another hoping Tangled could support private repositories. A different commenter questioned why Spaces is needed instead of encrypting data locally and storing the encrypted archive on ATProto or another server.

**Tags**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#data portability`

---

<a id="item-tech-news-4"></a>
### [NVIDIA Announces Space Data Center Platform Co-Designed With SpaceX](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex) ⭐️ 8.0/10

NVIDIA announced a computing platform for space data centers, centered on a Kyber Galaxy system co-designed with SpaceX and based on Vera Rubin NVL72; NVIDIA says the system is one-third the volume of its ground-based counterpart. The company plans to place it on SpaceX solar-powered satellites in low Earth orbit to process satellite observation data and handle AI inference tasks originating from the ground. The source presents this as a planned capability rather than a shipped system, and it discloses no launch date, performance figures, or availability details. No independent corroboration was provided.

telegram · zaihuapd · Dec 1, 13:46

**「Background」** Vera Rubin NVL72 is NVIDIA&\#x27;s rack-scale AI computing platform, normally deployed in terrestrial data centers. NVIDIA&\#x27;s space-computing materials frame orbital data centers around abundant solar power, radiative cooling, and room to scale, which is the rationale for packaging a ground-based rack design into a space-qualified form factor.

<details><summary>References</summary>
<ul>
<li><a href="https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex">NVIDIA Launches Vera Rubin NVL72 Space Computing Platform in ...</a></li>
<li><a href="https://www.nvidia.com/en-us/edge-computing/space-computing/">Space Computing: On-Orbit AI &amp; Accelerated Computing | NVIDIA</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#SpaceX`, `#space data centers`, `#AI infrastructure`, `#orbital computing`

---

<a id="item-tech-news-5"></a>
### [Google DeepMind announces CellGemma to predict cell responses](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) ⭐️ 7.0/10

Google DeepMind announced CellGemma, a model intended to predict cell responses and, according to the announcement, help accelerate cancer research. The supplied item provides no technical details on model size, training data, license, benchmark results, or availability, so its performance and usability cannot be verified. This is a research announcement rather than an independently measured capability.

hackernews · carlesonielfa · Dec 1, 17:06 · [Discussion](https://news.ycombinator.com/item?id=50717614)

**「Background」** CellGemma is an open foundation model built on Google’s Gemma 4 E4B architecture and fine-tuned to predict cellular responses to perturbations. It is designed to take baseline gene expression together with perturbational information as input, supporting in silico simulation of how cells react to drugs and gene targets.

**「Impact for cancer researchers」** Because CellGemma is released as an open-weight biological foundation model, cancer researchers can run virtual screens over thousands of candidate drugs and gene targets and use the predictions to prioritize which experiments to pursue in the lab. This shifts part of the early screening burden to computation before wet-lab validation.

**「Community discussion」** Commenters were divided: one described this as the true promise of AI for finding cures and scaling research, while others pressed for details on license, model size, and novelty compared with ordinary pathway searches. One commenter specifically questioned a reported baseline that only predicts the average response, suggesting the gap between older models and that baseline deserved more attention.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>
<li><a href="https://huggingface.co/google/cellgemma-e4b">google / cellgemma -e4b · Hugging Face</a></li>
<li><a href="https://www.youtube.com/watch?v=OMJP67YRNXc">CellGemma : Simulating how cells respond to drugs - YouTube</a></li>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>
<li><a href="https://www.zdnet.com/innovation/google-cellgemma-cancer-research-advance-ai-public-benefit/">How Google’s CellGemma model could improve cancer research ...</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#cancer research`, `#cell response prediction`, `#Google DeepMind`, `#machine learning`

---

<a id="item-tech-news-6"></a>
### [L3Harris Says It Identified Cause of FAA Flight-Grounding Failure](https://www.local3news.com/regional-national/cause-of-faa-systems-failure-that-grounded-flights-nationwide-identified-contractor-says/article_194bc6e5-67cd-57e0-9cf9-ee66f381e067.html) ⭐️ 7.0/10

L3Harris says it has identified the cause of an FAA systems failure that grounded flights nationwide, but the supplied report gives no technical root cause, affected system name, outage date, or independent confirmation. The statement is therefore a contractor claim about a nationwide air-traffic disruption, not a verified account of what failed. For FAA operators and airlines, the cause is asserted but not yet actionable: without specifics, they cannot determine which systems or cutover practices need review.

hackernews · firesteelrain · Dec 1, 02:45 · [Discussion](https://news.ycombinator.com/item?id=50710127)

**「Background」** The disruption stemmed from a November 13 failure of FAA telecommunications systems that led the agency to issue a nationwide ground stop affecting thousands of flights. L3Harris, the FAA&\#x27;s main telecommunications contractor, says a router issue caused the failure, and MassLive reported that it was only the third nationwide ground stop in the past 25 years.

**「Impact」** The practical consequence landed on airlines and passengers: the November 13 failure led the FAA to ground all US flights for nearly four hours — only the second such nationwide order since the September 11, 2001 attacks. Reporting on the mechanism, in which a new piece of networking equipment began flooding the rest of the system with data, puts the operational burden on validating and monitoring legacy connections before and during such cutovers rather than after a ground stop.

**「Community Discussion」** Commenters were skeptical of the vague explanation, with one asking whether it is plausible or a &quot;total cop out&quot; and another saying it does not add up; others focused on undocumented legacy-network behavior and recommended passive traffic capture before cutovers. A separate commenter questioned the reported $50bn cost of rebuilding air traffic control.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnn.com/2026/11/30/us/cause-faa-systems-failure">Cause of FAA systems failure that grounded flights nationwide ...</a></li>
<li><a href="https://www.yahoo.com/news/us/articles/faa-contractor-confirms-cause-nationwide-132836117.html?fr=sycsrp_catchall">FAA contractor confirms cause of nationwide ground stop - Yahoo</a></li>
<li><a href="https://www.masslive.com/news/2026/12/faa-contractor-reveals-likely-cause-of-system-failure-before-nationwide-ground-stop.html">FAA contractor reveals likely cause of system failure before ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/11/16/after-a-nationwide-ground-stop-us-faces-aviation-infrastructure-questions">After a nationwide ground stop, US faces aviation ... | Al Jazeera</a></li>
<li><a href="https://www.nytimes.com/2026/11/15/us/router-network-faa-airline-ground-stop.html">What to Know About the Cause of the FAA ’s Nationwide Ground Stop...</a></li>

</ul>
</details>

**Tags**: `#FAA`, `#air traffic control`, `#network outage`, `#legacy systems`, `#infrastructure reliability`

---

<a id="item-tech-news-7"></a>
### [Report: DeepSeek open-sources DeepInfer for Huawei Ascend](https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg) ⭐️ 7.0/10

A Telegram post reports that DeepSeek has open-sourced DeepInfer, inference code for Huawei Ascend that the post describes as production-grade and already serving large-scale online traffic for DeepSeek V4.1 Flash. The post says optimizations cover core operators, communication and memory management, inference flow, and task scheduling. It cites benchmarks on an Ascend 950DT-PC16 UBL128 machine with 98K average input tokens: 277 ms P50 time-to-first-token, 138 tokens/s single-stream output, and ¥118 per card-hour at idle pricing. No primary source or independent benchmark was supplied, so the model name, machine configuration, and performance figures remain unverified.

telegram · zaihuapd · Dec 1, 12:34

**「Context: what DeepInfer is」** DeepInfer is DeepSeek&\#x27;s own high-performance inference framework, the one it says powers its large-scale production services, so this release exposes code that was previously internal. Its README describes the open-source package as an offline inference engine rather than a hosted API or a model, supporting Nvidia SM100 GPUs and Huawei Ascend 950 NPUs and targeting the DeepSeek V4.1 Flash model.

**「Impact」** The reported results are tied to a specific Ascend 950DT-PC16 UBL128 machine and an average input length of 98K tokens, so teams on other Ascend configurations should treat the 277 ms P50 time-to-first-token and 138 tokens/s as configuration-specific rather than portable.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/deepseek-ai/DeepInfer">GitHub - deepseek -ai/ DeepInfer : DeepInfer : High-performance...</a></li>
<li><a href="https://dev.to/cognitalk/deepseek-deepinfer-insane-engine-not-a-full-service-491i">DeepSeek DeepInfer : INSANE Engine, NOT a Full... - DEV Community</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#Huawei Ascend`, `#open source`, `#AI infrastructure`, `#hardware acceleration`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Warren Buffett, Berkshire Hathaway&\#x27;s longtime leader, dies at 96](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 8.0/10

Warren Buffett, Berkshire Hathaway&\#x27;s former chairman and CEO, died Tuesday at 96, the company announced. He had already stepped down as CEO at the end of 2025 and as chairman in September, with Greg Abel and Howard Buffett succeeding him in those roles.

rss · CNBC Finance · Dec 2, 00:04

**「Background」** Buffett led Berkshire for six decades, generating a nearly 20% compounded annual return—almost double the S&amp;P 500—and the company closed Tuesday worth $1.2 trillion after becoming the first nontechnology company to top $1 trillion in August 2024.

**Tags**: `#Warren Buffett`, `#Berkshire Hathaway`, `#executive succession`, `#philanthropy`, `#investing`

---

<a id="item-finance-news-2"></a>
### [Nscale Reportedly Signs Compute Leases With Tencent, ByteDance; FT Estimates $3 Billion](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 8.0/10

Nscale has reportedly signed undisclosed compute-lease agreements with Tencent and ByteDance for at least 30MW of capacity, which the Financial Times estimates are worth about $3 billion. The deals fall under new US licensing requirements effective Nov. 19 for renting chip compute to Chinese customers, and the leases are under review, according to the report.

telegram · zaihuapd · Dec 1, 09:18

**「Background」** Nscale is a British company that rents out AI computing capacity — a so-called &quot;neocloud&quot; — and the leases with the two Chinese firms were not publicly disclosed. The relevant US rule is a Commerce Department interim final rule that took effect on November 19, 2026 and extended chip export controls to remote access, meaning rentals of advanced US computing power to Chinese customers now require a license.

**「Who is affected」** The licence requirement means Nscale needs US approval before leasing chip access to Tencent, ByteDance and other China-headquartered customers such as Alibaba, potentially delaying the computing capacity those firms have contracted for early 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f?syn-25a6b1a6=1">Nscale ’s Chinese AI deals face scrutiny amid new US chip controls</a></li>
<li><a href="https://www.mayerbrown.com/en/insights/publications/2026/11/bis-extends-chip-controls-to-remote-access-and-tightens-license-requirements">BIS Extends Chip Controls to Remote Access and Tightens ...</a></li>
<li><a href="https://www.cnbc.com/2026/11/26/neoclouds-nvidia-china-ai.html">Nvidia chip buyers told to rule out Chinese renters to ... - CNBC</a></li>
<li><a href="https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f?syn-25a6b1a6=1">Nscale ’s Chinese AI deals face scrutiny amid new US chip controls</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-19/nscale-s-bytedance-deal-faces-scrutiny-under-us-chip-curbs">Nscale ’s ByteDance Agreement Faces US Scrutiny Over AI Chip...</a></li>

</ul>
</details>

**Tags**: `#AI compute`, `#export controls`, `#Tencent`, `#ByteDance`, `#data centers`

---

<a id="item-finance-news-3"></a>
### [China to require export licenses for large humanoid robots from Dec. 29](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China’s Commerce Ministry and Customs Agency said that starting Dec. 29, exporters will need licenses for humanoid robots with legs or wheels that weigh at least 80 kilograms with a battery, or 65 kilograms without, plus related software and technology, citing national-security concerns.

rss · CNBC Finance · Dec 1, 15:37

**「Background」** The licensing move follows Chinese rules that took effect in September allowing exit bans for people who violate tech export controls, and U.S. restrictions announced in late July on imports of humanoid and other advanced robots over cybersecurity concerns.

**「Impact」** The licensing step directly affects robotics companies that sell covered humanoids and related software abroad, and their overseas customers, by requiring government approval before export.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and underlying tech</a></li>

</ul>
</details>

**Tags**: `#China export controls`, `#humanoid robots`, `#technology policy`, `#national security`, `#robotics industry`

---

<a id="item-finance-news-4"></a>
### [China extends visa-free entry for 49 countries through end-2028](https://cs.mfa.gov.cn/zyxx/202612/t20261201_12070696.html) ⭐️ 7.0/10

China&\#x27;s foreign ministry announced on December 1 that it will extend its unilateral visa-free policy for 49 countries — including France, Germany, Japan, South Korea, the U.K. and Canada — until December 31, 2028. Spokesperson Mao Ning said the extension is intended to further open the economy and make travel between China and other countries easier.

telegram · zaihuapd · Dec 1, 11:10

**「Background」** The extension keeps in place a policy that allows ordinary passport holders from the listed countries to enter China without a visa for up to 30 days for business, tourism, family visits and transit, according to DW.

**「Impact」** Ordinary passport holders from the 49 countries can continue entering China visa-free for stays of up to 30 days for tourism, business, family visits or transit, sparing eligible travelers and the airlines, hotels and tour operators serving them the cost and delay of visa applications.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dw.com/en/china-extends-visa-free-policy-for-49-countries-including-germany/a-80103191">China extends visa - free policy for 49 countries</a></li>
<li><a href="https://en.nia.gov.cn/n147418/n147463/c183390/content.html">List of Countries Covered by Unilateral Visa Exemption Policies</a></li>

</ul>
</details>

**Tags**: `#China visa policy`, `#inbound travel`, `#tourism`, `#policy extension`, `#international business travel`

---

<a id="item-finance-news-5"></a>
### [China regulator tightens micro-drama rules after 195,000 removals](https://content-static.cctvnews.cctv.com/snow-book/index.html?toc_style_id=feeds_default&amp;amp;item_id=5963897379788121646&amp;amp;channelId=1119) ⭐️ 7.0/10

China’s National Radio and Television Administration said on Dec. 1 that it would tighten oversight of micro-dramas, citing 195,000 removals of harmful or vulgar works this year, and that all newly released micro-dramas must be reviewed before broadcast.

telegram · zaihuapd · Dec 1, 16:12

**「Background」** The National Radio and Television Administration launched a special campaign against harmful, vulgar and pirated micro-dramas—short, serialized online videos—in June, making the Dec. 1 meeting a follow-up enforcement push.

**「Impact」** Micro-drama platforms and producers will face added compliance work, requirements to reduce the share of “boss” and “rebirth” genres, and a year-end deadline to stop “watch-for-cash” promotions.

<details><summary>References</summary>
<ul>
<li><a href="https://fanta-21.com/manyvoices/read/news_cctv_com_2026_06_03_artirazrzldko3uhjfzkwrc1260603_shtml_d6b9e0cc">fanta-21.com/manyvoices/read/news_cctv_com_ 2026 _06_03...</a></li>

</ul>
</details>

**Tags**: `#China media regulation`, `#micro-drama industry`, `#content moderation`, `#online platforms`

---