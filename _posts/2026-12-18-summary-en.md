---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 43 items, 14 important content pieces were selected

---

**Technology News**
1. [Mistral releases Mistral 5 Nano and Flash](#item-tech-news-1) ⭐️ 8.0/10
2. [Reported Keycloak authentication bypass raises account-takeover concerns](#item-tech-news-2) ⭐️ 8.0/10
3. [Go 1.28 release candidate adds vetfiles; gofmt leaves doc comment quotes alone](#item-tech-news-3) ⭐️ 8.0/10
4. [Dirty Wrap Linux kTLS Flaw Lets Local Users Escalate to Root](#item-tech-news-4) ⭐️ 8.0/10
5. [Report: 1Password autofill leaked names, emails, partial card numbers](#item-tech-news-5) ⭐️ 7.0/10
6. [Magnolia Launches Free, Europe-Operated Post-Quantum Certificate Authority](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic&\#x27;s Claude Conjectures Funds Academic Validation of AI-Generated Scientific Ideas](#item-tech-news-7) ⭐️ 7.0/10
8. [CVE-2026-128988: PHP shell escaping bypass with legacy charsets](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenCode v2.6.0 replaces Electron with native Rust Rune UI](#item-tech-news-9) ⭐️ 7.0/10
10. [AMD discloses Radeon vBIOS flaws, leaving RX 5000/6000 unfixed](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [The Internet Didn&\#x27;t Get Worse; You Just Got Old](#item-tech-blog-1) ⭐️ 5.0/10

**Financial News**
1. [EU Fines TikTok €1.91 Billion Over Addictive Design](#item-finance-news-1) ⭐️ 8.0/10
2. [美参议院通过法案拟限制中国网联汽车输美至2042年](#item-finance-news-2) ⭐️ 7.0/10
3. [China fines Kuaishou 417 million yuan over food-vendor vetting](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Mistral releases Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral released Mistral 5 Nano and Flash; the supplied item includes no vendor documentation, pricing, or availability details, so specifics come chiefly from community discussion. Commenters reported strong benchmark results and parameter-efficiency gains, including a claim that Flash scored 41/43 on a data-analytics exam and that Nano matched Kimi K3.1 at 64 on an AA cybersecurity index. Several commenters cautioned that, despite the improvement over earlier Mistral generations, Mistral 5 remains behind the Pareto frontier once output-token efficiency and cost are considered.

hackernews · terramex · Dec 17, 18:33 · [Discussion](https://news.ycombinator.com/item?id=50940325)

**「Background」** Mistral 5 Flash and Nano are open-weight models with 1-million-token context windows; Flash lists 422.1 billion total parameters with 24.1 billion active, while Nano lists 95.2 billion total with 6.7 billion active. Mistral positions the 95B Nano as outperforming its earlier Mistral Large 4 while running over 15x faster, framing the release against its previous generation.

**「Practical impact」** For teams that require open-weight models from a provider outside China, Mistral 5 Flash now leads that group with an Artificial Analysis Intelligence Index score of 40. DeepSeek V4.1 Flash 1214 and Kimi K3.1 Pro still score higher among open-weight models, so Mistral 5 Flash is a stronger non-Chinese option rather than an overall open-weight leader.

**「Community discussion」** Commenters highlighted practical uses for Nano, with one saying its cybersecurity scores make it suitable for cheap, fast per-commit security scanning and that it can run locally on hardware such as a DGX Spark or Strix Halo with 5-bit or 6-bit quantization. Others reported that Flash scored well in their own analytics test but argued that competitor models remain more token-efficient, so Mistral’s price advantage is narrower than per-token pricing suggests.

<details><summary>References</summary>
<ul>
<li>Mistral 5 Flash and Nano: Specs, Benchmarks, License | CellCog</li>
<li>Mistral releases open-weight Mistral 5 Flash and Nano with 1M-token context | MLQ.ai</li>
<li>Mistral 5. Nano and Flash</li>
<li>Mistral 5 Flash scores 40 on the Intelligence Index, the leading open weights model developed outside China | Artificial Analysis</li>

</ul>
</details>

**Tags**: `#Mistral`, `#LLMs`, `#model release`, `#benchmarks`, `#parameter efficiency`

---

<a id="item-tech-news-2"></a>
### [Reported Keycloak authentication bypass raises account-takeover concerns](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

A reported authentication bypass and account takeover vulnerability in Keycloak is prompting discussion among operators, but the supplied advisory is incomplete and does not establish affected versions, fixed releases, or workarounds. Commenters describe possible exposure for deployments using passkeys or federated login and question whether non-Red Hat distributions are affected, but those details are unconfirmed in the available material. The discussion also highlights upgrade risk for older installations, including a reported database lock when adding an index to a large EVENT\_ENTITY table.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Background」** Keycloak&\#x27;s identity brokering lets a realm delegate sign-in to an external identity provider and then complete a local login; CVE-2026-127227 concerns the “post-broker login completion state” used in that flow. Red Hat classifies the flaw as CWE-841 \(improper enforcement of behavioral workflow\), and a linked analysis says the reusable state can let an attacker log in as any local user, including a realm administrator, without that user&\#x27;s password or MFA.

**「Upgrade exposure and remediation」** Organizations running Keycloak should prioritize moving to a supported release that contains the fix; Red Hat lists upgrading as the recommended remediation and refers to mitigations only &quot;if one exists.&quot; The vulnerability is rated CVSS 3.1 9.6 \(critical\), with high confidentiality and integrity impact under a changed-scope vector, so affected identity deployments should treat it as an urgent patch rather than rely on routine hardening.

**「Community discussion」** K0IN argued that repeated Keycloak security issues make a self-hosted product harder to sell and questioned whether an identity provider with a very large feature set is worth the added attack surface; bogantech reported an upgrade stall caused by an index operation on a large EVENT\_ENTITY table and advised truncating the table and setting event expiration beforehand. dijit said the flaw appears to allow switching users and to affect both passkeys and federated login, while floating-io questioned whether it enables account takeover through Apple or Google sign-in and why a reported severity of 9.6 does not seem higher.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE - 2026 - 127227 - Red Hat Customer Portal</a></li>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover ( CVE - 2026 - 127227 )</a></li>
<li>CVE-2026-127227 - Red Hat Customer Portal</li>
<li>CVE Record: CVE-2026-127227</li>

</ul>
</details>

**Tags**: `#Keycloak`, `#security vulnerability`, `#authentication`, `#account takeover`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Go 1.28 release candidate adds vetfiles; gofmt leaves doc comment quotes alone](https://go.dev/doc/go1.28) ⭐️ 8.0/10

Go 1.28 has reached release candidate stage, with the release notes highlighting tooling changes rather than language-level ones. Two called out are vetfiles, a mechanism for sharing vet analyzers, and a change to \`gofmt\`/\`go fmt\` so it no longer rewrites ASCII quote sequences such as \`&\#x27;&\#x27;\` and backticks in doc comments into Unicode equivalents. Because this is a release candidate rather than the final release, the notes linked from go.dev are the primary detail available, and commenters point to the fuller overview in the notes&\#x27; introduction.

hackernews · typical182 · Dec 17, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50938897)

**「Background」** Go documentation is derived from source comments through the go/doc and go/doc/comment packages, which tools such as go doc use to extract package and symbol documentation. Because gofmt formats those comments, its quote-rewriting behavior and the new ability to share vet analyzers through vetfiles directly affect documentation and lint tooling workflows.

**「Impact」** Library authors gain a way to ship custom vet analyzers as vetfiles included with a package, rather than building and distributing a separate binary, which commenter Groxx argues removes a long-standing barrier to adding minor checks. Anyone whose workflows or tests depended on \`gofmt\` normalizing ASCII quote sequences in doc comments should note that behavior no longer occurs.

**「Community Discussion」** Commenters focused on tooling usability: Groxx welcomed vetfiles as filling &quot;a massive library-usability gap&quot; for sharing analyzers, while typical182 noted the release is large and linked the overview section. cherryteastain was more skeptical of new composite-literal initialization forms shown in the introduction \(for example \`var origin Point = \{\}\`\), comparing them to C++ initialization complexity; nickjj and rollulus instead praised Go&\#x27;s concurrency model and fast build/test cycle as reasons for using the language.

<details><summary>References</summary>
<ul>
<li><a href="https://go.dev/doc/comment">Go Doc Comments - The Go Programming Language</a></li>

</ul>
</details>

**Tags**: `#Go`, `#programming languages`, `#release candidate`, `#toolchain`, `#static analysis`

---

<a id="item-tech-news-4"></a>
### [Dirty Wrap Linux kTLS Flaw Lets Local Users Escalate to Root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

Security researcher Juan Agustin Niccolini has published working exploit code for &quot;Dirty Wrap&quot; \(CVE-2026-145930\), a Linux kernel TLS \(kTLS\) subsystem vulnerability that lets an unprivileged local user modify read-only files in the page cache and escalate to root. The flaw affects unpatched Linux versions from v4.20 through v7.4-rc6 as well as some backported kernels such as RHEL 8.10, and the report says the exploit was verified under default configurations on six major distribution series, including RHEL, AlmaLinux, Rocky, Oracle and CloudLinux 8–10, Debian 12/13, and Ubuntu 24.04. RHEL/CentOS 6 and 7 are not affected, and Ubuntu 26.04 is described as generally hard to exploit because it restricts loading of the tls module by default. Exploitation requires local code execution and a loaded tls module and is not directly remote, though the report notes a potential container-escape risk from default Docker containers if the module is loaded on the host.

telegram · zaihuapd · Dec 17, 03:32

**「Background」** kTLS is a Linux kernel facility that lets an application offload TLS encryption for a TCP socket to the kernel: the program enables kTLS on the socket and supplies the encryption key, and the kernel handles the TLS record processing. It is implemented by the kernel&\#x27;s tls module, whose loading state is relevant to the vulnerability&\#x27;s exposure.

**「Impact」** Administrators running affected kernels on RHEL, AlmaLinux, Rocky, Oracle, CloudLinux, Debian or Ubuntu 24.04 should treat any local account or container as a potential root path until the kernel is patched. Where patching must wait, disabling or blocking the tls module removes the attack surface, as Ubuntu 26.04 already does by default, though hosts that load it remain exposed to container-to-host escape attempts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE - 2026 - 145930 &quot; Dirty Wrap &quot;: Linux privilege...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap : any user becomes root through kTLS</a></li>
<li><a href="https://threatdefence.com/article/dirty-wrap-cve-2026-145930-linux-kernel-tls-patching-hunting">Dirty Wrap CVE-2026-145930: Linux Patching and Hunting ...</a></li>
<li><a href="https://computingforgeeks.com/dirty-wrap-cve-2026-145930/">Dirty Wrap CVE-2026-145930: Check and Patch the Linux kTLS ...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#privilege escalation`, `#kTLS`, `#CVE`

---

<a id="item-tech-news-5"></a>
### [Report: 1Password autofill leaked names, emails, partial card numbers](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

A Terra Security report says 1Password’s browser autofill leaked users’ names, email addresses, and partial payment card numbers, according to the supplied item. The available material does not specify affected versions, browser coverage, or the conditions needed to reproduce the leak, so the scope and severity remain unclear.

hackernews · mkmk · Dec 17, 17:43 · [Discussion](https://news.ycombinator.com/item?id=50939439)

**「Background」** 1Password&\#x27;s browser extension is built to autofill logins, two-factor codes and credit cards without leaving the browser or opening the desktop app. Commenters in the discussion say the extension once invoked the native 1Password application instead of running the password manager inside the browser, and that the shift was forced by Chrome&\#x27;s deprecation of Manifest V2 — an attribution offered by a commenter rather than confirmed by the supplied source.

**「Recommended action」** The reported name and partial card-number leaks were fixed in 1Password 8.12.50.20 and 8.12.48.25, respectively, so users on older builds should update. Even after updating, email addresses still leak by default in the reported autofill scenario unless email and username suggestions are disabled.

**「Community discussion」** Commenters debated whether the exposure is specific to 1Password or a broader browser-extension security-model problem, with one saying native autofill integrations avoid injecting a password manager into an untrusted browser sandbox. Another commenter traced an architectural shift from invoking the native 1Password app to running the password manager inside the extension, attributing it to Manifest V2 deprecation, while a third asked whether non-Chromium browsers are affected because the demo page checks only Chrome, Edge, and Brave.

<details><summary>References</summary>
<ul>
<li><a href="https://1password.com/downloads/browser-extension">Browser Password Manager: Download | 1 Password</a></li>
<li><a href="https://tldr.tech/story/f57d45b8-e9ac-4c21-89b5-d1a140505e74">1Password Autofill Leaked Name, Email &amp; Card Digits | TLDR</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#password-managers`, `#browser-extensions`, `#autofill`, `#privacy`

---

<a id="item-tech-news-6"></a>
### [Magnolia Launches Free, Europe-Operated Post-Quantum Certificate Authority](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia has introduced a free, Europe-operated certificate authority that it describes as post-quantum, giving developers and organizations another option in the web PKI. The item provides little technical detail about supported algorithms, issuance interfaces, trust-store acceptance, or availability. Its accompanying discussion focused on certificate issuance and post-quantum PKI design, particularly Merkle Tree Certificates and ACME.

hackernews · toomuchtodo · Dec 17, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50942178)

**「Background」** Web PKI certificates are issued by certificate authorities that browsers and operating systems trust, and ACME is commonly used to automate certificate issuance. Merkle Tree Certificates, an emerging design in which certificates are batched into a Merkle tree, were raised in the discussion as a relevant issuance model for a post-quantum CA.

**「Impact」** For organizations testing post-quantum certificate workflows, Magnolia could offer a no-cost, European-operated option, but production reliance would require confirming that its certificates are accepted by relevant trust stores and that its issuance interface is compatible with existing ACME clients.

**「Community Discussion」** Commenters praised the team&\#x27;s expertise and raised design questions about whether ACME issuance for batched Merkle Tree Certificates would require clients to poll until the next tree head is published, and whether issuing intermediates to ccTLD operators would distribute load and improve resilience. One commenter cautioned that describing cryptography as “post-quantum” means no public classical or quantum attack is known, not that quantum computers have been proven to offer no advantage.

**Tags**: `#post-quantum cryptography`, `#public key infrastructure`, `#Merkle Tree Certificates`, `#ACME`, `#European digital sovereignty`

---

<a id="item-tech-news-7"></a>
### [Anthropic&\#x27;s Claude Conjectures Funds Academic Validation of AI-Generated Scientific Ideas](https://www.anthropic.com/conjectures) ⭐️ 7.0/10

Anthropic has introduced Claude Conjectures, an initiative that pairs AI-generated scientific research ideas with academic funding for experimental validation. Grant terms quoted in community discussion of the page state that each conjecture carries an initial award of $120,000 in cash plus $100,000 in Claude credits, with the work oriented toward wet-lab biology. The supplied material consists only of the announcement and reader commentary, so it does not independently establish that any conjecture has yielded a validated result.

hackernews · acossta · Dec 17, 17:05 · [Discussion](https://news.ycombinator.com/item?id=50938868)

**「Context: Anthropic&\#x27;s AI for Science grant program」** Claude Conjectures builds on Anthropic&\#x27;s AI for Science program: each accepted project receives an initial $120,000 cash award, including up to $20,000 for indirect costs, plus $100,000 in Claude credits, with researchers at academic and nonprofit institutions applying from the page of any conjecture open for applications. Reuters describes the launch as an open catalog of several hundred AI-identified biological research candidates, backed by up to $100 million in grants for scientists to test them.

**「What it means for grantees」** Outside researchers who receive Anthropic funding to validate its conjectures will retain ownership of their results, but outside scientists have cautioned that at least one highlighted gene-editing mechanism remains preliminary with an unknown function, so grantees should plan for open-ended experimental validation rather than confirmation of a working tool.

**「Community Discussion」** Commenters found the science interesting but pressed on practical and incentive limits: one argued that data centers cannot run biology experiments and that bottlenecks will remain outside them, while another, writing from lab experience, doubted the per-conjecture award would cover wet-lab consumables. A third commenter questioned the incentives, describing the structure as potentially an &quot;academic-laundered showroom&quot; for industry backers even if the funded research is genuinely open.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://www.reuters.com/science/anthropic-offers-scientists-up-100-million-grants-test-biology-conjectures-2026-12-17/">Anthropic offers scientists up to $100 million in grants to ...</a></li>
<li><a href="https://conjectures.claude.com/about">About Claude Conjectures</a></li>
<li>Why was Anthropic&#x27;s &#x27;Claude-led&#x27; CRISPR-like discovery controversial? What it means for the Conjectures</li>
<li>Anthropic releases hundreds of AI biology ‘conjectures’ — and offers $100 million for testing them | Nature</li>

</ul>
</details>

**Tags**: `#AI for science`, `#Anthropic Claude`, `#scientific discovery`, `#research funding`, `#AI-generated hypotheses`

---

<a id="item-tech-news-8"></a>
### [CVE-2026-128988: PHP shell escaping bypass with legacy charsets](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 7.0/10

The PHP project has published a security advisory for CVE-2026-128988, a shell-escaping bypass involving legacy character sets that can lead to command injection. The issue affects PHP operators whose applications pass legacy-charset strings through the language&\#x27;s shell-escaping behavior. The supplied material does not specify affected PHP releases, vulnerable functions, fixed versions, or the exact trigger conditions.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「Prerequisite」** PHP&\#x27;s shell-escaping functions operate on the byte string they receive, according to Red Hat&\#x27;s description of CVE-2026-128988. When the process locale uses a multibyte character set such as GBK or GB18030, or when the shell interprets the command line under a different character set than PHP, PHP can fail to escape shell metacharacters whose byte values are part of a multibyte character.

**「Impact」** For affected PHP deployments, code paths that pass legacy-charset data through PHP&\#x27;s shell-escaping routines should be treated as possible command-injection vectors, even when inputs are escaped rather than passed raw.

**「Community discussion」** Commenter numpad0 argued that non-UTF-8 locales remain in use because older CJK binaries and APIs can mangle or crash on UTF-8 input, explaining why legacy-charset paths still matter. Commenter knuckleheads noted that seven unrelated reporters were credited on the bug and speculated that automated tooling may have found it, while cpriest reported patching six servers in about five minutes and argued that LLM-assisted discovery also speeds patching.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-128988">CVE-2026-128988 - Red Hat Customer Portal</a></li>

</ul>
</details>

**Tags**: `#PHP`, `#security vulnerability`, `#command injection`, `#character encoding`, `#open source`

---

<a id="item-tech-news-9"></a>
### [OpenCode v2.6.0 replaces Electron with native Rust Rune UI](https://opencode.ai/changelog/v2.6.0) ⭐️ 7.0/10

OpenCode v2.6.0 replaces its Electron-based desktop and web UI with Rune, a native implementation written in Rust. The changelog entry does not provide a detailed technical account or independently verify performance claims.

hackernews · wondersky · Dec 17, 15:01 · [Discussion](https://news.ycombinator.com/item?id=50936753)

**「Background」** Through v2.5.1, OpenCode&\#x27;s desktop app shipped on Electron, which is why v2.6 includes automatic migration for existing v2.5.1 installations. The replacement was developed as a separate from-scratch Rust project, opencode-rune, targeting native macOS, Windows, and Linux apps and the same application in a browser over WebGPU.

**「Practical tradeoff」** OpenCode users get a native UI without a bundled Electron browser engine, but contributors now depend on a Rust toolchain; commenters described Rust compile times and disk footprint as ongoing costs, with caching to speed builds making disk use worse.

**「Community discussion」** A commenter who checked the linked pull requests found Windows warm-start first paint improving from 556 ms to 38.1 ms \(14.6x\) and input-ready from 597 ms to 40.0 ms \(14.9x\), rather than the 100x figure being sought. Another commenter welcomed moving away from bundled browser engines as memory costs have gained attention, while a Rust developer reported that slow compilation and large disk requirements remain practical obstacles.

<details><summary>References</summary>
<ul>
<li><a href="https://opencode.ai/changelog/v2.6.0">Goodbye Electron: Native Desktop and Web on Rune | OpenCode</a></li>
<li><a href="https://github.com/anomalyco/opencode-rune">GitHub - anomalyco/opencode-rune: OpenCode (Rune) desktop ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Electron`, `#desktop applications`, `#AI coding tools`, `#performance`

---

<a id="item-tech-news-10"></a>
### [AMD discloses Radeon vBIOS flaws, leaving RX 5000/6000 unfixed](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 7.0/10

AMD released two security advisories on December 8, 2026, disclosing vulnerabilities in Radeon graphics card vBIOS and other firmware. The most severe, CVE-2023-20502, has a CVSS 4.0 score of 8.5 and primarily requires local access. AMD said the RX 5000 and RX 6000 series will not receive fixes because of hardware limitations, while the RX 7000 series has fixed firmware available and the RX 9000 series is unaffected.

telegram · zaihuapd · Dec 17, 15:02

**「Background」** A graphics card&\#x27;s vBIOS is the firmware that initializes the GPU before the driver loads, so a flaw at that layer has to be corrected with a vendor-supplied firmware image rather than a driver patch. AMD&\#x27;s product security pages track status per CVE and generation: the entry for CVE-2023-20502 lists &quot;No fix planned&quot; for the Radeon RX 5000 series, and PC Gamer reported that despite a German office&\#x27;s statement that a mitigation exists, AMD&\#x27;s pages still note no fixes planned for the RX 5000 and RX 6000 cards.

**「Impact」** Users of Radeon RX 5000 and RX 6000 cards will remain on unpatched vBIOS firmware, so mitigation depends on limiting local and privileged access, which the disclosed flaw requires. RX 7000 owners should install AMD’s firmware updater or updates from their card manufacturer, while RX 9000 cards are unaffected.

<details><summary>References</summary>
<ul>
<li>AMD Video BIOS Vulnerabilities</li>
<li>Generations of AMD Radeon GPUs have a potentially nasty vBIOS vulnerability but only a handful of cards will actually get a fix for it | PC Gamer</li>
<li>Generations of AMD Radeon GPUs have a potentially nasty vBIOS vulnerability but only a handful of cards will actually get a fix for it | PC Gamer</li>
<li>AMD discloses Radeon RX 7000 vBIOS security flaws, leaves RX 5000 and RX 6000 unpatched</li>

</ul>
</details>

**Tags**: `#GPU security`, `#AMD Radeon`, `#vBIOS vulnerability`, `#firmware updates`, `#CVE-2023-20502`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [The Internet Didn&\#x27;t Get Worse; You Just Got Old](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 5.0/10

rss · Sean Goedecke · Dec 18, 00:00

**「Background」** A new wave of nostalgia around Randall Munroe’s xkcd comic “Internet Friends” has renewed complaints that the pre-2005 internet of forums and IRC channels was fresher, more open, and better gatekept than today’s social media. Sean Goedecke argues that this diagnosis mistakes a change in the reader for a change in the network.

**「Solution」** Goedecke’s central claim is that the qualities people miss were characteristics of adolescence, not of a particular technology. The old text-heavy internet, with its hundred-page forum threads and arcane inside jokes, demanded time and attention; teenagers had both, along with a hunger for novelty and belonging. The same experiences now happen on Reddit and YouTube, then Discord and Twitch, and will migrate again, because demand for niche communities persists. He also warns that nostalgia whitewashes real harms: the 2000s internet was misogynistic even by the standards of the time, with “there are no girls on the internet” as a refrain and self-fulfilling prophecy, while niche spaces incubated contempt culture and gatekeeping that excluded anyone on the wrong side. Those who truly want the old model can visit 4chan, running since 2003, but Goedecke notes that it comes with regressive cultural trends and slurs, and that discussion quality is better in better-moderated spaces—which is why people moved. He adds that discovering small communities has never been easier, citing Discord, small subreddits, and Bluesky; the real barrier is that he is less interested in keeping up with a subculture than he was as a teenager.

**「Takeaway」** What people miss is not the old internet but the experience of being young and encountering friends, ideas, and subcultures for the first time. Recapturing that feeling requires cultivating a childlike sense of wonder, not building the right PGP-signed, cryptographically trusted platform.

**Tags**: `#internet-culture`, `#online-communities`, `#nostalgia`, `#moderation`, `#gatekeeping`

---

## Financial News

<a id="item-finance-news-1"></a>
### [EU Fines TikTok €1.91 Billion Over Addictive Design](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 8.0/10

The European Commission fined TikTok €1.91 billion on Dec. 17 under the Digital Services Act, its largest fine under the law, saying the platform&\#x27;s addictive design and inadequate protections for minors pose serious risks; TikTok rejected the decision as politically motivated and said it will appeal.

telegram · zaihuapd · Dec 17, 14:32

**「Background」** The Digital Services Act requires large online platforms to assess and mitigate systemic risks, including risks to minors&\#x27; mental and physical health.

**「Impact」** The Commission requires TikTok to submit a remediation plan by the end of May 2027, including disabling addictive features and adding break reminders.

**Tags**: `#EU Digital Services Act`, `#TikTok`, `#regulatory fine`, `#platform design`, `#minor protection`

---

<a id="item-finance-news-2"></a>
### [美参议院通过法案拟限制中国网联汽车输美至2042年](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

12月17日，中国外交部发言人郭嘉昆回应美国参议院前一日一致通过的《2026年网联汽车安全法案》修正版，表示中方敦促美方停止泛化国家安全概念、停止将经贸问题政治化，并将密切关注事态发展。该法案拟禁止中国、俄罗斯、伊朗和朝鲜车企的整车在美进口、销售或制造至至少2042年，并对网联汽车通信软硬件分阶段设限，同时把中资持股门槛在2029年前设为25%、2030年起降至20%。法案已退回众议院重新表决，须经总统签署方可成法。

telegram · zaihuapd · Dec 17, 07:50

**「背景」** 此前众议院已通过《2026 年网联汽车安全法案》的版本，但参议院此次通过的是修正版，因此法案须退回众议院重新表决，并经总统签署后才能成法。

**「潜在影响」** 若法案最终成法，中国车企及相关网联汽车软硬件供应商将被挡在美国市场之外直至至少2042年，而2030年起20%的持股门槛还会把限制扩大到部分合资或参股合作方。

<details><summary>References</summary>
<ul>
<li><a href="https://cnevpost.com/2026/12/12/china-summons-gm-other-us-automakers/">China summons GM and other US automakers , criticizing... - CnEVPost</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#auto industry`, `#connected vehicles`, `#regulation`, `#foreign ministry`

---

<a id="item-finance-news-3"></a>
### [China fines Kuaishou 417 million yuan over food-vendor vetting](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation said it fined and confiscated a total of 417 million yuan from Kuaishou and ordered the platform to stop onboarding new food-delivery restaurants for three months, after finding it failed to check the qualifications of 3,740 listed food vendors. The agency said the platform&\#x27;s legal representative and food safety director were separately fined a combined 3.2729 million yuan, and that all the outlets involved have been removed.

telegram · zaihuapd · Dec 17, 10:30

**「Background」** &quot;Ghost kitchens&quot; \(幽灵外卖\) are unlicensed, often unregistered operators that use forged or borrowed licences and fake addresses to pose as legitimate restaurants on delivery platforms; rules issued in 2026 require platforms to verify licences in person and re-check merchant details at least every six months \[tool-1-3\]. In April 2026 the market regulator fined seven e-commerce platforms a combined 3.597 billion yuan over 67,604 such shops, which it described as the largest food-safety penalty to date \[tool-1-2\].

**「Who is affected」** Restaurants that want to join Kuaishou&\#x27;s food-delivery business are blocked for three months, and the penalties on named executives, alongside the regulator&\#x27;s pledge to intensify its nationwide crackdown on unlicensed &quot;ghost&quot; takeaways, mean delivery platforms face closer scrutiny of how they screen merchants.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cfsn.cn/news/detail/22/345590.html">平台“幽灵外卖”案深度解读——35.97亿罚单背后的法律适用与执法要点</a></li>
<li><a href="https://news.qq.com/rain/a/20260602A02D6L00">一问到底丨网络餐饮新规如何阻断“幽灵外卖”？专家解读</a></li>

</ul>
</details>

**Tags**: `#平台监管`, `#食品安全`, `#行政处罚`, `#快手`, `#外卖行业`

---