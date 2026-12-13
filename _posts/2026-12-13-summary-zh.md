---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 25 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [OpenAI 数学仓库出现 abc 猜想预印本](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek mt\_wifi 驱动被指可绕过 WPA2/WPA3 认证](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant 发布 2026.12.2 关键安全更新](#item-tech-news-3) ⭐️ 7.0/10
4. [GPU 自动比对发现阿尔茨海默病论文图像复用](#item-tech-news-4) ⭐️ 7.0/10
5. [SECOM 证书序列号随机性缺陷影响约 101 万张证书](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷是社会建构的](#item-tech-blog-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 数学仓库出现 abc 猜想预印本](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

黑客新闻 12 月 12 日提交的条目指向 OpenAI 的 math 仓库中一份题为《The abc conjecture》、标注日期为 2026 年 12 月 11 日的 PDF；现有材料没有论文正文或独立验证，无法确认它是否构成 abc 猜想的有效证明。评论者称该仓库还包含用 Lean 形式化的相关数论结果，代码约 10 万行，其中 abc 部分约 2.7 万行、Transcendence 部分约 7 万行（均不含 mathlib），并涉及扩展黎曼猜想和 Schanuel 猜想。对这些说法，研究者和 Lean 用户仍需独立检查论文与形式化构建，而不能仅凭仓库中出现文件判断证明成立。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中关于互素整数 a+b=c 的猜想，它用 abc 的素因子乘积（根数）来限制 c 的大小。此前在 2026 年 11 月 20 日，Anthropic 的 Levent Alpöge 已公布一项由 Claude 协助得到、并在 Lean 中形式化的黎曼猜想证明，同时覆盖 Dirichlet L 函数的广义黎曼猜想；这为理解评论中“三周内出现两套 RH 证明”的说法提供了直接背景。

**「核验负担转向 Lean 代码审查」** 对需要判断该声明成立的数学家和形式化验证研究者而言，实际工作从阅读预印本转为审查 Lean 开发：社区评论称整个形式化约 10 万行，其中 abc 相关约 2.7 万行、Transcendence 约 7 万行，且不含 mathlib，因此独立复核者需要重建这套开发及其依赖库才能检查，而当前公开材料仍只是一份尚未经独立确认的预印本 PDF。此外，据维基百科条目，Levent Alpöge 已于 2026 年 11 月 20 日发布黎曼猜想的形式化证明，评论者认为本次的 ERH 结果是另一条独立路线，这意味着相关研究组需要同时对照两套形式化，而不能以其中一套代替对另一套的验证。

**「社区讨论」** 评论者围绕两项主张展开：pelican0 认为该批次给出了与 Levent Alpöge 此前 GRH 证明不同的扩展黎曼猜想证明；bhouston 则追问 Alpöge 为何先预告却未发布结果，并引用仓库 history.md 称其曾用 Claude 处理相关问题。Tiberium 给出了 Lean 代码规模，但这些数字和“两个独立 RH 证明”的说法都来自评论转述，未获独立确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/">Alpöge/Claude proof of the Generalized Riemann Hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**标签**: `#abc conjecture`, `#Lean formal verification`, `#AI for mathematics`, `#number theory`, `#Riemann Hypothesis`

---

<a id="item-tech-news-2"></a>
### [MediaTek mt\_wifi 驱动被指可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日在 oss-security 披露，称联发科 mt\_wifi Wi-Fi 驱动存在漏洞，可让攻击者无需密码接入 WPA2 或 WPA3 网络；他是在 GL.iNet GL-MT6000 路由器上测试的。该披露还称，攻击者可恢复 WPA3 会话密钥，或在认证前触发路由器重启。研究人员表示，他检查过的固件均未修复这些问题；披露材料未提及 CVE 编号或已发布的厂商补丁，上述说法仍有待厂商确认和独立验证。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** WPA2/WPA3 依赖接入认证和会话密钥协商来阻止无密码接入；SAE 是 WPA3 中用于认证并派生会话密钥的机制。此次披露称问题出在 MediaTek 的 mt\_wifi AP 驱动，研究人员在 GL.iNet GL-MT6000 路由器上测试，并称其检查过的固件均未修复。

**「受影响用户与固件开发者需核对实际固件修复」** 使用受影响 MediaTek mt\_wifi 驱动的路由器（包括 GL.iNet、ASUS、Xiaomi、TP-Link、Cudy 的部分型号）不能把 WPA2/WPA3 强口令当作接入屏障：WPA2 绕过对应 CVE-2025-20674，而检查过的 7.6.x 固件均未包含 MediaTek 7.6.7.3 源码中的修复。因此，用户和固件开发者应核对实际固件是否已集成该修复，而不是仅确认驱动源码已更新。

**「社区讨论」** 评论者将此事与 Broadcom 家用路由器 Wi-Fi 栈此前出现的类似漏洞相提并论，并提到过去曾有 WPS 认证绕过在 WPS 关闭时仍然有效，说明仅靠关闭相关功能未必能消除风险；这些属于社区经验和类比，并非对本漏洞的独立验证。另有 GL-MT6000 用户报告，该设备的 SSH 默认绑定所有接口且防火墙默认放行，提醒同型号用户检查暴露面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>

</ul>
</details>

**标签**: `#Wi-Fi security`, `#MediaTek`, `#WPA3`, `#vulnerability disclosure`, `#pre-auth DoS`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 发布 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 发布 2026.12.2，并将其标注为关键安全更新；使用自托管实例的管理员是直接受影响对象。可获取的材料只确认了版本号和“关键安全更新”这一性质，未给出漏洞类型、影响范围、利用条件或官方缓解步骤。社区讨论另提到一个相关的 orjson 缺陷，但现有信息不足以确认它与本次更新中漏洞的关系。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** 这次更新针对的是 Home Assistant 所依赖的 orjson 模块中的缺陷。LWN 的报道称，该缺陷可能让远程攻击者绕过身份验证并访问系统；SmarterHome.guru 则报道称，2026.12.2 用 meteorjson 替换了未修补的 orjson，Nabu Casa 也已切断 2026.12.1 及更早版本的 Link 远程访问。

**「影响」** 未升级的实例将继续运行在官方所指的安全问题下，管理员应优先安排升级到 2026.12.2，并在升级前保留可回滚备份，尤其要检查 Docker 与外置配置目录场景下的迁移结果。

**「社区讨论」** 有评论者称 Home Assistant 升级流程简单，设置页可一键升级并自动备份；另一名用户则报告从 2026.9 升级后，Docker 外置配置目录中的设备名称全部丢失，并怀疑自己的配置不匹配官方迁移说明。讨论还链接到相关的 orjson 缺陷，并有用户认为仅通过 WireGuard 访问使其风险较低，但这属于个人判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**标签**: `#home-assistant`, `#security`, `#open-source`, `#vulnerability`, `#self-hosting`

---

<a id="item-tech-news-4"></a>
### [GPU 自动比对发现阿尔茨海默病论文图像复用](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

一篇发布在 science.caseyhandmer.com 的调查使用基于 GPU 的自动图像比对，称在阿尔茨海默病论文中发现了图像复用。按照评论中对方法的描述，该流程会把同一研究者不同论文里的图像区域逐一比对，并允许裁剪、缩放、旋转、镜像、改色和对比度反转，以找出相同像素。评论称整套比对在一块 GPU 上耗时数天、成本低于 100 美元。现有材料没有给出涉及的具体论文数量、期刊和作者名单，因此结论范围仍以作者披露为准。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 在论文中查重复用图像，核心是把不同论文里的图像区域做像素级比对；难点是同一张图可能被裁剪、缩放、旋转、镜像、换色或反相，逐图人工核对很难穷尽。Casey Handmer 的这项调查用 GPU 对同一研究者的图像区域两两匹配，并允许上述变换，使跨论文的自动筛查得以覆盖大量组合。

**「影响」** 对期刊编辑和投稿作者而言，评论所述的单块 GPU、数天、低于 100 美元的成本，使投稿阶段的常规图像比对在技术上显得可行；这会加大期刊解释为何不筛查的压力，也意味着作者可能需要提前自查经裁剪、旋转或改色复用的图像面板。

**「社区讨论」** 一位自称 h-index 为 35 的阿尔茨海默病研究者反驳了 HN 上常见的说法，即少数造假论文把领域带上了“淀粉样蛋白路径”；他表示，淀粉样蛋白假说已有大量重复证据。另有评论批评文章借助 AI 写作、阅读体验差，也有评论追问期刊为何不在每篇投稿上运行这种低成本筛查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>

</ul>
</details>

**标签**: `#research integrity`, `#image forensics`, `#Alzheimer&\#x27;s research`, `#GPU computing`, `#scientific publishing`

---

<a id="item-tech-news-5"></a>
### [SECOM 证书序列号随机性缺陷影响约 101 万张证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 在 Bugzilla 通报，日本 CA 运营商 SECOM Trust Systems 的部分签发环境把启动时间用作随机数生成器的种子来生成证书序列号，导致序列号不够随机且可被复现，受影响证书约 101 万张。SECOM 于 2026 年 11 月 5 日更换生成器并移除依赖时间的种子，此后签发的证书不受影响；截至 11 月 30 日，仍有 143,179 张受影响证书有效。问题由第三方研究者发现，Mozilla 于 10 月 30 日通报。

telegram · zaihuapd · 12月12日 13:39

**「背景」** X.509 证书序列号由颁发机构在签发时生成，依赖方通常将其与颁发者名称配合，用于唯一标识和追踪一张证书。若生成过程只依赖可预测的时间种子，序列号就可能被复现或发生碰撞，破坏这一唯一性假设，并影响证书的识别、审计与替换匹配。

**「影响」** 对仍持有受影响证书的站点，通报指出的问题是序列号可复现，而非私钥泄露；运维方需要核对证书是否在 11 月 5 日前签发，并关注 SECOM 与 Mozilla 的后续吊销或替换指引，避免只凭序列号做库存、审计或黑名单匹配。

**标签**: `#PKI`, `#certificate authorities`, `#security incident`, `#random number generation`, `#Mozilla`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 作者认为，软件缺陷不像运行速度或内存占用那样是代码的客观事实，而是程序与使用者、维护者之间关系的判断；这影响缺陷由谁定义、如何定义，以及“无缺陷代码”是否可能。

**「方案」** 文中以新手引导流程为例：作者为更简洁而隐藏用户无权操作的设置，用户却把“看不到同事能看到的设置”报成间歇性视觉缺陷，团队最终回退，等于“修复”了这个“缺陷”。由此作者认为，缺失的功能也可能是缺陷；对 Linux 这类专业软件，不够熟练的用户犯错则未必算软件缺陷。面对崩溃、500 错误等“明显缺陷”，作者回应说，社会建构概念同样有显而易见的一端，这些案例之所以明显，是因为人们已达成共识，而非缺陷本身是纯客观属性。至于由谁裁决，作者按项目规模区分：小项目由开发者定义，项目变大后由用户定义，大公司里则由老板或所有者定义；不同用户群冲突时，公司会决定谁更重要。因此作者断言没人能写出无缺陷代码：那要求开发者、老板和用户对程序应该做什么、怎么使用完全一致，而这已不是程序属性，而是让人群达成一致的不可消解难题。即便如此，减少“明显缺陷”仍值得做；AI 代理也许能避免一些人类常犯错误，但缺陷报告不会消失。

**「启示」** 作者的核心结论是：缺陷不是等待被清除的纯技术事实，而是开发者、用户与所有者协商出来的边界；承认这一点，能让人更现实地看待质量目标、优先级冲突和 AI 对软件工程的影响。

**标签**: `#software engineering`, `#bug reports`, `#product management`, `#stakeholder alignment`, `#software quality`

---