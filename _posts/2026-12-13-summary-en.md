---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 25 items, 6 important content pieces were selected

---

**Technology News**
1. [Purported OpenAI abc conjecture proof posted with Lean formalization](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek mt\_wifi flaws: WPA2/WPA3 bypass, SAE key recovery, pre-auth DoS](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant ships critical security update in 2026.12.2](#item-tech-news-3) ⭐️ 7.0/10
4. [GPU image matching reports reused figures in Alzheimer&\#x27;s papers](#item-tech-news-4) ⭐️ 7.0/10
5. [Mozilla reports SECOM certificate serial-number flaw affecting 1.01 million](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Software Bugs Are Socially Constructed](#item-tech-blog-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Purported OpenAI abc conjecture proof posted with Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

The linked item is a purported OpenAI preprint dated December 11, 2026 that claims a proof of the abc conjecture and has attracted major community interest. A commenter described the accompanying Lean formalization as roughly 100,000 lines excluding mathlib, with about 27,000 lines for ABC and 70,000 for Transcendence. Commenters also cited repository documentation stating that Lean proves the classical Riemann hypothesis and the generalized Riemann hypothesis for primitive Dirichlet characters, but the supplied evidence does not establish independent verification of any of these claims.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The abc conjecture is a number-theory claim relating sums of coprime integers a+b=c to the distinct prime divisors of abc. The item follows Levent Alpöge&\#x27;s November 2026 release of a Lean-formalized proof of the Riemann hypothesis and of the generalized Riemann hypothesis for Dirichlet L-functions, produced with Anthropic&\#x27;s Claude.

**「Verification burden」** The practical consequence for mathematicians and Lean users is that evaluating the claim requires building and checking a large formal artifact, not just reading the PDF: commenters describe roughly 100k lines of Lean \(about 27k for ABC and 70k for Transcendence, excluding mathlib\), so reviewers should check which Lean and mathlib versions the repository targets and inspect the ABC and transcendence modules. Because the repository is also said to include an Extended Riemann Hypothesis result, and Alpöge&\#x27;s separate formal Riemann hypothesis proof was released on 20 November 2026, reviewers would additionally need to establish whether the new formalization is independent rather than merely compatible.

**「Community discussion」** Commenters treated the apparent batch as notable for reportedly including the Extended Riemann Hypothesis and Schanuel&\#x27;s conjecture, and one questioned why Levent Alpöge had pre-announced related results without releasing them. These are community observations; the thread does not provide independent confirmation of the proofs.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/">Alpöge/Claude proof of the Generalized Riemann Hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#abc conjecture`, `#Lean formal verification`, `#AI for mathematics`, `#number theory`, `#Riemann Hypothesis`

---

<a id="item-tech-news-2"></a>
### [MediaTek mt\_wifi flaws: WPA2/WPA3 bypass, SAE key recovery, pre-auth DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany reported on Dec. 12 that flaws in MediaTek&\#x27;s mt\_wifi access-point driver allow an attacker to join WPA2 or WPA3 networks without the password, recover WPA3 SAE session keys, or trigger a router reboot before authentication. He said he tested the issues on a GL.iNet GL-MT6000 and that every firmware version he checked was unpatched. The disclosure was posted to the oss-security mailing list, but the supplied material does not say whether MediaTek, GL.iNet, or downstream router vendors have issued fixes or CVE identifiers.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Context」** MediaTek&\#x27;s mt\_wifi driver is the access-point software that implements Wi-Fi authentication on routers built on its chips, including the GL.iNet GL-MT6000 used in the reported tests. WPA2-PSK checks a shared password, while WPA3-SAE performs a password-authenticated handshake designed to resist offline guessing; the reported flaws sit in how the driver handles those authentication paths. The researcher says every firmware version he checked was still vulnerable.

**「Firmware exposure」** Because the flaws sit in MediaTek&\#x27;s proprietary mt\_wifi driver, which GL.iNet, ASUS, Xiaomi, TP-Link, Cudy and others ship in some routers, owners cannot treat the WPA2/WPA3 passphrase as a trust boundary until their vendor ships firmware containing MediaTek&\#x27;s 7.6.7.3 source fix — which the researcher says appears in none of the 7.6.x images they examined. The WPA2 bypass is tracked as CVE-2025-20674, and WPA3 session keys are passively recoverable because the driver&\#x27;s random numbers come from a 32-bit LFSR seeded once from jiffies.

**「Community discussion」** Commenters stressed MediaTek&\#x27;s reach in the router market, with BlackRabbit1 calling it a near-standard AP/router supplier and noting OpenWrt&\#x27;s use of its SoCs, while haukem cited a similar Broadcom home-router Wi-Fi stack flaw. A GL-MT6000 owner, flowerthoughts, separately reported finding SSH exposed to the internet by default on the same model, an anecdotal configuration issue distinct from the disclosed driver flaws.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>

</ul>
</details>

**Tags**: `#Wi-Fi security`, `#MediaTek`, `#WPA3`, `#vulnerability disclosure`, `#pre-auth DoS`

---

<a id="item-tech-news-3"></a>
### [Home Assistant ships critical security update in 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant has published version 2026.12.2 as a critical security update for users of the self-hosted home automation platform. The supplied item does not include vulnerability details, affected versions, or exploitation status, so the precise risk remains unclear. The release and linked discussion indicate a substantive security issue rather than a routine update.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** Home Assistant&\#x27;s JSON handling used the orjson library, and the version in use contained an unpatched flaw that could let a remote attacker bypass authentication. Version 2026.12.2 replaces that dependency with meteorjson, and Nabu Casa has cut Link remote access for Home Assistant 2026.12.1 and older.

**「Impact」** Administrators should plan to upgrade to 2026.12.2, but one commenter reported losing all device names after upgrading from 2026.9 on Docker with an external configuration directory. Backing up the configuration and checking device and entity names after the update is therefore prudent.

**「Community Discussion」** Commenters focused on upgrade experience and caveats: one reported losing all device names after moving from 2026.9 in a Docker setup with an external config directory, while another praised Home Assistant&\#x27;s one-click backup-and-upgrade flow as reliably easy. A third said they had upgraded and felt mostly protected because they access Home Assistant only through WireGuard, and another linked a discussion of an underlying orjson bug.

<details><summary>References</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026 . 12 . 2</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**Tags**: `#home-assistant`, `#security`, `#open-source`, `#vulnerability`, `#self-hosting`

---

<a id="item-tech-news-4"></a>
### [GPU image matching reports reused figures in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

A GPU-based image-matching investigation on Casey Handmer&\#x27;s site reports finding reused images across Alzheimer&\#x27;s research papers, a result aimed at researchers, journals and readers assessing the literature. The described method compared each image region with every other region from the same researcher, allowing for cropping, rescaling, rotation, mirroring, recolouring and contrast inversion. The supplied material does not document any corrections, retractions or journal adoption resulting from the analysis.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** Image-integrity screening of the kind described compares image regions rather than whole figures, so it can find matching pixels across papers even after cropping, rescaling, rotation, mirroring, recoloring, or contrast inversion. The approach matters because journals have not routinely applied such checks to submissions, a gap commenters highlighted when noting the modest GPU cost of the work.

**「Impact」** For journals and research-integrity teams, the concrete consequence is a low-cost screening option: a commenter estimates the all-vs-all matching took under $100 and a few days on one GPU, while asking why it is not run on every submission. The supplied material does not show any journal adopting such a screen or any flagged paper being corrected or retracted.

**「Community discussion」** Commenters debated why journals do not routinely screen every submission with this kind of image matching, with one putting the cost at under $100 and a few days on a single GPU. A self-identified Alzheimer&\#x27;s researcher with an h-index of 35 pushed back on the idea that a few falsified papers sent the field down a dead-end amyloid path, saying amyloid&\#x27;s role is among the most replicated findings in medicine; another reader criticized the post&\#x27;s AI-assisted writing.

<details><summary>References</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>

</ul>
</details>

**Tags**: `#research integrity`, `#image forensics`, `#Alzheimer&\#x27;s research`, `#GPU computing`, `#scientific publishing`

---

<a id="item-tech-news-5"></a>
### [Mozilla reports SECOM certificate serial-number flaw affecting 1.01 million](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

A Mozilla Bugzilla report says SECOM Trust Systems issued about 1.01 million certificates whose serial numbers were generated with a weakly randomized, reproducible process. The Japanese CA operator&\#x27;s issuance environment used startup time as the seed for its serial-number generator, and a third-party researcher found the problem, according to the report. Mozilla disclosed it on October 30, 2026; SECOM replaced the generator on November 5 and removed the time-dependent seed, so certificates issued afterward are unaffected. As of November 30, 143,179 of the affected certificates were still valid.

telegram · zaihuapd · Dec 12, 13:39

**「Why certificate serial numbers matter」** Certificate serial numbers are CA-assigned identifiers that distinguish individual certificates and are referenced in revocation workflows. Mozilla uses a public Bugzilla tracker for CA compliance reports, which is where this disclosure appeared.

**「Impact」** The 143,179 affected certificates that remained valid on November 30 can still be encountered by relying parties; SECOM&\#x27;s November 5 change only prevents new certificates from receiving the defective serial numbers.

**Tags**: `#PKI`, `#certificate authorities`, `#security incident`, `#random number generation`, `#Mozilla`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs Are Socially Constructed](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Sean Goedecke argues that software bugs are not brute facts about a program, like speed or memory use, but facts about the relationship between a program and the people who use and maintain it. That distinction matters because it changes who gets to define a bug and what “bug-free” software could even mean.

**「Solution」** Goedecke illustrates the idea with an onboarding flow he made “smart” by hiding stages users could not interact with. Users disliked the more elegant result and reported a “weird intermittent visual bug” because they could not see settings a colleague could; showing unavailable options mattered, so the change was reverted and the “bug” was fixed. He extends this to missing features, which users experience simply as things that do not work, and to professional software with “you’re holding it wrong” failures, such as a botched Linux installation: only sufficiently skilled users get to call those bugs. Even obvious failures, such as crashes or valid code failing to compile, are socially constructed in his account—they are obvious because people agree they are bugs. Who counts also shifts with scale: small projects answer to their developer, user-facing projects to their users, and large companies to their owners. Conflicting user groups complicate this, and an enterprise customer’s complaint may outweigh many free users’ preferences. From this, Goedecke concludes that bug-free code is a conceptual error, since it would require developers, bosses, and users to agree perfectly. Eliminating obvious bugs remains worthwhile, and AI agents may remove some low-level mistakes, but bug reports and stakeholder tradeoffs will persist.

**「Takeaway」** Bugs are negotiated definitions among developers, users, and owners rather than objective properties of code. Recognizing that makes bug-free software an impossible goal and frames prioritization as the hard work of deciding whose expectations matter.

**Tags**: `#software engineering`, `#bug reports`, `#product management`, `#stakeholder alignment`, `#software quality`

---