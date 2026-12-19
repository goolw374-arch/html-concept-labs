# HTML 概念实验室 · Concept Labs

**把抽象概念，放进浏览器里动手玩。**

**简体中文** · [English](README.en.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md)

[![在线体验](https://img.shields.io/badge/GitHub%20Pages-online-2058cf?style=flat-square)](https://goolw374-arch.github.io/html-concept-labs/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-00806f?style=flat-square)](CONTRIBUTING.md)
[![Any Field](https://img.shields.io/badge/concepts-any%20field-e0561a?style=flat-square)](docs/zh/wishlist.md)
[![Single File](https://img.shields.io/badge/single--file-HTML-2b4668?style=flat-square)](CONTRIBUTING.md#checklist)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-00806f?style=flat-square)](LICENSE)
[![Any Discipline](https://img.shields.io/badge/disciplines-all%20welcome-7c3aed?style=flat-square)](docs/zh/wishlist.md)

[在线体验](https://goolw374-arch.github.io/html-concept-labs/) · [愿景](#愿景知识共享推动知识共产) · [使用方式](#使用方式) · [更多](#more)

> **一句话**：这是一个面向所有人的「交互式概念科普」合集——每个"光看文字很难懂"的概念，都值得拥有一个能亲手拖一拖、转一转的 HTML 演示。
>
> 目前收录的是 **凸优化（最优化方法）** 的 8 个实验；但这里**不只属于凸优化**。数学、物理、化学、生物、医学、计算机、经济、工程、心理、语言、艺术……**任何领域**的概念都欢迎，也期待你一起维护与优化。

![HTML 概念实验室演示：拖动 A、B 两点，看线段是否留在集合里，点击「圆周」立刻看到反例](assets/demo.gif)

---

## 愿景：知识共享，推动知识共产

2026 年 12 月 16 日，曾经离「人类历史上最大的真正开放图书馆」只有一步之遥的**安娜档案馆（Anna's Archive）**宣告落幕：在接连的禁令与判决之后，团队连自己的服务器都无法再访问，只能在首页留下一封告别信。它曾替无数穷学生、研究者与绝版书找到过栖身之所，却在一夜之间变得遥不可及。

<figure>
  <img src="assets/annas-archive-farewell.jpg" alt="安娜档案馆（Anna's Archive）首页告别公告《安娜档案的终章》中文译文截图" width="380">
  <figcaption>安娜档案馆在首页留下的告别公告（2026-12-16，中文译文）</figcaption>
</figure>

<figure>
  <img src="assets/zlibrary-tribute.jpg" alt="Z-Library 首页为安娜档案馆挂出的纪念图：Anna never dies, anyone can be Anna." width="340">
  <figcaption>Z-Library 首页为安娜档案馆挂出的纪念图：「Anna never dies, anyone can be Anna.」（2026-12）</figcaption>
</figure>

安娜档案馆的结局让人难过，也让人清醒：**知识一旦被锁进付费墙、会员制或某一家公司的服务器里，它就不再真正属于需要它的人。** 我们今天习以为常的「能读到」，背后是无数人的善意与开放许可在托着；一旦这些被抽走，知识就会重新变成少数人的特权。

所以，这个仓库的愿景很简单——**知识共享**；再往前一步，是我们想推动的**「知识共产」（Knowledge Commons）**：

- **知识属于每一个人。** 它不该因为出身、学校、钱包的厚薄被分成三六九等——山区的学生和顶尖实验室的研究者，应当有同等的权利去理解同一个概念。
- **知识应当可复制、可带走、可传播。** 保存知识最好的方式，是让它拥有无数份副本，分散在每一个愿意保存它的人手里。
- **知识的价值在于流动，而不是被圈起来收费。** 一个概念被更多人看懂、用上、再讲给下一个人听，才是它真正的生命力。
- **人人都可以是知识的共同创作者与维护者。** 不是只有专家、出版社或平台才有资格整理与传播知识。

安娜档案馆想做的，是把已经存在的书「存下来」；我们想做的，是把难懂的概念「讲明白」，并且让这份讲法**合法、开放、可自由复制**——每个实验都是单个 HTML 文件，CC BY-NC 4.0 许可（署名、非商业），双击即开、离线可用，可以随手发给同学、贴进群里、放进课件：不用注册，不用付费，也不会因为某个网站被关掉而消失，因为它早已在每一个打开过它的人手里。

> **知识不该被锁起来。多一个人看懂，就多一个人拥有。**

---

## 使用方式

### 在线体验

**<https://goolw374-arch.github.io/html-concept-labs/>**

打开首页，按卡片进入各个实验即可；5 个凸性微实验的页脚可以一路点「下一站」，各实验之间可互相跳转。

### 本地运行

- 双击任意 `.html` 即可打开。
- 5 个凸性实验与简版梯度迭代法完全离线；两个综合实验室需联网加载 three.js 0.160.0（jsDelivr）与 Noto 字体（miaoda CDN），网络不可达时页面会提示刷新重试。

---

<a id="more"></a>

## 更多内容

- 📖 **[这是什么](docs/zh/about.md)** — 为什么做这个项目：四个「没画面」的困惑与三点信念
- 📂 **[当前收录与仓库结构](docs/zh/layout.md)** — 8 个凸优化实验、主题目录与完整仓库结构
- 🤝 **[参与共建](CONTRIBUTING.md)** — 你可以怎么帮、贡献新实验四步提交、收录标准（自检清单）、维护者
- 💡 **[概念愿望单](docs/zh/wishlist.md)** — 任何领域的概念都可以认领或补充
- ❓ **[常见问题](docs/zh/faq.md)** — 不会前端能做吗、必须用 three.js 吗、能放进课堂吗……
- 📜 **[许可证](docs/zh/license.md)** — CC BY-NC 4.0（署名、非商业）
- 🙏 **[贡献者与致谢](CONTRIBUTING.md#credits)**
