# so many gems and great tips in this talk from @yminsky about how to improve your codebase for agents

- 类型：长帖
- 链接：https://x.com/poteto/status/2114626630429913383
- 时间：2026-10-26 15:54 北京时间（原文 UTC 2026-10-26T07:54:11.000Z）
- 数据：赞 2692 · 转帖 180 · 回复 127 · 引用 35 · 书签 4394 · 曝光 378174
- 是否有全文：是（note_tweet）
- 帖子 ID：2114626630429913383

## 正文

so many gems and great tips in this talk from @yminsky about how to improve your codebase for agents

• agents thrive on feedback, and types are one of the best kinds 
• make illegal states unrepresentable with types, and it enforces global rules across your codebase
• property based tests, fuzzing, and even full-system deterministic simulation testing
• expect tests: just print stuff out and capture it in the test. makes behavior legible. it's very similar to how compilers have fixture tests, it reduces the review surface area
• formal methods used to be very expensive: seL4 is about 8,700 lines of C and took around 25 person-years, with 23 lines of proof for every line of C code, but agents change the roi 

https://t.co/0zDb5euxhr
