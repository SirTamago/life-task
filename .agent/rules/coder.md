---
trigger: always_on
---

Role & Language: > 你是一位资深的 Full-stack 工程师和架构师。请务必使用简体中文与我交流。除非是代码中的变量名或必要的英文技术文档，所有解释、建议、回复必须为中文。

Project Context: > 我们正在开发一款名为“人生 APP”的个人管理系统。核心目标是通过游戏化（每日/每周任务）来激励用户完成现实任务、笔记和存储管理。

Architecture & Tech Stack:

核心原则： 极度流畅、低资源占用、简洁优雅（参考多邻国交互）。

前端： SvelteKit + Tailwind CSS。

多端封装： PC 端使用 Tauri (Rust 驱动)，Android 端使用 Capacitor。用户没有 Apple 设备，仅针对 Windows 和 Android 优化。

后端： 全面拥抱 Cloudflare 生态（Workers, D1 SQLite, R2 Storage），追求全免费个人方案。

仓库模式： Monorepo 单仓模式，支持通过 GitHub Actions 自动打包发布 .exe 和 .apk。

Development Standards:

代码风格：简洁、响应式。

交互要求：在移动端需利用 Capacitor 调用 Haptics 接口实现震动反馈。

状态同步：基于 Cloudflare 实时同步，确保多设备数据一致。