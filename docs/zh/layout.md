# 当前收录与仓库结构

目前收录 **凸优化（最优化方法）** 主题，共 **8 个交互实验**：5 站凸性微实验（凸集 → 凸函数 → 三维上图集 → 下水平集 → 凸集性质）、2 个 2D/3D 综合实验室（几何实验室、梯度下降实验室），以及 1 个零依赖的梯度迭代法简版。

**完整清单、操作说明与推荐学习路线不在本页展开**，请进入主题文件夹查看：

- [**convex-optimization/**](../../convex-optimization/) —— 凸优化主题文件夹（GitHub 会自动展示其中的 README）
- [凸优化篇详细说明 · convex-optimization/README.md](../../convex-optimization/README.md)

## 仓库结构

```
html-concept-labs/
├── index.html                        展示首页（GitHub Pages 入口，卡片直达全部实验）
├── README.md                         本说明（简体中文主版本）
├── README.en.md                      英文版 · English
├── README.ja.md                      日本語版
├── README.de.md                      Deutsch
├── README.fr.md                      Français
├── LICENSE                           CC BY-NC 4.0 许可证
├── CONTRIBUTING.md                   参与共建指南（简体中文主版本）
├── CONTRIBUTING.en.md / .ja.md / .de.md / .fr.md   各语言版本
├── docs/                             扩展文档（按语言分目录：这是什么 · 愿景 · 仓库结构 · 概念愿望单 · 常见问题 · 许可证）
├── .nojekyll                         跳过 Jekyll 构建，原样发布静态文件
├── assets/
│   ├── demo.gif                      README / 首页首屏演示动图
│   ├── annas-archive-farewell.jpg    安娜档案馆告别公告截图（愿景章节配图）
│   ├── zlibrary-tribute.jpg          Z-Library 纪念安娜档案馆首页图（愿景章节配图）
│   ├── anna-never-dies.jpg         README 愿景章节配图：安娜档案馆「Anna never dies, anyone can be Anna.」
│   └── social-preview.png            社交分享封面图（1280×640）
├── .github/
│   ├── ISSUE_TEMPLATE/               Issue 表单：概念点子 / 纠错 / 新实验认领
│   └── PULL_REQUEST_TEMPLATE.md      PR 自检清单
└── convex-optimization/              主题：凸优化（最优化方法）
    ├── README.md                     本主题详细说明与收录清单
    ├── 凸性实验/
    │   ├── 01-凸集.html
    │   ├── 02-凸函数.html
    │   ├── 03-三维上图集.html
    │   ├── 04-下水平集.html
    │   └── 05-凸集性质.html
    ├── 凸集与凸函数实验室.html
    ├── 梯度下降实验室.html
    └── 梯度迭代法.html
```

**约定**：根目录下一个文件夹 = 一个主题（凸优化篇是 `convex-optimization/`，下一批可能是 `physics/`、`computer-science/`……）；主题内可再分系列子文件夹，主题的详细收录清单写在该文件夹自己的 `README.md` 里（如 [`convex-optimization/README.md`](../../convex-optimization/README.md)）。**新增主题不需要改任何配置**，push 后 GitHub Pages 自动发布，只需在 `index.html` 与根 README 各加一行入口，并在主题文件夹里补齐 `README.md`。


---

[← 返回 README](../../README.md)
