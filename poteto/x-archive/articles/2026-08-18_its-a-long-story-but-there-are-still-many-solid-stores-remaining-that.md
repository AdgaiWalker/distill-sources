# it's a long story, but there are still many solid stores remaining that we still use with React in Cursor, and we find many observer leaks and unexpected fan out. it's not the only cause of the perf problems of course, but that's why we're going to be refactoring the agents window to move to our new framework. Cursor is complex enough and the rate of PRs landing is so high that we are struggling without much constraints.

- 类型：长帖
- 链接：https://x.com/poteto/status/2089592031043879011
- 时间：2026-08-18 13:55 北京时间（原文 UTC 2026-08-18T05:55:37.000Z）
- 数据：赞 4 · 转帖 0 · 回复 6 · 引用 0 · 书签 3 · 曝光 2831
- 是否有全文：是（note_tweet）
- 帖子 ID：2089592031043879011

## 正文

it's a long story, but there are still many solid stores remaining that we still use with React in Cursor, and we find many observer leaks and unexpected fan out. it's not the only cause of the perf problems of course, but that's why we're going to be refactoring the agents window to move to our new framework. Cursor is complex enough and the rate of PRs landing is so high that we are struggling without much constraints. 

we had the benefit of starting from scratch for Grok @Bot and the React framework we built that now powers it encodes many of the lessons we learnt from issues in Cursor as hard constraints. you will find that it is incredibly smooth and performant. we have much more to do and will continue to invest in Cursor!
