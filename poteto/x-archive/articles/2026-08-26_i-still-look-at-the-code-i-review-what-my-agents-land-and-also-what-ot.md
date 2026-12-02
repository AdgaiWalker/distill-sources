# i still look at the code! i review what my agents land, and also what other engineers on my team are merging and i try to be observant about where the code smells are. then i either refactor the code to eliminate the problem entirely or i add lints to prevent it from happening. this is where i always have my agents working 24/7 just silently observing and improving the codebase continuously. over time it means that landing code becomes very safe as long as CI passes. reading the code gives you a ton of insights and it gives me a lot of ideas about things to improve, which is why i'm able to ship so much.

- 类型：长帖
- 链接：https://x.com/poteto/status/2092512896408592713
- 时间：2026-08-26 15:22 北京时间（原文 UTC 2026-08-26T07:22:06.000Z）
- 数据：赞 17 · 转帖 1 · 回复 0 · 引用 1 · 书签 8 · 曝光 1929
- 是否有全文：是（note_tweet）
- 帖子 ID：2092512896408592713

## 正文

i still look at the code! i review what my agents land, and also what other engineers on my team are merging and i try to be observant about where the code smells are. then i either refactor the code to eliminate the problem entirely or i add lints to prevent it from happening. this is where i always have my agents working 24/7 just silently observing and improving the codebase continuously. over time it means that landing code becomes very safe as long as CI passes. reading the code gives you a ton of insights and it gives me a lot of ideas about things to improve, which is why i'm able to ship so much.

for architecture (eg in grok @bot's code), i started by looking at what we had built in our first prototype and then reflecting on the cursor codebase and seeing where agents most commonly tripped up. what were the causes of perf problems or regressions? what made the code difficult to understand and maintain? it took a bit of reflection (with the help of an agent of course) to come up with the design principles that went into Dune, our client framework for grok bot. i actually wrote Dune with a "readme driven design" approach using /technical-writing from pstack, where i had my agent come up with a tutorial and guide on how to write a Dune app, and that was really useful in understanding what the hell my agent was saying
