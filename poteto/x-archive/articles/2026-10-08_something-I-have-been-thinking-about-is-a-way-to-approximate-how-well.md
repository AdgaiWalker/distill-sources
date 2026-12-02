# something I have been thinking about is a way to approximate how well you’ve setup your codebase for agents. think of it as a thought experiment and rough heuristic, not a real number that can be compared

- 类型：长帖
- 链接：https://x.com/poteto/status/2107913381751730352
- 时间：2026-10-08 03:18 北京时间（原文 UTC 2026-10-07T19:18:08.000Z）
- 数据：赞 1753 · 转帖 46 · 回复 171 · 引用 25 · 书签 949 · 曝光 105548
- 是否有全文：是（note_tweet）
- 帖子 ID：2107913381751730352

## 正文

something I have been thinking about is a way to approximate how well you’ve setup your codebase for agents. think of it as a thought experiment and rough heuristic, not a real number that can be compared

it’s not a fully formed idea yet, but i think there’s something to the idea of “time to (fully automated, hands off) rewrite” or ttr

as a thought experiment, lets say you decided to rewrite your code in a different language/framework/architecture. how long would it take a single engineer to do it?
 
the number itself isn’t that important, but it leads you to more questions that can help you directionally figure out how to make your codebase more legible and productive for agents. 

for example, maybe you think your ttr is high because you wouldn’t trust the final result - because your agents don’t have a way to verify their work and convince you that their output is identical in user visible behavior to the original. well, that inability is likely also a problem today and slows you and your agents down 

there’s also a more subtle question of the quality of the rewrite that would be produced. is perf better, the same, or regressed? is the code easy to delete and extend? and how much do you trust the rewritten version to be able to maintain its quality over time as PRs start flowing into it?

what do you think?
