---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 13 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [Freenet 1.0 发布，采用 Rust 完全重写](#item-tech-news-1) ⭐️ 8.0/10
2. [Firefox 桌面版正式启用 Happy Eyeballs v3](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Freenet 1.0 发布，采用 Rust 完全重写](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

去中心化网络项目 Freenet 1.0 正式发布，该版本采用 Rust 语言对项目进行了完全重写。此次发布由原作者主导，引发了社区对其架构、匿名性保障以及软件易用性的广泛讨论。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 最初的 Freenet 项目于 2023 年更名为 Hyphanet，而原 Freenet 团队随后将一个名为 Locutus 的新项目接管并重新命名为 Freenet。

**「影响」** 部分用户反馈称，该软件当前的安装与卸载流程存在侵入性过强的问题，例如残留后台进程以及遗留 root 权限的软链接，这可能会给日常运维和清理工作带来不便。

**「社区讨论」** 社区讨论主要集中在强匿名性对于无审查互联网的必要性上，部分评论者指出内容消费者与内容创作者的匿名需求存在差异，同时也有用户对该平台基于 WebAssembly 的架构表示赞赏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://www.hyphanet.org/">Hyphanet</a></li>

</ul>
</details>

**标签**: `#networking`, `#rust`, `#decentralization`, `#open source`, `#anonymity`

---

<a id="item-tech-news-2"></a>
### [Firefox 桌面版正式启用 Happy Eyeballs v3](https://datatracker.ietf.org/meeting/125/materials/slides-125-happy-hev3-in-firefox-00) ⭐️ 7.0/10

Mozilla 工程师宣布已在所有 Firefox 桌面版正式版中启用了 Happy Eyeballs v3。基于 A/B 实验数据，该功能使首次内容绘制（FCP）在各个百分位均有所改善，其中中位数提升了 2.4%（减少 16 毫秒），P99 提升了 2.6%（减少 231 毫秒），同时显著增强了连接的健壮性。

hackernews · doodlesdev · 12月26日 06:49 · [社区讨论](https://news.ycombinator.com/item?id=51058181)

**「背景」** Happy Eyeballs（又称快速回退）是 IETF 发布的一项算法，旨在使双栈应用程序能够同时尝试 IPv4 和 IPv6 连接，从而在避免单栈故障的同时提升响应速度。

**「影响」** Firefox 桌面版用户在访问支持双栈的网络时将获得更低的加载延迟以及更高的连接成功率。

**「社区讨论」** 评论区中作为 Mozilla 网络工程师的作者分享了具体的性能收益数据；同时，有用户对在防火墙内部未启用 IPv6 栈或在受限移动网络下的实际表现和测试链接提出了疑问。

**标签**: `#Networking`, `#Firefox`, `#IPv6`, `#Performance`, `#Web Standards`

---
{% endraw %}
