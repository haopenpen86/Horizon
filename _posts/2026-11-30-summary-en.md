---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 35 items, 10 important content pieces were selected

---

**Technology News**
1. [Nginx case study traces hidden TCP throttling to cgroup memory reclaim](#item-tech-news-1) ⭐️ 8.0/10
2. [ASML and TSMC plan 6-by-12-inch EUV photomasks for post-2nm chips](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic limits new frontier models for 14 days, delays next-gen pretraining](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic lattice-crypto papers: asymptotic quantum speedup, no practical ML-KEM/ML-DSA threat](#item-tech-news-4) ⭐️ 7.0/10
5. [Nvdriver: a clean-room, open-source Rust driver for Nvidia GPUs](#item-tech-news-5) ⭐️ 7.0/10
6. [Roc reaches 0.1.0 after eight years of development](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepSeek model hits 100 trillion weekly tokens; Chinese models lead OpenRouter 9-to-1](#item-tech-news-7) ⭐️ 7.0/10
8. [ThreatBook Permanently Removes Open-Source CyberStrikeAI Pentest Platform](#item-tech-news-8) ⭐️ 7.0/10

**Technology Blog**
1. [Suffix Decoding on the GPU in vLLM&\#x27;s Model Runner V2](#item-tech-blog-1) ⭐️ 9.0/10

**Financial News**
1. [China Imposes Export Licensing on Some Advanced Legged Robots](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nginx case study traces hidden TCP throttling to cgroup memory reclaim](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

A CDN77 engineering blog post walks through an nginx debugging case in which TCP throughput was throttled inside the Linux kernel by cgroup memory reclaim rather than by anything in the application or network configuration. As quoted in the discussion, the post describes reclaim reporting how many pages it scanned and freed per cgroup; once roughly two megabytes of pages have been scanned the kernel turns that into a ratio, and if it freed less than about 40% of what it walked, every socket in that cgroup is throttled for one second — a formula that does not consider how much free memory the machine actually has. The debugging narrative runs an nginx instance launched as a systemd service, since systemd places each service in its own cgroup and sets default controllers. The post is a practitioner case study, not a kernel patch or an announced fix.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**「How cgroup memory reclaim reaches TCP」** Linux cgroup v2&\#x27;s memory controller accounts for socket memory as well as process memory, and the kernel&\#x27;s TCP memory-pressure check consults the socket&\#x27;s cgroup. During reclaim, the kernel compares pages scanned with pages freed; when a shortfall occurs in a small scan window, it can mark the cgroup as under socket pressure and shrink receive windows for every TCP socket in that group. The trigger depends on reclaim efficiency inside the cgroup, not on the host&\#x27;s total free memory.

**「Impact」** For operators running latency-sensitive services inside memory-limited cgroups, the reported symptom is throughput loss or latency that no application-level or network-level metric explains, so the cgroup&\#x27;s reclaim statistics become part of the diagnostic path. A commenter notes the current workaround is the boot parameter \`cgroup.memory=nosocket\`, which stops socket memory from counting toward the cgroup&\#x27;s limit — reasonable when socket memory is negligible but a trade-off for anyone who needs that accounting.

**「Community discussion」** Commenters valued the write-up as a bridge from conceptual networking to concrete Linux implementation, and one reader flagged specific details worth extracting, such as systemd assigning each service its own cgroup with default controllers. The main disagreement was over the heuristic itself: a commenter questioned why memory pressure is judged on the scanned-to-freed ratio without reference to the machine&\#x27;s free memory, while another warned that the cgroup memory controller also charges page cache and tmpfs, so using it purely as a leak limit can degrade performance long before an OOM kill.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linuxoperatingsystem.net/tcp-mem-cgroup-v2-tuning/">tcp_mem cgroup v2: Eliminate Kernel 6.6+ Socket Memory ...</a></li>
<li><a href="https://zeli.app/story/50699391">Linux Kernel&#x27;s Hidden TCP Throttling Bug · Hacker News | Zeli</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#TCP`, `#cgroup memory controller`, `#network debugging`, `#nginx`

---

<a id="item-tech-news-2"></a>
### [ASML and TSMC plan 6-by-12-inch EUV photomasks for post-2nm chips](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

ASML and TSMC are planning to enlarge EUV photomasks from 6-inch square to 6 inches by 12 inches, a change intended for processes after 2nm. According to Nikkei, simple area scaling suggests exposure throughput could reach about twice the current level. The companies aim to set up a large-mask pilot line by 2031 and put the new exposure equipment into practical use by 2033. The report describes this as the first update to the photomask size specification in more than 30 years; it is a roadmap target, not a shipped capability.

telegram · zaihuapd · Nov 30, 06:42

**「Background」** A photomask carries the circuit pattern that a lithography tool projects onto a wafer. The current EUV mask format has been 6 inches square for more than 30 years, and the proposed 6-by-12-inch format is positioned for generations after 2nm.

**「Impact」** If the plan is realized, chipmakers would need new exposure equipment to use the larger masks, with the companies targeting practical use in 2033. The roughly twofold throughput gain is an area-based estimate and has not been demonstrated in production.

**Tags**: `#EUV lithography`, `#semiconductor manufacturing`, `#ASML`, `#TSMC`, `#photomask`

---

<a id="item-tech-news-3"></a>
### [Anthropic limits new frontier models for 14 days, delays next-gen pretraining](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

Anthropic CEO Dario Amodei said in a Monday blog post that each new frontier model the company trains will not be used for its first 14 days in research on a successor model, a deliberate speed limit on recursive self-improvement. He said next-generation pretraining has been moved from November to January—at least a six-week delay—to strengthen safeguards, not because of a safety incident, and that it could be delayed again if progress is insufficient. The company also delayed full internal deployment of a frontier model and recently paused public release of a new frontier model.

telegram · zaihuapd · Nov 30, 15:15

**「Background」** The 14-day window targets “recursive self-improvement,” the feedback loop in which a model’s output helps train a stronger successor, potentially compressing each generation’s development cycle. Amodei’s post is labeled Part 2 of “We Must Pace the Frontier,” and Anthropic frames the measures as voluntary actions by a public benefit corporation rather than externally imposed rules.

**「Impact」** For Anthropic&\#x27;s researchers, the policy adds a mandatory two-week lag before a new frontier model can be used in successor work, while January is the new start for the delayed pretraining run, not a release date.

**「Community discussion」** Commenters questioned whether the limit can survive competition: one said labs below Anthropic&\#x27;s or OpenAI&\#x27;s level have no reason to adopt it and wanted non-US labs to keep moving, while another said past pause announcements were followed shortly by new models. Others asked who is actually setting the frontier pace and whether international cooperation would be more efficient than competitive resource use.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#frontier models`, `#AI governance`, `#recursive self-improvement`

---

<a id="item-tech-news-4"></a>
### [Anthropic lattice-crypto papers: asymptotic quantum speedup, no practical ML-KEM/ML-DSA threat](https://twitter.com/justalexoki/status/2127397764250456277) ⭐️ 7.0/10

Anthropic has published four lattice-cryptography theory papers, including one describing a quantum algorithm that achieves faster asymptotic solving of parts of the math behind ML-KEM and ML-DSA only at key sizes far beyond practical use; at real-world sizes it remains much slower. Anthropic says it could not extend the approach into a practical threat and still considers both post-quantum standards among the strongest public-key algorithms, while the four papers lower its long-term confidence in structured lattices and raise it in unstructured lattices. The results were found with an unreleased Claude model, were shared with external cryptographers and the U.S. government before publication, and have no real-world consequences for current systems, according to Anthropic.

hackernews · aklein · Nov 30, 15:41 · [Discussion](https://news.ycombinator.com/item?id=50701252)

**「Background」** ML-KEM and ML-DSA are lattice-based post-quantum standards whose security depends on the hardness of module-lattice problems such as Module-LWE; Anthropic&\#x27;s result is a theoretical quantum, quasi-polynomial-time algorithm for some versions of those problems, not a demonstrated break of deployed systems \(tool-2-1, tool-2-3\). The Hacker News item concerns a leaked paper title rather than the paper itself, with commenters describing how a hash commitment to the title was decoded by guessing plausible titles \(tool-3-2\).

**「Impact」** Organizations planning or executing a post-quantum migration should not treat this as a reason to abandon ML-KEM or ML-DSA; Anthropic recommends continuing migration with hybrid schemes and crypto-agile systems that can switch algorithms quickly.

**「Community discussion」** Commenters questioned how a 127-character, 16-word paper title could be recovered by “just guessing,” and speculated that the hash commitment may have been a deliberate red herring. Another commenter tried to frame the result as evidence that standards chose a weaker form of lattice cryptography, an interpretation not established by the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic ’s Findings on Lattice Cryptography</a></li>
<li><a href="https://www.theguardian.com/technology/2026/nov/30/anthropic-encryption-algorithm-data-security-post-quantum-cryptography-claude-explainer">What is Anthropic ’s encryption breakthrough and how... | The Guardian</a></li>
<li><a href="https://news.ycombinator.com/item?id=50701252">Cryptanalytic result from Anthropic : paper title leaked | Hacker News</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum cryptography`, `#lattice cryptography`, `#AI-assisted cryptanalysis`

---

<a id="item-tech-news-5"></a>
### [Nvdriver: a clean-room, open-source Rust driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

QuixiAI&\#x27;s nvdriver is a GitHub project that presents itself as a clean-room, open-source Linux kernel driver for Nvidia GPUs written in Rust. The submitted item contains no supporting documentation: no supported GPU generations, kernel versions, feature coverage, benchmark results, or license analysis are supplied, so the driver&\#x27;s real capabilities and legal standing remain unverified. The only reception evidence available is a Hacker News thread in which commenters debated whether such a reimplementation is technically feasible given Nvidia&\#x27;s undocumented hardware behavior.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**「What “clean-room” means here」** A clean-room driver is developed independently of the vendor’s proprietary source code, so its compatibility rests on independently derived knowledge of hardware behavior rather than reuse of Nvidia’s implementation. The nvdriver repository describes the project as a \`\#\!\[no\_std\]\` Rust Linux kernel driver intended as a drop-in replacement for Nvidia’s proprietary kernel driver; that description is the project’s own positioning, not an independently verified feature set.

**「Impact」** The concrete question raised in the thread is what nvdriver would add over NVIDIA&\#x27;s own published open GPU kernel modules; commenter zokir argued that the remaining proprietary pieces were generally understood to sit in userland rather than in the kernel driver, and asked what distinguishes this project. Until the repository documents supported hardware, a feature matrix, and kernel compatibility, developers cannot assess it as a usable or drop-in alternative.

**「Community Discussion」** diydsp, drawing on earlier work in AMD&\#x27;s GPU driver code, argued that drivers depend on undocumented register-level details — micro-cache enables, &quot;chicken bits&quot;, and memory access radices — that are often set once and only manifest as crashes far downstream, making clean-room reimplementation unusually difficult. Others disagreed about feasibility and payoff: ttul claimed frontier LLMs are effective at such measurable parity tasks, while mootothemax described running eight GV100 32GB cards and finding those cards&\#x27; limitations painful to live with, and zokir asked how the project differs from NVIDIA&\#x27;s existing open kernel modules.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/QuixiAI/nvdriver">GitHub - QuixiAI / nvdriver · GitHub</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Linux kernel`, `#Rust`, `#open-source`, `#GPU drivers`

---

<a id="item-tech-news-6"></a>
### [Roc reaches 0.1.0 after eight years of development](https://rtfeldman.com/roc-0.1.0) ⭐️ 7.0/10

Roc has reached version 0.1.0 after eight years of development, according to the project announcement. The release is a milestone for the statically typed language, which emphasizes error handling and developer experience, but Roc remains an early-stage project rather than a widely adopted one. Community reports describe fast compilation and hot reloading as notable parts of the development experience.

hackernews · DrDeadCrash · Nov 30, 12:15 · [Discussion](https://news.ycombinator.com/item?id=50698834)

**「Background」** Roc is a functional programming language that bills itself as “fast, friendly, functional.” Its stated design goals are to compile faster than Go and produce programs that run nearly as fast as Rust, with user-friendly tooling.

**「Early-stage adoption」** Developers who want to try Roc can now target 0.1.0, but they should expect an early-stage language; users in the discussion report real projects, including a screenwriting app and a web framework, without claiming broad adoption.

**「Community discussion」** Users report positive experiences: one has used Roc for two years for client work and built the Joy web framework, while another says the screenwriting app Bliss Writer benefits from fast code without fighting the language. A recurring caveat is maturity: one commenter is reluctant to adopt an infant language without evidence it can support sophisticated software such as web servers or GUI apps.

<details><summary>References</summary>
<ul>
<li><a href="https://rtfeldman.com/roc-0.1.0">Roc version 0 . 1 . 0 , eight years in the making</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#Roc`, `#error handling`, `#developer tooling`, `#software releases`

---

<a id="item-tech-news-7"></a>
### [DeepSeek model hits 100 trillion weekly tokens; Chinese models lead OpenRouter 9-to-1](https://www.yicai.com/news/103459685.html) ⭐️ 7.0/10

OpenRouter data for Nov. 23–29 shows DeepSeek&\#x27;s V4.1-Flash-1017 reaching 100 trillion weekly tokens, up 54% week over week and accounting for nearly 40% of platform traffic, a single-model record. Chinese models took seven of the top 10 slots and totaled 165.94 trillion tokens that week, versus 18.27 trillion for three US models—about nine times as much—and OpenRouter says Chinese models have led for 31 consecutive weeks. OpenRouter cautions that the figures cover only traffic through its platform and are not equivalent to global market share.

telegram · zaihuapd · Nov 30, 09:31

**「What OpenRouter traffic measures」** OpenRouter is a third-party platform that routes developers&\#x27; API requests across many model providers, so its leaderboard reflects calls made through that one gateway rather than total model usage worldwide. Token volume counts the text a model processes per request, which makes it a measure of consumption rather than of user numbers or revenue. The source itself notes the figures cover only OpenRouter traffic and are not equivalent to global market share.

**「Impact」** For developers routing work through OpenRouter, that concentration means one model&\#x27;s availability, rate limits or pricing can affect a large share of platform traffic; the platform&\#x27;s caveat also means the 9-to-1 comparison should not be used as a global market-share measure.

**Tags**: `#DeepSeek`, `#OpenRouter`, `#LLM usage`, `#China AI`, `#token volume`

---

<a id="item-tech-news-8"></a>
### [ThreatBook Permanently Removes Open-Source CyberStrikeAI Pentest Platform](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html) ⭐️ 7.0/10

ThreatBook has permanently removed its open-source AI penetration-testing platform CyberStrikeAI from GitHub and related open-source communities, effective immediately, saying threat actors abused it to automate attacks. The Chinese cybersecurity company, which acquired the project in late September, warned users not to assume that surviving forks are safe or reliable. Before removal, CyberStrikeAI had more than 7,400 GitHub stars and over 1,300 forks, and independent forks remain accessible. Infrawatch attributed 19.7% of the AI attack-framework detections it tracked to CyberStrikeAI, behind ARTEX at 51.4%, while Shadowserver counted 3,805 exposed AI attack-framework instances on November 29, down from 4,262 on November 23.

telegram · zaihuapd · Nov 30, 13:44

**「Background」** CyberStrikeAI was an open-source AI penetration-testing framework that ThreatBook acquired in late September 2026, shortly before the removal. On GitHub, a fork is an independent copy of a repository, so deleting the upstream project does not by itself eliminate existing forks—a detail relevant because the source notes that independent forks remained accessible.

**「Impact」** Security teams that adopted CyberStrikeAI or its forks lose a maintained upstream project and must independently assess fork safety, since ThreatBook explicitly warns that it cannot vouch for their reliability. Surviving forks are a remaining route to the code, so organizations should treat them as unvetted third-party software rather than supported releases.

**Tags**: `#AI security`, `#open source`, `#penetration testing`, `#cybersecurity`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Suffix Decoding on the GPU in vLLM&\#x27;s Model Runner V2](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2) ⭐️ 9.0/10

rss · vLLM Blog · Nov 30, 00:00

**「Background」** vLLM v0.34.0 replaces its suffix-decoding speculator, which until then called Snowflake&\#x27;s Arctic Inference CPU suffix tree for every request at every decode step. Because that required freshly sampled tokens on the host, it ran only on the V1 model runner with async scheduling disabled; with V1 removed in v0.34.0, suffix decoding needed a device-resident design.

**「Solution」** The new speculator drafts entirely on the GPU from two sources each step and keeps the better draft. A Triton kernel, reusing the blocked layout of vLLM&\#x27;s ngram\_gpu speculator, finds the longest earlier occurrence of the request&\#x27;s own suffix \(up to 24 tokens, newest occurrence preferred\); separately, finished responses are appended to a 1M-token GPU ring buffer and indexed by hash tables keyed on the preceding 2 and 4 tokens, with 8 slots per bucket \(one per recent document\) holding the newest position via atomic\_max. Lookup returns up to 16 candidate positions, but each is re-verified backwards against the request, so hash collisions and overwritten entries drop out rather than producing wrong drafts; candidates then vote token-by-token by match length, chains are scored by summed vote share, and the corpus draft competes with the own-history draft. Drafts stay fixed-width at k tokens \(unmatched slots filled with the last token\) for CUDA-graph and async compatibility, while adaptive verification — online integer accept counters with Laplace smoothing halved every 1,024 steps — trims slots under load. Ingestion runs before request slots are freed, is order-independent, and writes each position exactly once; 256 finished 4K responses ingest in 0.57 ms, and every tensor-parallel rank holds an identical corpus without collectives. Proposing takes 11–34 µs of GPU time for batches of 1–256, unchanged at 1M and 4M corpus tokens. The author reports the hash index gives up about 1% acceptance versus exact search \(1.937 vs 1.956 mean tokens per step on 21,299 replayed requests\) and matches Arctic, and with adaptive verification beats the prior implementation by 1.05–1.22× offline up to 64 concurrent requests and 1.19–1.33× at 128–256 on the same backend, staying 1.04× above no speculation at 256 where Arctic falls to 0.84×. Costs are candid: only finished responses are indexed, seeded sampling is no longer reproducible with a shared corpus, and median TTFT rises from 73 to 126 ms at one request.

**「Takeaway」** The author&\#x27;s case is that a cheap, hash-indexed GPU corpus plus learned per-slot confidence can make draft-model-free speculation practical inside an asynchronous, tensor-parallel engine, not just an offline trick. The remaining gaps — in-flight indexing, reproducibility, and first-token latency — define where the design still bends.

**Tags**: `#speculative decoding`, `#suffix decoding`, `#GPU kernels`, `#vLLM`, `#LLM inference`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Imposes Export Licensing on Some Advanced Legged Robots](https://www.news.cn/fortune/20261130/b5e6ada4ad54476bb917581e872cefb8/c.html) ⭐️ 7.0/10

China’s Commerce Ministry said Monday \(Nov. 30\) that exporters of some advanced legged robots, related components and software will need licenses before selling them overseas.

telegram · zaihuapd · Nov 30, 15:45

**「Background」** The ministry cited national security, saying the restricted items can be used for reconnaissance, bomb disposal and other military purposes or have both civilian and military applications.

**「Impact」** The licensing requirement directly affects Chinese exporters of the covered robots and components, who must now obtain government approval before foreign sales.

**Tags**: `#export controls`, `#robotics`, `#China trade policy`, `#dual-use technology`, `#national security`

---