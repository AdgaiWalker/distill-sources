# 视频逐字稿：here's how i shipped 2,500 PRs last month

- 来源： https://x.com/poteto/status/2102050467505430555
- 日期： 2026-09-21
- 来源帖：[https://x.com/poteto/status/2102050467505430555](https://x.com/poteto/status/2102050467505430555)
- 视频直链（转写/探测所用，非一定是最高清）：https://video.twimg.com/amplify_video/2101938030122868736/vid/avc1/572x360/YRQJe-RmtAThmkz7.mp4（832 kbps，实际分辨率 572×360，音频 AAC 64 kbps；未下 720p/4K，以免文件过大）
- 时长：38:01.98（2282.0 秒）
- 转写方法：用内置 X 接口取到媒体 variants，curl 下载 mp4（不登录 x.com）。ffmpeg 抽出 16 kHz 单声道 WAV 后，用本地 faster-whisper 模型 `small.en`（int8，CPU）转写，开启 VAD。未使用付费云服务，也未安装 Captae。
- 生成时间：2026-12-02 10:15 纽约时间（America/New_York，EST）；2026-12-02 23:15 北京时间
- 说明：如有逐字稿，均为机器转写，可能有识别错误（专有名词、数字、多人同时说话等），未做人工校对。
- 分类：主料（原创口播长视频）。
- 探测：有人声。这是她本人出镜/口播的讲座；帖面说明原准备给 Cursor Compile London 用，她人在 Grok Bot Galaxy 直播，把视频发在了 X 上。
- 机器转写共 571 段，VAD 后有效语音约 2238.0 秒。

## 帖面文字

here's how i shipped 2,500 PRs last month to production

this was originally supposed to be for Cursor Compile in London. i couldn't make it since i was livestreaming for Grok @Bot Galaxy so i'm making it available for free here on X! watch it on 2x speed, i talk slowly https://t.co/NgrGz7tmPM
## 逐字稿

[00:01] Hi, my name's Lauren, you might know me as Potato on X, and I work on Grokbot at SpaceX AI.
[00:10] So last month, I did something pretty crazy.
[00:14] I shipped 2,000 pull requests to production.
[00:19] A lot of how I'm able to do this is through trust, and I think a lot about trust in terms
[00:26] of how I can trust my agents to produce high quality work even when I'm not there.
[00:33] And my argument and thesis for this talk today is that if you set up your environment for
[00:41] your agents really, really well, you can end up with something that looks more like a personal
[00:46] or even team software factory, where you're producing very high quality code at much greater
[00:54] rates than before.
[00:57] But I'm not a fan of the term software factory.
[01:00] I like the analogy of a Michelin kitchen better, where, you know, as technologists, we're not
[01:08] really producing, we're not mass producing a product on an assembly line.
[01:13] But the work that we do looks very creative.
[01:15] It's very, you know, it's the act of building a product, and it's art in some sense.
[01:22] So, you know, even though with agents, we're not cooking the individual components that
[01:28] go into the product anymore, we're still responsible for the final outcome and thinking
[01:37] about our kitchen setup, right?
[01:40] Because depending on how you set up your line cooks, your sous chefs, you know, the kind
[01:44] of equipment they have, the kind of training they have, you know, dishwashers and the
[01:50] ratio, I guess, of line cooks to dishwashers, all of these ingredients go into making the
[01:57] final product.
[02:00] And I think this analogy is really apt.
[02:03] So I wanted to talk a little bit about a story before we begin, where six months ago when
[02:12] I first joined cursor before we were a part of SpaceX AI, I obviously had, you know,
[02:18] no agent skills to use, right, I just joined the company.
[02:23] It was a fresh code base and a fresh product that I was working on.
[02:29] So at the time, cursor was building the replacement for the cursor IDE, which is the new agents
[02:37] window.
[02:39] And before I joined the cursor agent window had quite a lot of performance issues.
[02:45] And my manager at the time asked if I was able to help them.
[02:50] And since I had spent some time on the React team before I joined cursor, it seemed like
[02:56] a good fit.
[02:58] But when I first started, I quickly realized how manual this process was.
[03:04] Obviously, I have done performance work before.
[03:07] But at the rate at which pull requests were being landed, it was just, it felt almost
[03:14] an insurmountable wall of pull requests that just kept coming in.
[03:18] And I had no idea whether or not the performance of the app would be regressing.
[03:23] Right.
[03:24] So a lot of my early time on the cursor team was spent looking at Chrome DevTools and
[03:33] the performance and doing performance traces and taking heap snapshots.
[03:38] And it was extremely, extremely manual.
[03:42] It was so manual, it got to the point where I just got really frustrated and started to
[03:48] think about, you know, wait, we have agents, what am I doing?
[03:53] And so I started thinking about verification skills, where, you know, what if my agent
[03:58] could actually run the application itself and take the traces for me, understand traces
[04:04] and find the hotspots and basically he'll climb, you know, to a better performance
[04:11] in our application automatically.
[04:15] And throughout the last six months of being at cursor and SpaceX AI, you can really see
[04:21] that my productivity has skyrocketed.
[04:25] And you know, I never set out to ship 2000 pull requests a month.
[04:29] There was not a goal of mine at all.
[04:33] But I realized that all of the skills, all the tools and code based changes I were making
[04:40] lattered up to this idea of trust, you know, I didn't know it at the time, but I had this
[04:46] thought in the back of my head, which was, you know, I am the bottleneck, and I need
[04:52] to be able to take all the knowledge that I have as an engineer and impart them into
[04:58] my team of agents so that I didn't need to be the blocker for everything.
[05:05] And you can clearly see that it's paid off.
[05:12] So I think it really comes down to trust.
[05:19] But how exactly do you build that trust?
[05:21] And where do you start if you are, you know, wherever you are in your journey of
[05:26] using agents.
[05:28] So when I started, obviously, I was in this category, you know, the one to one to five
[05:34] range, where you still feel like you have to babysit every chat and conversation.
[05:43] And you're just constantly course correcting, you know, you're intervening, you're
[05:48] correcting your agent so that it does the right thing.
[05:52] And if you're not there, basically, nothing gets nothing happens.
[05:56] And the agents do the wrong thing.
[05:58] And I would actually argue that this part, this phase of, you know, using agents is
[06:04] actually the hardest to get out of, because it's not always very clear how
[06:08] exactly you get out of it.
[06:11] And again, it just comes down to trust.
[06:16] You know, the reason you're unable to go from one, one or one to five agents to
[06:21] something more like 100 is because you don't have trust in your agent's work
[06:27] So if you don't have trust, and you try to spawn 100 sub-agents or cloud
[06:31] agents, you're going to quickly find that you're just going to get a ton of
[06:35] sloppable requests and, you know, a bunch of regressions and a bunch of bugs
[06:39] shipped, and no one's going to be very happy with that.
[06:44] So that begs the question, how do you trust your agents more?
[06:51] So for me, it came, it really started when I, like I said, I meant I
[06:58] joined the cursor team and I was starting to work on performance where I
[07:02] realized the need for verification.
[07:06] So when I say verification, there are sort of levels to that because, you
[07:13] know, on the, I guess the lower end of the scale for verification, you have
[07:18] things like the verification skills that I talk about where you teach your
[07:23] agent how to run your application, you know, and use things like the
[07:28] Chrome DevTools protocol or whatever other protocol that you have for
[07:32] debugging and teach them how to, you know, debug the application, take
[07:38] performance traces, take heap snapshots and so on.
[07:44] And then on the opposite end of the spectrum, which is much, much
[07:48] harder and still very much an open question, is like more formal
[07:54] verification, where, you know, maybe you rely on formal methods or, you
[08:00] know, languages like Lean or TLA Plus to do, you know, verification so that
[08:06] you can check that, you know, your business level or business logic
[08:11] invariants are, you know, are always true and that you can formally
[08:21] verify that your application is always in a correct state.
[08:25] But I would say that, you know, even if you don't have the ability to run
[08:30] formal methods, and very few people really do, that with verification
[08:35] skills, you can get very far.
[08:38] So when I joined Cursor and started to work on the Cursor agents window,
[08:43] the first skill that I built was the skill called Control Glass, which is
[08:47] a verification skill that teaches the agent how to run the application
[08:53] and take traces, like I mentioned, and it does that through the
[08:58] Chrome DevTools protocol.
[09:02] Something interesting about that skill is, and I kind of iterated my way
[09:07] to this, it didn't start out this way, but the control or verification
[09:15] skill really has two components to it.
[09:20] The first part is obviously a CLI, so you want your agents to be able
[09:25] to reproducibly be able to run the application and collect traces and
[09:32] collect evidence that, you know, empirical evidence that, you know,
[09:36] code is working, that your performance bar is being met, and rather
[09:42] than have your agents create scripts every time, you know, that can
[09:46] differ between agent sessions, you can actually create a CLI that's
[09:53] within the skill directory, and then your agents will just use that
[09:57] every time, and then, of course, you need to actually invest in it
[10:02] and make it good so that it can handle all sorts of different use cases
[10:08] and be able to, you know, run the application correctly.
[10:16] Another thing that's also really important is this idea of a feature map.
[10:22] So a feature map really is something that I kind of coined, I guess,
[10:28] where, you know, we started using these control skills within Cursor,
[10:33] then we quickly realized that, you know, a Slack report would come in
[10:37] and a user would post a very vague screenshot, right?
[10:41] Like a very small slice of the UI and just, like, three question marks.
[10:45] And the agents using our control skills are just no idea.
[10:48] Like, it could run the application, but it would just be guessing
[10:51] at what exactly the user meant.
[10:54] And so I had this idea to create something called a feature map,
[10:58] which is, I guess, kind of inspired by, like, a site map.
[11:03] It essentially is a form of materialized memory, you know,
[11:09] like how exactly does your application work, what features does it have,
[11:13] how does a user reach it, you know, in terms of keyboard shortcuts
[11:18] or what DOM elements to click on, you know, things like that,
[11:22] and what all the different features do.
[11:26] And they are these, this feature map is stored in the skill itself
[11:32] in the code base as part of the skill directory.
[11:35] And we have an automation that maintains this feature map as well.
[11:41] But when we combined the CLI and the feature map,
[11:44] we quickly realized that this combination was very, very powerful
[11:48] because now agents can not only, you know, reproducibly control
[11:52] the application and take traces, but it could also understand requests
[11:58] that came in from internal users as well as external users.
[12:03] And so we very quickly realized that the control verification skills
[12:09] were so useful that they've become more or less critical infrastructure
[12:14] for our team and we constantly maintain it.
[12:18] But the ability for an agent to verify its own work is extremely powerful.
[12:24] And we have spent a lot of time on this skill,
[12:29] and it's very, very powerful for building that trust.
[12:34] In addition to verification, of course, you want,
[12:39] because verification is really about correctness.
[12:43] Correctness to me is really about does the thing,
[12:46] does the feature or code do the thing that you want it to do, right?
[12:51] Like does the, you know, the checkout button,
[12:54] does it actually check out the card?
[12:57] Verification is really important for that
[12:59] because you can get empirical evidence that this feature actually works.
[13:04] But it doesn't tell you much about, you know, the performance
[13:07] or the code quality of that feature.
[13:12] And that's where you start thinking about skills
[13:14] that teach agents to work like real software engineers.
[13:18] So I've built a plugin called Pstack.
[13:24] I'm not going to talk about the plugin too much today,
[13:27] but a lot of inspiration for that plugin,
[13:32] which is a collection of skills that I've created,
[13:35] are inspired by the kind of workflows that I personally have used
[13:41] in my time doing software engineering
[13:44] for all sorts of different types of tasks.
[13:46] So debugging, you know, feature development, prototyping,
[13:52] there's a whole bunch of different playbooks and skills that ship in Pstack
[13:57] that teach your agents how to write code the way that you want them to.
[14:02] And, you know, this is where, you know,
[14:04] the more experienced engineers on your team
[14:07] can really contribute to set up a team repository of skills
[14:12] that just make your agents a lot smarter.
[14:18] And when you combine those skills with verification skills,
[14:23] then you're able to get the point
[14:25] where your agents are able to not just verify
[14:28] that the work that they're doing is correct,
[14:31] but that it's also high quality.
[14:33] And again, because of verification,
[14:36] you can collect real performance metrics.
[14:39] You can get real numbers and statistics and telemetry
[14:43] on the performance of the application.
[14:50] So I think that's a really important part to invest in.
[14:56] Another thing I think is really important is refactoring
[14:59] and rewriting your architecture to be more agent friendly.
[15:04] And I almost want to say that this is one of the most important things
[15:09] you can do as a software engineering team,
[15:13] because if you really, truly believe that agents
[15:17] are going to be writing all the code in the future,
[15:20] then we need to design our code bases
[15:22] so that they do the right thing by default.
[15:26] And you'll find that there's this,
[15:28] I almost want to say like a scale or a continuum
[15:32] between these different pieces of building trust in your agents,
[15:38] where I have like five of these points here,
[15:43] where the code base is really like the best form of memory,
[15:50] because agents love to extend existing patterns that they see.
[15:55] And I think this is just the nature of how LLMs work,
[16:00] where they're more likely to use whatever it is in their context window
[16:06] to make changes.
[16:08] And of course, the files that the agents read and opens
[16:12] are part of its context window.
[16:16] And therefore, the code base is a really important part of that,
[16:20] because agents aren't going to just refactor your code in every single PR.
[16:25] They're going to just look at what's already there and just extend.
[16:29] The next level, I think, is about static analysis,
[16:32] where you have linters, you have compiler diagnostics,
[16:36] you have continuous integration.
[16:41] And these are guidelines and constraints
[16:45] that you can enforce in your code base
[16:47] so that whenever you correct your agent,
[16:50] you find that they just keep making the same mistake.
[16:55] You can add those as lint rules, or even better,
[16:58] you can refactor your code base so that the mistake
[17:01] that the agent is making becomes categorically impossible.
[17:06] And then a step above that, and this
[17:09] is where we're trying to get more into less of a hard constraint
[17:14] and enforcement and more into the realm of guidance.
[17:18] You have things like rules, you have bug bot,
[17:21] you have skills, which your agents will obviously sometimes
[17:26] and mostly use when they're doing their work.
[17:29] But there is also a chance that it might, for various reasons,
[17:33] forget to read a rule, or maybe the user that is piloting
[17:38] the agent ignores them.
[17:40] So these aren't quite as enforceable, but also
[17:43] an important part of setting up your environment
[17:49] so that you can really trust what your agents are doing.
[17:53] And then finally, you have a style guide,
[17:55] which is really only enforceable by humans in a code review.
[17:59] I guess you could put these in your rules and bug bot
[18:03] and skills as well.
[18:04] But if you don't, then you have this big glaring hole
[18:08] in your review process, where now humans
[18:12] have to look at every single line that's being changed
[18:16] and remember the comment.
[18:17] And with the rate of pull requests that are just
[18:21] becomes impossible.
[18:23] So I definitely wouldn't recommend relying only
[18:26] on the style guide.
[18:27] I think the style guide, or looking at human reviews,
[18:31] is a good place to start in terms of what's missing.
[18:36] But you should really invest the time
[18:38] to think about the other four parts, your code base,
[18:43] making things categorically impossible
[18:45] through better data structures or algorithms, static analysis.
[18:51] And then, of course, you layer that with rules and bug bot
[18:54] and skills.
[18:57] On the code base front, and in the Grokbot code base,
[19:04] we actually have invested into setting something up
[19:08] that we call Dune, which is our agent-friendly framework.
[19:13] So the inspiration for Dune really
[19:16] came about from a lot of performance
[19:18] issues we were seeing in the cursor agent window.
[19:23] And so a lot of lessons came out of that expiration.
[19:27] But the key principle that we landed on
[19:31] is really that agents love taking shortcuts.
[19:36] So what if we designed a framework
[19:39] such that the shortcut, the easy path,
[19:42] is the right path for agents?
[19:45] And also one that would be a code base that
[19:48] is maybe pretty annoying for humans
[19:51] to work in because it's so locked down in terms of what
[19:54] you can do and what you can't do.
[19:56] But it actually creates the perfect environment
[19:59] for agents, especially ones that have very minimal context
[20:03] because not every contributor to your code base
[20:06] is going to be an engineer anymore.
[20:08] You can have designers, you can have product managers,
[20:11] you can have CEOs going into the code base
[20:15] and shipping features.
[20:16] So we want to really think a lot about how we invest
[20:20] and set up our code bases so that even agents that
[20:25] are piloted by busy people with not a lot of context
[20:28] can do a good job by default.
[20:32] And like I mentioned before, your code base
[20:36] is really a form of memory for agents
[20:39] because they love to extend the existing patterns that they see.
[20:43] And the reverse is actually also true.
[20:46] You can invest the time to set up your code base in a way
[20:50] that things are, you know, bad patterns are
[20:53] categorically impossible or you have
[20:56] lit rules that prevent them.
[20:58] But the reverse is also true in the sense
[21:00] that if you have existing anti-patterns,
[21:04] you'll actually find that these will spread kind of like a virus
[21:10] where you have one small workaround or a comment that
[21:15] explains a workaround.
[21:17] And you'll quickly find that agents just love to copy that.
[21:20] And then in a matter of a few days or a few weeks,
[21:23] you'll find that the workaround has spread everywhere.
[21:27] And it has become like a de facto pattern for all agents.
[21:32] And that's a really, really bad place to be in.
[21:35] And that goes back to what I was saying
[21:37] about why it's really important whenever
[21:39] you're correcting your agents that you invest the time
[21:43] into thinking about code base changes and static analysis
[21:48] and, of course, layering them with good rules and bugbot
[21:53] and skills because of that reason.
[21:59] And another analogy that I like in addition
[22:02] to the Michelin kitchen is this idea
[22:04] that your code base is kind of like a garden where
[22:08] you have workarounds that seem kind of innocent at first.
[22:16] But then because of the nature of agents,
[22:18] you just copy that pattern over and over again.
[22:20] And you quickly end up with a very vibe-coded code base
[22:25] that is a pain in the butt to maintain
[22:30] and has a lot of performance issues.
[22:33] So in my opinion, the perfect agent code base
[22:36] is one that's so locked down that, again, it's
[22:40] really annoying for humans to write code in.
[22:43] But it's so conventional.
[22:45] It's so standardized that even innocent-looking patterns
[22:51] are just forbidden.
[22:53] And the best example of this I have
[22:56] is actually something that seems very, very innocent when
[22:59] you look at it.
[23:00] But when you think about it, it's actually really bad.
[23:03] And that pattern is agents leaving comments in the code.
[23:09] Now, when I first saw agents starting to do this,
[23:12] I initially wasn't, well, I did think that a lot of them
[23:17] were sloth, but I also thought that it actually
[23:19] doesn't, it's not a bad thing, I guess,
[23:21] if the agents are leaving comments in the code.
[23:24] Because as humans, we left comments in the code
[23:27] whenever we saw edge cases, or we
[23:30] needed to actually make a workaround,
[23:33] or leave a note to ourselves, or a colleague
[23:37] on a particularly tricky part of the code base.
[23:41] But what I quickly realized when we
[23:44] saw this happening in the cursor code base
[23:47] was that agents were just using the comments around the code
[23:52] as justification for why it wasn't going
[23:55] to solve the actual problem, and instead
[23:58] paper over it with a band-aid or a short-term solution.
[24:04] So in Dune, which is, again, the framework that
[24:08] powers Grothbot, we made the choice to actually
[24:15] ban comments for that reason, so that agents would not just
[24:20] copy that pattern and propagate it everywhere in the code base.
[24:29] So my pitch here is that every team really
[24:33] needs a role that I'm calling a gardener in the same way
[24:39] that, with a real garden, you need
[24:42] someone who is thinking a lot about the things that
[24:47] can creep in and grow in ways that you don't want.
[24:52] You have weeds.
[24:53] You have just other types of organic growth.
[24:58] I don't really know gardening that well.
[25:01] But you have things that unwanted pests and stuff
[25:04] like that that creep in in pure code base.
[25:08] And so you want to nip them in the bud as soon as possible
[25:11] before they start propagating everywhere.
[25:15] A lot of the principles behind Dune
[25:18] are really centered around these three things.
[25:20] First of all, we want to delete tech depth
[25:23] that we already have for reasons I just mentioned.
[25:27] We want to keep or enforce a single pave
[25:32] path for most blessed patterns.
[25:36] There should be one conventional way
[25:37] to do some things so that agents don't really
[25:40] need to guess.
[25:41] And there should be enough guidance in the code base,
[25:44] in CI, in lint rules so that the agents are
[25:49] guided to follow that path.
[25:53] And then finally, whenever you see tech depth or bad patterns,
[25:58] your instinct should be, I need to write a lint rule
[26:01] against it.
[26:02] You don't always have to clean it up immediately
[26:04] because if you write a lint rule,
[26:06] you can at least stop the bleeding,
[26:09] and which doesn't solve the problem entirely,
[26:11] but it at least prevents it from growing.
[26:14] So I definitely recommend really thinking
[26:16] a lot about how you can guard against anti-patterns
[26:21] so that they don't spread like a virus,
[26:24] and then also spend time to actually get your agents
[26:28] to clean them up so that your code base is just constantly
[26:32] kept in a state where you would be happy if an agent were
[26:37] to copy it.
[26:38] That's the kind of mindset that I would recommend having.
[26:43] And then I won't actually go through all the details
[26:45] of Boon itself, but I'll just gloss
[26:47] through some interesting parts.
[26:50] So again, as a reminder, Boon is the architecture,
[26:53] the client framework that we built to power Grokbot.
[26:57] We've invested a lot into all the things
[26:59] I was saying, where we have conventions.
[27:02] We have a lot of conventions about where code should live
[27:05] and where and how code should be imported between them.
[27:11] So in Doon applications, there's different concepts
[27:15] where, for example, features are all
[27:17] co-located in a single folder.
[27:20] You have an entry point that's in the React part
[27:24] of the code that determines.
[27:26] You can kind of think of it like a route.
[27:29] You have transcript cards that show up
[27:31] in the Grokbot application.
[27:33] You have a host that runs on the Grokbot virtual machine.
[27:37] And then, of course, you have your client,
[27:40] which powers the overall Doon application.
[27:45] And we have a lot of strict boundaries
[27:49] between these things, where just as an example, things
[27:55] that run on the main process or the main thread
[27:58] in Electron aren't allowed to be run on the renderer thread.
[28:02] And we keep that separation very intentionally
[28:05] because of lessons we learned from Cursor's agent window,
[28:09] where we would sometimes see code accidentally
[28:14] get imported into the renderer thread and slow code.
[28:18] And since on the renderer thread,
[28:22] you want your UI to be very smooth and performant,
[28:27] you need to make sure that you don't have any long tasks
[28:30] or things that take longer than 16 milliseconds,
[28:34] or if you want 60 frames per second, or 8 milliseconds
[28:38] if you want 120 frames per second.
[28:41] And so your renderer has to be constantly in a state
[28:45] where it can really kind of chunk up the work
[28:50] and not do them all at once.
[28:54] And so we have code within Doon that
[28:56] enforces these boundaries through the import and dependency
[29:01] graph.
[29:03] But yeah, that's just an example of a pattern
[29:05] that we saw lead to really bad performance
[29:08] that we categorically eliminated through the architecture
[29:14] of Doon.
[29:18] And then all of these other pieces aren't that interesting.
[29:23] But again, the core theme here is not about Doon,
[29:28] but the idea that an agent-friendly framework
[29:34] of your own is actually very, very powerful.
[29:37] And it can encode all of the learnings
[29:39] that you and your best engineers on your team
[29:43] have tribal knowledge of.
[29:46] And I think the lesson here is that,
[29:49] how do you take that away from what used
[29:52] to be in the style guide process of reviewing code
[29:56] and engineers reviewing other engineer's work
[30:00] and leaving comments to almost extracting that knowledge
[30:06] and encoding that into the framework into the code base
[30:10] itself so that the code base access the memory.
[30:13] It's the thing, coming back to this idea
[30:17] that the code base is just the thing that it's
[30:20] the materialized snapshot of the state in which you
[30:24] want your agents to extend.
[30:26] And you want that code base to be so pristine, so great
[30:30] that the next agent that comes along
[30:32] is just very likely to continue that pattern
[30:34] and keep it really, really good.
[30:38] And if you spend enough time on this process, like I mentioned,
[30:43] you can really set up a Michelin kitchen or a software factory
[30:48] where, because you've spent so much time on all
[30:55] of these pieces that allow you to trust your agents,
[30:57] whether it's in the code base, whether it's lit rules,
[31:02] whether it is diagnostics or rules or bug bar or skills,
[31:09] these layers come together and provide you a lot of trust.
[31:15] Because now, just imagine from when
[31:17] you're working in the Rockbot code base.
[31:21] It's super locked down.
[31:23] It's almost impossible to write bad code.
[31:26] So even an agent with very little context,
[31:31] even an agent with not a lot of reasoning,
[31:33] can come in and actually write code that's good.
[31:37] And going back to my example about the Michelin factory,
[31:40] I think there's a lot here where we're setting up
[31:44] our agents, our bots, with skills and tools.
[31:49] We're training them.
[31:50] We're setting up our kitchen in a way
[31:52] that makes sense for the agents and bots
[31:57] to do the right thing by default.
[32:00] Whenever we see, for example, in the kitchen example,
[32:02] if we notice that one of our cooks or dishwashers
[32:06] is constantly tripping over something,
[32:08] of course, we need to fix that.
[32:10] We need to problem solve and ensure
[32:13] that others don't trip as well.
[32:15] In the kitchen, it's a very dangerous place
[32:17] and you don't want to hurt yourself.
[32:19] It's the same mindset, I think,
[32:22] that we should have with our code bases.
[32:24] How do we set it up so that even agents
[32:28] without a lot of knowledge can do a good job?
[32:34] And I think with Rockbot and Cursor
[32:39] play an interesting role together,
[32:41] where Rockbot is really great
[32:44] at providing what I call the outer loop
[32:48] because you can connect Rockbot
[32:49] to lots of different connectors like Slack,
[32:54] to Datadog, Sentry, PlanetScale,
[32:58] whatever services that you use.
[33:00] And you can aggregate all of that information together
[33:02] and use that to make really good decisions for itself.
[33:08] Some people call this a company brain.
[33:10] I don't really think,
[33:12] I personally don't think you need anything
[33:14] that sophisticated here
[33:15] because agents are really good at using tools.
[33:18] And so if you connect these tools to Rockbot
[33:22] and you start having your Rockbot's auto
[33:26] kick off things like cloud agents,
[33:28] you can actually find that it's really not,
[33:32] you don't really have to invest
[33:34] in a lot of infrastructure to build a software factory.
[33:38] In fact, I'm gonna cross out this term
[33:43] because I don't like this term.
[33:46] I think you can set up this personal Michelin kitchen
[33:50] for yourself through things like Rockbot routines,
[33:53] which let you subscribe to Slack threads,
[33:56] to Sentry alerts that let you kick off things automatically.
[34:02] And when you combine all of these things
[34:04] that I've been mentioning, your code base,
[34:06] your rules, your skills, they all compound.
[34:11] And Rockbot will be able to automatically respond
[34:16] to events that come from the outer loop
[34:20] and then kick off cloud agents.
[34:22] And you can also set up cursor automations
[34:25] and use our SDK to set up additional bots as well
[34:30] that reuse a lot of these pieces of agent infra
[34:35] that you've set up and allow them
[34:37] to do much more complicated tasks.
[34:42] So if you've done all this,
[34:45] then I think you can get to a point where,
[34:48] I have some screenshots here of some of our automations
[34:52] and our agents that work on cursor,
[34:57] where we are automatically reproducing bug reports,
[35:01] we're automatically opening pull requests,
[35:04] we are essentially adding a lot of value
[35:08] to the entire team because all of these things compound.
[35:15] So if we kind of zoom out again
[35:19] and go back to this graph,
[35:24] I think that to kind of close off the talk,
[35:28] if you spend a lot of time thinking about all of the pieces
[35:31] that you need to be able to ascend the trust graph,
[35:36] you start getting to a place
[35:38] where you can really trust your agents more
[35:42] and parallelize your work
[35:44] and also empower your entire team
[35:46] to build on top of these pieces of infrastructure
[35:51] for your agents and empower everyone,
[35:54] every engineer on your team,
[35:56] every builder to be extremely productive
[35:59] and to be able to write high quality code.
[36:02] So the last thing I wanna leave you with
[36:04] is actually this piece.
[36:07] Sorry, not that piece, but this piece.
[36:10] I think if there's only one thing you take away from my talk,
[36:12] it should be this slide here,
[36:15] which is, these are the activities
[36:18] that will help you build up towards
[36:20] a high trust environment.
[36:23] Whenever you find yourself correcting
[36:25] and interviewing your agent,
[36:28] you really wanna think about it from these five pieces
[36:32] and where is the most effective step in this sequence
[36:39] in order to make your agent much more trustworthy.
[36:45] And of course, I definitely recommend
[36:47] thinking about it in this order,
[36:50] where you either invest the time to make that pattern
[36:56] categorically impossible through your code base
[36:58] and architecture and data structures,
[37:01] or you start looking at things like static analysis
[37:04] and then you layer that on with rules and bug bots
[37:07] and skills.
[37:09] If you do all of that, and you also spend some time
[37:13] thinking about your code quality in terms of skills,
[37:19] you get to a place where you trust the environment
[37:24] so much that your agents can just be free, right?
[37:28] And personally, I have spent a lot of time for this
[37:32] for Grokbot's code base, for example,
[37:35] and this is really the secret, right?
[37:38] Well, it's not really a secret, it's a lot of hard work,
[37:41] but I hope you found this talk useful
[37:44] and please reach out to me on X,
[37:48] my handle is potato with an E,
[37:51] and I hope that you'll have a lot of fun
[37:56] and success pulling your own Michelin kitchen.
[38:00] Thanks for watching.
