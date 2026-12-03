---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 36 items, 11 important content pieces were selected

---

**Technology News**
1. [NSA urges immediate post-quantum cryptography transition](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 模型现可通过 AWS AI Factories 在客户自有数据中心运行](#item-tech-news-2) ⭐️ 8.0/10
3. [WireGuard mailing list discusses post-quantum plans and a possible v2](#item-tech-news-3) ⭐️ 7.0/10
4. [Dwarkesh Patel argues Anthropic and OpenAI should release their internal models](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenSSH Post-Quantum Cryptography Reference Page Draws Interoperability Notes](#item-tech-news-5) ⭐️ 7.0/10
6. [Nvidia and SpaceX reportedly plan space-based datacenters, details scarce](#item-tech-news-6) ⭐️ 7.0/10
7. [Microsoft says November Outlook outage may cost nearly $500 million](#item-tech-news-7) ⭐️ 7.0/10
8. [Chinese institute claims 1 Tbps satellite laser downlink record](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Warren Buffett, the investor who built Berkshire Hathaway, dies at 96](#item-finance-news-1) ⭐️ 8.0/10
2. [China to Require Export Licenses for Large Humanoid Robots From Dec. 29](#item-finance-news-2) ⭐️ 7.0/10
3. [Tencent Plans to Shift Up to Half of 2027 Nvidia Budget to Domestic Chips](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA urges immediate post-quantum cryptography transition](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA is advising organizations to begin migrating to post-quantum cryptography now, a policy signal aimed at protecting encrypted data and national systems even though current algorithms such as RSA and ECDSA are not known to be broken. The advisory calls for transition and prioritization rather than an immediate shutdown of existing cryptography, and it is not evidence of a demonstrated cryptographic break. It reportedly lacks technical detail, leaving algorithm choices and deadlines to standards and vendor guidance.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** NSA’s push builds on an existing migration schedule: CNSA 2.0, the agency’s algorithm suite for National Security Systems, calls for a full transition to quantum-resistant algorithms by 2035, and the advisory explicitly addresses NSS owners, operators, and vendors. NIST guidance separately deprecates RSA and elliptic-curve cryptography after 2030 and disallows it after 2035, so the new message accelerates work already planned rather than responding to a demonstrated break.

**「Impact」** Operators of long-lived encrypted data face a concrete planning task: inventory RSA and ECC dependencies and schedule post-quantum support to reduce exposure to harvest-now-decrypt-later attacks. Because the advisory reportedly offers little technical detail, teams will need standards bodies and vendors to fill in algorithm and timeline choices.

**「Community Discussion」** Commenters largely read the advisory as direction-setting rather than a warning that RSA or ECDSA has been broken, with one quoting a separate same-day release saying recent advances do not present an immediate and widespread threat. Another noted that the UK NCSC&\#x27;s guidance is less urgent, setting completion of highest-priority actions by 1 January 2031, while others said the NSA push could accelerate enterprise post-quantum adoption.

<details><summary>References</summary>
<ul>
<li><a href="https://functorfund.com/quantum/pqc-migration-deadlines">Post - Quantum Migration Deadlines: NIST, NSA , UK and EU</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post - Quantum Cryptography ...</a></li>
<li><a href="https://www.akmsecure.com/insights/cnsa-2.0-says-symmetric-wins.-akm-already-knew-that">CNSA 2 . 0 Says Symmetric Wins. AKM Already Knew That.</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity policy`, `#NSA`, `#cryptographic migration`, `#infrastructure security`

---

<a id="item-tech-news-2"></a>
### [OpenAI 模型现可通过 AWS AI Factories 在客户自有数据中心运行](https://x.com/OpenAI/status/2128193948124619259) ⭐️ 8.0/10

12 月 2 日，OpenAI 表示客户现在可以通过 Amazon Bedrock，使用 AWS AI Factories 在自己的数据中心运行其模型。AWS 负责构建和运营专用基础设施，OpenAI 称推理在客户的安全边界内完成。客户可继续使用他们在 AWS 区域中使用的同一套 Amazon Bedrock API。该公告未具体说明哪些模型、定价或普遍可用时间表。

telegram · zaihuapd · Dec 2, 19:49

**「背景」** AWS AI Factories 是一项让客户在自有数据中心内运行由 AWS 搭建和运营的 AI 基础设施的服务，本次发布将 OpenAI 模型纳入其可用模型范围。据 TechCrunch 报道，AWS 与 Anthropic 在 12 月 2 日的 re:Invent 大会上宣布 Claude 首次可在客户自有数据中心运行，同一服务同时向 OpenAI 模型开放。

**「对企业部署的影响」** 对于无法将推理移出自身设施的组织，这条路径在理论上可以让它们采用 OpenAI 模型，同时保留数据边界，而无需重写已为 Bedrock 编写的应用集成。由于 AWS 负责运营专用基础设施，运维负担落在云提供商而非客户团队身上；客户仍需确认哪些模型和区域实际支持这一部署方式。

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/damogallagher/aws-ai-factories-now-run-claude-and-openai-models-on-prem-what-is-stated-5ejb">AWS AI Factories Now Run Claude and OpenAI Models On-Prem...</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on-premises... | TechCrunch</a></li>
<li><a href="https://www.tedchats.ai/p/amazon-drops-new-ai-factories">Amazon Drops New &quot; AI Factories &quot; | TEDchats AI Newsletter</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AWS`, `#Amazon Bedrock`, `#enterprise AI`, `#data sovereignty`

---

<a id="item-tech-news-3"></a>
### [WireGuard mailing list discusses post-quantum plans and a possible v2](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) ⭐️ 7.0/10

A WireGuard mailing-list post is discussing post-quantum WireGuard and the direction of a possible WireGuard v2, drawing substantial Hacker News interest. The supplied excerpt provides no implementation details, version targets, timelines, or confirmation that either effort has shipped or been formally scheduled. WireGuard users and VPN operators are the relevant audience, but the current evidence supports only an early directional discussion.

hackernews · cpach · Dec 2, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50736464)

**「Background」** WireGuard&\#x27;s handshake depends on asymmetric cryptographic primitives, and the project already offers an optional 256-bit pre-shared key that mixes symmetric key material into the session as a mitigation, according to Jason A. Donenfeld&\#x27;s post as summarized by TLDR. A post-quantum variant of the WireGuard handshake protocol has also been published in academic literature, so the current mailing-list discussion concerns how the mainline project should approach that transition rather than raising the idea for the first time.

**「Deployment impact」** For operators who need quantum-resistant tunnels now, the practical path is provider-specific rather than stock WireGuard: IVPN states its apps already use post-quantum key exchange for WireGuard by default, and Tailscale documents a separate post-quantum cryptography approach. Because the mailing-list post describes direction rather than a shipped upstream WireGuard v2 or a standardized post-quantum handshake, mixed deployments cannot assume a common PQ handshake across implementations.

**「Community Discussion」** Commenters were positive about the project&\#x27;s direction, with one saying they use WireGuard&\#x27;s pre-shared key option to secure a publicly exposed port and another praising the tone of the statement. An IVPN employee linked the company&\#x27;s existing quantum-resistant VPN work and said it is being revised, while another commenter said Tailscale needs to adopt the effort.

<details><summary>References</summary>
<ul>
<li><a href="https://tldr.tech/story/d3aeaff7-0ed6-4be9-a866-0bb6d2053414">Post Quantum WireGuard, WireGuard v2, ongoing AI… | TLDR</a></li>
<li><a href="https://ieeexplore.ieee.org/stampPDF/getPDF.jsp?arnumber=9519445">Post-quantum WireGuard - IEEE Xplore</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post - quantum cryptography · Tailscale Docs</a></li>
<li><a href="https://www.ivpn.net/">VPN for Privacy &amp; Security | IVPN | Resist Online Surveillance</a></li>

</ul>
</details>

**Tags**: `#WireGuard`, `#post-quantum cryptography`, `#VPN`, `#open source`, `#networking`

---

<a id="item-tech-news-4"></a>
### [Dwarkesh Patel argues Anthropic and OpenAI should release their internal models](https://www.dwarkesh.com/p/no-internal-external-gap) ⭐️ 7.0/10

Dwarkesh Patel&\#x27;s essay argues that Anthropic and OpenAI should close the gap between the models they use internally and the models they release publicly. The piece, circulated on Hacker News, frames that internal-external gap as a power asymmetry between frontier labs and the rest of society, and describes public release as costly &quot;schlep&quot; that labs have little competitive reason to take on. It is an argument about release policy rather than an announced change: neither company has said it will publish its strongest internal models, and the item supplies no model names, versions, or timelines.

hackernews · jekude · Dec 2, 20:28 · [Discussion](https://news.ycombinator.com/item?id=50735572)

**「Background」** Dwarkesh Patel&\#x27;s December 2, 2026 essay responds to an earlier proposal by Anthropic&\#x27;s Dario Amodei for &quot;pacing&quot; frontier AI development — deliberately slowing progress for safety. Patel&\#x27;s version amends that idea so a model cannot be used for recursive self-improvement until it has been publicly deployed for at least 90 days, aimed at the gap between internal checkpoints and the models outside users can access.

**「Impact」** If labs adopted the proposal, the added cost would land on their release process: commenters identify legal liability for misuse and the engineering work of packaging a model for outside use as the burdens that currently argue against publishing the strongest versions. Under the status quo, outside researchers and evaluators can only test and compare the models the labs choose to release.

**「Community Discussion」** Commenters largely welcomed the argument: itkovian\_ called the power asymmetry between model builders and society the most underdiscussed AI risk, and modeless contended that the industry has repeatedly withheld models that were not dangerous enough to warrant it while overstating harms. rhdunn preferred releasing architecture details, as open-weight labs and the original &quot;Attention Is All You Need&quot; paper did, arguing this would aid comparison and evaluation, while sixdimensional suggested at minimum public demos of the internal models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dwarkesh.com/p/no-internal-external-gap">Anthropic &amp; OpenAI should release their secret internal models</a></li>
<li><a href="https://podcastrex.com/shows/dwarkesh-podcast/anthropic-openai-should-release-their-secret-internal-models">Anthropic &amp; OpenAI should release their secret internal models</a></li>
<li><a href="https://explainx.ai/blog/dwarkesh-internal-external-model-gap-release-rsi-amendment-december-2026">Internal vs External AI Models: Dwarkesh Proposal | explainx ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#model release`, `#AI safety`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-5"></a>
### [OpenSSH Post-Quantum Cryptography Reference Page Draws Interoperability Notes](https://www.openssh.org/pq.html) ⭐️ 7.0/10

OpenSSH&\#x27;s post-quantum cryptography documentation page is a reference overview of the project&\#x27;s PQ key-exchange and ML-DSA signature algorithms, not a new release announcement. It is relevant to SSH operators assessing post-quantum migration, but the Hacker News submission did not introduce a new version or capability.

hackernews · pmontra · Dec 2, 19:42 · [Discussion](https://news.ycombinator.com/item?id=50734745)

**「Background」** SSH connections negotiate key-exchange and signature algorithms separately, so a post-quantum deployment only works when both client and server support the selected combination. OpenSSH’s documentation covers hybrid post-quantum key exchange and ML-DSA signature keys, the two pieces needed before keys and sessions can use PQ algorithms end to end.

**「Interoperability gap for ML-DSA keys」** The practical consequence is an interoperability gap: mldsa44-ed25519 keys were introduced in OpenSSH 10.4 \(2026-07-06\) and enabled by default in 10.6 \(2026-10-06\), but the algorithm is not implemented by Dropbear or libssh, so hosts and clients built on those stacks cannot use the new keys. The same boundary applies to older OpenSSH builds still in wide distribution, such as the OpenSSH\_10.5p1 shipped with macOS, which can generate mldsa44-ed25519 keys that then fail against 10.6 servers.

**「Community Discussion」** Commenters treated the page as an &quot;oldie,&quot; linking an archived 2025 snapshot, and one reported that an mldsa44-ed25519 key generated with macOS&\#x27;s OpenSSH\_10.5p1 would not work against servers running OpenSSH 10.6, while regenerating the key with 10.6 resolved it. Another commenter described relying on Tinyssh with NTRU Prime but noted that terminal emulators in their plant did not implement it.

<details><summary>References</summary>
<ul>
<li><a href="https://wiki.archlinux.org/title/SSH_keys">SSH keys - ArchWiki</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#OpenSSH`, `#SSH`, `#cryptography`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Nvidia and SpaceX reportedly plan space-based datacenters, details scarce](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) ⭐️ 7.0/10

Nvidia and SpaceX are reportedly partnering to launch datacenters into space, according to a Next Platform report summarized here. The available account gives no concrete figures on power capacity, launch cadence, thermal design, cost, or timeline, and does not specify whether the effort is a study, a demonstration, or a funded deployment. The claim should therefore be read as a reported partnership rather than a demonstrated or independently measured capability.

hackernews · jonbaer · Dec 2, 15:41 · [Discussion](https://news.ycombinator.com/item?id=50730556)

**「What Kyber Galaxy is」** The reported partnership is attached to Nvidia’s Kyber Galaxy effort, which Nvidia’s newsroom describes as a Vera Rubin NVL72 space-computing platform designed with SpaceX. The Next Platform reports that Kyber Galaxy is expected to launch into orbit next year with SpaceX, and Nvidia executives present it as a reference architecture for other companies building space-qualified systems on Nvidia technology.

**「Community reaction」** Commenters focused on whether the physics closes: cloudie78 estimated that holding 1 GW of thermal load at 40°C would need roughly 2.04 km² of radiator at 0.9 emissivity facing deep space, plus about 2.45 km² of solar collection at 30% efficiency, and argued the concept does not add up. Others questioned the sustainability and profitability case against terrestrial datacenters running on renewables with closed-loop cooling, and pncnmnp cited a CACM article on space-based solar power to raise orbital-debris, radio-interference, and dark-sky concerns; bhewes linked a separate cost breakdown.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880">Nvidia Partners With SpaceX To Launch Datacenters Into Space</a></li>
<li><a href="https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex">Nvidia NewsroomNVIDIA Launches Vera Rubin NVL72 Space ...</a></li>

</ul>
</details>

**Tags**: `#space datacenters`, `#Nvidia`, `#SpaceX`, `#data center cooling`, `#orbital infrastructure`

---

<a id="item-tech-news-7"></a>
### [Microsoft says November Outlook outage may cost nearly $500 million](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

Microsoft&\#x27;s commercial business CEO said on Dec. 1 that a November Outlook outage lasting nearly a day is expected to reduce Microsoft 365 commercial cloud revenue growth by 1 to 2 percentage points year over year and to incur costs under service-level agreements. CNBC reported the disruption could represent nearly $500 million in lost revenue, and Microsoft shares fell 2% that day. Microsoft said users in Europe and Asia were more heavily affected.

telegram · zaihuapd · Dec 2, 07:30

**「Why an outage carries revenue and SLA costs」** Microsoft reports Microsoft 365 commercial cloud growth as a headline metric for its productivity business, so a multi-day-scale service disruption feeds directly into the growth rate the company cites to investors. Under standard cloud service-level agreements, a provider owes affected customers service credits when uptime commitments are missed, which is the mechanism behind the reference to Microsoft bearing costs &quot;按服务级别协议&quot; for the November Outlook outage.

**「Customer impact」** The immediate customer-facing consequence is SLA exposure: Microsoft said it will bear costs under its service-level agreements after the near-day Outlook disruption, with European and Asian users more heavily affected. CNBC estimated the outage could reduce Microsoft 365 commercial cloud revenue by nearly $500 million, so affected organizations should verify their agreement’s credit eligibility and claim process.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html">Microsoft Outlook outage may cost nearly $ 500 million</a></li>

</ul>
</details>

**Tags**: `#Microsoft 365`, `#Outlook`, `#服务中断`, `#SLA`, `#云服务`

---

<a id="item-tech-news-8"></a>
### [Chinese institute claims 1 Tbps satellite laser downlink record](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Chinese Academy of Sciences&\#x27; Aerospace Information Research Institute, working with several partners, completed a laser-communication experiment at the Miyun station of China Remote Sensing Satellite Ground Station, reaching a 1 Tbps downlink and claiming a domestic speed record. The team reported hour-level stable, zero-error transmission under strong atmospheric turbulence, with transmission efficiency held above 95%. The result is a ground-based demonstration rather than an operational satellite service, and the report does not give link distance, terminal parameters, or a deployment timeline.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Free-space optical links carry data on laser beams rather than radio frequencies, and atmospheric turbulence can perturb the beam and raise error rates. The reported hour-level zero-error run therefore tests link stability under turbulence, not only peak throughput.

**「Impact」** For remote-sensing ground-station operators, the reported hour-level zero-error operation under strong turbulence is the condition that would determine whether a Tbps-class downlink is usable outside controlled conditions. The report omits link distance, optical terminal specifications, and an operational schedule, so the 1 Tbps figure does not yet define a service specification or interoperability requirement.

**Tags**: `#laser communication`, `#satellite communications`, `#6G`, `#wireless systems`, `#China aerospace`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Warren Buffett, the investor who built Berkshire Hathaway, dies at 96](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 8.0/10

Warren Buffett, who built Berkshire Hathaway into a $1.2 trillion company, died Tuesday at 96, Berkshire announced. He had already stepped down as CEO at the end of 2025 and as chairman in September 2026, with Greg Abel and Howard Buffett succeeding him in those roles.

rss · CNBC Finance · Dec 2, 01:10

**「Background」** Berkshire was a struggling textile manufacturer when Buffett began buying it in 1962; he later used it as a holding company and generated a nearly 20% compounded annual return over six decades, almost double the S&amp;P 500.

**Tags**: `#Warren Buffett`, `#Berkshire Hathaway`, `#executive succession`, `#investing`, `#philanthropy`

---

<a id="item-finance-news-2"></a>
### [China to Require Export Licenses for Large Humanoid Robots From Dec. 29](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China plans to require Commerce Ministry export licenses starting Dec. 29 for humanoid robots weighing at least 80 kilograms with a battery, or 65 kilograms without, plus related software and technology, citing national-security and dual-use concerns.

rss · CNBC Finance · Dec 2, 13:11

**「Background」** The licensing rules follow Chinese measures that took effect in September restricting people from leaving the country if they violate technology export controls, and they come after the U.S. FCC announced restrictions in late July on imports of humanoid and other advanced robotic devices over cybersecurity concerns.

**「Impact」** Chinese humanoid-robot makers would face added licensing requirements and higher compliance costs, and Counterpoint Research analyst Shaochen Wang expects supply-chain diversification to accelerate as a result.

**Tags**: `#China export controls`, `#humanoid robots`, `#robotics industry`, `#technology policy`, `#supply chains`

---

<a id="item-finance-news-3"></a>
### [Tencent Plans to Shift Up to Half of 2027 Nvidia Budget to Domestic Chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 7.0/10

Tencent plans to redirect up to half of its planned 2027 budget of at least 30 billion yuan for Nvidia chips to domestic suppliers, Reuters reported, while Alibaba and ByteDance also shift some Nvidia spending.

telegram · zaihuapd · Dec 2, 05:34

**「Background」** The shift follows tighter U.S. export restrictions that limit Chinese companies&\#x27; access to advanced Nvidia AI processors, including through overseas data centers, making domestic suppliers a fallback even though their capacity remains constrained.

**「Impact」** The reallocation would send orders to domestic suppliers such as Huawei, Enflame, Cambricon and Alibaba&\#x27;s T-Head while reducing Nvidia&\#x27;s expected China sales, though the report says domestic capacity remains too limited to meet demand.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/tencent-alibaba-bytedance-shift-nvidia-052402523.html">Tencent , Alibaba , ByteDance shift Nvidia budgets to Chinese chips ...</a></li>
<li><a href="https://www.cnbc.com/2026/11/30/us-chip-curbs-china-ai-models.html">U . S . chip curbs could widen China AI model gap</a></li>

</ul>
</details>

**Tags**: `#China tech`, `#AI chips`, `#Nvidia`, `#domestic semiconductors`, `#US export controls`

---