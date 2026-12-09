# 如果你在使用任何Agent，请无脑安装Ego-Lite浏览器+CUA！

- 类型：长帖
- 链接：https://x.com/gengdaJ/status/2129404586700230959
- 时间：2026-12-06 10:36 北京时间（原文 UTC 2026-12-06T02:36:30.000Z）
- 数据：赞 1032 · 转帖 143 · 回复 57 · 引用 6 · 书签 1864 · 曝光 90950
- 是否有全文：是（note_tweet）
- 帖子 ID：2129404586700230959

## 正文

如果你在使用任何Agent，请无脑安装Ego-Lite浏览器+CUA！

这两个东西组合起来，提升的效率十倍不止！！！我已经把Codex的LCU和Vercel的Agent-Desktop打入冷宫了。

这两玩意儿到底变态在哪？😱

一、Ego-Lite
Ego-Lite是一个给Agent操作的浏览器。后台工作不抢鼠标，人也能随时介入。最恐怖在于它的“Space”功能。理论上来说内存够大就可以无限开Space，可以是一个Profile，也可以是一个Profile并行开的多个窗口。

举个例子。假设你有五个Chrome账号，你既可以选择每一个Chrome账号开一个Space（总共5个），也可以选择一个Chrome账号的五个窗口同时开五个Space（总共25个）。

Ego-Lite更炸裂的是——能在后台并行操控多个spaces！我让它去帮我把8个谷歌账号的cloudflare同时完成注册，实测自动完成！没有任何人工介入，也不影响我在前台做别的工作！

唯一需要注意的一点⚠️一个Space一次性最多开8个窗口，让Agent在同一个Space进行复杂工作的时候，记得让它合理规划窗口使用。

二、CUA 
然后CUA 专门来兜底和补足桌面端应用的自动化操作，他能在后台并发多个虚拟光标操作整台电脑——Ego-Lite兜底、剪映AE等原生App、iPhone镜像等。

特别是操作iPhone镜像这块，本来的 CUA 可能还没有Codex开Computer Use的 terra6.1fast 快，但是用了土豆姐的提示词“加快100倍”之后，Carbon真的给我快了有10倍（用上terra6.1fast估计真能到100，模型思考占了很长时间）。。。

然后你就能用iPhone镜像非常丝滑得切换Apple ID了，以后别再傻乎乎自己切换多个Apple账号，取消Claude订阅了，别问我是怎么猜到的😅。。。

三、我的Agent底层操作框架
加入了Ego-Lite浏览器和CUA 之后，我的整个操作系统的底层框架也就构建完成了，现在效率真的是起飞——

优先原生接口和CLI，然后ego-Lite后台并发，CUA操作桌面端软件，LCU进行兜底。同时加入应用互斥锁和抢鼠标等强制操作。

这一套系统让你提效十倍，我真没开玩笑，你甚至能把银行卡密码和所有账号密码告诉你的Agent，那你提升百倍效率我也不意外了🤣

然后，老规矩吧，直接开源给大家。

GitHub仓库地址：https://t.co/uhA30iSmKk

Ego-Lite浏览器：https://t.co/jzSNBvmAXy

CUA开源仓库：https://t.co/HsvzJssFw2
