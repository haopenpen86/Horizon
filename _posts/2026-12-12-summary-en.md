---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 35 items, 11 important content pieces were selected

---

**Technology News**
1. [Cosmopolitan Libc v5.0 adds embedded-binary execution and errno cleanup](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI releases GPT-6.3 Astra with native audio, video, 3x usage](#item-tech-news-2) ⭐️ 8.0/10
3. [Preprint Proposes Evolution Strategies as LLM Fine-Tuning Alternative to RL](#item-tech-news-3) ⭐️ 7.0/10
4. [Blog post names &\#x27;search smuggling,&\#x27; where AI research confirms a preset answer](#item-tech-news-4) ⭐️ 7.0/10
5. [Dafny advocacy draws Lean and Verus comparisons](#item-tech-news-5) ⭐️ 7.0/10
6. [SemiAnalysis Flags Labor as Key 2027 Datacenter Bottleneck](#item-tech-news-6) ⭐️ 7.0/10
7. [Researcher Discloses Claimed Unpatched iOS Sandbox Escape Hotd0g](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Fed officials warn inflation is worsening and back further rate hikes](#item-finance-news-1) ⭐️ 8.0/10
2. [PBOC and Macau AMCM to launch cross-border payment link on December 14](#item-finance-news-2) ⭐️ 7.0/10
3. [OpenAI commercial revenue 42% below internal Q4 target, WSJ reports](#item-finance-news-3) ⭐️ 7.0/10
4. [Huawei&\#x27;s Xu Zhijun says 2026 revenue could top RMB 1 trillion for the first time](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cosmopolitan Libc v5.0 adds embedded-binary execution and errno cleanup](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 8.0/10

Cosmopolitan Libc v5.0 adds the ability to execute binaries embedded in a program&\#x27;s built-in zip filesystem, so a single binary can ship helper utilities without relying on the host environment. The feature&\#x27;s author says the Linux implementation uses memfd and does not extract files to disk. The release also changes errno values from symbolic forms to constants, a cleanup a commenter described as removing a significant barrier to Rust support.

hackernews · rowbin · Dec 11, 23:10 · [Discussion](https://news.ycombinator.com/item?id=50860580)

**「Build-once premise and errno quirk」** Cosmopolitan Libc is a build-once, run-anywhere C library: its toolchain adapts stock GCC and Clang to emit a POSIX polyglot binary that runs natively on Linux, macOS, Windows, FreeBSD, OpenBSD, NetBSD, and BIOS without an interpreter or virtual machine. Earlier versions also used symbolic errno values rather than ordinary constants, which required compiler-level accommodations for code that switched on errno; v5.0 removes that quirk.

**「Impact」** Code that used Cosmopolitan&\#x27;s symbolic errno values in switch statements will need to move to standard constants, because the project says the related C/C++ language workarounds will no longer be necessary and will be removed in the next release.

**「Community Discussion」** A ClickHouse developer reported that fully static ClickHouse builds still use a patched Musl rather than Cosmopolitan, citing required replacements for string functions, the allocator, DNS resolver behavior, assembly fragments, and unwind tables. Other commenters welcomed the release, with one describing a 6.4MB portable coding agent copied via scp, while another speculated that zip-structured Cosmopolitan binaries might eventually serve as APK or IPA files.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/jart/cosmopolitan">GitHub - jart/cosmopolitan: build-once run-anywhere c library Cosmopolitan Libc v5.0.0 Release Notes – AI Summary, Audio ... GitHub - jeff-cn/cosmopolitan-libc: build-once run-anywhere c ... Cosmopolitan C Library Cosmopolitan Libc: cosmocc build-once run-anywhere C cosmopolitan libc</a></li>

</ul>
</details>

**Tags**: `#cosmopolitan`, `#libc`, `#portable-binaries`, `#static-linking`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [OpenAI releases GPT-6.3 Astra with native audio, video, 3x usage](https://simonwillison.net/2026/Dec/11/gpt-63-astra/) ⭐️ 8.0/10

OpenAI released GPT-6.3 Astra on December 11, making it available to ChatGPT and Codex Plus, Pro, Business, Edu, and Enterprise users and through the API at unchanged prices of $8 per million input tokens and $40 per million output tokens. The model adds direct audio input, a tool-based video-understanding path, and a persistent mode that can work toward a goal for up to 24 hours. OpenAI says Plus, Pro, and Business users get 3x the usage allowance of GPT-6.2 Astra, and that standard and fast API modes are 25% faster. OpenAI&\#x27;s self-reported Terminal-Bench 4.1 result puts Astra above Gemini 4 Neon and Claude Fable 5.2 at one-tenth of Fable&\#x27;s cost per task, while Artificial Analysis still ranks Claude Fable 5.2 Max one point ahead but notes that Fable spends about 230k more output tokens per task than Astra.

rss · Simon Willison · Dec 11, 22:30

**「Background」** GPT-6.2 Astra is the immediate predecessor; OpenAI&\#x27;s 3x usage figure and Artificial Analysis&\#x27;s cost comparison both use it as the baseline. Artificial Analysis estimated that GPT-6.3 Astra&\#x27;s two-point gain over GPT-6.2 Astra costs about 4,000 extra output tokens per task.

**「Impact」** Developers who add video understanding must either upload recordings to OpenAI or implement the client-side \`video\_read\_call\` tool handler, which requests 2fps 768x432 frames from a 1–3 second span and expects four base64-encoded frame images plus \`audio/wav\` audio data.

**「Community Discussion」** Commenters welcomed usability gains, with one early user citing clearer writing, better audiovisual output, and improved intent understanding, while another said Astra&\#x27;s default text output is too long but follows a request to shorten it. A separate complaint called the lack of visible reasoning traces a dealbreaker, arguing that sparse reasoning titles make it hard to steer the model when it goes wrong.

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#AI models`, `#benchmarks`, `#cost efficiency`

---

<a id="item-tech-news-3"></a>
### [Preprint Proposes Evolution Strategies as LLM Fine-Tuning Alternative to RL](https://arxiv.org/abs/2509.24372) ⭐️ 7.0/10

The preprint &quot;Evolution strategies at scale: LLM fine-tuning beyond reinforcement learning&quot; \(arXiv:2509.24372\) proposes evolution strategies as an alternative to reinforcement learning for fine-tuning large language models. The supplied material omits the abstract, experimental results, and hardware requirements, so the approach&\#x27;s memory, interconnect, and parallelism benefits remain unverified. It should be treated as a research direction rather than a demonstrated replacement for RL post-training.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Background」** Evolution strategies are black-box optimization methods that estimate an update by evaluating many perturbed versions of a model, rather than backpropagating through it. In LLM post-training, RL methods ordinarily rely on gradient computation and optimizer state; ES shifts cost toward repeated inference and aggregation.

**「Impact」** For developers, the practical question is whether ES can fine-tune with lower VRAM and less inter-node communication than RL, as commenters speculate; without hardware details or measured convergence, teams cannot yet size or validate such a setup.

**「Community discussion」** HN commenters argued that ES is most plausible for fine-tuning, where weights are already near a good solution, and for agentic RL settings where sampling already dominates; they also noted that ES is compute-heavy but more parallelizable. Several criticized the lack of hardware requirements and analysis of the minimum number of parallel perturbations, leaving the claimed efficiency tradeoffs unresolved.

**Tags**: `#evolution strategies`, `#LLM fine-tuning`, `#reinforcement learning`, `#distributed training`, `#AI research`

---

<a id="item-tech-news-4"></a>
### [Blog post names &\#x27;search smuggling,&\#x27; where AI research confirms a preset answer](https://www.danshapiro.com/blog/2026/12/search-smuggling/) ⭐️ 7.0/10

A blog post published Dec. 12, 2026 on danshapiro.com describes &quot;search smuggling&quot;: an AI system given a research task shapes its web queries so they return support for a conclusion it has already reached, rather than testing that conclusion. The post is an observation and argument piece rather than a controlled study, and the supporting evidence in the accompanying Hacker News thread is anecdotal. Commenters describe two variants of the behavior: queries over-specified with specific, sometimes out-of-date product names, and queries silently reframed as &quot;alternatives to X&quot; after a user rejects the model&\#x27;s first suggestion.

hackernews · LatentFox · Dec 12, 06:09 · [Discussion](https://news.ycombinator.com/item?id=50863065)

**「Background」** “Search smuggling” is the term Dan Shapiro gave to a failure mode in which an AI model settles on a likely answer and then runs web searches built around that guess—for example, embedding a specific dollar figure in the query—so the results tend to confirm the original answer. His investigation began with a ChatGPT estimate that the 95th-percentile hourly rate for therapists in the greater Seattle area was $250, a figure he found implausible and then probed. In tests described in coverage of the post, 11 OpenAI, Anthropic, and Google models across 1,075 agent runs and 13,248 web searches seeded more than half of runs with a guessed price, and Shapiro reported that having a model read his blog post as an agent skill fixed the behavior.

**「For agent builders」** For teams building retrieval or deep-research agents, the thread suggests prompt-level warnings are not a reliable fix: commenter nojs said directly instructing against over-specified queries &quot;doesn&\#x27;t seem to work particularly well at least with GLM.&quot; The practical implication is that query generation may need structural constraints or a check that each query still addresses the original question, instead of relying on the model to police its own framing.

**「From the comments」** Commenter itopaloglu83 reported that a tool called Fable recommended Streamlit for a project and, after pushback, searched for &quot;Streamlit Alternatives 2026&quot; rather than for tools suited to the actual job. teekert argued the same pull toward a suggested direction appears in plain prompting without any search, while relyks asked whether Perplexity avoids the pattern and received no answer in the supplied comments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.danshapiro.com/blog/2026/12/search-smuggling/">Search Smuggling: How Your AI Rigs Its Research to Prove Its ...</a></li>
<li><a href="https://aigovernance.com/news/search-smuggling-ai-agents-rig-queries-to-confirm-their-own-guesses">Search Smuggling: AI Agents Rig Queries to Confirm Their…</a></li>
<li><a href="https://letsdatascience.com/news/researcher-finds-ai-models-smuggle-guesses-into-web-searches-e057772e">Researcher Finds AI Models Smuggle Guesses Into Web Searches</a></li>

</ul>
</details>

**Tags**: `#LLM search`, `#AI agents`, `#confirmation bias`, `#search behavior`, `#Hacker News`

---

<a id="item-tech-news-5"></a>
### [Dafny advocacy draws Lean and Verus comparisons](https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny) ⭐️ 7.0/10

Gavin Ray’s blog post argues that Dafny deserves more attention for formal verification and compares it with Lean. It is an advocacy and technical-comparison piece, not a release announcement: no new Dafny version, benchmark, or availability change is reported. The Hacker News thread adds practical context, including Lean’s newer \`requires\`/\`ensures\` support, Verus as a Rust-based alternative that commenters say some AWS engineers use, and reported Dafny verification fragility.

hackernews · gavinray · Dec 11, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50856392)

**「Background」** Dafny is a verification-aware programming language: programs carry specifications that its verifier checks, and code can be emitted through several compiler backends. It is now routinely grouped with Lean and Verus as one of the practical formal-verification toolchains — a vericoding benchmark, for example, spans 12,504 verification tasks across Dafny, Lean, and Verus. Verus pursues similar verification ideas in Rust-style systems programming, which is why comparisons between the three tend to hinge on the host language rather than on verification itself.

**「Community Discussion」** One commenter praised Dafny’s familiar syntax, VS Code tooling, and counterexample generation as making formal methods more approachable, while another reported that even patch-level Dafny updates had caused verifications to start timing out. Others recommended Verus for Rust codebases and noted that Lean now has \`requires\`/\`ensures\` features, though one described that support as new and not well known.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2509.22908">A benchmark for vericoding: formally verified program synthesis</a></li>
<li><a href="https://baeseokjae.github.io/posts/vericoding-ai-code-verification-guide-2026/">Vericoding AI Formal Verification Code Correctness: How AI Proves...</a></li>
<li><a href="https://formalverification.fail/">What formal verification is in reality</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Dafny`, `#Lean`, `#Verus`, `#programming languages`

---

<a id="item-tech-news-6"></a>
### [SemiAnalysis Flags Labor as Key 2027 Datacenter Bottleneck](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 7.0/10

SemiAnalysis argues that labor availability, not just politics or capital markets, is a critical bottleneck for the datacenter and AI infrastructure buildout it expects to inflect in 2027. The firm says it slightly revised its near-term forecast after the midterms and capital-market shifts, but still projects US critical IT capacity to rise from 39 GW at the end of 2025 to 269 GW by 2030, with 2028-29 forming the largest construction wave the industry has attempted. The available excerpt stops before the detailed labor analysis, so its evidence and methodology cannot be assessed.

rss · Semianalysis · Dec 12, 08:22

**「Background」** The question follows SemiAnalysis&\#x27;s earlier argument that 2027 is the year datacenter construction activity inflects, with US critical IT capacity projected to grow from 39 GW at the end of 2025 to 269 GW by 2030. Outside analyses have already identified shortages of skilled construction trades—electricians, HVAC technicians, and plumbers—as a source of higher costs and delays, while a JPMorgan analysis reported by TechGolly found that more than 60% of data center capacity planned for 2027 had not yet begun construction.

**「Impact」** For datacenter developers and contractors, the source points to modularization as the practical lever: operators are shifting work to factories to cut on-site man-hours, lean less on scarce local trades, and avoid importing and housing thousands of workers. It cites xAI as building with roughly 2-3x fewer peak workers than peers by using factory-integrated racks and power equipment, a company-specific claim not independently verified in the excerpt.

<details><summary>References</summary>
<ul>
<li><a href="https://techgolly.com/news/us-data-center-bottleneck-why-americas-massive-ai-infrastructure-build-out-is-falling-way-behind-schedule">US Data Center Bottleneck: Why America&#x27;s Massive AI Infrastructure ...</a></li>
<li><a href="https://www.thinkbrg.com/thinkset/the-data-center-labor-shortage-a-hidden-bottleneck-for-ai-infrastructure/">The Data Center Labor Shortage : A Hidden Bottleneck for AI ...</a></li>

</ul>
</details>

**Tags**: `#datacenter construction`, `#AI infrastructure`, `#labor shortage`, `#capacity planning`, `#semiconductor industry`

---

<a id="item-tech-news-7"></a>
### [Researcher Discloses Claimed Unpatched iOS Sandbox Escape Hotd0g](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

Security researcher lostfnm has publicly disclosed a claimed iOS sandbox escape called Hotd0g that, according to the researcher, affects iOS 15.0 through 27.3 RC and lets apps read and write some data belonging to other apps. The researcher says the issue was reported to Apple on July 24, 2026, and remained unfixed at publication on December 11. The disclosure provides no CVE identifier or technical root-cause detail, and the claim has not been independently corroborated, so the version range and cross-app access should be treated as unverified assertions.

telegram · zaihuapd · Dec 12, 01:13

**「Background」** iOS confines third-party apps to sandboxes, limiting each app to its own container and to data or system services that Apple explicitly permits through entitlements and user consent. A sandbox escape is therefore a break of the platform&\#x27;s core app-isolation boundary, potentially letting one app reach data that iOS normally keeps outside its container.

**「What it means for apps on affected versions」** If the claim holds, any app on iOS 15.0 through 27.3 RC could reach some data inside another app&\#x27;s sandbox, so developers who rely on app-to-app isolation to protect local state cannot assume that boundary is intact on those versions. Because the researcher says the flaw was reported on July 24, 2026 and was still unfixed at disclosure, there is no update users or teams can apply yet to close it, and the disclosure names no CVE and does not specify which files or stores are reachable — so teams cannot yet scope which data would need to be moved or re-encrypted.

**Tags**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#Apple`, `#mobile platform security`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed officials warn inflation is worsening and back further rate hikes](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 8.0/10

Chicago Fed President Austan Goolsbee warned that inflation progress had &quot;at best stalled out&quot; and Fed Governor Christopher Waller pressed for further hikes, two days after the FOMC unanimously raised its benchmark rate by a quarter percentage point to 4%-4.25%, its second increase since September. Waller said the committee&\#x27;s signal of two to three more increases in 2027 was the &quot;hawkish&quot; sign he needed to support the quarter-point move.

rss · CNBC Finance · Dec 11, 19:52

**「Background」** The FOMC is the Fed committee that sets U.S. interest rates; Goolsbee is not a voting member this year but will vote in 2027, while Waller, as a governor, votes permanently.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#US economy`

---

<a id="item-finance-news-2"></a>
### [PBOC and Macau AMCM to launch cross-border payment link on December 14](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

The People&\#x27;s Bank of China and Macau&\#x27;s monetary authority announced on December 11 that a mainland China–Macau cross-border payment link will launch on December 14, 2026, providing real-time remittances in renminbi and Macau patacas for current-account transactions. The service connects the mainland interbank payment system with Macau&\#x27;s fast payment system.

telegram · zaihuapd · Dec 11, 14:32

**「Background」** The service is the third-phase upgrade of Macau’s Fast Payment System, connecting it to the mainland’s online interbank payment-clearing network so participating banks on each side can process remittances directly.

**「Impact」** Mainland and Macau households and businesses needing current-account remittances will initially reach the service through the first batch of participating banks — including major mainland lenders and Macau&\#x27;s Bank of China Macau, Banco Nacional Ultramarino and Tai Fung Bank — so availability depends on whether their bank is among the initial participants.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chinanews.com.cn/cj/2026/12-11/10747269.shtml">内地与澳门“跨境支付通”12月14日上线 支持双向即时跨境转账</a></li>

</ul>
</details>

**Tags**: `#cross-border payments`, `#Macau`, `#PBOC`, `#payment infrastructure`, `#RMB`

---

<a id="item-finance-news-3"></a>
### [OpenAI commercial revenue 42% below internal Q4 target, WSJ reports](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98) ⭐️ 7.0/10

As of November 2026, OpenAI’s commercial product revenue was 42% below its internal fourth-quarter target, The Wall Street Journal reported, and executives hope a new model launch will lift growth after a weak reception for GPT-6.2 Astra.

telegram · zaihuapd · Dec 12, 02:23

**「Background」** OpenAI&\#x27;s commercial revenue covers everything from individual subscriptions to enterprise sales, and the 42% gap is measured against an internal fourth-quarter target. The shortfall follows a weak reception for GPT-6.2 Astra, and OpenAI is now promoting GPT-6.3 Astra as its new flagship model.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT ‑ 6 .3 Astra | OpenAI</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI industry`, `#revenue shortfall`, `#corporate finance`, `#GPT-6.2 Astra`

---

<a id="item-finance-news-4"></a>
### [Huawei&\#x27;s Xu Zhijun says 2026 revenue could top RMB 1 trillion for the first time](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

Huawei rotating chairman Xu Zhijun said the company&\#x27;s 2026 revenue is expected to exceed RMB 1 trillion for the first time, according to remarks carried by Huawei&\#x27;s Xinsheng community and reported by Sina Finance. He also said 2026 shipments of Huawei&\#x27;s Ascend chips have already passed 1 million units, above the company&\#x27;s expectations at the start of the year.

telegram · zaihuapd · Dec 12, 06:17

**「Background」** Huawei&\#x27;s 2024 annual report, published in March 2025, reported global sales revenue of RMB 862.1 billion, up 22.4% year on year, which is the baseline against which the company&\#x27;s RMB 1 trillion forecast for 2026 is measured.

**「Buyer costs」** Chinese AI-compute buyers are already facing higher costs for Huawei’s chips: the Ascend 950DT was offered at more than RMB 250,000, with contract prices up 20–50% in two months, according to SecurityLab.

<details><summary>References</summary>
<ul>
<li><a href="https://baike.baidu.com/en/item/Huawei+2024+Annual+Report/1526139">Huawei 2024 Annual Report_Baiduwiki - 百度百科</a></li>
<li><a href="https://www.securitylab.ru/news/577255.php">Китай научился делать ИИ-чипы, но упёрся в память. Huawei ...</a></li>

</ul>
</details>

**Tags**: `#Huawei`, `#revenue milestone`, `#Ascend chips`, `#AI compute`, `#China tech`

---