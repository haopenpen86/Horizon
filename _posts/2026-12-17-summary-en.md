---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 40 items, 9 important content pieces were selected

---

**Technology News**
1. [CVE-2026-86990: iOS Camera Access After Tapping &\#x27;Don&\#x27;t Allow&\#x27;](#item-tech-news-1) ⭐️ 8.0/10
2. [Oracle Patches Oracle24Shell, a 24-Year-Old Unauthenticated RCE](#item-tech-news-2) ⭐️ 8.0/10
3. [Chinese teams report 270 K superconductivity in high-pressure hydrides](#item-tech-news-3) ⭐️ 8.0/10
4. [Canada Passes Bill C-22; Windscribe Cites Secret Surveillance Orders](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis confirms 8.4 MB of backups from 26 customer databases taken](#item-tech-news-5) ⭐️ 7.0/10
6. [Google launches Gemini Live 1 and Gemini Live Duplex 1 voice models](#item-tech-news-6) ⭐️ 7.0/10
7. [Google Announces Gated Gemini Titanium Cybersecurity Model](#item-tech-news-7) ⭐️ 7.0/10
8. [Four States Sue AI Firms, Seek Frontier-Model Injunction](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Apple, Micron Agree $8.5 Billion Deal for U.S.-Made Modem Memory](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [CVE-2026-86990: iOS Camera Access After Tapping &\#x27;Don&\#x27;t Allow&\#x27;](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A security write-up reports an iOS camera-permission bypass, tracked as CVE-2026-86990, in which an app could access the camera despite the user tapping “Don’t Allow” on the permission prompt. According to a commenter quoting the article, Apple fixed the issue on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2, and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. The supplied material does not explain the bypass mechanism or provide the conditions under which the denial failed.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** On iOS, apps are supposed to obtain per-app user consent before accessing the camera; the reported CVE-2026-86990 concerns an access-control flaw that let a malicious app bypass that check. Apple&\#x27;s advisory says the issue was addressed with improved access restrictions in iOS and iPadOS 18.7.11 and 26.7.2, and a third-party report identifies the affected component as the CoreMedia framework.

**「Impact」** On affected unpatched systems, a “Don’t Allow” tap cannot be assumed to prevent camera capture in the reported case; users who rely on the permission prompt as a hard block should update to the listed fixed releases.

**「Community Discussion」** Commenters questioned whether the green camera indicator provides an independent safeguard: one linked Apple’s secure-exclave material for the claim that only the iPhone 18 and Duo enforce it in hardware, while a former FaceTime team member said the indicator was controlled by the app with camera access. Others reported separate permission surprises—apps inferring location without location access and a link opening an app despite a denial—but these are anecdotes, not evidence about CVE-2026-86990.

<details><summary>References</summary>
<ul>
<li>NVD-CVE-2026-86990 - NIST</li>
<li>About the security content of iOS 27.2 and iPadOS 27.2 - Apple Support</li>
<li>iPhone Camera Security Bypass Patch: Update to iOS 27.2 Now</li>

</ul>
</details>

**Tags**: `#iOS security`, `#camera privacy`, `#permission bypass`, `#vulnerability disclosure`, `#CVE`

---

<a id="item-tech-news-2"></a>
### [Oracle Patches Oracle24Shell, a 24-Year-Old Unauthenticated RCE](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle fixed CVE-2026-127507 \(dubbed Oracle24Shell\), a CVSS 9.8 flaw in the Oracle XML DB component, in its December Critical Patch Update. The bug has reportedly lain dormant for roughly 24 years: an integer underflow while parsing HTTP authentication headers causes an out-of-bounds write, letting an attacker execute system commands without credentials, reachable both through normal web interfaces and through the default port 1521 database listener, and without leaving the usual failed-login audit records. Affected releases are 19.3 through 19.32, 21.3 through 21.24, and 23.4.0 through 23.26.3 \(including Free\); 19c and 23ai administrators are directed to 19.33 and 23.26.4 respectively, while 21c requires the December patch. The source reports no confirmed in-the-wild exploitation yet, but says technical analyses and third-party exploit code have circulated, and recommends patching and restricting access to port 1521; it adds that unsupported older releases such as 9.2 and 10.2 share the underlying defect with differing trigger paths and no regular patches, so upgrading or tightening network access is advised.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** Oracle XML DB is the database component that handles XML-related features and can be exposed through Oracle’s database listener on the default port 1521. Oracle addresses such flaws in its quarterly Critical Patch Update; the affected code had reportedly gone unnoticed for roughly 24 years.

**「Impact」** Administrators running affected versions should patch promptly or restrict network access, because the flaw is reachable without credentials — including through the default 1521 listener — and the source notes it leaves no conventional failed-login audit record, removing a common detection signal. Organizations still on unsupported releases such as 9.2 and 10.2, which share the underlying defect but receive no regular patches, must either upgrade to a supported version or tightly limit access to port 1521. No confirmed in-the-wild exploitation has been reported yet, though technical analysis and third-party exploit code have circulated, so the exposure window is already open.

<details><summary>References</summary>
<ul>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127507">NVD-CVE-2026-127507</a></li>
<li><a href="https://blog.previdian.com/oracle24shell-cve-2026-127507/">Oracle24Shell (CVE-2026-127507): Oracle Database RCE FAQ</a></li>

</ul>
</details>

**Tags**: `#Oracle Database`, `#Security Vulnerability`, `#Remote Code Execution`, `#CVE`, `#Patching`

---

<a id="item-tech-news-3"></a>
### [Chinese teams report 270 K superconductivity in high-pressure hydrides](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two independent research teams at Jilin University report superconducting transitions at 270 K and above in high-pressure lanthanum-scandium hydrides, with their papers published simultaneously in Nature and described as a new record. Liu Guangtao&\#x27;s group prepared the cage-like hydrogen-rich compound LaSc2H24 and observed transitions above 270 K in more than ten sample batches, following a design concept from Ma Yanming and theoretical predictions by Liu Hanyu. Huang Xiaoli&\#x27;s group found a 270 K-or-higher transition in a cubic La-Sc-H system and used hydrogen-deuterium isotope substitution, which lowered the transition temperature by about 72 K, as evidence that hydrogen-atom vibrations play a key role.

telegram · zaihuapd · Dec 17, 00:46

**「Background」** Hydrogen-rich hydrides are a leading route to higher-temperature superconductivity because the light hydrogen lattice can host high-frequency vibrations that mediate electron pairing. Earlier hydride superconductors had reached roughly 250 K, while the reported LaSc2H24 measurements were made at pressures of 195–268 GPa, underscoring that the effect still requires extreme compression.

**「Impact」** The reported superconductivity is confined to high-pressure conditions, so the results do not demonstrate ambient-pressure operation; groups seeking to build on the record will need to reproduce the phases and assess their stability outside high-pressure experiments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41586-026-11438-y">Evidence for superconductivity above 270 K in ... - Nature</a></li>

</ul>
</details>

**Tags**: `#superconductivity`, `#materials science`, `#high-pressure physics`, `#research papers`, `#Nature`

---

<a id="item-tech-news-4"></a>
### [Canada Passes Bill C-22; Windscribe Cites Secret Surveillance Orders](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Canada has passed Bill C-22, which the Canadian Civil Liberties Association says lets the government order any digital service—from messaging apps and smart-home devices to laptops and phones—to build surveillance capabilities into its products without judicial authorization and in secret. The CCLA says companies could be forced to track users’ locations, contacts, and app usage and retain that data for up to six months. Canadian VPN provider Windscribe announced it will not comply and is pulling out of Canada, and the post notes that all opposition parties opposed the bill.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** Bill C-22, the Lawful Access Act, would require phone and internet providers and major technology companies to maintain technical capabilities for government access to private data, including longer metadata retention and backdoors. Before its passage, it had cleared the House of Commons and was awaiting Senate action, while civil-liberties groups urged Canadians to oppose its surveillance provisions.

**「Service and compliance exposure」** Windscribe has said it will not comply with Bill C-22 and is pulling out of Canada, so Canadian users of the VPN should plan for possible loss of service and arrange an alternative. For providers, the exposure follows legal domicile, meaning an exit requires relocating the corporate entity rather than merely moving servers.

**「Community discussion」** Windscribe’s Yegor said the bill was tabled in March and moved through the House and Senate with little media or public attention, urging people to follow legislation earlier. Other commenters argued that the worst provisions will likely face Charter challenges and that mandated access built into systems is itself a security risk, citing Salt Typhoon’s compromise of AT&amp;T and Verizon through CALEA wiretap systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.junonews.com/p/what-you-should-know-about-carneys">What you should know about Carney’s surveillance plan</a></li>
<li><a href="https://id-times.com/news/canadians-are-running-out-of-time-to-oppose-bill-c-22/">Canadians Are Running Out Of Time To Oppose Bill C - 22 - ID Times</a></li>
<li><a href="https://hypersinc.com/article/canadas-tech-exodus-vpn-giants-join-signal-in-threatening-to-leave-1779447689375">Canada &#x27;s Tech Exodus: VPN Giants Join Signal in... — HyperSinc</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#technology policy`, `#civil liberties`, `#VPN`

---

<a id="item-tech-news-5"></a>
### [Redis confirms 8.4 MB of backups from 26 customer databases taken](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis has confirmed a security incident in which 8.4 MB of backups from 26 customer databases were taken. The available disclosure gives the scope of the exfiltration but does not detail how the backups were accessed or which customers are affected.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Background」** Redis distributes official software through APT packages, so its package-signing key and GitHub credentials are part of the supply chain customers depend on. The disclosure says the December 14 incident affected Redis development systems, and reports on it say attackers used stolen GitHub tokens and that Redis is rotating its APT signing key.

**「Impact」** Affected Redis customers should treat the contents of the 26 stolen backups as exposed and assess what data those backups held. Other customers should review who can download backups, since the incident involved backup data rather than only live database access.

**「Community discussion」** One commenter suggested adding data-volume limits to temporary access keys so a token intended for a small read cannot download an entire history, though they acknowledged this would be complex to implement. Another praised Redis&\#x27;s clarity and transparency and said HashiCorp, or IBM, should follow the same approach.

<details><summary>References</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>

</ul>
</details>

**Tags**: `#Redis`, `#security incident`, `#data breach`, `#cloud security`, `#access control`

---

<a id="item-tech-news-6"></a>
### [Google launches Gemini Live 1 and Gemini Live Duplex 1 voice models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google released two voice models: gemini-live-1, pitched for shipping production voice agents, and gemini-live-duplex-1, aimed at realtime experimentation. Both are available through Google AI Studio and the Gemini API; the duplex model can also be built on over WebRTC and WebSocket via the Live Interactions API, with async tool calling and Google Search grounding. Google lists developer docs, a model comparison guide, and pricing alongside the launch, though the announcement text is the only evidence supplied here and no independent benchmarks were provided.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Gemini Live 1 is positioned as the successor to earlier Gemini Live voice models: a third-party model directory lists it as the recommended upgrade from Gemini 4 Live and Gemini 3.8 Live. Google describes the companion Gemini Live Duplex 1 as its first full-duplex model, able to see, listen, and talk at the same time, and notes it is primarily optimized for English while supporting 2000+ voices.

**「Developer impact」** Teams building voice agents must now choose between a production-labeled model ID \(gemini-live-1\) and an experimentation-oriented one \(gemini-live-duplex-1\) on the same surface. Because the only early field reports concern duplex behavior in AI Studio, developers should verify end-to-end audio latency and mic/speaker feedback handling in their own environments before shipping, since async tool calling and Search grounding are attached to the duplex model in the announcement.

**「Community discussion」** A commenter reported that after a couple of minutes with gemini-live-duplex-1 in AI Studio the audio lagged behind an up-to-date transcript, and said they hoped it was a UI issue rather than a model problem. Another reported that running gemini-live-1 over speakers and a microphone at high volume produced a feedback loop in which the model could not isolate its own voice, while a third said a short test &quot;seems good.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://theresanaiforthat.com/model/gemini-live-1/">Gemini Live 1 | AI Model | There&#x27;s An AI For That</a></li>

</ul>
</details>

**Tags**: `#voice-ai`, `#realtime-api`, `#gemini`, `#llm-agents`, `#model-release`

---

<a id="item-tech-news-7"></a>
### [Google Announces Gated Gemini Titanium Cybersecurity Model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google introduced Gemini Titanium, a frontier cybersecurity model that it says delivers industry-leading performance in cyber defense. Access is limited to approved partners through Fairwind Beacon, a new tier of its Fairwind Program that adds extra vetting. Google says the model is already being deployed with some internal teams and tested with Wiz, Mandiant and its own security operations teams; in early tests, five groups of security researchers used it to find and report more than 100 zero-day vulnerabilities in 48 hours, with the findings handled under responsible disclosure. The supplied announcement gives no model specifications or independent benchmark results.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Fairwind Program context」** Gemini Titanium is distributed through Google&\#x27;s Fairwind Program, the framework that governs access to its cybersecurity-focused models; the Fairwind Beacon tier is a newly added level within that program requiring additional vetting and the strongest security controls \(tool-1-1\). Google&\#x27;s program page describes Beacon as the tier that carries frontier cybersecurity models alongside heightened governance and tailored safeguards covering malware and binary reverse engineering and specialized security testing \(tool-1-2\).

**「Gated access limits deployment」** Direct access to Gemini Titanium is limited to a small group of vetted critical-infrastructure, government, and other approved partners through the Fairwind Beacon tier. Organizations outside that group, including many smaller security teams, should not plan on direct access and will need to account for the restriction when evaluating it for defensive work.

**「Community Discussion」** Commenters focused on the gated access, with several arguing that models aimed at vetted, large organizations leave startups and independent developers to rely on general-purpose AI for security work. One commenter said the restrictions appeared to treat reverse engineering as more dangerous than penetration testing, which they viewed as a problem for defenders who need to decode malicious code quickly. Others argued that although abuse is a real concern, access should not be confined to a select few.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models for Defenders ...</a></li>
<li><a href="https://www.unite.ai/google-restricts-gemini-titanium-access-to-vetted-cyber-defenders/">Google Restricts Gemini Titanium Access to Vetted Cyber Defenders</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Gemini`, `#cybersecurity`, `#model access`, `#Google`

---

<a id="item-tech-news-8"></a>
### [Four States Sue AI Firms, Seek Frontier-Model Injunction](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico and New Hampshire sued Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot and Zhipu on Wednesday in the U.S. District Court for the District of Rhode Island, alleging they raced to develop more advanced models without adequately addressing existing safety problems. The states seek court-mandated independent safety oversight, liability for harms caused by the companies&\#x27; models, and whistleblower protections. They also requested a preliminary injunction barring the U.S. companies from training or releasing frontier models until they demonstrate that their systems are sufficiently safe. The report does not provide a case number or company responses, and no injunction has been granted.

telegram · zaihuapd · Dec 16, 15:33

**「Procedural context」** The suit was filed Wednesday in Rhode Island District Court. As The Guardian reported, the four attorneys general are not seeking monetary damages, so the requested oversight, liability, and whistleblower remedies are the case&\#x27;s central stakes.

**「Impact」** If granted, the requested preliminary injunction would create a court-supervised pause on frontier-model training and releases by Anthropic, OpenAI, Meta, SpaceX and Alphabet during the litigation, rather than leaving safety decisions to the companies. The states&\#x27; parallel demands for liability and whistleblower protections could also affect how these firms document and report internal safety concerns.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety">Four states sue US and Chinese AI giants in demand for safety ...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#AI industry`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Apple, Micron Agree $8.5 Billion Deal for U.S.-Made Modem Memory](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 8.0/10

Apple and Micron have reportedly agreed an $8.5 billion deal for Micron to make LPDDR5X memory at its Manassas, Virginia plant for Apple&\#x27;s future 5G modems, starting in 2028 and continuing into the next decade. Micron will invest at least $1 billion more in the plant, bringing its total Virginia spending to more than $3.5 billion, a project the company says will support over 3,100 jobs.

telegram · zaihuapd · Dec 16, 15:15

**「Background」** The agreements expand a long-standing partnership between the two companies, with Micron developing memory for Apple&\#x27;s in-house 5G cellular modems.

<details><summary>References</summary>
<ul>
<li><a href="https://investors.micron.com/news/press-release/2026/Micron-and-Apple-Expand-Partnership-with-American-made-Memory/default.aspx">Micron Technology, Inc. - Micron and Apple Expand Partnership ...</a></li>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American‑made memory</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#Micron`, `#semiconductors`, `#US manufacturing`, `#supply agreements`

---