# the most effective strategy is refactoring imo. for example, we used to have issues with agents accidentally importing code that should run on electron's main thread into the renderer thread, which caused frame drops/long tasks. in Grok @Bot's codebase, we have dependency graph analysis and CI failures if you do this.

- 类型：长帖
- 链接：https://x.com/poteto/status/2090203111243817108
- 时间：2026-08-20 06:23 北京时间（原文 UTC 2026-08-19T22:23:50.000Z）
- 数据：赞 0 · 转帖 0 · 回复 3 · 引用 0 · 书签 0 · 曝光 348
- 是否有全文：是（note_tweet）
- 帖子 ID：2090203111243817108

## 正文

the most effective strategy is refactoring imo. for example, we used to have issues with agents accidentally importing code that should run on electron's main thread into the renderer thread, which caused frame drops/long tasks. in Grok @Bot's codebase, we have dependency graph analysis and CI failures if you do this.

our folder structure is also very conventionally named and organized, so it's obvious where code should go
