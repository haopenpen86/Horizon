---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 46 items, 14 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.0 ships Rust server and breaking upgrade rules](#item-tech-news-1) ⭐️ 8.0/10
2. [Weavon claims near-complete Pandoc compatibility in 9.3 MB Rust binary](#item-tech-news-2) ⭐️ 8.0/10
3. [Researcher Examines eMudhra Certificate With ECDSA Key d=4](#item-tech-news-3) ⭐️ 8.0/10
4. [Report: US banks sent hashed SSNs to Reddit and X](#item-tech-news-4) ⭐️ 8.0/10
5. [Amazon&\#x27;s Trainium3 Targets Merchant AI Silicon With New SRAM Chip](#item-tech-news-5) ⭐️ 8.0/10
6. [AI Rediscovery of Elliptic-Curve Attack Remains Unverified](#item-tech-news-6) ⭐️ 7.0/10
7. [Noema essay argues generative AI accrues intellectual debt](#item-tech-news-7) ⭐️ 7.0/10
8. [dbgos: an experimental OS that replaces threads with the actor model](#item-tech-news-8) ⭐️ 7.0/10
9. [Tarides Introduces Wax, a More Readable WebAssembly Text Syntax](#item-tech-news-9) ⭐️ 7.0/10
10. [Qwen open-sources Qwen4-35B-A3B multimodal MoE under Apache 2.0](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic opens public beta of Terraform provider for Claude agents, workspaces](#item-tech-news-11) ⭐️ 7.0/10
12. [Chrome to stop trusting CAs with ECDSA P-256 keys in 2027](#item-tech-news-12) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM&\#x27;s Day-0 Serving Stack for Qwen4-35B-A3B](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI Mathematics Is Not Brute-Force Proof Search](#item-tech-blog-2) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.0 ships Rust server and breaking upgrade rules](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang v1.0.0 begins the 1.x line, and upgrading from 0.5 can require launch-command changes: unsupported settings now fail at startup or with a 4xx, deprecated flags are removed, and admin routes require \`--admin-api-key\`. The release replaces the legacy sgl-model-gateway with sgl-router 0.1.0 and adds an experimental Rust frontend server, off by default and enabled with \`SGLANG\_RUST\_SERVER=1\`, covering nearly all of the Python server&\#x27;s HTTP API. It adds 12 models including Kimi-K3.1-Pro and ERNIE-5.5-Flash, plus Cambricon MLU support, and the release notes report up to 59% more throughput per GPU for DeepSeek-V4.1-Flash PD on GB300 and 36-49% faster first tokens with long shared prefixes. SGLang says a written 1.x compatibility policy is still to come, while committing to deprecation before removal and labeling experimental features.

github · Fridge003 · Dec 4, 22:25

**「Background」** SGLang is an LLM serving framework, and v1.0.0 is the first release in its 1.x line after the 0.5 series. The 0.5 series is the direct baseline for this upgrade: options deprecated there are removed in 1.0, and settings that 0.5 adjusted or ignored now produce startup errors or 4xx responses. The release also marks the router transition from the legacy sgl-model-gateway to the first versioned sgl-router release, 0.1.0.

**「Upgrade impact」** Operators upgrading from the 0.5 series must revise launch commands before deploying 1.0: flags, choice values and environment variables deprecated during 0.5 now abort startup with an error naming the replacement, and any setting SGLang cannot honor that was previously adjusted or ignored with a warning now fails instead. Administrative routes additionally require \`--admin-api-key\`, since \`--api-key\` alone no longer unlocks them, so existing automation that relied on the old single key will break. Clients sending invalid requests should also expect 4xx responses at the entry point rather than later failures, which changes error handling for code that tolerated the previous behavior.

**Tags**: `#SGLang`, `#LLM serving`, `#major release`, `#Rust`, `#inference performance`

---

<a id="item-tech-news-2"></a>
### [Weavon claims near-complete Pandoc compatibility in 9.3 MB Rust binary](https://github.com/weavon/weavon) ⭐️ 8.0/10

Weavon v0.2.0 is a self-described drop-in replacement for Pandoc 3.13, written in safe Rust and shipped as a single 9.3 MB stripped macOS ARM64 binary with no runtime dependencies beyond libSystem, compared with Pandoc&\#x27;s 195 MB binary. The author reports support for all 52 Pandoc 3.13 input formats and 77 output formats, including Lua 5.4.8, LPeg, citeproc, and 194 syntax-highlighting languages, and says it matches 65,891 of 65,937 baseline tests \(99.93%\), with the 46 differences intentional. On 1 MB Apple Silicon benchmarks, the author claims 15.3x to 49.7x faster runs and 5.6x to 19.2x lower peak memory, plus a TeX-free embedded PDF engine with Unicode font subsetting, TeX math, SVG, PDF/A and PDF/UA, DOCX and PPTX round-trips, sandboxed WebAssembly filters, and LSP and MCP servers; these results are self-reported and not independently verified. It can be tried in a browser playground or installed through the project&\#x27;s install script.

hackernews · deyvium · Dec 4, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50762625)

**「Background」** Pandoc is a general-purpose document converter distributed as both a Haskell library and a command-line program, with separate modules for each input and output format. It is released under the GPL, version 2 or later, a licensing detail that shapes the discussion around a clean-room rewrite positioned as a drop-in replacement for Pandoc 3.13.

**「Deployment and compatibility」** Teams that currently install Pandoc plus a multi-gigabyte TeX Live distribution have a concrete alternative to evaluate: a single 9.3 MB binary that claims the same 52 input and 77 output formats and an embedded PDF engine with PDF/A and PDF/UA tagging. Before swapping it into production, however, they should test their own documents and Lua filters, because the 99.93% compatibility and 15–50x speed figures are author-reported, 46 baseline units intentionally differ, and the described build is macOS ARM64 only.

**「Community discussion」** Commenters focused on the project&\#x27;s clean-room rewrite of GPL-licensed Pandoc and its licensing implications: some called such rewrites ethically borderline and argued they show software licenses are hard to enforce in the LLM era, while others said a faster Rust Pandoc is useful but they would rather support the original Haskell maintainer. One commenter also asked whether the approach is faster or more convenient than Typst.

<details><summary>References</summary>
<ul>
<li><a href="https://pandoc.org/">Pandoc - index</a></li>
<li><a href="https://github.com/jgm/pandoc/blob/main/COPYRIGHT">pandoc /COPYRIGHT at main · jgm/ pandoc · GitHub</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Pandoc`, `#document-conversion`, `#PDF-generation`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Researcher Examines eMudhra Certificate With ECDSA Key d=4](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 8.0/10

A security researcher has published a detailed account of investigating an eMudhra-issued certificate whose ECDSA private key is the trivially small value d=4, describing how close the key came to being recovered. Because the private scalar is so small, it falls among the first values any exhaustive search would try, making the case a concrete illustration of a key-generation failure rather than a cryptanalytic break. The write-up is framed as a technical deep-dive for cryptography and TLS practitioners; it describes the near-recovery rather than announcing that the key was recovered.

hackernews · hannob · Dec 4, 09:15 · [Discussion](https://news.ycombinator.com/item?id=50758376)

**「Earlier eMudhra key compromise」** eMudhra is a certificate authority whose issuing-certificate private keys were reported compromised in October 2026; security researcher Scott Helme found that one ECDSA private key was simply the integer 4. In ECDSA, the private key is meant to be a large secret integer, so such a tiny value is trivially guessable. Hanno Böck&\#x27;s follow-up explains that his badkeys detection tool came close to flagging that key roughly 11 months before the compromise became public.

**「Impact」** Because an ECDSA private key with d=4 can be derived directly from the corresponding public key, a certificate carrying such a key provides no authentication: anyone who can read the certificate can compute the key and impersonate its holder, so the certificate has to be treated as compromised and revoked rather than merely flagged. In the wider eMudhra incident, eight intermediate CA certificates with weak keys were revoked, and vendors shipped trust-store updates to reflect that revocation.

**「Community Discussion」** Commenters debated whether the weakness could be exploited at scale, with one proposing a crawler that connects to HTTPS hosts and brute-forces keys under a short time budget, or browsers that distribute the search through a shared registry of already-tried keys. Others asked whether baby-step giant-step is the right algorithm and which candidate values to try first, and whether choosing such a low private key was simply a mistake or offered some performance benefit.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/10/20/indian-certification-authority-emudhras-private-keys-compromised-one-of-them-was-the-number-4/5304312">Indian certification authority eMudhra’s private keys ...</a></li>
<li><a href="https://news.lavx.hu/article/badkeys-almost-caught-the-emudhra-d-4-private-key">badkeys almost caught the eMudhra d=4 private key | LavX News</a></li>
<li><a href="https://www.offsec.com/blog/emudhra-certificate-compromise/">Keys to the Kingdom: The eMudhra Weak-Key Compromise</a></li>
<li><a href="https://www.keyfactor.com/blog/emudhra-ca-key-compromise-how-to-respond-when-your-ca-loses-trust-overnight/">eMudhra CA Key Compromise: How to Respond When Your CA Loses ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#ECDSA`, `#TLS`, `#certificate-authorities`, `#security-research`

---

<a id="item-tech-news-4"></a>
### [Report: US banks sent hashed SSNs to Reddit and X](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) ⭐️ 8.0/10

A report claims that US banks are sending hashed Social Security numbers to advertising platforms Reddit and X, potentially before a user submits an online form. Because the US SSN space is only about one billion possible values, the report argues that the hashes can be reversed with a precomputed lookup table if they are not salted. The claim is based on a single source and has not been independently verified; the supplied material does not establish which banks are involved or whether salting was used.

hackernews · DeepLogin · Dec 4, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50759957)

**「Background」** Ad platforms let advertisers attach hashed customer identifiers to tracking pixels so visits can be matched back to ad exposure, and that matching mechanism is what researchers found running on bank application forms. Hashing does not anonymize a low-entropy identifier like a Social Security number: the set of possible values is small enough to enumerate, so a precomputed table can map a hash back to the original number. Coverage of the same research reports that one bank removed the data-collecting code after being contacted, and that the hashed SSNs and routing numbers reached Reddit and X even when applicants never submitted the form.

**「What this means for customers」** If the reported transmissions are confirmed, the hashed SSNs should be treated as SSN disclosures, not anonymized ad signals: the FTC has warned that hashing does not make data anonymous, and SSNs occupy a small enough space that a lookup table can cover the possibilities. Affected customers cannot rotate an SSN as they would a password, so the practical fix is for banks to stop sending the value to ad-tech endpoints and audit prior transmissions.

**「Community discussion」** Commenters focused on the pre-submission transmission and the weak protection of hashing SSNs: one estimated that generating SHA-256 hashes for all one billion possible SSNs would take about two minutes on a modern CPU. Others questioned why banks would share such data with Reddit or X at all, and one commenter named CIT Bank and Northwest Bank as apparent offenders.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/us-banks-sharing-social-security-221001482.html">US banks are sharing Social Security numbers with advertising ...</a></li>
<li><a href="https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/">Bank Forms Sent Hashed Email Addresses, SSNs We Never Submitted</a></li>
<li><a href="https://www.yahoo.com/news/us/articles/researchers-u-banks-sent-social-154032453.html?fr=sycsrp_catchall">Researchers Say U.S. Banks Sent Social Security Numbers to ...</a></li>
<li>&#x27;Hashing Does Not Anonymize Personal Data.&#x27; Is the FTC Right?</li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#web-tracking`, `#data-leakage`, `#financial-tech`

---

<a id="item-tech-news-5"></a>
### [Amazon&\#x27;s Trainium3 Targets Merchant AI Silicon With New SRAM Chip](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

At Re:Invent 2026, Amazon&\#x27;s Annapurna silicon group detailed Trainium3 and introduced Trainium3SR \(Trn3SR\), an SRAM-based low-latency decode chip aimed at fast inference alongside Cerebras and Groq. SemiAnalysis reports that Trainium3 is now on InferenceX and shows superior performance per dollar versus Nvidia&\#x27;s GB300, and that its microbenchmarks support Annapurna&\#x27;s ML-specific microarchitecture; these are SemiAnalysis&\#x27;s benchmark claims and were not independently verified in the supplied material. Amazon CEO Andy Jassy said on the Q3 2026 earnings call that Trainium3 will be sold externally next year, moving Annapurna silicon beyond AWS-only rentals.

rss · Semianalysis · Dec 4, 04:01

**「Background」** Amazon&\#x27;s custom silicon group, Annapurna, was reorganized in December 2025 into a standalone organization led by Peter DeSantis that reports directly to CEO Andy Jassy rather than to the AWS CEO, giving it a separate P&amp;L outside AWS. That structure is the backdrop for Amazon&\#x27;s plan, confirmed on its Q3 2026 earnings call, to sell Trainium3 externally on a merchant basis starting next year. SemiAnalysis had earlier assessed Trainium2 as putting Amazon on a path toward competitive custom silicon for both training and inference.

**「Merchant silicon option」** Enterprise AI infrastructure buyers will be able to procure Trainium3 as merchant silicon rather than only renting it through AWS, with Andy Jassy saying external sales begin in 2027. That gives procurement teams a quoted alternative to Nvidia&\#x27;s GB300, but the performance-per-dollar advantage is SemiAnalysis&\#x27;s own benchmark, so buyers should treat it as a claim to validate on their workloads and software stack.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techtimes.com/articles/329735/20261030/amazon-commits-selling-trainium-chips-outside-aws-late-2027-target-set.htm">Amazon Commits to Selling Trainium Chips Outside AWS; Late ...</a></li>
<li><a href="https://cryptobriefing.com/amazon-annapurna-trainium3-external-chip-sales/">Amazon prepares to sell Annapurna’s Trainium chips to outside ...</a></li>

</ul>
</details>

**Tags**: `#Amazon Trainium`, `#custom silicon`, `#AI hardware`, `#benchmarking`, `#semiconductors`

---

<a id="item-tech-news-6"></a>
### [AI Rediscovery of Elliptic-Curve Attack Remains Unverified](https://an.dywa.ng/ecc.html) ⭐️ 7.0/10

A Hacker News discussion is examining a blog post that asks whether an AI system independently rediscovered an elliptic-curve cryptography attack the NSA may have known about since 2015. The item is framed as a question rather than a confirmed breakthrough, and the supplied discussion does not establish that any such rediscovery occurred. It centers on a linked comment by ECC expert Alfred Menezes, who offers a plausible but unconfirmed explanation in which an NSA algorithm breaks elliptic curves with effort proportional to the cube root of 2^N. Under that hypothesis, 256-bit curves could be within reach of wealthy states such as the U.S. or China, while 384-bit curves would remain safe, and the comment notes that Bernstein and Lange had already published an algorithm with that complexity.

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**「Background」** The discussion follows a December 1, 2026 NSA advisory warning of “recent discoveries” affecting elliptic-curve cryptography and a December 4 essay asking whether LLMs had independently reproduced a practical ECC weakness the agency already knew about. The essay’s 2015 clue is that P-256 was removed from the NSA’s approved list that year while RSA was added back, and Alfred Menezes’s commentary notes that the newer NSA statements target P-256 and Curve25519 but still allow P-384 and 3072-bit RSA. The claim that an AI system rediscovered the attack is a premise of the essay and remains unverified in the supplied material.

**「Impact」** If Menezes&\#x27;s hypothesis were correct, organizations relying on 256-bit elliptic curves would need to treat those curves as potentially breakable by well-resourced nation-state adversaries, while 384-bit curves would not be affected at that complexity level. The discussion provides no evidence that such an attack has been demonstrated, so the practical step is to watch for confirmation rather than migrate solely on the basis of this thread.

**「Community Discussion」** Commenters are skeptical rather than treating the rediscovery as settled: one argues that the post&\#x27;s “secret” classification thresholds look like ordinary steps above public industry recommendations, and another questions the article&\#x27;s claim that an LLM by November 2026 could produce all mathematics results humans have discovered. Menezes&\#x27;s cube-root explanation is presented as the most substantive technical argument, but it remains a supposition.

<details><summary>References</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since ...</a></li>
<li><a href="https://explainx.ai/blog/ai-ecc-nsa-rediscovery-claimed-vs-verified-december-2026">AI ECC Attack Rediscovery: What Is Verified? | explainx.ai Blog</a></li>
<li><a href="https://zeli.app/story/50762585">The NSA Has Known About a Weakness · 94 HN comments | Zeli</a></li>
<li><a href="https://www.linkedin.com/feed/update/urn:li:activity:7534562438206275584/">Alfred Menezes’ Post - LinkedIn</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#elliptic-curve-cryptography`, `#cryptanalysis`, `#AI`, `#NSA`

---

<a id="item-tech-news-7"></a>
### [Noema essay argues generative AI accrues intellectual debt](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

A Noema magazine essay argues that generative AI creates a form of intellectual debt: text and software can be produced without the understanding that writing or building them by hand would have forced, so the comprehension cost is deferred rather than eliminated. The piece, discussed on Hacker News, invokes Joan Didion&\#x27;s line that she writes &quot;entirely to find out what I&\#x27;m thinking&quot; to frame composition as the process by which an idea&\#x27;s limits and consequences become visible, and it treats cognitive reliance on model output as a maintenance liability in the same family as technical debt. It is an argument essay rather than a study: it reports no measurements of defect rates, maintenance costs, or skill loss, so its claims about what gets deferred rest on reasoning and example rather than data.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「What “intellectual debt” extends from」** “Intellectual debt” borrows the software-engineering metaphor of technical debt — costs deferred by taking a shortcut today — and applies it to understanding rather than code. Generative AI makes that shortcut unusually cheap, since a model can produce working output whose reasoning the user never had to reconstruct; Noema frames the essay around the question of who bears the cost when people and institutions stop cultivating real expertise. The concern is therefore a maintenance problem rather than a single bad output: the missing understanding still has to be rebuilt later, by someone.

**「Impact」** The essay&\#x27;s practical upshot for developers is a review standard rather than a tooling change: accepting code from a model that no one on the team can explain shifts the cost of future debugging and modification onto whoever inherits that file, which is the concrete form the deferred debt takes.

**「Community Discussion」** Commenter randcraw raised the sharpest counterpoint, asking whether the debt must be repaid by humans at all if AI agents rather than people coordinate future maintenance and evolution of the software, in which case the knowledge sufficient to ship a working app may not constitute debt. Others described the reliance as hard to reverse in practice: caidan reported that people who start using AI to code — including self-described coding enthusiasts — often stop coding entirely, and pton\_xd said their own sense of taste is &quot;rapidly disintegrating&quot; with heavier LLM use, both offered as personal experience rather than evidence of a general trend.

<details><summary>References</summary>
<ul>
<li>Intellectual Debt After Generative AI - Noema Magazine</li>

</ul>
</details>

**Tags**: `#generative AI`, `#intellectual debt`, `#software engineering`, `#AI and society`, `#epistemics`

---

<a id="item-tech-news-8"></a>
### [dbgos: an experimental OS that replaces threads with the actor model](https://www.timdbg.com/posts/dbgos-actor-model/) ⭐️ 7.0/10

A blog post on timdbg.com describes dbgos, an experimental operating system design that removes threads and structures concurrency around the actor model, where isolated actors communicate by passing messages rather than sharing memory under a preemptive scheduler. The post is an architecture write-up aimed at systems and concurrency readers, not a release announcement: the material available describes the design direction without reporting benchmarks, a shipped kernel, or a comparison against threaded kernels. Specific implementation choices made in the post — how scheduling, memory isolation, and I/O are realized — are therefore not characterized here.

hackernews · ingve · Dec 4, 09:34 · [Discussion](https://news.ycombinator.com/item?id=50758542)

**「Background」** The actor model is a concurrency approach in which independent actors communicate by passing messages rather than sharing memory; it is most often associated with Erlang, whose designers used an actor-style model to show that large-scale systems could work that way \(tool-2-2\). A commenter on the post credits Carl Hewitt as the model&\#x27;s originator and recommends a panel discussion featuring Hewitt, Tony Hoare, and Joe Armstrong \(tool-2-3\). The post&\#x27;s premise is to carry this model down to the operating-system level, treating actors and their peer-to-peer messages as the primitives while shared queues are implemented at the application level \(tool-2-3\).

**「Impact」** For anyone weighing an actor-based kernel, the design moves responsibility for anything that must wait — disk reads, timers, input — onto message protocols between actors, so the OS has to specify how such an operation suspends and later resumes an actor when there is no thread to block. Readers should treat the post as a design description rather than evidence that the model is faster or simpler than a threaded kernel, since the available material includes no measurements.

**「Community discussion」** Commenters pushed on the non-blocking premise: torginus argued that bare actor systems support only one-way sends, so practitioners usually layer remote procedure calls on top, which reintroduces the blocking behavior the design is meant to avoid, while tancop suggested linear-type message passing that transfers ownership of an object instead of copying it, preserving isolation without duplicating memory. zoom6628 pointed to 1970s COBOL queue-driven transaction processing — programs reading from and writing to queues to form DAGs, scaled by watching queue backpressure — as an early version of the same idea, and notpublic recommended recorded talks featuring Carl Hewitt, Tony Hoare, and Joe Armstrong on the foundational concurrency models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.timdbg.com/posts/dbgos-actor-model/">An OS with no threads - The Actor Model // TimDbg</a></li>
<li><a href="https://news.ycombinator.com/item?id=50758542">An OS with no threads : The Actor Model | Hacker News</a></li>

</ul>
</details>

**Tags**: `#actor model`, `#operating systems`, `#concurrency`, `#message passing`, `#systems design`

---

<a id="item-tech-news-9"></a>
### [Tarides Introduces Wax, a More Readable WebAssembly Text Syntax](https://tarides.com/blog/2026-11-26-wax/) ⭐️ 7.0/10

Tarides has introduced Wax, a proposed human-readable syntax for WebAssembly text intended to be easier to author than the existing WAT format. The project also emphasizes translating WAT back into higher-level languages, an unusual reverse direction for compiler tooling. The supplied material provides no version, release channel, or compatibility details.

hackernews · theanonymousone · Dec 4, 15:12 · [Discussion](https://news.ycombinator.com/item?id=50761885)

**「WAT and the case for a new syntax」** WebAssembly&\#x27;s standard text form, WAT, is an S-expression-based representation that is typically treated as compiler IR rather than a language for human authors. Wax is presented as a Rust-like alternative, paired with an OCaml toolchain that converts between Wax, WAT, and binary Wasm in both directions, so existing WAT and binary modules can be brought into the new syntax rather than replacing them outright.

**「Community discussion」** Commenters debated whether a Rust-like surface syntax is the right goal for WAT, which gavinray described as an IR rather than a human-authored language; the reverse WAT-to-high-level-language path was cited as the genuinely interesting use. pcwalton compared the approach to GCC&\#x27;s GIMPLE, which was designed to resemble a C subset, while julesrms welcomed an alternative to WAT&\#x27;s parentheses but noted that parsing them is only a small part of a compiler&\#x27;s work.

<details><summary>References</summary>
<ul>
<li>Wax: A User-Friendly Syntax for WebAssembly - Reddit</li>
<li>Wax: A User-Friendly Syntax for WebAssembly | Hacker News</li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#compilers`, `#programming languages`, `#developer tools`, `#syntax design`

---

<a id="item-tech-news-10"></a>
### [Qwen open-sources Qwen4-35B-A3B multimodal MoE under Apache 2.0](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 7.0/10

The Qwen team has released the weights for Qwen4-35B-A3B on ModelScope and Hugging Face under Apache 2.0, allowing developers to download, deploy, and use the model commercially for free. The native multimodal mixture-of-experts model has 35 billion total parameters, activates 3 billion per inference, and supports a 1-million-token context. The team says a quantized version can run on a single GPU; the announcement provides no benchmark results or further technical details.

telegram · zaihuapd · Dec 4, 02:50

**「Background」** Qwen4-35B-A3B uses a mixture-of-experts architecture, which stores many more parameters than it computes: a routing step sends each token through only a subset of expert subnetworks, so the 35B total parameters cost roughly 3B active parameters of computation per inference. Qwen&\#x27;s own announcement and the Hugging Face release post both describe the model as a natively multimodal MoE, with the latter framing it as bringing Qwen&\#x27;s &quot;next-generation hybrid design&quot; into production.

**「Impact」** Developers can adopt the model without a bespoke license, but those planning single-GPU deployment should verify the quantized variant&\#x27;s hardware requirements and performance, since the source gives no benchmarks or configuration details.

<details><summary>References</summary>
<ul>
<li>Qwen on X: &quot;Qwen4-35B-A3B is open-weight under Apache 2.0 ...</li>
<li>Welcome Qwen 4: Cutting-edge intelligence on-device - Hugging Face</li>

</ul>
</details>

**Tags**: `#Qwen`, `#multimodal models`, `#open source AI`, `#mixture-of-experts`, `#model release`

---

<a id="item-tech-news-11"></a>
### [Anthropic opens public beta of Terraform provider for Claude agents, workspaces](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 7.0/10

Anthropic has moved its Terraform provider into public beta, letting developers create and manage Claude managed agents, workspaces, and members from a single configuration file. According to Anthropic, that configuration can be version-controlled alongside other infrastructure and previewed for review before changes are applied; in the demo, one command created a workspace, a member, and an agent. The provider is referenced as anthropics/anthropic. The source is an aggregator post relaying Anthropic&\#x27;s announcement, so documentation, schema details, and independent testing of the beta were not available.

telegram · zaihuapd · Dec 4, 04:35

**「Background」** Terraform is HashiCorp&\#x27;s infrastructure-as-code tool: you declare desired resources in configuration files, and it reconciles the target platform to match, showing a plan of pending changes before anything is applied. Providers are the plugins that translate those declarations into a specific vendor&\#x27;s API calls, which is why supporting a provider is what makes a platform&\#x27;s resources manageable alongside the rest of an organization&\#x27;s infrastructure. Anthropic&\#x27;s provider is published under the \`anthropics/anthropic\` namespace and is in public beta.

**「Impact」** Teams that already manage infrastructure with Terraform can now express Claude workspaces, members, and managed agents as code, so changes can go through the same version-control and plan-review process as other infrastructure before an apply. The provider is only in public beta, so teams should validate it in non-production workspaces first and expect possible schema or behavior changes as it stabilizes.

**Tags**: `#Terraform`, `#Anthropic`, `#Claude`, `#Infrastructure as Code`, `#AI agents`

---

<a id="item-tech-news-12"></a>
### [Chrome to stop trusting CAs with ECDSA P-256 keys in 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 7.0/10

Chrome plans to stop trusting certificate authorities whose keys use ECDSA P-256 beginning March 15, 2027; sites whose certificate chains depend on such CAs must obtain replacement certificates or visitors will see a full-screen warning page. On the same day, Mozilla said Firefox will change its key-share configuration after the U.S. NSA recommended immediate migration to post-quantum cryptography, preferring P-384 over P-256 when a hybrid post-quantum option is unavailable.

telegram · zaihuapd · Dec 4, 06:27

**「Background」** ECDSA P-256 \(secp256r1\) is a widely used elliptic-curve algorithm, and Chrome’s change applies to CA keys using it: websites whose certificate chains anchor to such a CA will need a replacement certificate to remain trusted by default. Mozilla is separately evaluating stronger classical algorithms such as P-384 as an interim option while it weighs its own post-quantum transition.

**「Impact」** Site operators should check whether any CA in their certificate chain uses an ECDSA P-256 key and plan replacement before the deadline; otherwise Chrome&\#x27;s full-screen warning is intended to interrupt access for visitors.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/">Chrome will stop trusting popular HTTPS certificates in March</a></li>
<li><a href="https://blog.mozilla.org/en/mozilla/post-quantum-transition/">Accelerating Mozilla&#x27;s post-quantum cryptography transition</a></li>

</ul>
</details>

**Tags**: `#Chrome`, `#TLS certificates`, `#post-quantum cryptography`, `#browser security`, `#PKI`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM&\#x27;s Day-0 Serving Stack for Qwen4-35B-A3B](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B is the first open Qwen4 model: a multimodal mixture-of-experts with 35B total and 3B active parameters, 20B of N-gram embeddings, a 2B MTP module, and native 1M-token context. Serving it means fitting that context on one GPU while keeping short, 3B-active decode steps efficient.

**「Solution」** vLLM&\#x27;s day-0 support spans NVIDIA Blackwell/Hopper, AMD MI350X/MI355X, and Alibaba T-Head Zhenwu. Its key memory move is architectural: only the 10 Qwen Sparse Attention layers keep a KV cache, in NVFP4, while 30 Gated DeltaNet layers retain a fixed-size state; the 20B N-gram table lives in pinned host memory. The author reports this brings a 1M-token context to 8 GiB, versus 80 GiB with BF16 full attention in all 40 layers. Because decode steps are short—about 4 ms for a 4-position verify plus 3 MTP drafts on a B300—vLLM also cuts overhead: MTP draft steps 2 and 3 replay as one CUDA graph after GPU-side metadata updates, sampling masks spread work across SMs, and PDL overlaps dependent kernels. On one B300 with FP8 weights, the reported single-request result is 514 output tokens/s, 1.91 ms P50 TPOT, and 46 ms P50 TTFT. For RL, VLLM\_BATCH\_INVARIANT=1 yielded 0/682,536 bitwise mismatches across 10 DAPO steps, versus 97.8% of generated tokens diverging when off, at 92.7% of standard rollout throughput \(6,322 tokens/s on one GB200 at c=32\).

**「Takeaway」** Architecture-aware memory placement and overhead removal can make 1M-context serving and bitwise-reproducible RL practical on a single GPU, the author argues. Batch invariance is not free, however: it retained 92.7% and 89.2% of standard rollout throughput at the two tested concurrencies.

**Tags**: `#vLLM`, `#LLM inference`, `#MoE architecture`, `#batch invariance`, `#kernel optimization`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics Is Not Brute-Force Proof Search](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** A common explanation for recent AI mathematics results is brute force: generate millions of candidate proofs and let Lean, a formal proof checker, filter them, so any success reflects luck rather than creativity. Sean Goedecke tests this claim against the available, mostly second-hand reports.

**「Solution」** He argues that the evidence points instead to natural-language proof discovery followed by later Lean formalization. OpenAI’s August and October drops describe proofs found and written up in natural language before formalization; the ETH disproof was reportedly discovered on October 16 and formalized on October 17, with the local smoothing proof following the same next-day pattern. Kevin Buzzard says OpenAI told him its May Unit Distance disproof was not formalized in Lean, and he relays Akhil Mathew producing a counterexample with Sol and then using Fable to formalize it. Anthropic’s Riemann Hypothesis lower-bound work was supposedly informal first, and its released subagent transcript contains natural-language reasoning but no Lean. DeepMind’s AlphaProof and Harmonic’s Aristotle do pursue formal or hybrid search, but the author says this is not the dominant route behind headline results. He acknowledges that LLMs may try many human-like lines of reasoning and appear not yet to have produced brand-new mathematical ideas, but they combine existing ideas more like mathematicians than brute-force solvers. He suspects the brute-force story persists because it preserves the belief that AI cannot have creative insight.

**「Takeaway」** The author concludes that AI mathematics is best explained by human-like natural-language reasoning plus later formal verification, not mass candidate generation; the brute-force framing mainly helps explain away evidence of machine creativity.

**Tags**: `#AI mathematics`, `#Lean formal verification`, `#LLM reasoning`, `#AI capabilities debate`, `#proof discovery`

---