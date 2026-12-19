# 安全策略 · Security Policy

## 支持范围 / Supported versions

本项目是纯静态站点（无后端、无登录、无用户数据），仅维护 `main` 分支上的最新代码。

| 版本 | 是否支持 |
|---|---|
| `main` 分支最新提交 | ✅ |
| 历史提交 / fork | ❌ 不单独维护 |

## 报告安全问题 / Reporting a vulnerability

请**不要**通过公开的 Issue、Discussion 或 Pull Request 报告安全漏洞。

请使用 GitHub 的「私密漏洞报告」功能提交：

👉 https://github.com/goolw374-arch/html-concept-labs/security/advisories/new

报告中请尽量包含：问题类型、受影响的文件或页面、复现步骤（或 PoC）、可能的后果，以及你希望如何署名。

收到报告后，我会在 3 个工作日内确认，并在私密通道里同步处理计划。

## 安全边界 / Scope

本项目由一组独立的单文件 HTML 演示和一个静态首页 `index.html` 组成，通过 GitHub Pages 提供在线访问。以下问题在受理范围内：

- 实验页面或 `index.html` 中的脚本注入、XSS、恶意跳转或伪造表单；
- 贡献的 HTML 中隐藏恶意代码、钓鱼内容或危害访问者的资源；
- 外部 CDN 依赖被篡改或存在已知高危漏洞（如 three.js、Noto 字体）；
- 仓库中意外泄露的凭证、密钥或隐私信息。

以下情况通常不属于本安全策略的处理范围：

- 上游依赖库本身的漏洞：请优先向对应上游项目报告；
- 纯粹的样式、兼容性或功能 Bug：请改用 Issue 或 PR 反馈；
- 与本仓库无关的仿冒站点、钓鱼或社会工程。

## 处理方式 / What to expect

- 确认收到报告后，会在 GitHub 私密安全公告（Security Advisory）中与你沟通；
- 修复发布后，如你同意，会在此处或项目致谢中署名；
- 在修复发布之前，请不要公开漏洞细节。

---

# Security Policy (English)

## Supported versions

This is a static-only site (no backend, no login, no user data). Only the latest commit on the `main` branch is supported.

## Reporting a vulnerability

Please **do not** report security issues through public Issues, Discussions, or Pull Requests. Use GitHub's private vulnerability reporting:

https://github.com/goolw374-arch/html-concept-labs/security/advisories/new

Please include the issue type, affected files or pages, reproduction steps (or a PoC), potential impact, and how you would like to be credited. I will acknowledge your report within 3 business days and share a remediation plan in the private thread.

## Scope

The project is a set of standalone single-file HTML demos plus a static `index.html`, served via GitHub Pages. In scope:

- script injection, XSS, malicious redirects, or fake forms in lab pages or `index.html`;
- hidden malicious code, phishing content, or harmful resources in contributed HTML;
- tampered or vulnerable external CDN dependencies (e.g. three.js, Noto fonts);
- leaked credentials, secrets, or private information in the repository.

Out of scope: vulnerabilities in upstream libraries (please report them upstream), ordinary styling/compatibility/feature bugs (use Issues or PRs), and unrelated phishing or social engineering.

## What to expect

- After acknowledgement, communication happens in the GitHub Security Advisory thread;
- Once a fix ships, you will be credited here or in the acknowledgements if you wish;
- Please keep details private until a fix is released.