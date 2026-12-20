---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 29 items, 5 important content pieces were selected

---

**Technology News**
1. [OpenAI model writes and tunes Etched inference kernels, reaching 97% of roofline](#item-tech-news-1) ⭐️ 8.0/10
2. [1Password to end corporate Linux device use after fake-interview breach](#item-tech-news-2) ⭐️ 7.0/10
3. [Anthropic to Block Claude Pretraining Research From Next Opus](#item-tech-news-3) ⭐️ 7.0/10
4. [cnblogs Operator Fined RMB 1 Million Over 1.7M Spam Posts Targeting AI Search](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [China Regulator Sets Deadlines for Bank and Insurance Complaints](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI model writes and tunes Etched inference kernels, reaching 97% of roofline](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI reports that its model, given only architecture documentation and no prior exposure to Etched&\#x27;s chip architecture, wrote a Kimi-K3 Gated MLA inference kernel from scratch and optimized it to 97% of roofline in 28 hours. On an already-tuned Kimi-K3 setup, a further 30 hours of model-driven optimization raised single-chip prefill throughput by 14.2% while keeping output cosine similarity above 0.999, and the model also improved a Kimi KDA decode kernel by 21.25% at concurrency 8. For DeepSeek-V3.1 671B decode, reported gains were 27%, 49%, and 116% at concurrency 1, 16, and 256, respectively. These figures come from a vendor announcement summarized by a secondary source, with no independently verified measurements or methodological details such as baseline kernel configurations and roofline assumptions.

telegram · zaihuapd · Dec 19, 04:18

**「Why roofline kernels on new silicon are hard」** A roofline sets the upper bound on a workload&\#x27;s achievable performance given a chip&\#x27;s memory bandwidth and compute limits, so hitting 97% of it means code that is close to the hardware&\#x27;s practical ceiling. Writing such inference kernels for a new accelerator traditionally requires engineers to learn its architecture and programming model by hand over weeks or months. OpenAI&\#x27;s own post notes that Etched&\#x27;s architecture and programming environment were absent from the models&\#x27; training data, leaving architecture documentation as the starting point.

**「Impact」** Teams evaluating new accelerator architectures could use model-generated kernels as a starting point and reduce manual kernel-engineering effort, but these results come from an OpenAI–Etched vendor collaboration with limited methodological detail and no independent reproduction. Because the reported Kimi-K3 output similarity is above 0.999 rather than exact, adopters would still need numerical and correctness validation before relying on such kernels in production.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>
<li><a href="https://www.unite.ai/openai-models-optimize-inference-on-unfamiliar-etched-hardware/">OpenAI Models Optimize Inference on Unfamiliar Etched ...</a></li>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#kernel optimization`, `#inference performance`, `#hardware`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [1Password to end corporate Linux device use after fake-interview breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password is ending corporate use of Linux devices after a fake job interview led to a breach, The Register reports. The supplied item identifies the policy change and its stated cause but provides no technical details on the attack path, affected systems, or when the change takes effect.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**「Background」** Earlier reporting on the incident said an employee downloaded malware disguised as a coding challenge during a fake job interview, letting attackers steal GitHub credentials and access private source code and customer data. The Linux machine involved was running only part of the required security tooling, and the stolen token was first used on November 17 to list and copy private repositories. The breach has also prompted guidance for other organizations to inventory corporate Linux developer machines and review SSH trust from personal or unmanaged computers.

**「Impact」** Organizations that allow Linux endpoints need to enforce remote-access bans technically, through host firewalls or endpoint controls, rather than relying on policy alone, as commenters emphasized. Dedicated Linux endpoint-management tooling exists, but commenters argued it is not as turnkey as macOS MDM, so security teams may need extra tooling or tighter restrictions for Linux fleets. Within 1Password, employees using corporate Linux devices will have to move to a platform the company can manage under its revised policy.

**「Root-cause debate」** Commenters disagreed about the root cause: one argued that inbound remote access to corporate machines, not Linux, was the real failure and that firewall policy should have prevented it, while another said Linux lacks a strong corporate MDM story and that Macs are easier to manage. A third questioned why a developer had credentials to a corporate machine on a personal device and noted that SSH and WSL make the same risk possible on other platforms; another argued that the immediate priority was protecting against other employees&\#x27; similarly configured Linux devices rather than debating whether other OSes could be attacked.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html">1 Password Hack Began With a Fake Job Interview and Led to...</a></li>
<li><a href="https://f4n6.co.uk/security-feed/1password-breach-via-bogus-interview-exposes-source-code-and-customer-data/">1 Password breach via bogus interview exposes source code and...</a></li>
<li><a href="https://www.techradar.com/pro/security/1password-says-its-recent-security-breach-was-caused-by-an-employee-accepting-a-fake-job-interview">1 Password says its recent security breach was caused... | TechRadar</a></li>
<li><a href="https://www.opus.pro/blog/linux-mdm-software">Linux MDM Software in 2026: What It Is, Why It Matters</a></li>
<li><a href="https://itcommons.com/blog/linux-endpoint-management">Linux endpoint management: distros and vendors</a></li>

</ul>
</details>

**Tags**: `#security`, `#linux`, `#incident response`, `#enterprise IT`, `#MDM`

---

<a id="item-tech-news-3"></a>
### [Anthropic to Block Claude Pretraining Research From Next Opus](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 7.0/10

Anthropic said that, starting with its next Opus model, Claude will block assistance with large-model pretraining research, including pretraining data, tokenizers, model architecture, optimizers and scaling. The block will be visible in the app, which will automatically fall back to earlier Claude models, while API developers can opt in. Most reinforcement-learning and kernel work is unaffected for now, though Anthropic expects to add restrictions later, possibly covering reinforcement learning. The company said it adjusted public-model training after Claude Fable 5.2 so the model would not greatly exceed Claude Opus 5.5 in this area; non-large-model coding and machine-learning work and internal research models are not restricted.

telegram · zaihuapd · Dec 19, 02:45

**「What pretraining covers and why Anthropic is targeting it」** Pretraining is the first stage of building a large language model, where the model learns from large corpora before any later fine-tuning or alignment work. Anthropic describes the new restriction as a safeguard against rapid, hard-to-control advances in AI research, and it applies the block to that pretraining stage first, starting with its next Opus model.

**「Impact」** Teams using Claude through the app for large-model pretraining work will be routed to earlier models rather than the next Opus, while API users can choose whether to opt in to the restriction.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#Anthropic`, `#LLM pretraining`, `#API restrictions`, `#AI safety`

---

<a id="item-tech-news-4"></a>
### [cnblogs Operator Fined RMB 1 Million Over 1.7M Spam Posts Targeting AI Search](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

The company operating the Chinese developer blogging platform cnblogs \(博客园\) has been fined RMB 1 million by a regulator for allowing clients to mass-publish roughly 1.7 million paid posts — more than 4,000 per day, at an average of about 3 yuan each — that spread false and rule-violating soft articles to pollute AI corpora and distort AI model output. The regulator ordered the operator to halt the activity immediately, shut down its paid-posting service, and delete the offending content. The report comes from a brief aggregation of Chinese tech news, so the specific regulator, the penalty document, and the timing of the order are not identified in the available material.

telegram · zaihuapd · Dec 19, 10:32

**「Background」** GEO, or generative engine optimization, is the practice of tailoring web content so that AI search and answer engines retrieve and cite it. Unlike conventional SEO aimed at ranked links, it can be abused by paying sites to mass-publish promotional or false articles that enter the indexed corpus and influence generated answers—what regulators describe as polluting AI corpora and model outputs.

**「影响」** 对同样经营付费发帖的内容社区而言，博客园被责令停止该业务并清理软文，表明相关审核失守的后果不只包括100万元罚款，还可能直接叫停相关业务。GEO服务商则需区分基于真实资质和可验证数据的内容优化，以及伪造共识、隐蔽注入等被归为数据投毒的手法。

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20251005A00G5400">GEO被定性为灰产？生成式引擎优化的合规边界与法律风险解析</a></li>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_18_913075.shtml">知名网站因AI投毒被罚100万！滥发170万篇GEO软文</a></li>

</ul>
</details>

**Tags**: `#GEO黑产`, `#AI搜索污染`, `#内容审核`, `#监管处罚`, `#博客园`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Regulator Sets Deadlines for Bank and Insurance Complaints](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

China&\#x27;s National Financial Regulatory Administration issued rules on Dec. 18 requiring banks and insurers to resolve consumer complaints with clear facts and simple disputes within 10 working days, extendable to 30 days for complex cases. Consumers dissatisfied with the result may seek review from the next-level institution within 30 days, up to the head office, and the rules allow institutions to refer disorderly complainants to police.

telegram · zaihuapd · Dec 19, 10:20

**「Background」** The National Financial Regulatory Administration had already run consumer-protection campaigns targeting &quot;dormant&quot; life insurance policies and inactive bank accounts, and it listed a product-suitability rule for banks and insurers in its 2024 regulatory legislative plan.

<details><summary>References</summary>
<ul>
<li><a href="http://paper.people.com.cn/rmrb/images/2024-08/05/18/rmrb2024080518.pdf">CJZKRMRB18B20240805C</a></li>

</ul>
</details>

**Tags**: `#financial regulation`, `#consumer protection`, `#banking`, `#insurance`, `#China`

---