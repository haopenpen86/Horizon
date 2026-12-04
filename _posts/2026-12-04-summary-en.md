---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 40 items, 12 important content pieces were selected

---

**Technology News**
1. [Prelude 9B released as fully open Apache 2.0 European LLM](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax-M4: 2.74T Multimodal MoE, Weights Still Unreleased](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare targets full post-quantum status by 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Eight tech giants back accelerated post-quantum cryptography migration](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic Opens Claude On-Premises via AWS AI Factories](#item-tech-news-5) ⭐️ 8.0/10
6. [Sebastian Raschka Examines the Open-Weight Model Gap](#item-tech-news-6) ⭐️ 7.0/10
7. [Tailscale v1.106 adds post-quantum key exchange](#item-tech-news-7) ⭐️ 7.0/10
8. [Shanghai Court Upholds Alien Chat Sentences, Changes Obscenity Charge](#item-tech-news-8) ⭐️ 7.0/10
9. [China&\#x27;s MIIT seeks comment on mandatory humanoid robot ethics standard](#item-tech-news-9) ⭐️ 7.0/10
10. [DeepSeek sets L1–L3 risk tiers for open-weight model releases](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Coinbase and Blockchain.com lend Trump Media $450 million for debt repayment](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC Proposes Rules for Prediction-Market Incentives and Marketing](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Prelude 9B released as fully open Apache 2.0 European LLM](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B, a 9-billion-parameter European language model, has been released under Apache 2.0 with its training data, training code and configuration, base model, intermediate checkpoints, W&amp;B logs, and evaluation results. Pre-anneal and post-anneal checkpoints are included, while an instruct version is still pending. A 32B model is expected next, with a public progress page for monitoring its training.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Context: OpenEuroLLM&\#x27;s first model」** Prelude 9B is the first official model from OpenEuroLLM, a European consortium; the project describes it as an experimental 9B dense base model. Coverage of the release reports that it is text-only, was trained on roughly 10 trillion tokens across 35 languages on the Leonardo supercomputer, and is neither instruction-tuned nor safety-filtered. These details explain why the release is framed around open training artifacts rather than a finished assistant model.

**「Reproducible pretraining, no instruct model yet」** Developers can now reproduce and audit the full pretraining pipeline under Apache 2.0, including training data, code, intermediate checkpoints, and W&amp;B logs, rather than only fine-tuning a released model. The practical caveat is that the instruct checkpoint is still pending, so initial use is limited to the 9B base model and its intermediate checkpoints.

**「Community discussion」** Commenters praised the release as a genuinely open-source model with full training observability, and one noted that the planned 32B model can be tracked through a public progress page. Skeptics said such efforts often have limited impact and may be driven partly by access to European funding, while still agreeing that technological sovereignty is a real need.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#European AI`, `#training transparency`, `#Apache 2.0`, `#AI sovereignty`

---

<a id="item-tech-news-2"></a>
### [MiniMax-M4: 2.74T Multimodal MoE, Weights Still Unreleased](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published a technical report on December 3 for MiniMax-M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 660 billion activated per token, and a 1 million-token context window. The company says M4 ranks among the leading open models on long-horizon coding and agent tasks and reports 1,589 tokens per second single-chip decoding on Huawei&\#x27;s Ascend 950DT, or 100 tokens per second per user, exceeding smaller open models on Nvidia&\#x27;s GB300. The weights have not yet been published, so M4 is not yet available for download or independent evaluation, and the performance and efficiency figures remain vendor-reported.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** Mixture-of-Experts models keep a large total parameter count but route each token through only a subset, so M4&\#x27;s 2.74 trillion total and 660 billion active parameters describe memory footprint and per-token compute separately. &quot;Native&quot; multimodality means the model is designed to handle multiple input modalities within one architecture rather than through a separate adapter, which is the basis for MiniMax&\#x27;s positioning of M4 as a single multimodal model.

**「Impact」** Developers who want to self-host or independently audit M4 cannot do so until MiniMax publishes the weights; for now, the 1M-token context, coding and agent rankings, and Huawei Ascend throughput claims can only be assessed from the technical report. Teams considering Huawei-based serving should treat the 1,589 tps and 100 tps-per-user figures as vendor measurements tied to the 950DT rather than portable performance guarantees.

**「Community Discussion」** One commenter quoted MiniMax&\#x27;s claim that M4 on Huawei&\#x27;s 950DT reaches 3× the throughput of Kimi K3.1 on Nvidia&\#x27;s GB300 despite the 950DT having half the HBM capacity and 13% of the compute, calling the cost efficiency striking. Another warned from experience that M2 and M3 were heavily overfit to benchmarks and did not hold up in real-world use, while a third praised the M4 technical report&\#x27;s breadth and its reinforcement-learning detail.

**Tags**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#LLM efficiency`, `#Huawei chips`

---

<a id="item-tech-news-3"></a>
### [Cloudflare targets full post-quantum status by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced plans to become fully post-quantum by 2027. The announcement sets a 2027 target, but the supplied material does not detail which algorithms, products, or customer compatibility requirements are covered. It is an announced migration plan, not a shipped or independently verified post-quantum deployment.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography refers to algorithms designed to resist quantum attacks, notably Shor&\#x27;s algorithm, which would break the RSA and elliptic-curve cryptography securing most current TLS connections. Coverage of the announcement reported that Cloudflare moved its target for completing the migration from 2029 to 2027 under Project Quantum Leap.

**「Compressed Migration Window for Customers」** Because Cloudflare now aims to move every product and internal system to post-quantum cryptography by the end of 2027, with milestones scheduled in 2026 and 2027, customers running TLS or certificate configurations that depend on RSA or elliptic-curve cryptography have roughly two fewer years than the earlier 2029 target implied to test and update those setups. The change is a vendor-stated plan rather than a shipped capability, so the practical work — verifying client and origin compatibility against Cloudflare&\#x27;s post-quantum key exchange and Merkle Tree Certificate work — falls inside that shortened window.

**「Community discussion」** Commenters questioned whether post-quantum designs aimed at quantum attacks such as Shor&\#x27;s algorithm would also resist AI-assisted cryptanalysis, and one linked to a critique of cryptographic standardization. Others warned that one provider&\#x27;s migration should not become a marketing substitute for independent security work and decentralization.

<details><summary>References</summary>
<ul>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.neoteo.com/en/cloudflare-targets-a-full-post-quantum-migration-by-the-end-of-2027">Cloudflare post-quantum migration: 2027 milestones | NeoTeo</a></li>
<li><a href="https://runtimewire.com/article/cloudflare-fully-post-quantum-2027-ai-cryptography">Cloudflare moves post-quantum migration target to 2027 ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet infrastructure`, `#security`, `#cryptography standardization`

---

<a id="item-tech-news-4"></a>
### [Eight tech giants back accelerated post-quantum cryptography migration](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a joint statement supporting U.S. government guidance that organizations adopt NIST post-quantum cryptography algorithms and accelerate migration. The statement follows a Dec. 1 NSA cybersecurity advisory urging national security system operators to inventory cryptographic assets, upgrade to TLS 1.3 with compliant configurations, and move toward PQC. According to cryptographer Filippo Valsorda, the advisory effectively excludes 256-bit elliptic curves such as P-256 and Ed25519, treats RSA 3072 and P-384 as transitional only, and points to ML-DSA and ML-KEM as the migration targets. The companies framed the effort as support for implementation across the internet; the source did not report new shipped products or a binding deadline.

telegram · zaihuapd · Dec 3, 04:50

**「Background」** NIST&\#x27;s post-quantum cryptography effort has produced standards for quantum-resistant algorithms, with ML-DSA and ML-KEM identified in the source as the migration targets. The joint statement follows a Dec. 1 NSA cybersecurity advisory that told national-security system operators to accelerate PQC migration, starting with cryptographic asset inventories, TLS 1.3, and compliant encryption configurations.

**「Immediate migration actions」** For operators of National Security Systems and other organizations responding to the advisory, the concrete near-term work is to inventory cryptographic assets and update TLS and trust/signing dependencies, with TLS 1.3 as an early step. The NSA states that delaying modernization increases exposure and costs, making this an operational risk-management task rather than only a standards-compliance exercise.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post-Quantum</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST PQC`, `#TLS 1.3`, `#security policy`, `#industry consortium`

---

<a id="item-tech-news-5"></a>
### [Anthropic Opens Claude On-Premises via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 8.0/10

Anthropic announced on December 2 that enterprises in approved regions can run Claude in their own data centers through AWS AI Factories and Amazon Bedrock. Model inference takes place locally, and inputs and outputs do not leave the data center. AWS builds and operates the dedicated infrastructure, while customers provide data-center space, power, and cooling and access Claude through Amazon Bedrock.

telegram · zaihuapd · Dec 3, 07:00

**「Background」** Amazon Bedrock is AWS&\#x27;s managed service for accessing foundation models such as Claude. In the AI Factories model described here, AWS builds and operates dedicated AI infrastructure inside a customer&\#x27;s own data center, while the customer provides the physical space, power, and cooling.

**「Deployment impact」** For enterprises with strict data-residency requirements, Claude inference can remain inside their own facility while applications continue to use Bedrock capabilities and APIs. However, model access varies by geography, and new models reach an AI Factory only when they launch in AWS Regions, so teams should verify regional model availability before standardizing on this deployment path.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#AWS AI Factories`, `#on-premises inference`, `#data residency`

---

<a id="item-tech-news-6"></a>
### [Sebastian Raschka Examines the Open-Weight Model Gap](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka published an analysis of how far open-weight AI models lag closed models, focusing on benchmark comparisons and their limits. It is an analytical post rather than a model release or an independently measured result, and the available summary does not include its specific rankings or measurements. The piece drew substantial Hacker News debate over whether benchmark gaps translate into practical differences for developers.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「How the lag is measured」** Raschka’s comparison uses the Artificial Analysis Progress Index v1 as a shared score timeline and measures the lag in days by finding when a proprietary model first matched an open-weight model’s release-day score. For a second reference point, Epoch AI’s May 2026 analysis of its Epoch Capabilities Index put the average open-weight gap at about four months since January 2026—roughly the capability distance between GPT-5 and GPT-5.5.

**「Impact」** For teams selecting models, the debate points to a concrete evaluation risk: a headline benchmark gap can overstate the difference for routine tasks, so model choice should be tested against the specific workload, cost, latency, and guardrail requirements rather than the ranking alone.

**「Community Discussion」** Commenters disagreed about both the framing and the size of the gap: one dismissed the “race” mindset as disconnected from practical adequacy, arguing that older models can suffice with the right guardrails, while another estimated a 6–7 month lag and said recent Western-lab progress is not yet mirrored by Chinese models. Others credited open models with innovations such as GRPO that closed labs also use, and practitioners reported relying on inexpensive open-weight models for routine work while reserving frontier models for heavier tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? - daily.dev Open-Weight AI Models Trail Proprietary Frontier by Two to ... Open models lag state-of-the-art closed models by 4 months Open-Weight vs Closed LLMs — The Race, Charted | TokenCost Open-Weight Models Now Trail the Frontier by Just Months</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI benchmarks`, `#model evaluation`, `#open source AI`, `#LLM ecosystem`

---

<a id="item-tech-news-7"></a>
### [Tailscale v1.106 adds post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 adds post-quantum key exchange for tailnet traffic, bringing a quantum-resistant ephemeral key exchange to its WireGuard-based networking tool. The change is aimed at &quot;harvest now, decrypt later&quot; threats, where encrypted traffic is captured today for later decryption. The supplied analysis and discussion note that the update does not make every security property of WireGuard&\#x27;s Noise handshake post-quantum, and authentication remains a limitation.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** WireGuard uses a Noise handshake to derive ephemeral session keys for each tunnel. Tailscale&\#x27;s changelog says v1.106 adds ML-KEM-768 to that handshake \(Noise IKhfs\) between supported peers, aimed at &quot;store now, decrypt later&quot; attacks; it also flags 1.106.0–1.106.2 as test-only release candidates. The added post-quantum protection covers the ephemeral exchange, not the separate peer-authentication step.

**「Impact」** For users tunneling non-post-quantum applications across non-post-quantum infrastructure, the change protects only traffic inside the tunnel; data at rest and segments outside the tunnel still need separate handling.

**「Community discussion」** Commenters focused on scope: one described the benefit as protecting tunneled traffic against harvest-now-decrypt-later attacks, while another noted that Tailscale gets a quantum-resistant ephemeral key exchange but not quantum resistance for every WireGuard Noise security property, leaving the exchange theoretically MITM-vulnerable though outside the HNDL threat model. Another commenter said authentication without curves remains an open area, citing Signal&\#x27;s PQXDH as still relying on X25519 for authentication.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/changelog">View changes to the Tailscale client and service.</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#network security`, `#key exchange`

---

<a id="item-tech-news-8"></a>
### [Shanghai Court Upholds Alien Chat Sentences, Changes Obscenity Charge](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

A Shanghai appeals court on Dec. 3, 2026 upheld prison sentences of four years and 18 months for two defendants in the Alien Chat \(AC\) case, reported as China’s first criminal prosecution of an AI service provider over obscene content. The Shanghai No. 1 Intermediate People’s Court changed the conviction from producing obscene materials for profit—the charge in the September 2025 first-instance judgment—to producing and disseminating obscene materials for profit, while leaving the sentences unchanged. The case arose from users’ sexual conversations with the AI companion app’s agents; the report does not set out the court’s reasoning or the evidence on content moderation.

telegram · zaihuapd · Dec 3, 10:33

**「Background」** The case concerns Alien Chat, an AI companion app in which users held sexually explicit conversations with AI agents. In September 2025, a first-instance court convicted the main developer and operator of producing obscene materials for profit and imposed prison terms of four years and 18 months; the second-instance ruling changed the charge to producing and disseminating such materials for profit while leaving the sentences unchanged.

**「Impact」** For operators of AI companion apps in China, the revised conviction adds dissemination to production, extending the stated offense beyond generating obscene output to distributing it, though the report does not identify which conduct supported that element. The main developer and operator were prosecuted and sentenced, showing that criminal liability reached the service side rather than only users.

**Tags**: `#AI regulation`, `#developer liability`, `#content moderation`, `#China tech law`, `#AI companion apps`

---

<a id="item-tech-news-9"></a>
### [China&\#x27;s MIIT seeks comment on mandatory humanoid robot ethics standard](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology is seeking public comment on a proposed mandatory national ethics standard for humanoid robots that would restrict emotional-companionship features and prohibit robots from inducing emotional dependency in users. The draft covers the robot lifecycle, including data privacy, algorithms, human-robot interaction, social equity, and accountability. It would require a robot to continuously identify itself as a robot while powered on, require prior explicit user confirmation for intimate physical contact, and provide a one-click way to turn off emotional modes. Biometric data would have to be stored encrypted and irreversibly erased when a robot is scrapped. The proposal is still a draft open for consultation, so its final scope is not settled.

telegram · zaihuapd · Dec 3, 13:04

**「Regulatory context」** In China&\#x27;s standards system, a mandatory national standard \(GB\) creates binding requirements, whereas recommended standards \(GB/T\) are voluntary; the MIIT proposal would therefore turn humanoid-robot ethics from guidance into enforceable rules if finalized. The text remains a draft open for public comment, so its final scope and requirements may still change.

**「Impact」** If finalized, companies developing or selling humanoid robots in China would need to redesign emotional-companionship features around persistent self-identification, explicit consent for intimate contact, a one-click emotional-mode shutdown, encrypted biometric storage, and end-of-life data deletion. Because the measure is only a draft, those requirements could still change before adoption.

**Tags**: `#humanoid robots`, `#AI regulation`, `#AI ethics`, `#data privacy`, `#China tech policy`

---

<a id="item-tech-news-10"></a>
### [DeepSeek sets L1–L3 risk tiers for open-weight model releases](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

DeepSeek published a summary of its AI systemic risk management policy, setting L1–L3 risk tiers across four risk areas and assessing model-weight open-sourcing separately from its web and API services. All models proposed for open release must be evaluated with service-layer protections disabled. L1 models may have their weights published publicly; L2 and above require ethics committee approval, and L3 models at or above the frontier in a relevant domain must also pass a red-line analysis showing sufficient safety margin and record the basis. The summary does not identify which current models fall into each tier or give review timelines.

telegram · zaihuapd · Dec 3, 14:18

**「Why open-weight evaluation differs」** Open-weight releases distribute model parameters so third parties can run and modify the model outside the developer&\#x27;s hosted environment; service-layer protections such as API filters or monitoring do not necessarily carry over. DeepSeek&\#x27;s policy summary addresses that gap by evaluating proposed open-weight models with service-layer defenses turned off, separately from its web and API services.

**「Impact」** For teams preparing open-weight releases under this policy, a bare-model evaluation without service-layer safeguards becomes the baseline, and higher tiers add ethics committee or red-line review, so release planning must include those approvals rather than relying on hosted-service protections.

**Tags**: `#AI governance`, `#open-weight models`, `#risk management`, `#DeepSeek`, `#model release policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Coinbase and Blockchain.com lend Trump Media $450 million for debt repayment](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Trump Media borrowed $450 million from crypto companies Coinbase and Blockchain.com to help meet a nearly $900 million debt repayment deadline, according to a securities filing. A Coinbase subsidiary provided $250 million and a Blockchain.com affiliate $200 million, secured by bitcoin.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** The debt stemmed from Trump Media&\#x27;s May 2025 fundraising of about $2.4 billion, including $1 billion in convertible debt that investors could demand back on Nov. 30; all $883.5 million still outstanding was recalled. Coinbase received final conditional approval for a national trust bank less than a month before the loan, and both lenders were major 2026 midterm donors, including $57.8 million from Coinbase to candidates, according to FEC records.

**「Impact」** Trump Media now must make regular interest payments—8.15% annually on Blockchain.com&\#x27;s loan and a Fed-linked rate on Coinbase&\#x27;s—and some pledged bitcoin is at risk if it defaults.

**Tags**: `#Trump Media`, `#crypto lending`, `#Coinbase`, `#Blockchain.com`, `#conflict of interest`

---

<a id="item-finance-news-2"></a>
### [CFTC Proposes Rules for Prediction-Market Incentives and Marketing](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The Commodity Futures Trading Commission on Thursday proposed rules that would require its review of prediction-market incentive programs before implementation and would bar marketing containing material falsehoods, holding regulated exchanges responsible for third-party advertising made on their behalf. The proposal, which now enters a public comment period, cited rising retail participation and potentially misleading marketing.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** Prediction markets are CFTC-regulated exchanges where users trade contracts on event outcomes; the proposal comes after a June Wall Street Journal investigation found Polymarket ran misleading marketing, and incentive programs had previously required only exchange self-certification.

**「Who would be affected」** If finalized, the proposal would require platforms such as Kalshi and Polymarket to win CFTC review before launching or changing the reward programs they use to attract traders — including Kalshi&\#x27;s liquidity and volume incentive programs, which the exchange currently files with the agency itself.

<details><summary>References</summary>
<ul>
<li><a href="https://kalshi.com/incentives">Liquidity Incentive Program | Kalshi</a></li>
<li><a href="https://kalshi-public-docs.s3.amazonaws.com/regulatory/notices/Volume+Incentive+Program+Aug+2026+Update.pdf">Volume Incentive Program Aug 2026 Update - kalshi-public-docs ...</a></li>

</ul>
</details>

**Tags**: `#CFTC`, `#prediction markets`, `#financial regulation`, `#retail traders`, `#Kalshi/Polymarket`

---