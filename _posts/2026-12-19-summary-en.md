---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 48 items, 12 important content pieces were selected

---

**Technology News**
1. [Google releases Gemini Helium for high-throughput, multi-step tasks](#item-tech-news-1) ⭐️ 8.0/10
2. [Three bugs in Anthropic&\#x27;s verified Rattle parser](#item-tech-news-2) ⭐️ 7.0/10
3. [Redis confirms GitHub breach involving hijacked accounts and signing key](#item-tech-news-3) ⭐️ 7.0/10
4. [Blog post argues AI benchmarks mislead, sparking evaluation debate](#item-tech-news-4) ⭐️ 7.0/10
5. [CockroachDB to Stop Publishing Source Code for New Versions](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI releases GPT-Live-1.2 with live video for ChatGPT](#item-tech-news-6) ⭐️ 7.0/10
7. [Immich v4.0 released for self-hosted photo management](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic Publishes Rattle, an Early-Stage Verified Language](#item-tech-news-8) ⭐️ 7.0/10
9. [chonk.cpp claims 95B Mistral 5 Nano inference on one RTX 3090](#item-tech-news-9) ⭐️ 7.0/10
10. [UK tax agency HMRC hacked, 8.5 million victims not notified](#item-tech-news-10) ⭐️ 7.0/10
11. [Huawei Targets Over 2 Million AI Chips in 2027, HBM Shortage Looms](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [New York Fed’s Williams says AI-driven demand may require higher rates](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google releases Gemini Helium for high-throughput, multi-step tasks](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google released Gemini Helium, a new Gemini model aimed at high-throughput workloads, parallel subagents, and complex multi-step tasks, available today through the Gemini API, Google AI Studio, Google Antigravity, enterprise Gemini offerings, the Gemini app, and Google AI Pro and Ultra subscriptions. Google says that at default thinking settings Helium matches the top intelligence level of its Hydrogen model while producing more than 40% fewer output tokens, and that its internal real-time coding tests project a 20%–30% cost reduction in medium thinking mode. Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens and supports a 1 million-token context window.

hackernews · \_hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**「Background」** Google&\#x27;s recent Gemini releases have used element-themed names: an October 2026 report described Gemini 4 Carbon launching with a 1-million-token context window and introductory pricing of $2 per million input tokens and $10 per million output tokens, and a December 9 report said those launch discounts ended on December 1, 2026, raising the rates to $4 per million input tokens and $20 per million output tokens. Helium is presented against Google&\#x27;s Hydrogen model, which serves as the intelligence baseline Google says Helium matches under default thinking settings.

**「Impact」** Developers can use Helium immediately, but teams planning multi-agent deployments should treat the reported token reduction and projected cost savings as vendor claims from Google&\#x27;s default-thinking and internal coding tests until their own workloads confirm them.

**「Community discussion」** Hacker News commenters largely criticized Gemini&\#x27;s naming and brand perception, with one saying the cryptic model names make it difficult to compare Google models with rival providers and another arguing that Gemini is competitive but suffers from perceptions formed by Google Search and its personal assistant. One commenter reported that Helium was the best-performing Google model on a Minecraft-based multi-agent long-horizon benchmark for latency-sensitive work, while another reported poor Gemini email drafting in paid Workspace.

<details><summary>References</summary>
<ul>
<li>Gemini 4 Carbon: Google&#x27;s New No. 1, Cyber Defenders First | BitsMinds</li>
<li>Gemini 4 Carbon Doubled. Caching Cannot Buy It Back.</li>

</ul>
</details>

**Tags**: `#Gemini`, `#LLM`, `#AI models`, `#Google`, `#model release`

---

<a id="item-tech-news-2"></a>
### [Three bugs in Anthropic&\#x27;s verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

A blog post documents three bugs in Anthropic&\#x27;s Rattle parser and examines what the parser&\#x27;s verified status does and does not cover. In the accompanying discussion, a commenter cites Rattle&\#x27;s README stating that the surface language currently has no defined semantics and that the frontend&\#x27;s compilation to MIR is trusted, and concludes that the parser itself is not verified.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**「Context」** Anthropic&\#x27;s Rattle is a Rust-like, dependently typed language intended to enable end-to-end verification of general-purpose programs down to the executable&\#x27;s bytes, according to its repository. Anthropic released Rattle as a research preview alongside AnTT, the proof assistant used for writing its contracts and proofs, shortly before this blog post appeared.

**「Impact」** Teams relying on Rattle should treat the frontend as trusted code rather than proof-covered code; the cited README also includes a &quot;Known bugs in the front end&quot; section in its threat model.

**「Community discussion」** Commenters debate whether &quot;verified&quot; applies to the parser: one points to the README&\#x27;s trusted-frontend caveat, while others argue that software specifications can themselves contain bugs or be stochastically generated, making such checks validation rather than verification. Another commenter frames the question as moving correctness assurance up a level, to whether the specification captures intent.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://modulovalue.com/blog/bugs-in-a-verified-parser/">Three bugs in Anthropic&#x27;s verified Rattle parser | modulovalue</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#parsers`, `#compiler frontends`, `#software correctness`, `#technical analysis`

---

<a id="item-tech-news-3"></a>
### [Redis confirms GitHub breach involving hijacked accounts and signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 7.0/10

Redis confirmed a GitHub breach in which hijacked accounts affected a signing key, according to secondary coverage. The report provides no technical details on which key was affected, whether it was exposed or misused, or what remediation Redis has taken. The incident raises supply-chain and CI/CD security concerns for users who rely on Redis repositories or published artifacts, but the available evidence does not establish a concrete impact on those users.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Background」** Before Redis confirmed the incident on December 16, an attacker used the GitHub accounts of two Redis engineers to push workflows designed to dump CI secrets across nine Redis repositories, including RediSearch, RedisJSON, RedisTimeSeries, and memtier\_benchmark. Reports say two of those workflows reached the part of Redis&\#x27;s build system holding the signing key for its Linux packages, and that exposed data included backups from 26 Redis Cloud databases.

**「Impact」** Because the compromised key is Redis&\#x27;s Linux package signing key, existing servers that still trust it may keep accepting packages signed with the revoked key unless administrators remove it from their trust stores and pin the expected key.

**「Community discussion」** Commenters focused on secrets stored in CI/CD systems, with one arguing that a second factor should become standard for sensitive read/write secrets, especially package publishing and infrastructure deployment, and another noting that GitHub workflows and tests are a common attack vector. One commenter reported a build-script failure this week after the URL for a public key changed, though the comment does not establish a connection to the Redis incident.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://robauto.ai/blog/redis-github-accounts-ci-secrets">Redis CI Compromise: Hijacked Engineer GitHub Accounts Pushed...</a></li>
<li><a href="https://tifon.dev/materia/aa06d031-97a6-49ab-818d-2085b815cc8f">Redis confirms CI/CD breach : hijacked engineer GitHub accounts ...</a></li>
<li>Redis Revoked Its Signing Key and Linux Still Trusts It - Scott Jarkoff</li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#open-source`, `#github`, `#redis`

---

<a id="item-tech-news-4"></a>
### [Blog post argues AI benchmarks mislead, sparking evaluation debate](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

A blog post titled “Lies, Damned Lies, and AI Benchmarks” argues that common AI benchmarks are misleading, and the Hacker News thread drew 175 comments on benchmark validity. Commenters focused on evaluation rigor and design rather than disputing the premise: they described benchmarks whose tests models can trivially satisfy, hidden tests that turn scores into guesswork, and noisy results that can drown out real model differences. The supplied material does not include the post&\#x27;s full text, so its specific evidence and benchmark examples are not available here.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Background」** Public AI benchmarks have become a common shorthand for comparing language models, even though they measure performance on fixed, shared tasks rather than on a specific product&\#x27;s workload. Hamel Husain&\#x27;s post distinguishes benchmarks as tools for AI research from their use &quot;in lieu of product evals to make business decisions,&quot; which is the practice its critique targets.

**「Why it matters」** For organizations comparing models, the thread&\#x27;s practical advice is to validate candidates on task-specific tests and repeated runs rather than rely on aggregate leaderboard scores; one commenter reported that the strongest model varied by coding or agentic work, multimodal tasks, and research or report writing.

**「Community discussion」** One commenter argued AI evaluation is a “pseudo-experimental-science” lacking mature experimental controls and said the fix is careful control of variables rather than more theory; another proposed signal-to-noise ratio as a simpler test for junk benchmarks, estimated from repeated runs of the same model and question versus variation across models and questions. A third explained why coding benchmarks are hard to build: visible tests can be satisfied trivially, while hidden tests can reward guessing and penalize otherwise correct solutions.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/HamelHusain/status/2133598108437316080">Hamel Husain on X: &quot;Lies, Damned Lies, and AI Benchmarks&quot; / X</a></li>
<li><a href="https://hamelhusain.substack.com/p/lies-damned-lies-and-ai-benchmarks">Lies, Damned Lies, and AI Benchmarks - hamelhusain.substack.com</a></li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#model evaluation`, `#LLM`, `#machine learning`, `#benchmark validity`

---

<a id="item-tech-news-5"></a>
### [CockroachDB to Stop Publishing Source Code for New Versions](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 7.0/10

Cockroach Labs says new versions of its distributed SQL database CockroachDB will be closed source, ending source availability for future releases. The announcement, titled “Source Code Protection,” does not provide version details in the supplied material. Commenters note that CockroachDB has been source-available rather than open source since 2019, and that the last Business Source release, 23.1.28, was reportedly relicensed under Apache 2.0 in April 2026.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Source-available baseline」** CockroachDB is a source-available distributed SQL database developed by Cockroach Labs. Its code has been publicly available for inspection without being distributed under a standard open-source license, which is the model the new private-development policy departs from.

**「Impact on open-source adopters」** Organizations that need to inspect, patch, or redistribute CockroachDB source will have to pin to the last permissively licensed release or rely on third-party forks rather than upstream updates. Commenters identify 23.1.28, which one states was re-licensed as Apache-2.0 in April 2026, as the final covered version, and point to ongoing maintenance work on older lines such as Oxide&\#x27;s 22.1 fork and a Cloudflare fork tied to a service the company describes as underpinning Durable Objects.

**「Community discussion」** Commenters debated the rationale and security implications: one argued the change is simply better for Cockroach Labs’ business, while another said AI-assisted reverse engineering makes closed source a weaker defense against inspection for vulnerabilities or cloning. Others pointed to existing forks, including Oxide’s maintenance of 22.1 and Cloudflare’s reported hiring for a CockroachDB fork used by Durable Objects.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/CockroachDB">CockroachDB - Wikipedia</a></li>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">CockroachDB Moves to Private Source Code Development</a></li>
<li><a href="https://developers.cloudflare.com/durable-objects/">Overview · Cloudflare Durable Objects docs</a></li>

</ul>
</details>

**Tags**: `#open-source licensing`, `#CockroachDB`, `#databases`, `#technology industry`, `#source-available`

---

<a id="item-tech-news-6"></a>
### [OpenAI releases GPT-Live-1.2 with live video for ChatGPT](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI released GPT-Live-1.2, a voice model that lets ChatGPT listen, speak, and see simultaneously through live camera video and phone screen sharing. Plus, Pro, Business, and Enterprise users default to it, with video and screen sharing available on iOS and Android, while Free and Go users default to GPT-Live-1.2 Quip. Developers can use the model and video features in the API, and ChatGPT has added 15 voices for a total of 41.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「Background」** GPT‑Live‑1.2 is the successor to OpenAI&\#x27;s GPT‑Live‑1.1 voice model, which OpenAI says it improves in intelligence, multilingual handling, and instruction following; the separate GPT‑Live‑1.2 Quip variant is audio-only. In the API, the model listens while it speaks and receives microphone audio and camera video over the same WebRTC connection, with the caller able to turn the camera on and off during a conversation.

**「Community discussion」** Commenters disputed the &\#x27;full-duplex video&\#x27; label, with one calling it misleading because users are not sending and receiving video at the same time, and another saying OpenAI&\#x27;s product positioning is unclear. A developer reported wiring GPT-Live-1.2 into a PS5 MCP to consume an H.264 stream as a gaming companion, while a long-time tester said recent OpenAI audio models felt like performance downgrades.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.openai.com/api/docs/models/gpt-live-1.2">GPT-Live-1.2 Model | OpenAI API</a></li>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT‑Live‑1.2 with full-duplex video - OpenAI</a></li>
<li><a href="https://deploymentsafety.openai.com/gpt-live-1-2">GPT-Live-1.2 system card - OpenAI Deployment Safety Hub</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#real-time multimodal AI`, `#full-duplex video`, `#AI agents`, `#developer API`

---

<a id="item-tech-news-7"></a>
### [Immich v4.0 released for self-hosted photo management](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

Immich v4.0 has been released for users of the open-source, self-hosted photo management platform. The supplied item provides no release notes or technical details about what changed in this major version. Comments focused on practical deployment and backup concerns rather than on new v4.0 capabilities.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**「Background」** Immich v4.0.0 follows the v3 line with breaking changes, and the project publishes a dedicated guide for migrating from v3 to v4. The v4.0.0 notes also list passkeys, Apprise notifications, FUTO Backups, and HDR previews, while the release provides an easier path to newer PostgreSQL versions and encourages users to update to pg19.

**「Community discussion」** Commenters said that backing up and restoring Immich remains difficult for non-technical family members, describing manual steps such as stopping the container and scripting database and media backups. Others discussed privacy-preserving ways to cull photos with AI, Tailscale connectivity issues for family devices, and choosing Immich because its unencrypted on-disk storage keeps photos accessible if the installation fails.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/immich-app/immich/releases">Releases · immich-app/immich · GitHub</a></li>
<li><a href="https://immich.app/blog/v4.0.0-release">Release v4.0.0 | Immich Blog</a></li>
<li><a href="https://immich.app/blog/v4-migration">Migrating to v4 | Immich Blog</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#self-hosted`, `#photo-management`, `#software-release`

---

<a id="item-tech-news-8"></a>
### [Anthropic Publishes Rattle, an Early-Stage Verified Language](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic has published Rattle on GitHub, an Apache 2.0-licensed, Rust-style dependently typed language and compiler released as a research preview that the company says it will not maintain or accept contributions for. The project claims end-to-end verification down to executable bytes for the target processor and sets goals of debug builds 10x faster than Rust and under 100 ms from an incremental edit to a generated binary. Those performance and latency figures are stated goals, not independently measured results.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Background」** Dependently typed languages let types depend on values, so a compiler can require machine-checked evidence that a program satisfies a property. End-to-end verification goes further by aiming to prove that the compiler&\#x27;s translation from source to executable machine code preserves those guarantees, a stage that is often verified only in part or left to trust.

**「Impact」** Anthropic&\#x27;s decision to release Rattle as an unmaintained, contribution-closed preview means it is suitable for experimentation and evaluation rather than as a production dependency; teams should treat the 10x debug-build and sub-100 ms incremental-build figures as targets to reproduce, not guarantees.

**「Community Discussion」** Co-creator sujayakar described the release as an early research artifact intended to share ideas and solicit feedback. Commenter johnbender argued that the refinement theorem&\#x27;s applicability is hard to assess because the documentation lists unsupported cases rather than stating assumptions such as the fairness notion used, while nyc\_pizzadev suggested “human understanding” should be a separate design pillar for AI-era languages.

**Tags**: `#programming languages`, `#compilers`, `#formal verification`, `#AI-assisted programming`, `#research artifact`

---

<a id="item-tech-news-9"></a>
### [chonk.cpp claims 95B Mistral 5 Nano inference on one RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

The Show HN submission for chonk.cpp claims 107.9 tok/s decode for a 95B Mistral 5 Nano mixture-of-experts model on a single 24GB RTX 3090, using quantization and MTP-2 speculative decoding. In a follow-up comment, the developer reports that v1.1 raised 32K-context prefill on the 3090 from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s, both with Q8\_0 and MTP-2. Those measurements used a prompt that repeats a paragraph and a Python function with changing record numbers; they are self-reported, early-stage results without independent verification.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Background」** Mistral 5 Nano is an open-weight 95B-parameter mixture-of-experts model with about 6.7B active parameters and a 1M-token context window, jointly pretrained with NVIDIA through the Nemotron Coalition and post-trained by Mistral. That sparse MoE design is what makes running a model of this size on a single 24GB consumer GPU plausible, with chonk.cpp targeting it via quantization and MTP-2 speculative decoding rather than full-precision weights. The weights are released under the Mistral 5 Ecosystem Open-Weight License, a modified MIT license that requires a separate agreement for Model-as-a-Service use or organizations with annual revenue above $1B.

**「Community discussion」** Commenters pressed for real-world and hardware-compatibility reports: one user of Qwen3.8 and Inkling-2-Mini at Q4 asked whether Mistral 5 Nano offers a good coding experience within a 24GB VRAM budget, while another asked whether it works on Linux and later reported about 70 tok/s on an RTX 4090, noting that tuning was still needed. A third asked whether the 95B model would fit two 16GB RTX 5060 Ti cards plus 64GB of DDR5; no answer was included.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>
<li><a href="https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview">mistralai/NemoChonk-Nano-95B-A7B-Preview · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#local-llm-inference`, `#moe-offloading`, `#speculative-decoding`, `#consumer-gpu`, `#open-source-tools`

---

<a id="item-tech-news-10"></a>
### [UK tax agency HMRC hacked, 8.5 million victims not notified](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

HMRC, the British tax agency, was hacked and did not tell about 8.5 million affected people that their data had been stolen, according to The Record. The report frames the failure to notify as a security, privacy, and government-accountability problem.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Regulatory context」** The UK Information Commissioner&\#x27;s Office has previously used public reprimands in response to large-scale data breaches. In July 2024 it reprimanded the Electoral Commission after hackers gained access to servers containing the personal information of roughly 40 million people.

**「Impact for affected taxpayers」** People whose details were exposed cannot rely on having been warned by HMRC, so they would need to treat unexpected contact about their tax affairs as potentially fraudulent. The reported data — names, addresses, and the dates and times people contacted the agency — is exactly the kind of detail that makes an impersonation call or email more convincing, and HMRC itself already publishes examples of scams that impersonate the department.

**「Community discussion」** Commenters disputed any suggestion that the exposed data was low-sensitivity, arguing that callers’ names, addresses, and contact dates and times would be useful for scams impersonating HMRC. Another commenter asked whether the full text of the reprimand is available, while one raised the Canada Revenue Agency’s security setup as a comparison.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techradar.com/pro/ico-reprimands-uk-electoral-commission-over-cyberattack-that-left-voter-data-exposed">40 million people had their information accessed by hackers</a></li>
<li><a href="https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/07/ico-reprimands-the-electoral-commission-after-cyber-attack-compromises-servers/">ICO reprimands the Electoral Commission after cyber attack...</a></li>
<li><a href="https://www.gov.uk/government/publications/phishing-and-bogus-emails-hm-revenue-and-customs-examples">Examples of HMRC related phishing emails, suspicious phone calls ...</a></li>
<li><a href="https://www.ftadviser.com/content/20c9b487-948f-54fa-a899-fa0c2e03b7db">Scammers impersonate HMRC in threatening phone calls - FTAdviser</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data-breach`, `#privacy`, `#government`, `#HMRC`

---

<a id="item-tech-news-11"></a>
### [Huawei Targets Over 2 Million AI Chips in 2027, HBM Shortage Looms](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Reuters reported on December 18, citing three people familiar with the matter, that Huawei has issued planning guidance to suppliers to ship more than 2 million AI chips in 2027, roughly double this year&\#x27;s volume. The figure is planning guidance rather than a firm delivery forecast; Huawei rotating chairman Eric Xu previously said that Ascend chip shipments exceeded 1 million units in 2026. The sources said high-bandwidth memory \(HBM\) shortages could prevent Huawei from meeting the target, and that the company has asked some customers to supply their own HBM while warning that some products may use older HBM2, HBM2E or LPDDR5 memory instead.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** AI 加速器配对高带宽内存（HBM）用于硬件，而根据路透社的报道，华为警告称，HBM 的供应有限可能迫使其部分产品改用较旧的 HBM2、HBM2E 或 LPDDR5 内存，或依赖客户自行提供 HBM。华为轮值董事长徐直军此前表示，昇腾芯片 2026 年出货量已超过 100 万颗，使这一供应限制成为其 2027 年出货超过 200 万颗目标的关键因素。

**「Impact」** Customers buying Huawei AI systems may need to source or allocate HBM themselves, or accept products using older or lower-bandwidth memory, which could affect system design and procurement planning if the shortage persists.

**Tags**: `#Huawei`, `#AI chips`, `#HBM`, `#semiconductor supply chain`, `#memory shortage`

---

## Financial News

<a id="item-finance-news-1"></a>
### [New York Fed’s Williams says AI-driven demand may require higher rates](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

New York Fed President John Williams said AI-related investment and spending are creating a persistent demand shock that is pushing up prices and likely will require somewhat higher interest rates. His forecast, not a policy decision, puts him at odds with the White House’s push for rate cuts.

rss · CNBC Finance · Dec 18, 19:54

**「Background」** Williams, who is also vice chair of the rate-setting Federal Open Market Committee, spoke a little more than a week after the Fed unanimously raised its benchmark rate by a quarter percentage point, its second such increase since September, with inflation above its 2% target for nearly six years.

**Tags**: `#Federal Reserve`, `#Monetary policy`, `#Inflation`, `#Interest rates`, `#AI investment`

---