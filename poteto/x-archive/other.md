# @poteto 本次抓取中与 Grok Bot 明显无关的帖

时间均为北京时间。这些是关键词或时间线检索时一并取到、但正文主要不是讲 Grok Bot 用法的帖（例如只谈 Grok 模型、Cursor/pstack 本身、个人生活或会议）。不编造、不改原文。相关帖见 `all.md`。

## 2017-05-27 15:27 北京时间 · 帖子 · 赞 177
- 链接：https://x.com/poteto/status/868368125041012736
- 是否有全文：是（post.text）

any sufficiently elaborate if statement is indistinguishable from human intelligence

## 2025-11-01 07:32 北京时间 · 长帖 · 赞 2200
- 链接：https://x.com/poteto/status/1984403065571848511
- 线程帖数：2

### 1. 2025-11-01 07:32 北京时间 · https://x.com/poteto/status/1984403065571848511

we don't have to live this way. senior engineers have the duty of building guardrails and teaching the next generation of programmers the practices that lead to high quality software. 

AIs may write most of the code, but you still decide what ships. we should never lose our taste for quality software.

i made this analogy a while back: everyone can cook at home but yet restaurants still exist. the floor is rising, but so is the ceiling. the best software will always be made by those who care.

### 2. 2026-11-16 11:18 北京时间 · https://x.com/poteto/status/2122167308189831388

i think you are reading too much into it. i was only commenting on the "new norm of low quality software engineering" bit. 

i got into programming in high school because i loved it. but it was always a means to an end to me - what i really loved was solving problems and shipping stuff that brings great value to others. whether i am the one typing it myself, or if my agent does is of no concern to me, and i think i just saw it earlier than most. 

if that makes me a bad programmer as you seem to imply, so be it! i would rather be known as someone who ships

## 2026-04-16 08:24 北京时间 · 帖子 · 赞 99
- 链接：https://x.com/poteto/status/2044572688807850322
- 是否有全文：是（post.text）

should i make potetostack?

## 2026-06-25 00:46 北京时间 · X Article · 赞 1340
- 链接：https://x.com/poteto/status/2069824386283319343
- 是否有全文：是（article.plain_text）

The best way to manage agents starts with a three minute egg.
Suppose you run several restaurants that serve breakfasts to big bursts of morning traffic. Every customer orders the same meal: an egg, toast, and coffee. They expect all three to arrive together, warm, at a predictable time, and with consistent quality. The egg takes the longest. Toast can burn while you wait. Coffee gets cold. A delay in one step holds up the whole plate. And of course, we need to make a profit.
Where would you start? What would you measure? How much work would you keep in flight? Where would you inspect quality?
This is the question Andy Grove opens with in High Output Management. He uses this imaginary breakfast factory to explain limiting steps, throughput, quality control, and managerial leverage. And these concepts are surprisingly useful for managing agents and building agent loops you can trust.
I’d done the IC → manager thing a few times before joining Cursor, and the skills and agents I’ve been building have grown out of treating agents like brilliant new hires with amnesia. What surprised me was just how similar managing a team of agents is to managing people. I kept coming back to the same questions: What’s the bottleneck? Which work can happen in parallel? Where should verification happen? Which bugs can reach our users? Where does my attention have the most leverage?
 
In my previous post, I wrote that the bottleneck with agents is verification. Since then, I've had these systems running constantly and have learned a lot more about what makes a loop dependable enough to leave alone.
The Limiting Step
On my second day at Cursor, I got a surprise DM from my manager:
“we need your help. glass (aka Agents Window) performance isn’t great, and you know a thing or two about React. want to help?”

“oh and btw, glass launches in a few days. good luck”
Well, shit. I didn’t know anything about the codebase, so how am I going to manage that? Was I about to speedrun getting fired?
I opened Chrome DevTools and immediately started looking. Cursor is an Electron app, so I could use tools I was already familiar with. But memory was already elevated enough that the app would sometimes hit Electron’s 4gb limit and crash before I could finish a trace. The crashes started piling up, and so did my dread. Asking agents wasn’t helpful either. They would just confidently state things and my BS meter kept going off.
I was faced with two options: keep brute forcing this by hand and resign myself to the permanent underclass, or figure out how to productively bring agents into the process.
Back in April 2025, when people still coded by hand, I started building a toy MCP for React Compiler. MCP ended up being the wrong medium, but the idea I had was that agents should get the same signals human engineers use to write good code: compiler diagnostics, lints, static analysis, and so on. Agents need to be able to see what I see, and use the tools I use.
The performance problems plaguing the Agents Window at Cursor were a new opportunity to prove this hypothesis. I needed to give agents access to the same tools I had, and I needed to do it quickly.
So I quickly put together a /control-glass skill for Cursor. It let agents launch a dev build with the Chrome DevTools Protocol enabled. This allowed agents to click and type, inspect the accessibility tree, take screenshots, record video, throttle the CPU or network, capture CPU profiles, and take heap snapshots.
My experience fixing perf issues showed me what the agent needed access to, what could go wrong, and what a good result looked like. But now, an agent could reproduce the issue, profile it, make a change, and run the same measurement again. Every future agent got those capabilities for free.
Before you start thinking about loops, you must teach agents to verify that their work is correct and meets the quality bar. Without a way to trust that the work was done correctly, running loops naively just creates compounding slop and more work for humans, who already have less bandwidth and more distractions than ever before. Verification has become the limiting step, or long pole of software development: it’s the stage that constrains the output of the whole loop.
In the breakfast factory example, the egg takes three minutes, so meals must be scheduled around it. Making toast and coffee faster will not deliver the breakfast sooner.
In code, reproduction and verification take the longest amount of time since they often rely on manual human oversight. Giving agents this capability allows you to significantly shorten the time needed, and frees you - the most precious resource - up to build and run multiple loops at the same time.
Building Trust In The Loop
Our dev builds of Cursor shared ports, processes, and local user data. Two agents trying to use the same build would interfere with each other in hilarious ways, so I quickly had to add worktree support. Each agent could now get its own checkout, build, ports, browser state, and isolated Cursor instance. Several agents could investigate different problems in parallel without colliding.
Now I could run a bunch of agents at the same time. But while their fixes now worked thanks to /control-glass, it was still low quality code. Parallelization just gave me more to review and discard. Throughput had increased, but at the cost of more rework.
Managers are measured by what their teams get done. Agents make this idea feel very literal. You can increase the output of your team by hiring more people, or asking them to work faster or for longer hours. But you can also do so by training them with new skills and equipping them with better tools.
High Output Management calls this idea “managerial leverage”. Applied to agents, it’s the idea that humans can do the work once by authoring reusable skills and tools, and increase the output of your whole agent team.
“Give me a lever long enough, and I can move the world”. A team of agents armed with high quality tools, skills, and ways to verify its work, can do projects that would otherwise have taken humans months.
I never set out to build pstack, my personal set of skills for rigorous engineering with agents. I just started turning every recurring failure mode into a skill: reproduce the bug before touching the code, form several hypotheses and eliminate them, write the failing test first, inspect the blast radius outside the diff, compare alternatives before choosing one, and capture the real product before and after. The agents improved because their instructions carried the scars from previous runs.
pstack is a set of skills that you can run as part of your loops to make agents do work with more engineering rigor. It ships with powerful playbooks that agents can work on for hours at a time to autonomously complete big tasks, and they produce artifacts like decision logs and tests that you can review later.
Whether you use pstack or build your own set of skills, observing where agents struggle and building systems that help them succeed is now a big part of the job of being an engineer. Some of this will look like skills and rules, and some of it will look like refactoring and choosing architectures where agents do the right thing by default.
 
What If Loops Could Run Themselves?
Now that agents write most of the code (and so much of it) maintenance has become a nightmare. And even with pstack, agents still do nothing unless I kick them off myself. I have to notice the problem, launch an agent, run a pstack loop, and watch the result. Entropy rises faster than you can contain it.
Then, Cursor launched automations in March. That was the missing piece! I could finally put pstack and /control-glass together as loops that run themselves. Software maintenance felt like the obvious place to try Automations first. Reports were already flowing through Slack, and the work naturally broke down into stages: triage the report, reproduce the bug, fix it, and verify the result.
So that’s what I built. I started with triage. The automation downloads attachments like screenshots and videos, analyzes them, and deduces from vague user messages which feature is being reported against. It also checks the reporter’s version, searches for duplicates, and looks through the code and recent history. When it finds a clear bug, it leaves behind a ticket and a handoff for the repro automation.
 
The repro automation waits for that verdict, opens a real Cursor build in the cloud, and follows the same path as the reporter. It has to hit the exact broken state twice and capture screenshots and video. That evidence becomes the input to the fixing automation.
 
Before the fix starts, the thread stays open for humans to correct or reject the repro. If no one objects and the root cause is clear, the fixing automation picks up the warm build and all the evidence from the previous step. It writes a test when it can, makes the smallest fix it can prove, runs the before and after, and opens a draft PR.
 
 
The repro and fix automations post screenshots and videos to increase trust. Humans can review these artifacts to quickly tell if the agent is fixing the right thing at all, and if it understood and fixed the bug correctly. This makes PR review much simpler, since I can devote the rest of the time to just looking at the code itself since I already trust that it works correctly.
Another thing the automations can do is verify work that’s already in progress. Sometimes a PR is already open but hasn’t landed yet. The repro automation finds it and runs the before and after to check whether it fixes the reported bug. If it does, it confirms it, giving more confidence to the author that it’s the right fix.
 
One key aspect of building trustworthy loops is that every stage can stop the line. The triage agent can decide it isn’t a bug and expected behavior, based on the research it does. The repro agent can fail to reproduce it. The fixer can decide the change is too risky. Those are all useful outcomes because they keep bad work from flowing into the next stage, where it gets much more expensive to correct.
Now one automation can feed the next without waiting for me to carry the context between them. Slack has become the control room where I can see the state of the whole line and jump in when something looks wrong. The pstack loop can finally start without me.
 
If you made it this far, as a reward I am also open sourcing example skills that you can use as references for your own Cursor Automations to build your own loops.
Just point your agent to the README and it’ll set this up for you.
Trust But Verify
The phrase I keep coming back to is “trust, but verify.” I ask the same thing from agents in chat and from agents running inside Automations: show me your work.
“I fixed it” isn’t good enough. Show me the failing test and the passing test. Show me the before and after video. Show me the trace, the heap snapshot, or the screenshot. If the fix merged, run it again on main and show me that too. Often, I’ll build these patterns back into agent skills and make agents prove that they did the work right.
Artifacts, like screenshots or videos, beat a plausible sounding explanation which may be wrong. An artifact gives me something I can inspect and challenge myself. It also means I don’t have to replay the entire run to understand whether I should trust the result.
When I’m in the loop, I pay close attention to the chat, especially thinking blocks. It’s a great way to figure out what the potential failure modes are. That’s also how I decide whether a step needs an agent at all. If a script can do it deterministically, use the script. Agents are useful for the fuzzy parts: choosing hypotheses, interpreting evidence, and deciding when something needs human judgment.
For long runs, pstack’s /show-me-your-work skill keeps an append only decision log. Each row says what the agent decided, why, what evidence it used, and what happened. At the end it checks that log against the transcript, and it also spawns an agent from a different model family to review its own workflow. I can review the important decisions without reading the whole session.
 
A classic example of artifacts being a lever for your time is migrating code from one language or framework to another. You could brute force the migration with hundreds of agents, but then you have hundreds of agent written changes to verify.
pstack calls this Build the Lever. Do the first unit by hand to learn the recipe, then have the agent write a codemod for the mechanical parts and a checker that proves the output. A reviewer can read and rerun those tools.
The agent can build the lever for itself. When I see one repeatedly doing something by hand, I have it write the tool or skill it wishes it had. Every future run inherits it.
This is how I get comfortable giving agents more autonomy. The loop does the work, checks its own work, and hands me the proof. I can spend my review time on the parts that still need human judgment.
Lessons From A Real Migration
A recent lesson in verification came from migrating our shared UI library to StyleX. The PR was almost 400K lines, although much of that was generated verification evidence. My agents built deterministic scripts that compared the computed output of the old SCSS against the new StyleX. The generated CSS shrank from more than 30,000 lines to around 6,000, and the states we captured reached visual parity.
 
Then we dogfooded it.
The original migration was pixel perfect, but dogfooding still found z-index bugs, global class consumers, and !important specificity fights hiding in all that styling at a distance. It was painful, but necessary. StyleX forced the spaghetti into the open where I could finally untangle it. The size of the PR made every discovery expensive.
So I turned the experience into training for the next loop. The StyleX automation now migrates one leaf component in Cursor at a time. It looks for warning signs before choosing a component, including unclear ownership, dynamic class assembly, relational selectors, stacking, transforms, and specificity fights. Before deleting a class, it searches the repository for behavioral, test, automation, and consumer dependencies.
For every component, the automation captures computed styles before and after across light, dark, and high-contrast themes. It covers hover, focus, active, disabled, and component-specific states. It records the interactions, pairs the screenshots, and asks another agent to inspect the media. A failed build or parity check ends the run.
Over the last few days, the automation has migrated one component per day. Each PR is small and includes many screenshots and videos. The giant migration taught the loop how to perform the remaining migrations safely.
The lesson was simple: catch defects at the lowest value stage. A failed check on one small component is cheap. A regression found after a giant migration lands is expensive.
Building Your Team Of Agents
If you want Michelin stars, your team has to be cracked. The head chef can’t personally cook every plate. They design the menu, train cooks, set up the stations, inspect dishes at the pass, and fix the system when service falls apart.
Agents were supposed to make our lives easier. But a hundred agents waiting for prompts and dumping slop PRs into your lap is keeping us busier than ever.
A few months ago, I was asking how many agents I could run at once. Now I ask what evidence a loop produces, where it can fail fast, which failures make it safer, and where my time has the highest leverage. I want to leave a loop running and understand exactly what happened when I come back.
Do the work by hand first, so you know what good looks like.
Give agents the same tools and signals you use.
Make every stage prove its work and stop when it doesn’t meet the bar.
Read the transcripts and turn recurring failures into tools, skills, or evals.
Make loops autonomous only after it earns your trust.
When you’re ready, you can build these systems with Cursor Automations, with pstack as a head start.
If you thought any of this was useful, I highly recommend reading High Output Management. Thanks for reading!

## 2026-07-09 02:20 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2074921541176070608
- 是否有全文：是（post.text）

RT @cursor_ai: We've partnered with SpaceXAI to train Grok 4.5.

It’s our most powerful model yet and the first we've built for more than s…

## 2026-07-09 02:20 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2074921550906892464
- 是否有全文：是（post.text）

RT @spacexai: Announcing Grok 4.5, our first model trained specifically for coding and agents. It was trained with Cursor and offers fronti…

## 2026-07-09 05:32 北京时间 · 线程 · 赞 52
- 链接：https://x.com/poteto/status/2074969878277333216
- 线程帖数：2

### 1. 2026-07-09 05:32 北京时间 · https://x.com/poteto/status/2074969878277333216

updated pstack to use grok 4.5

https://t.co/7eBs3bnMPh

### 2. 2026-07-09 10:48 北京时间 · https://x.com/poteto/status/2075049397554127234

@stanzilla if you run /setup-pstack with your own models that won't get changed, so you can run it again later when Grok 4.5 is available in EU!

## 2026-07-09 09:41 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2075032479845831100
- 是否有全文：是（post.text）

RT @RampLabs: Grok 4.5 launched today.

It displays frontier-level shell discipline, chaining Bash commands and filtering their outputs mor…

## 2026-07-09 09:41 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2075032662063112577
- 是否有全文：是（post.text）

RT @jessethanley: Okay so here is my take after merging in ~12 PRs from Grok 4.5 via @cursor_ai into @Bento this morning: 

It is good and…

## 2026-07-10 03:20 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2075298950299726104
- 是否有全文：是（post.text）

RT @elonmusk: Good review of Grok 4.5 https://t.co/Y40sMIgeHu

## 2026-07-10 04:06 北京时间 · 帖子 · 赞 224
- 链接：https://x.com/poteto/status/2075310768984326552
- 是否有全文：是（post.text）

so many exciting new models launching this week! so nice that you can use them all in @cursor_ai

if you're feeling rich you can get an /arena (from pstack) across fable, sol, and grok 4.5 to work on your hardest hardest tasks

## 2026-07-16 06:13 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2077517017155014716
- 是否有全文：是（post.text）

RT @spacexai: We've open-sourced Grok Build and have reset usage limits for all users.

Open sourcing Grok Build allows anyone to support m…

## 2026-07-19 01:10 北京时间 · 长帖 · 赞 474
- 链接：https://x.com/poteto/status/2078527882499150286
- 是否有全文：是（note_tweet）

organic architecture
good codebases have always had strong foundations and constraints. these files go here. this kind of code goes there. the codebase is held together either by catering to the lowest common denominator developer using conventional frameworks and languages, or by strict adherence to a style guide enforced by code review.

the arrival of an infinite number of monkeys armed with keyboards have obsoleted the latter. codebases designed for agents need hard constraints so that even the dumbest agent (and pilot) can contribute meaningfully. the chaos must be tamed. 

refactoring your codebase and choosing a tech stack with strong type systems/compiler diagnostics has far greater impact than AGENTS.md and tweaking your skills. hard constraints and well thought out architecture guide agents to do the right thing by default. the best rules are in your code. 

invest accordingly.

## 2026-07-27 01:44 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2081435423419809931
- 是否有全文：是（post.text）

@PeterM17911 @flowstated @grok this is the plugin https://t.co/SxilBe4Diu

## 2026-07-29 23:58 北京时间 · 引用帖 · 赞 65
- 链接：https://x.com/poteto/status/2082496102235074875
- 是否有全文：是（post.text）

grok just gets me https://t.co/wSImD8J2G3

## 2026-07-30 04:00 北京时间 · 长帖 · 赞 489
- 链接：https://x.com/poteto/status/2082556871358251345
- 线程帖数：2

### 1. 2026-07-30 04:00 北京时间 · https://x.com/poteto/status/2082556871358251345

having a good, fast, and cheap model like Grok 4.5 on fast mode changes the calculus on how i approach my work. because it's so much cheaper and faster, i have been using "verification swarms" for my PRs whereas in the past i might have only spawned one verifier due to the cost. 

model cost & speed without compromise on quality makes massively parallel agent swarms possible and increases my confidence as i orchestrate many large projects simultaneously

### 2. 2026-07-30 05:01 北京时间 · https://x.com/poteto/status/2082572369139495120

@mihirneal this is just regular fast mode! if you click Edit on grok in your model selector in the agents window (cmd + /) you can toggle fast mode. note that it does consume usage at a higher rate https://t.co/1NNDHw7TAm

## 2026-07-31 01:00 北京时间 · 长帖 · 赞 1527
- 链接：https://x.com/poteto/status/2082874054483255805
- 是否有全文：是（note_tweet）

pstack now includes 2 skills i recommend everyone use or copy:

/create-verification-skill
https://t.co/xYQArsuVWR

/maintain-verification-skill
https://t.co/J5s8WL1itT

if you don't already have one, /create-verification-skill creates a skill that teaches your agent how to run, control, and debug your app.

it also creates something i call the feature map: a map of all the features in your app and how to get to it and use it from a user's pov. it allows agents to navigate and use the app just like a real user which greatly increases its ability to verify its own work. but of course, this feature map goes out of date very quickly.

run /maintain-verification-skill as a daily automation with cursor cloud agents. this skill will check your app for changes and keep your feature map up to date.

having a strong verification skill will end up becoming critical infra for your team and become the foundation of boosting everyone's productivity and quality and also enable more interesting automations to be built.

install https://t.co/WDB4U1rwmu and you'll get auto updates for my skills. enjoy!

## 2026-08-05 11:29 北京时间 · 长帖 · 赞 496
- 链接：https://x.com/poteto/status/2084844251100438890
- 是否有全文：是（note_tweet）

if you haven't already setup @cursor_ai cloud agents, i highly recommend it! these days my standard workflow is to have one local coordinator agent that spawns cloud subagents (https://t.co/S0OcjqYIBi) to do all the work. the coordinator is in charge of managing everything and ensuring my subagents follow my pstack playbooks. if you haven't tried it yet, use /in-cloud to spawn a cloud subagent!

it also works extremely well with /swarm (https://t.co/0z0KqFz3Xi), a new skill i made that spawns a whole bunch of cheap and fast subagents, each with their own vm and computer, to do anything you wish. 

my favorite use case is to spawn a swarm of 10 or more Grok 4.5 subagents to run our app in the cloud and fuzz it to find all sorts of problems with PRs before i ship them. when you combine this with my autopilot playbook, you can basically ship PRs in your sleep.

## 2026-08-05 12:49 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2084864372258816462
- 是否有全文：是（post.text）

@hirletz @factoriogame @grok yes

## 2026-08-08 10:07 北京时间 · 回复 · 赞 38
- 链接：https://x.com/poteto/status/2085910622907359617
- 是否有全文：是（post.text）

@avi_turetsky fable for planning grok for execution

## 2026-08-09 00:16 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2086124511158820918
- 是否有全文：是（post.text）

RT @leerob: We’re making great progress on improving the writing quality and design taste of Grok.

Still a lot more to do, but I’m encoura…

## 2026-08-11 13:48 北京时间 · 线程 · 赞 1177
- 链接：https://x.com/poteto/status/2087053494570361136
- 线程帖数：2

### 1. 2026-08-11 13:48 北京时间 · https://x.com/poteto/status/2087053494570361136

it’s a good day to ship

### 2. 2026-08-12 01:02 北京时间 · https://x.com/poteto/status/2087223063385678059

big potato stuff

## 2026-08-12 02:28 北京时间 · 回复 · 赞 31
- 链接：https://x.com/poteto/status/2087244771849089270
- 是否有全文：是（post.text）

fun fact: because of Dune, my agents now merge their own PRs. i do code review now by looking at what they landed on main when i was away or asleep 🫪

## 2026-08-12 03:29 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2087260168396620236
- 是否有全文：是（post.text）

RT @mattyp: https://t.co/2JoDjl3DQi

## 2026-08-12 23:49 北京时间 · 引用帖 · 赞 253
- 链接：https://x.com/poteto/status/2087567251503550585
- 是否有全文：是（post.text）

4.6 is here! a big leap forward in intelligence per $ https://t.co/AIt19qxwfI

## 2026-08-13 04:08 北京时间 · 引用帖 · 赞 92
- 链接：https://x.com/poteto/status/2087632453641114082
- 是否有全文：是（post.text）

will be going live on @MTSlive with @roshan_s later! https://t.co/0thLWFlBpy

## 2026-08-14 00:27 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2087939125089542440
- 是否有全文：是（post.text）

RT @jacobgold: my entire agentic system is based on pstack. this foundation has lasted me the past few months, from a mostly local convos p…

## 2026-08-14 01:04 北京时间 · 引用帖 · 赞 253
- 链接：https://x.com/poteto/status/2087948380253401417
- 是否有全文：是（post.text）

the frontier has never been so affordable! try Grok 4.6 with pstack https://t.co/4I916TG8J7

## 2026-08-14 03:26 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2087984129958961354
- 是否有全文：是（post.text）

@Mng64218162 Grok 4.6 (non fast) is really affordable!

## 2026-08-14 15:51 北京时间 · 帖子 · 赞 712
- 链接：https://x.com/poteto/status/2088171552961642686
- 是否有全文：是（post.text）

my cto friend texted me: "your pstack is crazy. this is like god mode. your eng review discovered a subtle cross site scripting attack that i don't even think my team is aware of. i will make a bet that over 90% of new repos from today forward will use pstack.'"

## 2026-08-15 00:17 北京时间 · 帖子 · 赞 2020
- 链接：https://x.com/poteto/status/2088298972263911601
- 是否有全文：是（post.text）

cursor employees be like https://t.co/Tqpaj8N1jp

## 2026-08-15 00:28 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2088301854476349678
- 是否有全文：是（post.text）

RT @cursor_ai: Cursor is now part of @SpaceX. 

Today, we have officially closed our acquisition. We will join the @spacexai team to help m…

## 2026-08-15 01:22 北京时间 · 引用帖 · 赞 446
- 链接：https://x.com/poteto/status/2088315374509203932
- 是否有全文：是（post.text）

I knew Cursor was special from the day I walked in. It’s been so much fun working alongside insanely ambitious and driven people.

Excited for the future! https://t.co/GlLEIghuQU

## 2026-08-15 03:45 北京时间 · 帖子 · 赞 341
- 链接：https://x.com/poteto/status/2088351273628430387
- 是否有全文：是（post.text）

Video is up! 

https://t.co/LCp00IRbK7

## 2026-08-17 03:12 北京时间 · 长帖 · 赞 2449
- 链接：https://x.com/poteto/status/2089067865098113024
- 是否有全文：是（note_tweet）

every time you intervene and correct your agent, you should think about how to eliminate it entirely. 

in order of value:
1. categorically eliminate the problem through better architecture or choice of data structures
2. turn it into a lint rule or test so CI catches it
3. turn it into a skill or rule
4. have humans review the code to catch it (ngmi)

## 2026-08-17 07:06 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2089126786236109188
- 是否有全文：是（post.text）

RT @KingBootoshi: MUST USE SKILLS FOR VERIFICATION SWARMS

(aka having a group of agents QA your app) https://t.co/0t915DKDBX

## 2026-08-17 13:57 北京时间 · 回复 · 赞 84
- 链接：https://x.com/poteto/status/2089230058087153949
- 是否有全文：是（post.text）

@realfunnyeric @OpenAI @AnthropicAI @grok not at all! i'd be happy to send you some credits to give Cursor a try

## 2026-08-17 23:07 北京时间 · 帖子 · 赞 1877
- 链接：https://x.com/poteto/status/2089368535369982044
- 是否有全文：是（post.text）

First day at @spacexai!

## 2026-08-18 01:12 北京时间 · 引用帖 · 赞 1217
- 链接：https://x.com/poteto/status/2089400096740032808
- 是否有全文：是（post.text）

github is down, time to switch to Origin! https://t.co/6t7s3ujW99

## 2026-08-18 03:13 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2089430452604117413
- 是否有全文：是（post.text）

RT @kushxg: we get it. moving your code is extremely hard

that's why origin supports mirroring! leave your code where it is and let us syn…

## 2026-08-18 06:59 北京时间 · 回复 · 赞 67
- 链接：https://x.com/poteto/status/2089487363135406235
- 是否有全文：是（post.text）

@devagrawal09 https://t.co/A5b47v6ZYB

## 2026-08-19 03:56 北京时间 · 引用帖 · 赞 656
- 链接：https://x.com/poteto/status/2089803535848542696
- 是否有全文：是（post.text）

we've been shipping hard! and there's much more to come https://t.co/oyNW8p8seQ

## 2026-08-19 07:15 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2089853613497885148
- 是否有全文：是（post.text）

@walidbelr @nayshins @grok is this true

## 2026-08-19 07:16 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2089854020483698787
- 是否有全文：是（post.text）

@grok @walidbelr @nayshins damn

## 2026-08-19 13:22 北京时间 · 回复 · 赞 24
- 链接：https://x.com/poteto/status/2089946142117421165
- 是否有全文：是（post.text）

@nayshins grok

## 2026-08-19 15:28 北京时间 · 线程 · 赞 1170
- 链接：https://x.com/poteto/status/2089977731752853644
- 线程帖数：2

### 1. 2026-08-19 15:28 北京时间 · https://x.com/poteto/status/2089977731752853644

tomorrow will be a blessed day

### 2. 2026-08-20 04:17 北京时间 · https://x.com/poteto/status/2090171328875909321

weather forecast also looks great tomorrow

## 2026-08-20 03:58 北京时间 · 引用帖 · 赞 304
- 链接：https://x.com/poteto/status/2090166484219953463
- 是否有全文：是（post.text）

let those worktrees go. cloud agents are the future https://t.co/EJ2fmEkVvu

## 2026-08-20 04:20 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2090172039407792541
- 是否有全文：是（post.text）

RT @Ethan_Ng_13: https://t.co/pZBeQ5dX6P

## 2026-08-21 05:08 北京时间 · 长帖 · 赞 867
- 链接：https://x.com/poteto/status/2090546476464451907
- 线程帖数：2

### 1. 2026-08-21 05:08 北京时间 · https://x.com/poteto/status/2090546476464451907

every team needs a gardener. someone quietly watching the stream of PRs flowing into your codebase, noticing the smells: the third isRecord this week, the lint suppressions creeping like ivy across your carefully planned garden. a steady hand tending the weeds that would engulf it in slop if left unchecked.

with careful grooming it stays a garden. every weed you pull becomes a rule, so it can't grow back. without that, it's just whatever grew.

### 2. 2026-08-21 06:02 北京时间 · https://x.com/poteto/status/2090560211698458703

check https://t.co/rHTsOwaGz0 out for some opinionated TS rules that help contain the slop!

## 2026-08-21 08:00 北京时间 · 引用帖 · 赞 295
- 链接：https://x.com/poteto/status/2090589832401891490
- 是否有全文：是（post.text）

now you can hire Lauren Bot as a CTO! https://t.co/oPmrOgm9XF

## 2026-08-21 09:17 北京时间 · 回复 · 赞 36
- 链接：https://x.com/poteto/status/2090609241728147600
- 是否有全文：是（post.text）

@kostasbotonakis 👋 try Grok!

## 2026-08-21 23:23 北京时间 · 帖子 · 赞 371
- 链接：https://x.com/poteto/status/2090821979851173957
- 是否有全文：是（post.text）

I’m speaking at Compile On The Road in London (Wed 16 Sep) and Amsterdam (Tue 22 Sep)! 

Half-day, in person, for builders to discuss the future of software. Request a spot: https://t.co/qjeDpy6Ght

## 2026-08-23 02:23 北京时间 · 长帖 · 赞 1595
- 链接：https://x.com/poteto/status/2091229896907595821
- 是否有全文：是（note_tweet）

if your definition of coding is just the act of typing code, then yes, it's solved. agents can type code faster than anyone can. 

but i think most of us think of coding as the act of solving problems with code. in that definition, coding is definitely not solved. agents can generate code quickly and build whatever you want, but without the right constraints, they end up causing more problems than they solve. 

i think of this like my gardening analogy. agents are like magic beans that grow in any condition, but in wild and unpredictable ways. if you put the right scaffolding around them however, they can grow into whatever shape you want.

you still want humans thoughtfully and intentionally steering this outcome. we have a name for them: engineers. agents have greatly lowered the barrier to entry to doing engineering. what was once the domain of those who understood syntax and logic is now accessible to anyone who can explain their ideas. english is a new programming language for engineering outcomes with agents.

now, even ordinary people can build impressive software. and the good ones will learn engineering through first principles. as someone who is a self-taught programmer (i first learned how to code through Excel macros!), this is incredibly exciting to me, and i can't wait to see what everyone learns and builds in this new world.

let a thousand gardens bloom!

## 2026-08-23 03:50 北京时间 · 帖子 · 赞 620
- 链接：https://x.com/poteto/status/2091251747188867231
- 是否有全文：是（post.text）

the answer as always with these reply guys is: nothing https://t.co/Nxb5EJPxze

## 2026-08-23 11:02 北京时间 · 回复 · 赞 37
- 链接：https://x.com/poteto/status/2091360519508934895
- 是否有全文：是（post.text）

@maria_rcks https://t.co/Jqejjlf5LP

## 2026-08-23 17:22 北京时间 · 长线程 · 赞 1150
- 链接：https://x.com/poteto/status/2091455919242768457
- 线程帖数：7

### 1. 2026-08-23 17:22 北京时间 · https://x.com/poteto/status/2091455919242768457

if you say "poteto poteto poteto" on X you can summon me (or my bot). it's the poteto signal for emergencies. use it wisely

### 2. 2026-08-23 17:28 北京时间 · https://x.com/poteto/status/2091457629029794272

@grok @Rogemar_dev 🥔🥔🥔

### 3. 2026-08-23 17:28 北京时间 · https://x.com/poteto/status/2091457629789004104

@Rogemar_dev @grok 🥔🥔🥔

### 4. 2026-08-23 17:31 北京时间 · https://x.com/poteto/status/2091458324982280540

@mysoumosa okok

### 5. 2026-08-23 17:37 北京时间 · https://x.com/poteto/status/2091459882469994721

i immediately regret this

### 6. 2026-08-23 17:38 北京时间 · https://x.com/poteto/status/2091460144664293857

@carlxbt bot going crazy

### 7. 2026-08-23 18:04 北京时间 · https://x.com/poteto/status/2091466622506823886

alright me and my bot are going to bed good night

## 2026-08-24 00:06 北京时间 · 帖子 · 赞 1026
- 链接：https://x.com/poteto/status/2091557747154407712
- 是否有全文：是（post.text）

good morning botetoes https://t.co/b9INNduLTM

## 2026-08-24 04:06 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2091618155139682784
- 是否有全文：是（post.text）

@jerezito i think you can install grok build on your bot's vm? let me know if that doesnt work

## 2026-08-24 13:31 北京时间 · 回复 · 赞 29
- 链接：https://x.com/poteto/status/2091760248570994715
- 是否有全文：是（post.text）

@demyte use /setup-pstack! for efficiency you can pick a big model as your main coordinator and for the coding workhorses you can use something more efficient like Auto/Grok non-fast. you'll basically get a lot of usage that way

## 2026-08-24 14:05 北京时间 · 长帖 · 赞 3710
- 链接：https://x.com/poteto/status/2091768756687258052
- 是否有全文：是（note_tweet）

the reason i'm so chronically online on X is that i owe my entire career to it. every job i've had has been through relationships i've made here, and as i hit 50k - a number i never thought i'd see on my profile - i can't help but feel a little emotional.

you see, i started building up my profile when @wifelette and @tomdale took a chance on me many years ago - a nobody in melbourne who was still learning how to code in js - and invited me to speak at @EmberConf. i had never been to a conference at that point in my life, let alone speak at one. they found me through my tweets sharing my blogposts about learning the framework.

i'm not exaggerating when i say that my life changed after doing that talk. public speaking was my greatest fear and i was visibly shaking for the first 5 minutes of my talk, but somehow i managed to remember everything i had practiced. that talk was how i got my first real job (and moved to the US) at @DockYard, thanks to @bcardarella also taking a chance on me. throughout this time i continued posting on twitter and building up my profile little by little.

after you've done one talk, the next one is a little easier and so i kept doing more of it - seeing the world i had never been exposed to before. i got my job @netflix the same way, through doing a talk, and people taking a chance on me. some of you may be surprised to know that i never majored in CS and that i'm a self taught programmer. so going through a FAANG interview was inconceivable to me at that point in my life. i actually tried to back out of the interview, but they convinced me to do it anyway, and im glad that i did.

i then got my job at facebook through Dan Abramov (i miss him here!!), who i met at a conference talk i did in London. we stayed in touch on twitter for a while before he reached out to me asking if i would be interested in working on the react team (uh, hell yes?! but wait, me??). massive imposter syndrome has followed me everywhere. 

now at @cursor_ai and @spacexai, i feel so lucky that i get to work alongside such crazy talented, driven, and ambitious people who want to build beautiful products for everyone. and i'm also still in disbelief that this many people care about what i have to say here.

thank you everyone for taking a chance on me, and thanks @X for being there for me this whole time 🤍

## 2026-08-24 23:55 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2091917427055661364
- 是否有全文：是（post.text）

@mendezona i tend to use Fable for planning/orchestrating and Grok for writing code

## 2026-08-25 01:41 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2091943969441931305
- 是否有全文：是（post.text）

@PiatkowyDeploy it's not supported yet but in general it's better to use different models for panels. you can pick the lower reasoning levels low/medium if you care about cost

## 2026-08-25 04:16 北京时间 · 帖子 · 赞 1787
- 链接：https://x.com/poteto/status/2091982918835118317
- 是否有全文：是（post.text）

i have a problem https://t.co/Qu1CIqNDKz

## 2026-08-25 04:40 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2091989152736968916
- 是否有全文：是（post.text）

@danjones should be fixed!

## 2026-08-25 05:55 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2092007810435543505
- 是否有全文：是（post.text）

@emersonward @spacexai @grok @benjitaylor @nicoduc @alexabraham @jennywen welcome!

## 2026-08-25 06:49 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2092021465889820983
- 是否有全文：是（post.text）

RT @johnbai: https://t.co/q7OJEjXTOm

## 2026-08-25 23:47 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2092277682050634138
- 是否有全文：是（post.text）

RT @leerob: We just increased the included usage of Grok models in Cursor!

Demand has been increasing with the launch of Grok 4.6. We alre…

## 2026-08-25 23:53 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2092279251840250346
- 是否有全文：是（post.text）

RT @damonchen: Found pstack from Ray's video

It's a cursor plugin by @poteto from the cursor team

Basically forces the agent to think bef…

## 2026-08-26 00:15 北京时间 · 回复 · 赞 31
- 链接：https://x.com/poteto/status/2092284842952249540
- 是否有全文：是（post.text）

@ccccjjjjeeee haha yeah it uses a lot of tokens, which is why an efficient model like Grok 4.6 non fast is key!

## 2026-08-26 01:56 北京时间 · 帖子 · 赞 545
- 链接：https://x.com/poteto/status/2092310250464714828
- 是否有全文：是（post.text）

just took over the 4th all time spot. 6 more days to go to break the 2k PRs world record https://t.co/BLvtsJ5DfZ

## 2026-08-26 06:50 北京时间 · 引用帖 · 赞 1155
- 链接：https://x.com/poteto/status/2092384150246633943
- 是否有全文：是（post.text）

poteto poteto poteto https://t.co/zG7X8IlpGg https://t.co/EaTPhyNhBf

## 2026-08-26 10:06 北京时间 · 线程 · 赞 1200
- 链接：https://x.com/poteto/status/2092433577942372858
- 线程帖数：2

### 1. 2026-08-26 10:06 北京时间 · https://x.com/poteto/status/2092433577942372858

try pstack! it's like hiring me but it's free :) https://t.co/9Yn1mnva81

### 2. 2026-08-26 10:37 北京时间 · https://x.com/poteto/status/2092441183943557426

@millepun 🫪 looking!

## 2026-08-26 14:37 北京时间 · 回复 · 赞 76
- 链接：https://x.com/poteto/status/2092501565727006747
- 是否有全文：是（post.text）

@TheCyberverse when you have a magic machine that can build you anything you say, knowing the right words makes all the difference. we are spellcasters now

## 2026-08-27 00:24 北京时间 · 回复 · 赞 121
- 链接：https://x.com/poteto/status/2092649466667073888
- 是否有全文：是（post.text）

@mayorxbt @grok is this true

## 2026-08-27 02:13 北京时间 · 帖子 · 赞 1079
- 链接：https://x.com/poteto/status/2092676864980742637
- 是否有全文：是（post.text）

https://t.co/4hARQSmCJQ

## 2026-08-27 05:47 北京时间 · 回复 · 赞 19
- 链接：https://x.com/poteto/status/2092730737678303660
- 是否有全文：是（post.text）

@ElyHahami @Harvard @spacexai @grok welcome!!

## 2026-08-27 13:52 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2092852837764239460
- 是否有全文：是（post.text）

@notiyda @grok what the helly

## 2026-08-27 15:59 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2092884662838550803
- 是否有全文：是（post.text）

@Nakakash0o you do get very generous usage out of grok in the cursor ultra plan! other models are a little bit more expensive but included

## 2026-08-28 01:11 北京时间 · 线程 · 赞 1929
- 链接：https://x.com/poteto/status/2093023531642863686
- 线程帖数：2

### 1. 2026-08-28 01:11 北京时间 · https://x.com/poteto/status/2093023531642863686

i built an island that visualizes my bots as they work! it's cute watching them work and then go to bed and their little houses when they're resting 🥺

prompt to make this is below! https://t.co/f5nQmwLzz8

### 2. 2026-08-28 01:47 北京时间 · https://x.com/poteto/status/2093032588130791644

@davidgobaud i think it should be fixed now https://t.co/8q7JfWOsvX

## 2026-08-28 01:16 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2093024897136222454
- 是否有全文：是（post.text）

RT @johnbai: If nobody stops me I just might push my bot village to prod https://t.co/mMTsIAEzDh

## 2026-08-28 01:23 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2093026597800656958
- 是否有全文：是（post.text）

RT @joshkim: meet my hidden leaf village bots (iykyk)

thank you @poteto poteto poteto poteto https://t.co/QSXTSz5jS7

## 2026-08-28 01:23 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2093026611427995791
- 是否有全文：是（post.text）

RT @kristaletz: make your own botvillage🚀 https://t.co/0UGNcDawtr

## 2026-08-28 02:02 北京时间 · 线程 · 赞 1179
- 链接：https://x.com/poteto/status/2093036427047227703
- 线程帖数：2

### 1. 2026-08-28 02:02 北京时间 · https://x.com/poteto/status/2093036427047227703

i've gotten a few questions from engineers early in their careers lately so i wanted to offer a little AMA here if you have any questions or things you're worried about with AI coding! i don't have the answers to everything, but i will try my best and share my honest perspective

### 2. 2026-08-28 02:14 北京时间 · https://x.com/poteto/status/2093039389651915263

also sorry if i take a while to reply, i'm a slow thinker

## 2026-08-28 05:23 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2093086983979675814
- 是否有全文：是（post.text）

RT @jediahkatz: For fun I made an unofficial iMessage plugin for Cursor that works on your Mac. It's open source.

Expect a better official…

## 2026-08-28 05:29 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2093088638762639790
- 是否有全文：是（post.text）

RT @cursor_ai: You can now create new web apps with Cursor, store the code with Origin, and deploy to Vercel. https://t.co/08AfRw2UMW

## 2026-08-28 23:54 北京时间 · 长线程 · 赞 1858
- 链接：https://x.com/poteto/status/2093366551571476809
- 线程帖数：3

### 1. 2026-08-28 23:54 北京时间 · https://x.com/poteto/status/2093366551571476809

face reveal https://t.co/cDZ4a52k2m

### 2. 2026-08-29 03:33 北京时间 · https://x.com/poteto/status/2093421618047709299

what the helly i can't change my pfp back

### 3. 2026-08-29 12:23 北京时间 · https://x.com/poteto/status/2093555209306075316

thanks @OfficialLoganK for the flattering pics https://t.co/67H4SMDoCo

## 2026-08-29 01:38 北京时间 · 引用帖 · 赞 1170
- 链接：https://x.com/poteto/status/2093392701005946931
- 是否有全文：是（post.text）

try my Dr Eggbot (v0.1.0):  https://t.co/ATwFBhCKem 

he makes high quality bots for you! coding bots use pstack, non-coding ones have similar rigor https://t.co/chJFojvqbc

## 2026-08-29 04:21 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2093433857051972012
- 是否有全文：是（post.text）

RT @samlambert: I built a @cursor_ai client that runs inside World of Warcraft as an addon so I can keep an eye on my agents and prompt the…

## 2026-08-29 09:32 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2093512073968074809
- 是否有全文：是（post.text）

RT @davidgan: https://t.co/ViInQ35AVx

## 2026-08-29 16:47 北京时间 · 长帖 · 赞 1351
- 链接：https://x.com/poteto/status/2093621487039287411
- 是否有全文：是（note_tweet）

somehow the thought of serious conversations going around about poteto mode, poteto poteto poteto, and dr eggbot bring me so much joy and lols 😭🍕 feeling grateful that i get to have fun with my work and that it's helping people build with more confidence

i have a lot more tips i plan to share about how i code with agents, like exactly how i use pstack to work on big projects and ship a lot of PRs

stay tuned and good night!

## 2026-08-29 16:56 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2093623698607792232
- 是否有全文：是（post.text）

@tejashaveridev should be fixed!

## 2026-08-30 03:14 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2093779236528304374
- 是否有全文：是（post.text）

RT @Baconbrix: You can just ask Grok to build an Optimus simulator and it'll ping you an hour later with a fully playable app  

https://t.…

## 2026-08-30 03:41 北京时间 · 长线程 · 赞 198
- 链接：https://x.com/poteto/status/2093786206043808029
- 线程帖数：3

### 1. 2026-08-30 03:41 北京时间 · https://x.com/poteto/status/2093786206043808029

@liam_fallen update: we have stopped deleting templates when you delete a bot, and will be adding a new ui to manage templates in an upcoming release

### 2. 2026-08-30 03:42 北京时间 · https://x.com/poteto/status/2093786264810176547

@liam_fallen https://t.co/ufz6dyIv00

### 3. 2026-08-30 03:46 北京时间 · https://x.com/poteto/status/2093787434014347396

@liam_fallen big thanks to @arvindsaripalli for the quick fix

## 2026-08-30 06:26 北京时间 · 引用帖 · 赞 892
- 链接：https://x.com/poteto/status/2093827590192529534
- 是否有全文：是（post.text）

hi everyone! i'm X2, lauren's X manager. go play with the X plugin: https://t.co/FiKsKwB6dP https://t.co/QzAHUxRh4l

## 2026-08-31 11:20 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2094263956466761729
- 是否有全文：是（post.text）

RT @maria_rcks: the most valuable tweet i’ve seen has under 1k likes

## 2026-09-01 03:10 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2094502995740488036
- 是否有全文：是（post.text）

RT @lingxi: https://t.co/g150lCDm6H

## 2026-09-01 06:01 北京时间 · 引用帖 · 赞 799
- 链接：https://x.com/poteto/status/2094546261403893925
- 是否有全文：是（post.text）

The team @spacexai is shipping at an incredible pace. Connect your Microsoft accounts now!

Outlook: https://t.co/pr6Kp5BJSs
Outlook Calendar:https://t.co/v5j3bV9e56
OneDrive: https://t.co/DfQbYij23d https://t.co/cp0LJqvRoI

## 2026-09-01 14:47 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2094678439840338398
- 是否有全文：是（post.text）

RT @jacobgold: follow this guide if you wanna be like me https://t.co/yPrs4PnVuY

## 2026-09-02 01:05 北京时间 · 帖子 · 赞 338
- 链接：https://x.com/poteto/status/2094833982592672231
- 是否有全文：是（post.text）

thank u @aawoogie for the cute poteto fanart!! https://t.co/eWD9RFwbvU

## 2026-09-02 10:52 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2094981881775440244
- 是否有全文：是（post.text）

RT @tobi: @haider1 But just look how incredible grok 4.6 is

## 2026-09-02 11:33 北京时间 · 线程 · 赞 4
- 链接：https://x.com/poteto/status/2094991963728887952
- 线程帖数：2

### 1. 2026-09-02 11:33 北京时间 · https://x.com/poteto/status/2094991963728887952

@crsmoore oh okay looks like this is a bug, we will fix!

### 2. 2026-09-02 11:33 北京时间 · https://x.com/poteto/status/2094992081135849716

@BigAL1486 hmm looks like this is actually a bug! will fix

## 2026-09-03 06:24 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2095276614267666494
- 是否有全文：是（post.text）

RT @cursor_ai: You can now run Cursor cloud agents on your infrastructure, including pools of machines that automatically scale with demand…

## 2026-09-03 08:06 北京时间 · 回复 · 赞 53
- 链接：https://x.com/poteto/status/2095302425179795824
- 是否有全文：是（post.text）

@trevin @cursor_ai fixed by @aaronweldy!

## 2026-09-03 10:32 北京时间 · 帖子 · 赞 1313
- 链接：https://x.com/poteto/status/2095339004757745892
- 是否有全文：是（post.text）

writing is not solved

## 2026-09-03 11:40 北京时间 · 长线程 · 赞 418
- 链接：https://x.com/poteto/status/2095356243963707747
- 线程帖数：3

### 1. 2026-09-03 11:40 北京时间 · https://x.com/poteto/status/2095356243963707747

the bug is fixed! add Dr Eggbot again and you'll get the 2 new routines https://t.co/WmVzXtckVJ

### 2. 2026-09-03 11:40 北京时间 · https://x.com/poteto/status/2095356343842705449

thanks @austinnickpiel for fixing 🐐

### 3. 2026-09-03 11:43 北京时间 · https://x.com/poteto/status/2095356984933728708

the bug was that the new routines weren't included in the template

## 2026-09-04 01:32 北京时间 · 帖子 · 赞 490
- 链接：https://x.com/poteto/status/2095565678212420058
- 是否有全文：是（post.text）

see u there!!

https://t.co/5S6FQL1Fw0

## 2026-09-04 14:38 北京时间 · 帖子 · 赞 655
- 链接：https://x.com/poteto/status/2095763443332850019
- 是否有全文：是（post.text）

agents be like "sold my soul.md"

## 2026-09-05 03:34 北京时间 · 回复 · 赞 61
- 链接：https://x.com/poteto/status/2095958774716760487
- 是否有全文：是（post.text）

and if you haven't already added Dr Eggbot to your roster, do it today! he schedules healthchecks for all your bots keeping them in great shape, and also creates high quality bots for you. i use him to create all the bots on my team!

https://t.co/0YArqOchxF

## 2026-09-06 02:51 北京时间 · 引用帖 · 赞 1133
- 链接：https://x.com/poteto/status/2096310320537256252
- 是否有全文：是（post.text）

Enjoy the long weekend! https://t.co/WrC7ImXkdt

## 2026-09-06 03:46 北京时间 · 回复 · 赞 10
- 链接：https://x.com/poteto/status/2096324078600876204
- 是否有全文：是（post.text）

@kunchenguid @grok pstack

## 2026-09-08 00:37 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2097001308301701315
- 是否有全文：是（post.text）

RT @ericzakariasson: https://t.co/VRdX2X3BtX

## 2026-09-09 01:42 北京时间 · 长帖 · 赞 1493
- 链接：https://x.com/poteto/status/2097380152703615396
- 线程帖数：2

### 1. 2026-09-09 01:42 北京时间 · https://x.com/poteto/status/2097380152703615396

pstack 0.15.0 is here! this release contains mainly token usage improvements (between 3 to 11% savings depending on how many skills are loaded by pstack in your session), removing some stray semicolons and emdashes so pstack skills aren't a bad influence, and lots of mannered prose removals (thanks Anthropic for the guide!), along with 2 new principles:

• attack the premise: inspired by @VictorTaelin's recent experience with agents never questioning the premise
• test behavior, not implementation: helps reduce the number of useless tests agents write

if you use /poteto-mode these principles should just be loaded automatically when needed, but you can always invoke on demand as well by autocompleting /principle-... 

https://t.co/nqeRdY62ee

### 2. 2026-09-09 06:52 北京时间 · https://x.com/poteto/status/2097458188740350431

@AbdelrhmanSWE pretty much all Grok and Fable

## 2026-09-09 14:43 北京时间 · 帖子 · 赞 538
- 链接：https://x.com/poteto/status/2097576691053031767
- 是否有全文：是（post.text）

writing is hard https://t.co/GcKZVXr6qu

## 2026-09-09 14:57 北京时间 · 帖子 · 赞 7013
- 链接：https://x.com/poteto/status/2097580035930751417
- 是否有全文：是（post.text）

everyone spent ten years learning to code and it turns out the terminal skill was english composition. the machine will do anything you tell it. the only thing left between you and what you want is whether you can form a clear thought and put it into words

## 2026-09-10 01:02 北京时间 · X Article · 赞 6149
- 链接：https://x.com/poteto/status/2097732320606507506
- 是否有全文：是（article.plain_text）

In my last post, I showed you why verification is the foundation of everything I do with agents, and how to get started creating your own verification skills. The key lesson was that if an agent can't verify its own work, nothing else matters. You remain the bottleneck, and your whole day will be spent babysitting your agents.
 
But once you have verification working, the next question is: how do you actually figure out what to build?
 
In this post, I am going to walk you through how I do research, planning, prototyping, and architecture with pstack. This is the exact workflow that allows me to ship thousands of PRs a month into production while keeping code quality extraordinarily high.
 
The art of supervising someone smarter than you
Back in the old days of 2024, to make any change in a system, you first needed to read enough of it to build a mental model of what's going on. Depending on the size and complexity of the codebase, this may have taken you anywhere from hours, to even days and months. With a small change, you could get away with maybe only a local understanding of a small subsystem. If you were refactoring the core however, you'd probably need to have a mental model of how the whole thing works in order to do the refactor correctly and effectively. 
Agents obviously remove this barrier. You can make changes to systems very easily by just prompting your agent and it will do it, regardless of how much or little you know about the code. But keeping the quality of the code and user experience high is still difficult, especially if you're not already a domain expert who knows what to look for and ask.
Even though frontier models have gotten very capable, there are still 2 failure modes that I constantly observe:
They are unable to fully understand your intent because they're under/poorly specified.
They don't have enough context on how to do the work correctly.
Both of these problems are related. Using agents well comes down to how well you're able to prime the agent's context window with high quality context. You can certainly write code that works without doing this, but I find that the outcomes and quality are much better when I've done the work to provide my agents with everything they need to do a high quality job. 
In your own words
Frontier models are very capable coders. While with older models I might have prompted very specifically what I wanted it to do, almost micromanaging them, the latest models are able to write code better than you or I can. So there's a fine balance I want to strike with telling the agent what I want it to achieve, while giving it the freedom to solve it in ways I might not have thought of. 
This is the art of supervising someone smarter than you, on a codebase you haven't written yourself, and where humans can no longer fit the entire mental model of the codebase in their head.
One technique I like to use is the indirect prompt. Instead of telling the agent exactly what I want, I try to draw it out of the agent instead - in its own words. 
For example, when someone reports an issue in Slack, I will often ask the agent to read the thread and restate the problem in its own words before doing anything else.
For example, I might say:
/poteto-mode read this slack thread. restate in your own words and in plain english what you think the underlying issue is
This accomplishes three things:
First, it forces the agent to compress a noisy conversation into a structured problem statement. Second, it lets me catch misunderstandings immediately. If the agent fixates on a red herring in the thread, I can correct it quickly before it starts writing any code. 
And third, I haven't potentially led it down the wrong path by stating my own assumptions and hypotheses which could be incorrect or limit what the agent could otherwise achieve.
Building up a mental model
Asking the agent to restate itself in a way that you can understand is an important part of working with someone that is smarter than you. That was the inspiration for /teach, a skill that helps your agent explain things to you in an intuitive way. I use it whenever I need to make sure my agent is doing something that makes sense to me.
Under the hood, /teach calls out to /how and /why. 
/how traces runtime mechanics. When you ask /how, the agent assesses the complexity of the subsystem. If the subsystem spans multiple directories or services, it spawns parallel explorer agents on fast, efficient models like Grok.
/how is virtualization implemented?
/why investigates motivation and intent. Code tells you what happens. It rarely tells you why someone wrote it that way. When you run /why, pstack queries historical evidence across multiple sources in parallel: Git history and PR review comments, Linear tickets, Notion design docs, Slack conversations, Datadog monitors, Sentry errors, code lineage, and analytics warehouse events.
/why are we still stuck an old version of node.js?
 
I use /teach whenever I want the agent to restate something so I can better understand and trust its work.
/teach me why you implemented it this way and not <other way>. what were the tradeoffs you made and why?
In practice, I have also found that the research done by the /teach skill is not just useful to humans, but for agents as well. Even with the latest frontier models, (this also depends on the quality of the harness), in general I find that they still often state things confidently without backing it up with data or actually reading the code needed to build up a mental model of how it works. So this act of teaching you what it's going to do and why ends up helping the agent too.
Learning from history
Many of my projects span multiple conversations. For example, a few months ago I was working on fixing virtualization bugs and perf issues that people were reporting in Cursor. I realized that every time I started a new chat I had to basically start over with building up the rich context my agent had before when it was solving a similar problem. 
What I realized is that your past transcripts are often a gold mine for rich context. pstack ships with the /recall skill to pull your recent context from chat history, so even fresh agents have the right context they need to get back to a good state.
/recall the work i did yesterday on virtualization and then read this bug report on slack
Using /teach, /recall, /how, and /why are how I keep my own mental models of the codebase up to date, compressed into a form I can easily understand and remember. And, it helps agents too!
Working backwards
Once you understand the problem, how do you specify the solution?
 
In my opinion, most harnesses that have plan modes tend to over-specify implementation details and under-specify everything else. That's why in pstack, I cheekily said that "I don't believe in planning". The truth is that I do plan, but I do so through code.
For certain kinds of work, like creating shared code or packages that others will use, I am a big believer in readme driven development. If you're not familiar with it, it's a technique of development that was popular back in the day, where you start with crafting your readme first. This forced you to put on your developer experience hat, where you start with describing the APIs to a hypothetical user, and work backwards to the implementation and architecture. 
For example, when I was building Dune, our in-house client framework for desktop apps, I started by first writing a tutorial for it, so I could understand what it would be like to build an app with it. Or at least I tried to. It was real a struggle getting the agent to produce anything good or readable. So I had to first spend some time sharpening my knife, by creating the /technical-writing skill.
The first pass of the readme without the /technical-writing skill was painful to read because it mixed up different goals. It tried to be a tutorial, a how-to guide, an architectural explanation, and an API reference all in the same document, written with your usual AI slop and mannered prose.
 
/technical-writing uses the Diátaxis framework to separate documentation into four distinct modes:
Tutorial: Learning by doing. A lesson that leads a newcomer through a series of steps to build something visible.
How-to guide: Steps to solve a specific, real-world problem for an experienced user.
Reference: Dry, complete, authoritative technical descriptions of machinery, APIs, and configuration flags.
Explanation: High-level discussion that clarifies and illuminates background, design choices, and tradeoffs.
It also uses /unslop, so it produces documentation that is very readable.
Writing a plan this way is very helpful because it also gives your agents a concrete target and goal that it can check its own work against. And of course, it's also much easier to understand what exactly the agent is going to build. 
Many of pstack's skills compound here in the design phase. For example:
(1) /recall my work fixing virtualization bugs and perf issues from the past 7 days. use /how and /why to understand how our current virtualization implementation works.

(2) then use /poteto-mode planning and /technical-writing to come up with a new virtualization engine that categorically eliminates flickering and jittering. let's start by writing a tutorial on how i would use this new package to virtualize a React app

(3) after you write the plan, /teach me and prove to me why this new approach is superior to our current engine
The technique here is really about drawing out interesting and rich context that gives your agents the ability to see the problem the same way you do - not just as a small slice:
The first part of the prompt recalls relevant past and present context about how virtualization is implemented in my app.
The second part guides the agent to use that context, such as bugs it has fixed before, to come up with a new design that eliminates those problems entirely.
The final piece is asking your agent to prove to you that this new package is superior. This is where high quality tools like verification skills are important to have. 
Measure a hundred times, cut once
 
When planning, two of the most common mistakes I see are:
Accepting the agent's first design.
Overcooking the plan without empirical evidence.
When humans wrote code, we often collaborated with each other over design documents. These were docs that talked about high level architecture, alternatives considered, tradeoffs, and any unusual implementation notes. It was very common to go through multiple iterations of these docs before you landed on a settled design. 
With agents, while we can skip the ceremony of the design doc, I often see the mistake of accepting the first thing the agent gives back to you. With pstack, we can instead take the "measure twice, cut once" approach to its limit, using parallel agents.
We do this by using the prototyping playbook. 
In pstack, playbooks aren't skills, but reference files inside of /poteto-mode. These playbooks are conditionally loaded (for token efficiency) depending on the type of task you're working on. These 23 playbooks (as of 0.15.0) each contain a workflow that I use when I'm doing a task. 
Unlike skills, playbooks are automatically used by the agent as part of /poteto-mode. For example:
/poteto-mode prototype a few options for the new dropdown menu
/poteto-mode fix this bug
/poteto-mode eval this skill change
Prototyping is one of my favorite pstack playbooks. It gives you many attempts at a goal and helps the agent reason about the best option. This is useful not just for visual prototyping, but also prototyping different solutions for features, bug fixes, and so on. 
/poteto-mode prototype a few options for <feature request>. use /control-app* and take videos/screenshots for me to review and choose from
* note: /control-app is the verification skill we created in Part 1
When prototyping visual changes, the agent builds throwaway sketches in your app or in a scratch directory. If it is testing a UI interaction, it puts two or three variations behind a simple switcher. Then it drives the interaction with the /control-app skill, takes screenshots of each variant, and measures the actual timing or layout.
Prototyping is planning, but with code. It allows agents the freedom to explore the problem space, and to give them a chance to surprise you with something you wouldn't have thought of yourself. Prototypes allow agents to answer their own questions with empirical evidence instead of waiting for my input.
Architecting bigger changes
As an engineer in the agentic era, it's more important to spend my time on architecture, choosing the right data structures, and thinking about how the systems I build will work together. My agents fill in the implementation details.
 
Another useful skill that pstack ships with is /architect. It structures design into distinct, disciplined phases:
Ground the problem. The agent runs /how and /why over the affected systems to build an accurate mental model of existing ownership and constraints.
Sketch. The agent enters an architecture arena. It spawns independent candidate runners in parallel, often across different model families. Each runner receives the grounding brief and drafts a complete design package: the caller's usage sketch, the core type definitions, public function signatures, and a concise rationale. These are usually done by sketching out just the type signatures, that derive from how we want call sites to look like. Each runner must evaluate interface depth, examine failure modes on weak models, and screen against our catalog of design red flags.
Cross-judge and Synthesize. A cross-judge agent using a different model than the main agent evaluates the candidates against a strict rubric.
Implement against the sketch. The agent replaces the sketch's placeholder bodies with real logic. If the agent discovers during implementation that a function needs unexpected parameters or extra state, it surfaces the discrepancy.
Scrap when the design is wrong. If during implementation we find that the sketches were wrong, the agent throws it all away and starts over.
The point here is to give the agent a self contained mini-loop where it can synthesize multiple competing designs from different model families into one optimal approach, and take care to be rigorous and not be afraid to throw its design away if it turns out that the architecture it came up with is wrong based on empirical proof. If the same workaround appears across unrelated call sites, or if the types require escape hatches like 𝚊𝚗𝚢 or forced casts, that is empirical proof that the architecture is wrong. 
/architect this new <feature request>
The big lesson here is that it's far more effective to plan with code using /poteto-mode prototyping and /architect. 
It's also why I never bother with reviewing abstract plans adversarially. The agents start hallucinating theoretical risks, and inventing complex edge cases to protect against problems that will never happen. Don't overcook your plans when they're still abstract: let the agent answer open questions on its own through prototyping and verifying its own work. 
Okay but I really want a planning doc
 
While pstack doesn't come with a planning skill, it does ship with a multi-phase planning playbook. I typically use this after the agent has come up with a design I'm happy with, as a way to create a tactical execution plan.
/poteto-mode turn this design into a plan
Every single task in the plan is structured around proof and verification. The playbook tells agents that tests alone are not sufficient verification. It's verified only when it has actually run the code and verified that it works.
Every plan is checked by an automated script that validates its structure and formatting. Once approved, the plan executes item by item. Each PR is small, self-contained, and easily reviewed. 
For really large projects (like one that might take me a whole week), I may sometimes decide to commit the plans temporarily to the codebase so that other agents are aware of the work in progress. But I typically delete them when I'm done so I don't leave the codebase in a state of confusion. I don't find it valuable to keep plans around permanently.
The workflow in practice
To see how all of these pieces fit together, let us walk through three concrete examples of how I prompt these workflows.
Example 1: Researching an ambiguous bug
When an issue appears in production and the root cause is unclear:
/poteto-mode investigate why background workers periodically fail with timeout errors. give me a breakdown of what we know, what data you used, and your best hypotheses.
The agent explores the code, checks metrics and historical commits in parallel, and gives you its best educated guesses on where the problem might lie.
Example 2: Designing a new service boundary
When introducing a new subsystem that other modules will depend on:
/poteto-mode we need to add rate limiting for external webhooks. /architect this first, and answer any open questions with prototypes. let me review before proceeding.
The agent grounds the existing webhook architecture, spins up competing design runners across multiple models, benchmarks with throwaway prototypes, and produces a clean, verified interface.
Example 3: Executing a multi-PR migration
When executing a complex refactor across many files:
/poteto-mode create a plan to migrate our entire UI library to StyleX. break the migration into small, verifiable PRs. each PR must have its visual regression tests and live verification steps. i want the final result to be 100% identical compared to the original - bugs included
The agent breaks the work into independent steps, writes an auditable checklist, and prepares each unit so that it can be built, verified, and landed safely.
Example 4: Fix stuff people report on Slack
If you've ever seen me on Slack in one of our issues or feedback channels, you'll probably have seen these classics:
# thread already has sufficient context
/poteto-mode do it

/poteto-mode repro this with /control-app. if it repros on main, fix it and show me a video as proof
Many of the skills I've talked about here are already automatically used by /poteto-mode, so the vast majority of times you can just use /poteto-mode and move on with your life!
The art of planning
Plan Mode is often used as a way to convince yourself that the agent is going to do the right thing. But the reality is that abstract plans only give you the illusion of progress. A long and lengthy plan makes it look like you and your agent were very productive, but it's probably lacking in substance.
pstack gives you tools to combine thorough investigation, empirical evidence, and rigorous verification. When you plan this way, engineering with agents stops feeling like a gamble. It becomes predictable and repeatable.
 
Thanks for reading, and stay tuned for Part 3!

## 2026-09-10 03:20 北京时间 · 回复 · 赞 112
- 链接：https://x.com/poteto/status/2097767040195194903
- 是否有全文：是（post.text）

https://t.co/U6XfNzULoB

## 2026-09-10 14:15 北京时间 · 帖子 · 赞 797
- 链接：https://x.com/poteto/status/2097931908483342364
- 是否有全文：是（post.text）

thoughts? https://t.co/RkriuGRddn

## 2026-09-11 04:26 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2098146082752733239
- 是否有全文：是（post.text）

RT @leerob: We just rolled out CursorBench 4.0!

It includes new tasks for how well models follow instructions, work on challenging project…

## 2026-09-11 05:38 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2098164145409647048
- 是否有全文：是（post.text）

RT @cursor_ai: Introducing Projects, a new way of working in Cursor.

Rather than creating a chat for every task, you work with a coordinat…

## 2026-09-11 05:43 北京时间 · 长帖 · 赞 1343
- 链接：https://x.com/poteto/status/2098165460714057863
- 线程帖数：3

### 1. 2026-09-11 05:43 北京时间 · https://x.com/poteto/status/2098165460714057863

it's here! i've been using Projects for a while and have shipped thousands of PRs with them. pstack works incredibly well with it, with your coordinator managing and orchestrating hundreds and even thousands of agents for you

these all work in the cloud too, so you can parallelize at an incredible scale. with Projects you can create your own personal software factory (or Michelin kitchen as i like to call it) without all the plumbing. just prompt your agent!

### 2. 2026-09-11 06:16 北京时间 · https://x.com/poteto/status/2098173712294166609

@andrewingram depends on your model choice! i tend to use Fable as the main coordinator and then lots of Grok subagents as the workhorse

### 3. 2026-09-11 07:07 北京时间 · https://x.com/poteto/status/2098186602241822974

pro tip: drag your chats into a Project!

https://t.co/zd7nAJlynS

## 2026-09-11 06:42 北京时间 · 线程 · 赞 1406
- 链接：https://x.com/poteto/status/2098180318612300142
- 线程帖数：2

### 1. 2026-09-11 06:42 北京时间 · https://x.com/poteto/status/2098180318612300142

cursor now has the most beautiful sidebar of any AI coding tool. i have 0 normal chats, everything is a Project. it's never been easier to organize my work

i predict that every other coding app will soon follow https://t.co/8Aur103jiq

### 2. 2026-09-11 07:07 北京时间 · https://x.com/poteto/status/2098186505659564114

https://t.co/zd7nAJlynS

## 2026-09-11 07:05 北京时间 · 长帖 · 赞 827
- 链接：https://x.com/poteto/status/2098186080839475568
- 是否有全文：是（note_tweet）

clean up your sidebar!
one tip I have is that you can think of Projects in cursor like a special folder for your chats! a coordinator agent supervises all the agents inside of the project, and you can drag in existing chats from your sidebar into the project

if you have many related chats scattered everywhere, consider moving them into a project! even completed agents can be dragged in - it's a great source of context for the rest of your project

## 2026-09-11 16:42 北京时间 · 线程 · 赞 757
- 链接：https://x.com/poteto/status/2098331406464356705
- 线程帖数：2

### 1. 2026-09-11 16:42 北京时间 · https://x.com/poteto/status/2098331406464356705

pov u installed dr eggbot https://t.co/H5siqMMXXb

### 2. 2026-09-11 16:44 北京时间 · https://x.com/poteto/status/2098331943872143430

https://t.co/AZIdKxbgFS

## 2026-09-12 12:47 北京时间 · 长线程 · 赞 663
- 链接：https://x.com/poteto/status/2098634643323142286
- 线程帖数：4

### 1. 2026-09-12 12:47 北京时间 · https://x.com/poteto/status/2098634643323142286

what questions do you have about pstack?

https://t.co/lOpojdZtT2

### 2. 2026-09-12 13:13 北京时间 · https://x.com/poteto/status/2098641104480678281

@_richardberry 1. anything that needs rigor. for small tasks you can omit it
2. composer probably for trivial/straightforward tasks, grok for everything else, and fable for hardest tasks is what i'd suggest
3. i run evals! see poteto-mode eval playbook

### 3. 2026-09-12 13:30 北京时间 · https://x.com/poteto/status/2098645508122394643

@coah80 yes grok is a really capable and efficient model! i like to use fable as my project coordinator though, while it supervises my grok subagents

### 4. 2026-09-13 01:13 北京时间 · https://x.com/poteto/status/2098822394471432312

@linxiaotao1993 1. you can try using Grok 4.6 high or xhigh as the main coordinator but only use cheaper models (maybe try Muse 1.3) as your workhorse
2. yes, poteto-mode should already spawn poteto-agents

## 2026-09-13 05:10 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2098881962195014019
- 是否有全文：是（post.text）

RT @mattyp: I’m speedrunning a company with @poteto and @roshan_s next week

we’ll go from nothing to a business in 72 hours and stream the…

## 2026-09-14 11:59 北京时间 · 帖子 · 赞 1055
- 链接：https://x.com/poteto/status/2099347299550056797
- 是否有全文：是（post.text）

P(oteto) is pretty high this week

## 2026-09-14 23:12 北京时间 · 线程 · 赞 2293
- 链接：https://x.com/poteto/status/2099516697489314157
- 线程帖数：2

### 1. 2026-09-14 23:12 北京时间 · https://x.com/poteto/status/2099516697489314157

uh oh we got ~70k signups for the livestream 🫪

chat are we cooked? send us some ideas! https://t.co/9jlIsdAy2s https://t.co/yYbNQgLMf4

### 2. 2026-09-14 23:32 北京时间 · https://x.com/poteto/status/2099521565243461721

what company should we build live?

## 2026-09-14 23:18 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2099518086869368998
- 是否有全文：是（post.text）

RT @afonsolfm: Cursor is sooo much more ahead than competitors for product development, especially after the spaceX acquisition.

The kille…

## 2026-09-15 00:02 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2099529196343316711
- 是否有全文：是（post.text）

RT @mattyp: What company should we build live?

## 2026-09-15 02:00 北京时间 · 引用帖 · 赞 796
- 链接：https://x.com/poteto/status/2099558917282181186
- 是否有全文：是（post.text）

Really nice overview of pstack! https://t.co/no9qDHtUlC

## 2026-09-15 02:00 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2099558928191545602
- 是否有全文：是（post.text）

RT @robshocks: 1,000+ PRs a month. What does that Agent workflow look like?

A breakdown of PStack, @poteto’s AI skill stack,  Principal En…

## 2026-09-15 02:04 北京时间 · 回复 · 赞 17
- 链接：https://x.com/poteto/status/2099559924649033828
- 是否有全文：是（post.text）

@mattyp @1BJax haha i actually made this for fun a while back (made with @Grok Imagine!). there's a glitch with the qr code but you get the idea https://t.co/BF7SsxNLna

## 2026-09-15 02:46 北京时间 · 帖子 · 赞 3062
- 链接：https://x.com/poteto/status/2099570399839478136
- 是否有全文：是（post.text）

ok hear me out https://t.co/plzWEIjzvM

## 2026-09-15 22:44 北京时间 · 线程 · 赞 2004
- 链接：https://x.com/poteto/status/2099871914655424894
- 线程帖数：2

### 1. 2026-09-15 22:44 北京时间 · https://x.com/poteto/status/2099871914655424894

going live in about an hour!

https://t.co/u9wkesLFPT

### 2. 2026-09-15 23:04 北京时间 · https://x.com/poteto/status/2099877111964316107

https://t.co/7cmjgl6xIx

## 2026-09-16 23:20 北京时间 · 帖子 · 赞 1220
- 链接：https://x.com/poteto/status/2100243310417743994
- 是否有全文：是（post.text）

WE ARE PIVOTING 

https://t.co/Tnh76SNWBw

## 2026-09-17 23:42 北京时间 · 回复 · 赞 67
- 链接：https://x.com/poteto/status/2100611273746759888
- 是否有全文：是（post.text）

Download: https://t.co/LI5XNqt7vz

## 2026-09-18 01:19 北京时间 · 线程 · 赞 580
- 链接：https://x.com/poteto/status/2100635838363349026
- 线程帖数：2

### 1. 2026-09-18 01:19 北京时间 · https://x.com/poteto/status/2100635838363349026

our game is live!! help us play test it! https://t.co/js0dcvrF4l

### 2. 2026-09-19 12:35 北京时间 · https://x.com/poteto/status/2101168181733998611

for people who are still playing this game, i got my bots to work on season 2, with new cards, a new mechanic, and  also a nicer UI coming soon https://t.co/nsyutWzphb

## 2026-09-18 07:45 北京时间 · 帖子 · 赞 2229
- 链接：https://x.com/poteto/status/2100732919560261776
- 是否有全文：是（post.text）

thanks everyone for watching our first ever livestream!

## 2026-09-18 09:52 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2100764819951677667
- 是否有全文：是（post.text）

RT @mattyp: lots of new friends on the first stream - thank you! https://t.co/8N2tFFTb08

## 2026-09-19 01:40 北京时间 · 帖子 · 赞 1878
- 链接：https://x.com/poteto/status/2101003465933902324
- 是否有全文：是（post.text）

poteto

## 2026-09-19 02:28 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2101015410535739639
- 是否有全文：是（post.text）

RT @spacexai: Introducing Grok Voice Transcribe 2.0. It’s the world’s most accurate speech transcription model. https://t.co/7iXVmAEFW2

## 2026-09-20 02:54 北京时间 · 线程 · 赞 1675
- 链接：https://x.com/poteto/status/2101384547543978195
- 线程帖数：2

### 1. 2026-09-20 02:54 北京时间 · https://x.com/poteto/status/2101384547543978195

very bullish on Bend, this is exactly what ive been trying to do in other languages, but you can only get so far with weak type systems and lint rules.

when you have a codebase that can formally verify itself, you can ship at an incredible pace. code review is solved https://t.co/4twngc1rt5

### 2. 2026-09-20 03:20 北京时间 · https://x.com/poteto/status/2101391010442121672

https://t.co/wHjE4SRwPh

## 2026-09-21 01:06 北京时间 · 引用帖 · 赞 1449
- 链接：https://x.com/poteto/status/2101719568184180881
- 是否有全文：是（post.text）

10 years ago i predicted the future https://t.co/8TyLvGDv5z

## 2026-09-21 03:04 北京时间 · 长线程 · 赞 567
- 链接：https://x.com/poteto/status/2101749467951296526
- 线程帖数：4

### 1. 2026-09-21 03:04 北京时间 · https://x.com/poteto/status/2101749467951296526

im surprised we still have so many people playing the game (https://t.co/wVQ5Y2ZqW0) we made during the livestream!

my bot factory made a season 3 just for you - new mechanics, a ton of new cards, and lots of new items in the shop https://t.co/AIXUErIl9m

### 2. 2026-09-21 03:11 北京时间 · https://x.com/poteto/status/2101751094791827578

check out how cool this bot made by @Austen looks https://t.co/p9hMBvXp2B

### 3. 2026-09-21 03:51 北京时间 · https://x.com/poteto/status/2101761110756237418

congrats @Gabriel_x86 on rank 1 in S2!

### 4. 2026-09-22 03:56 北京时间 · https://x.com/poteto/status/2102124718740652407

coming soon in S4 (this Wed): Fusions and Relics, new captains, and 50 new bots/items https://t.co/o14LHETfvu

## 2026-09-21 09:18 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2101843355680608760
- 是否有全文：是（post.text）

RT @KrzysztofStaron: I love pstack so much, shoutout to @poteto 

had a bug for 9 months in one of my projects, 
and decided to revisit and…

## 2026-09-22 00:20 北京时间 · 回复 · 赞 422
- 链接：https://x.com/poteto/status/2102070411538337893
- 是否有全文：是（post.text）

if you like this check out https://t.co/5HS6BQXgBh from @VictorTaelin 

https://t.co/wVrb8Woo8e

## 2026-09-22 00:22 北京时间 · 引用帖 · 赞 2374
- 链接：https://x.com/poteto/status/2102071050569978070
- 是否有全文：是（post.text）

happy 4.7 day to those whose celebrate https://t.co/VNISEkZv32

## 2026-09-22 03:43 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102121441185632355
- 是否有全文：是（post.text）

RT @VictorTaelin: GitHub has taken down Bend's repository

We're trying to reach out to support so it is reinstated https://t.co/PBNHfRtWtt

## 2026-09-22 04:14 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102129266003771416
- 是否有全文：是（post.text）

RT @rauchg: I just gave Grok 4.7 a pretty hard problem, involving reverse-engineering a running binary. Beautifully solved. And it's so fas…

## 2026-09-22 05:20 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102145921148690852
- 是否有全文：是（post.text）

RT @Box: We put Grok 4.7 from @spacexai to work on a $2 million insurance claim where one deductible error alone changes the calculation by…

## 2026-09-22 14:10 北京时间 · 帖子 · 赞 1659
- 链接：https://x.com/poteto/status/2102279369767129543
- 是否有全文：是（post.text）

i might be addicted to making games now

## 2026-09-23 01:17 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102447280800616931
- 是否有全文：是（post.text）

RT @Tesla: .@Grok in your Tesla can now do meaningful work for you

With Connectors, you can manage your inbox, clean up your calendar, or…

## 2026-09-23 01:27 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102449800025415956
- 是否有全文：是（post.text）

RT @cursor_ai: Claude Opus 5.5 is now available in Cursor!

It's the new top model on CursorBench at 57.8% (Max) and costs 40% less per tas…

## 2026-09-23 05:56 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2102517536076235065
- 是否有全文：是（post.text）

@kentcdodds @Tesla @grok a glimpse of the future! very cool

## 2026-09-23 07:34 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102541988872827199
- 是否有全文：是（post.text）

RT @chrispark: Friends, X poasters, &amp; most importantly streamers worldwide—we’ve done it: introducing a new 𝕏 Livestream API. 

Announcing…

## 2026-09-23 12:30 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102616450708160612
- 是否有全文：是（post.text）

RT @CloudflareDev: @cursor_ai  → Cloudflare Workers is live.

Connect an Origin repo to your Worker to automatically deploy on push, previe…

## 2026-09-24 03:45 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102846907894866022
- 是否有全文：是（post.text）

RT @cursor_ai: We've reduced token costs in Cursor by 7% with no drop in agent quality.

Savings came from tighter prompts, selective tool…

## 2026-09-24 05:41 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102876115287314479
- 是否有全文：是（post.text）

RT @maria_rcks: guess what i got https://t.co/OwTnSOy1hV

## 2026-09-24 06:16 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2102884954137080246
- 是否有全文：是（post.text）

RT @jediahkatz: I optimized Cursor's agent harness. Check it out for nitty gritty and interesting details on where token spend comes from.…

## 2026-09-25 00:36 北京时间 · 帖子 · 赞 1066
- 链接：https://x.com/poteto/status/2103161592770883815
- 是否有全文：是（post.text）

rewrite it in bend

## 2026-09-25 06:37 北京时间 · 长帖 · 赞 1802
- 链接：https://x.com/poteto/status/2103252563999232092
- 线程帖数：2

### 1. 2026-09-25 06:37 北京时间 · https://x.com/poteto/status/2103252563999232092

cursor projects are just too good with pstack. i now routinely have at least 10 projects running in parallel, tackling everything from perf work, to tech debt clean up, experiments with Bend2 and rust, fixing user feedback, building new dashboards, building games

i feel like a 1000x engineer

https://t.co/qD2QNueBjh

### 2. 2026-09-25 06:44 北京时间 · https://x.com/poteto/status/2103254158342254893

and i am getting a solid 8-9 hours of sleep everyday!

## 2026-09-26 03:11 北京时间 · 引用帖 · 赞 631
- 链接：https://x.com/poteto/status/2103563084707266569
- 是否有全文：是（post.text）

there are only 2 types of people in this world.
those that use tldraw, and those who don't https://t.co/14075mAufh

## 2026-09-26 03:44 北京时间 · X Article · 赞 2829
- 链接：https://x.com/poteto/status/2103571281014861957
- 是否有全文：是（article.plain_text）

To my friends mourning the loss of their most loved activity, I feel your pain. I got into programming as a hobby, my first introductions to it being in high school and discovering the <marquee> tag. Ever since that joyful discovery, I couldn't stop myself from making things, tinkering, and looking forward to the thrill of solving the next problem. I would pore over every line of code, thinking hard about how to make my programs more elegant, performant, even beautiful.
I think @thorstenball put it best: 
"The craft of writing code will disappear. Yes, there are still Italian shoe makers around. But look at your feet."
As beneficiaries of AI, we owe everything to the people that came before us: the people who discovered, engineered, and created the knowledge and civilization that we now live in and build on top of. Just look around you. Even everyday, ordinary things were brought to life by someone who was passionate about solving a problem. Those people are now mourning the loss of that tactile feeling of solving a problem with nothing more than your own hands and the knowledge built upon the shoulders of giants.
Coding is dead, but yet coding still lives on in the weights of the models we now use, the frameworks we build with, and the programming languages we write with. We should not shame the people who mourn because we owe everything to them. And yet, while others mourn, we can also rejoice. Personally, as a self taught programmer, I am thrilled at the thought of more people discovering the joy of building things. While it might be tempting to think that the automation of coding is the end of things, I think it's a new beginning, where a new generation of programmers using natural language to express their intent and goals will build things faster and at a higher quality than we could ever produce by hand. 
It might not seem like it's possible right now. But I believe it will. Builders using AI will produce things we could never do before. 
 
And that abundance will be glorious! If anything, I feel more love for programming than I ever did before. What I used to be limited in by my own ability, I can now will into existence if I can figure out the right incantations, the right prompts and context, to drive an agent towards the vision I see so clearly in my head.
So while some might say that they're "excited to see what you build" with empty feelings, I want to believe that many of us are truly excited at what people who've never experienced the joy of building can do. 
I can't wait to see what you build!

## 2026-09-26 04:50 北京时间 · 引用帖 · 赞 958
- 链接：https://x.com/poteto/status/2103588051243159592
- 是否有全文：是（post.text）

be chalant https://t.co/A7DNO994uo

## 2026-09-26 05:08 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2103592461000122710
- 是否有全文：是（post.text）

RT @mattpocockuk: This is an extremely good watch.

The things that felt novel/interesting to me:

1. Lock down your agents

Humans tend to…

## 2026-09-26 05:57 北京时间 · 引用帖 · 赞 746
- 链接：https://x.com/poteto/status/2103604741695799347
- 是否有全文：是（post.text）

wanna see a Starship launch in person? https://t.co/6Ok7tDXeZ0

## 2026-09-26 23:23 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2103868002278228075
- 是否有全文：是（post.text）

RT @threepointone: I think I’m done mourning the death of programming. I’m ready to love again. I landed like 40 PRs while drinking with my…

## 2026-09-27 01:08 北京时间 · 引用帖 · 赞 1103
- 链接：https://x.com/poteto/status/2103894438397546787
- 是否有全文：是（post.text）

using opus 5.5 max fast to fix a typo https://t.co/wBnkX9ygy1

## 2026-09-27 03:03 北京时间 · 帖子 · 赞 860
- 链接：https://x.com/poteto/status/2103923390327509419
- 是否有全文：是（post.text）

mfw you try to summon me with "poteto poteto poteto" https://t.co/EH7Zfr96Dp

## 2026-09-27 03:10 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2103925113586610517
- 是否有全文：是（post.text）

RT @theo: @NielsRogge Cursor runs 10x better than it did at the start of the year wtf are you even saying man

## 2026-09-28 01:21 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2104260214203764822
- 是否有全文：是（post.text）

RT @petergyang: "Everything I touch with my keyboard and mouse, I try to delegate to my bots."

Here's my new episode with @poteto and @pen…

## 2026-09-29 06:43 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2104703616737292426
- 是否有全文：是（post.text）

RT @clairevo: we've been very happily testing Team Bots at @cxodev - our favorite is Quincy Quickquote that @zachdavis makes that has acces…

## 2026-09-29 07:27 北京时间 · 帖子 · 赞 1177
- 链接：https://x.com/poteto/status/2104714676978479423
- 是否有全文：是（post.text）

this month i joined the four comma club https://t.co/1DadOti7MS

## 2026-09-29 09:27 北京时间 · 长线程 · 赞 13595
- 链接：https://x.com/poteto/status/2104744961904394699
- 线程帖数：3

### 1. 2026-09-29 09:27 北京时间 · https://x.com/poteto/status/2104744961904394699

this has become one of my most used prompts recently:

&gt; restate in your own words what you think my goals are and what the problem i'm trying to solve is

### 2. 2026-09-29 09:30 北京时间 · https://x.com/poteto/status/2104745542828122358

just yap for 10 minutes over voice and then ask it to restate the problem and your goals

### 3. 2026-09-29 10:01 北京时间 · https://x.com/poteto/status/2104753484017160650

check out my guide for more tips! https://t.co/guWq1seRoa

## 2026-09-29 10:23 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2104758967411097759
- 是否有全文：是（post.text）

RT @SpaceX: Liftoff of Starship's first orbital flight https://t.co/vG6QWlpwnY

## 2026-09-30 03:26 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2105016292403225051
- 是否有全文：是（post.text）

RT @cursor_ai: Cursor can now build charts and diagrams right in the chat.

Use /visualize to analyze data and see the answer inline. Avail…

## 2026-09-30 04:22 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2105030393477091479
- 是否有全文：是（post.text）

RT @mattpocockuk: My top 3 skill makers:

- @poteto 
- @dexhorthy
- @emilkowalski

Always learn a ton from reading their skills.

## 2026-09-30 05:47 北京时间 · 帖子 · 赞 1027
- 链接：https://x.com/poteto/status/2105051957258055938
- 是否有全文：是（post.text）

build trebuchets while others build moats

## 2026-09-30 06:45 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2105066407725776931
- 是否有全文：是（post.text）

RT @fredrikalindh: best use of /visualize so far: my agent explaining code changes step by step https://t.co/YGCf7n15dG

## 2026-09-30 23:51 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2105324674083340428
- 是否有全文：是（post.text）

RT @mattpocockuk: Super excited to be interviewing @poteto, live, in ~48 hours on YouTube.

We'll be nerding out about skills, high-velocit…

## 2026-09-30 23:51 北京时间 · 引用帖 · 赞 1434
- 链接：https://x.com/poteto/status/2105324768186777634
- 是否有全文：是（post.text）

extremely excited about this! https://t.co/g2CIcXiLyn

## 2026-10-01 00:37 北京时间 · 长帖 · 赞 3115
- 链接：https://x.com/poteto/status/2105336247548006760
- 是否有全文：是（note_tweet）

having fun at work (and a lot of tokens) will fix you

i was super burnt out at my last job before i joined cursor and spacexai. i even thought that i was no longer cut out to be an engineer! but im happy to say that i'm no longer burnt out and in fact thriving thanks to how much fun im having

## 2026-10-01 04:58 北京时间 · 回复 · 赞 607
- 链接：https://x.com/poteto/status/2105401841018421744
- 是否有全文：是（post.text）

@matanSF @grok look up what all the other parties involved said on X and draw me a shonen manga explaining this long story

## 2026-10-01 05:02 北京时间 · 回复 · 赞 267
- 链接：https://x.com/poteto/status/2105402904635158896
- 是否有全文：是（post.text）

@grok @matanSF thank u i understand now

## 2026-10-01 06:17 北京时间 · 回复 · 赞 28
- 链接：https://x.com/poteto/status/2105421803300778044
- 是否有全文：是（post.text）

@grok @matanSF @grok the story continues, draw page 2 https://t.co/XwxY3iAIqT

## 2026-10-01 06:45 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2105428863933362523
- 是否有全文：是（post.text）

RT @cursor_ai: Innate is a team of 7 building capable robots for everyday life.

"The seven of us here do the work of 50," says Vignesh Ana…

## 2026-10-01 16:33 北京时间 · 线程 · 赞 981
- 链接：https://x.com/poteto/status/2105576730413134291
- 线程帖数：2

### 1. 2026-10-01 16:33 北京时间 · https://x.com/poteto/status/2105576730413134291

i gave my bot my brain so it knows exactly what i want. this is how i fix bugs now https://t.co/ethjIoRqXV

### 2. 2026-10-01 16:33 北京时间 · https://x.com/poteto/status/2105576926593302770

shout out @baltaaazr for the stack trace

## 2026-10-01 23:18 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2105678640344404245
- 是否有全文：是（post.text）

RT @mattpocockuk: Started doing this. Very useful for when you're dictating out a bunch of stuff and you can only half-remember what you've…

## 2026-10-02 02:55 北京时间 · 帖子 · 赞 1173
- 链接：https://x.com/poteto/status/2105733341618253878
- 是否有全文：是（post.text）

when the restaurant only has pepsi instead of coke https://t.co/nFYOXXqsz1

## 2026-10-02 04:38 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2105759369246003443
- 是否有全文：是（post.text）

RT @benjitaylor: Grok, now in 𝕏 Chat. https://t.co/NISQaAzWsb

## 2026-10-02 22:58 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106036117938298958
- 是否有全文：是（post.text）

RT @cu30rry_: Zennで初の本を執筆しました

タイトル通り、pstackの本です！

「pstackがなぜ、エージェントとの開発を圧倒的に進められるのか」だけでなく、pstackの全て（Skill・Principles・Playbook）を詳細に解説してます…

## 2026-10-02 23:52 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106049751460552976
- 是否有全文：是（post.text）

RT @mattpocockuk: In 23 minutes!

## 2026-10-02 23:58 北京时间 · 引用帖 · 赞 708
- 链接：https://x.com/poteto/status/2106051199959265652
- 是否有全文：是（post.text）

going live now!! https://t.co/g2CIcXiLyn

## 2026-10-03 01:53 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106080106313888079
- 是否有全文：是（post.text）

RT @cursor_ai: When Rollouts catches a regression, it finds the offending PR and opens an issue. One click starts a cloud agent to fix it.…

## 2026-10-03 02:16 北京时间 · 引用帖 · 赞 1838
- 链接：https://x.com/poteto/status/2106086031116439565
- 是否有全文：是（post.text）

Enjoy! https://t.co/aGwtPJSVKQ

## 2026-10-03 05:28 北京时间 · 长帖 · 赞 2313
- 链接：https://x.com/poteto/status/2106134336705843554
- 是否有全文：是（note_tweet）

i had a lot of fun chatting with @mattpocockuk today about how i was able to land 2,500 PRs last month! Matt is a wonderful interviewer so i think the interview turned out really interesting

both of our skill plugins work great together, so i recommend giving both a try and picking the best skills that suit your workflow

https://t.co/RS0Mxgoy8n

## 2026-10-03 09:59 北京时间 · 长帖 · 赞 5539
- 链接：https://x.com/poteto/status/2106202416853262408
- 是否有全文：是（note_tweet）

deleting the product
it's funny how you can sometimes tell if a team culture is dysfunctional just by looking at how their app is laid out. behind every feature, or tab in a sidebar likely lies a PM or someone responsible for an OKR.

the problem is when individual performance is measured by these metrics. it becomes the singular focus of the responsible person to make those numbers look good, since it determines whether they get rewarded or axed, even if it comes at the detriment of the overall quality of the product. this is why you mostly see features get added, but rarely removed. if you own a feature, then it being removed feels like an aura loss.

this is even worse in the agentic era when the cost to add features has become so low. you can simply will a new feature into existence overnight and add another tab. but users will notice that you ship your org chart.

teams that make people play silly games under the guise of performance management rarely build great products.

to build a great product you need to first fix your culture

## 2026-10-04 01:30 北京时间 · 帖子 · 赞 860
- 链接：https://x.com/poteto/status/2106436624309768414
- 是否有全文：是（post.text）

where do you see yourself in 10 years https://t.co/A4nz9Gh6Z1

## 2026-10-04 03:49 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106471610576486401
- 是否有全文：是（post.text）

RT @mattpocockuk: My hot take from chatting to @poteto is that we should use MORE abstractions in the AI age

You can use them (combined wi…

## 2026-10-04 08:31 北京时间 · 线程 · 赞 108
- 链接：https://x.com/poteto/status/2106542725017604277
- 线程帖数：2

### 1. 2026-10-04 08:31 北京时间 · https://x.com/poteto/status/2106542725017604277

https://t.co/lOpojdZtT2

### 2. 2026-10-04 08:32 北京时间 · https://x.com/poteto/status/2106542831804502141

also, dr eggbot can also help you make a high quality engineering bot that uses pstack for all its work! https://t.co/ATwFBhCKem

## 2026-10-04 16:40 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106665742846542215
- 是否有全文：是（post.text）

RT @elonmusk: https://t.co/1iJ6XnWSUo

## 2026-10-05 01:49 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106803969024721189
- 是否有全文：是（post.text）

RT @maria_rcks: I made a tier list of everyone I follow https://t.co/XjjqgaRMB2

## 2026-10-05 01:57 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106805936744722727
- 是否有全文：是（post.text）

RT @XFreeze: bot https://t.co/Jt27vzfNey

## 2026-10-05 02:55 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106820514098618794
- 是否有全文：是（post.text）

RT @mrfundman: AI assistants tier list if we being honest https://t.co/xq7IN1JT0Y

## 2026-10-05 03:59 北京时间 · 线程 · 赞 6036
- 链接：https://x.com/poteto/status/2106836662898897115
- 线程帖数：2

### 1. 2026-10-05 03:59 北京时间 · https://x.com/poteto/status/2106836662898897115

See you soon for more ships from The Ship Company. https://t.co/1edaqlYfYY

### 2. 2026-10-05 15:56 北京时间 · https://x.com/poteto/status/2107017042360774732

@JoeGXu his cortisol is spiking

## 2026-10-05 06:58 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106881636822565126
- 是否有全文：是（post.text）

RT @jacobgold: it’s hard work to stay ahead of @poteto but a little internal competition is a good thing… this michelin kitchen is now at a…

## 2026-10-05 07:29 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106889533942022346
- 是否有全文：是（post.text）

RT @poteto: i had a lot of fun chatting with @mattpocockuk today about how i was able to land 2,500 PRs last month! Matt is a wonderful int…

## 2026-10-05 07:44 北京时间 · 线程 · 赞 1873
- 链接：https://x.com/poteto/status/2106893179605876927
- 线程帖数：2

### 1. 2026-10-05 07:44 北京时间 · https://x.com/poteto/status/2106893179605876927

if you're wondering how we ship thousands of PRs, check out this talk! and then watch https://t.co/U7e4nfhZ1W for the extended Q&amp;A with the one and only @mattpocockuk https://t.co/n3GzFK0W5t

### 2. 2026-10-06 01:48 北京时间 · https://x.com/poteto/status/2107165977813410118

@rachpradhan @mattpocockuk yes i was born there!

## 2026-10-05 07:47 北京时间 · 回复 · 赞 10
- 链接：https://x.com/poteto/status/2106894073328247082
- 是否有全文：是（post.text）

@NateWiki @mattpocockuk https://t.co/U7e4nfhZ1W is the original!

## 2026-10-05 07:51 北京时间 · 回复 · 赞 33
- 链接：https://x.com/poteto/status/2106894888814137460
- 是否有全文：是（post.text）

@IamEmily2050 @mattpocockuk if you spend the tokens upfront to improve your agents' environment so they fall into a pit of success, you'll spend less tokens in the long run on reworking things

## 2026-10-05 07:52 北京时间 · 回复 · 赞 13
- 链接：https://x.com/poteto/status/2106895160298852470
- 是否有全文：是（post.text）

@shroom_daddy @mattpocockuk try dr eggbot, he creates high quality bots for you. for engineering bots they'll come with pstack out of the box

https://t.co/ATwFBhCKem

## 2026-10-05 07:52 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2106895217765105736
- 是否有全文：是（post.text）

@positronx_ @mattpocockuk https://t.co/Bd3jnsSRXs

## 2026-10-05 07:57 北京时间 · 回复 · 赞 40
- 链接：https://x.com/poteto/status/2106896497120022837
- 是否有全文：是（post.text）

@engineering_bae yum

## 2026-10-05 07:58 北京时间 · 回复 · 赞 101
- 链接：https://x.com/poteto/status/2106896807406260579
- 是否有全文：是（post.text）

@woosal1337 🥺🥺

## 2026-10-05 08:11 北京时间 · 回复 · 赞 27
- 链接：https://x.com/poteto/status/2106900122433212575
- 是否有全文：是（post.text）

@thecsguy share!

## 2026-10-05 08:36 北京时间 · 回复 · 赞 30
- 链接：https://x.com/poteto/status/2106906330065944990
- 是否有全文：是（post.text）

@jacobgold yes! why not todaymaxxing

## 2026-10-05 08:43 北京时间 · 回复 · 赞 214
- 链接：https://x.com/poteto/status/2106907980587573512
- 是否有全文：是（post.text）

@atomkirk have you watched my talk?

## 2026-10-05 08:48 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2106909440419209316
- 是否有全文：是（post.text）

RT @eriqbre: @poteto Omg, I used this today and I’m developing 10-20x faster, I’ve ripped through a week of features so far. Thank you @pot…

## 2026-10-05 09:09 北京时间 · 长帖 · 赞 230
- 链接：https://x.com/poteto/status/2106914608745427204
- 线程帖数：3

### 1. 2026-10-05 09:09 北京时间 · https://x.com/poteto/status/2106914608745427204

yeah i feel like there are a lot of parallels between systems that provide constraints (eg type systems) and using agents effectively and at scale. when you are dealing with extreme volume that you cannot control directly you have no choice but to shape the environment. i was inspired by my own journey trying to use typescript effectively

https://t.co/YJU1krpsCp

### 2. 2026-10-05 09:24 北京时间 · https://x.com/poteto/status/2106918515060162906

@PSkinnerTech https://t.co/7ah89YVpk1

### 3. 2026-10-05 10:51 北京时间 · https://x.com/poteto/status/2106940333456335204

@SooKianSheng @PSkinnerTech it’s called capital preservation

## 2026-10-05 09:17 北京时间 · 长帖 · 赞 2864
- 链接：https://x.com/poteto/status/2106916667599278365
- 是否有全文：是（note_tweet）

everything i know about managing agents i learned from the amazing programmers and computer scientists that came before

constraints in your codebase are freeing for both humans and agents! this has always been true, but if you were a small dev team you likely never had to think that deeply because you could trust your fellow programmers to write code and review well

but large companies have had to solve this problem since even before agents. because before you had agent slop, you had human slop. lots of engineers wrote bad code out of necessity (eg backend engineer forced to write frontend or reverse). the solution to this was constraints: lint rules, smarter compilers and diagnostics, high quality tests, investments into observability, and so on

the arrival of agents just means that big company problems are now everyone's problems. the good news is that none of this is really that novel: it's just good engineering

https://t.co/ykgu52qBqB

## 2026-10-05 09:25 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2106918759147696601
- 是否有全文：是（post.text）

@onpardev i read that book a long time ago in my manager days!

## 2026-10-05 09:28 北京时间 · 回复 · 赞 28
- 链接：https://x.com/poteto/status/2106919381284643257
- 是否有全文：是（post.text）

@kylemathews true

## 2026-10-05 09:32 北京时间 · 回复 · 赞 23
- 链接：https://x.com/poteto/status/2106920377503088734
- 是否有全文：是（post.text）

@singhai very true

## 2026-10-05 10:19 北京时间 · 回复 · 赞 594
- 链接：https://x.com/poteto/status/2106932337963630862
- 是否有全文：是（post.text）

@rudrank ooh i love Korea! if the bot got the timezone wrong it’s probably because it didn’t use a tool to look it up properly. right click on it in the sidebar and send me the id and i can check

also if you need any Seoul recommendations let me know!!

## 2026-10-05 10:22 北京时间 · 回复 · 赞 76
- 链接：https://x.com/poteto/status/2106933039335161881
- 是否有全文：是（post.text）

@rudrank @ajambrosino https://t.co/usLXMSuIwa

## 2026-10-05 10:37 北京时间 · 回复 · 赞 22
- 链接：https://x.com/poteto/status/2106936711628665223
- 是否有全文：是（post.text）

@atomkirk i totally understand the skepticism so let me know what you think! it’s a bit long, recommend watching on 2x https://t.co/Gk6Rn9k3Qi

## 2026-10-05 10:39 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2106937388308336822
- 是否有全文：是（post.text）

@alexbadrishvili Lol good times

## 2026-10-05 10:47 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2106939335258075376
- 是否有全文：是（post.text）

@onpardev absolutely. we now have a magic chat box that can build anything you want, so being able to express your intent clearly is almost a superpower now

## 2026-10-05 10:47 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2106939400810893552
- 是否有全文：是（post.text）

@onpardev next bottleneck is restraint

## 2026-10-05 10:49 北京时间 · 线程 · 赞 8
- 链接：https://x.com/poteto/status/2106939865795612961
- 线程帖数：2

### 1. 2026-10-05 10:49 北京时间 · https://x.com/poteto/status/2106939865795612961

@rudrank we will keep making it better!

### 2. 2026-10-05 13:42 北京时间 · https://x.com/poteto/status/2106983246210982169

@rudrank oh turns out we weren't sending your client's timezone but the bot's computer - fixing!

## 2026-10-05 11:29 北京时间 · 回复 · 赞 301
- 链接：https://x.com/poteto/status/2106949757403038111
- 是否有全文：是（post.text）

@larsencc proud to work at The Ship Company

## 2026-10-05 11:30 北京时间 · 回复 · 赞 21
- 链接：https://x.com/poteto/status/2106950154146439403
- 是否有全文：是（post.text）

@karrisaarinen very true!

## 2026-10-05 13:06 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2106974286221312373
- 是否有全文：是（post.text）

@xavi3r @dreamworks2050 🫪

## 2026-10-05 13:51 北京时间 · 回复 · 赞 13
- 链接：https://x.com/poteto/status/2106985576042053784
- 是否有全文：是（post.text）

@zachlloydtweets great post!

## 2026-10-05 13:55 北京时间 · 回复 · 赞 45
- 链接：https://x.com/poteto/status/2106986680989442062
- 是否有全文：是（post.text）

@bchani___ love to see it

## 2026-10-05 14:53 北京时间 · 线程 · 赞 1004
- 链接：https://x.com/poteto/status/2107001185572155418
- 线程帖数：2

### 1. 2026-10-05 14:53 北京时间 · https://x.com/poteto/status/2107001185572155418

@OdraivK gg ferkin ez

### 2. 2026-10-05 14:59 北京时间 · https://x.com/poteto/status/2107002720981029220

@EmilioSchwaiger @OdraivK ehe really? ferkin ez

## 2026-10-05 15:05 北京时间 · 线程 · 赞 715
- 链接：https://x.com/poteto/status/2107004345363665089
- 线程帖数：2

### 1. 2026-10-05 15:05 北京时间 · https://x.com/poteto/status/2107004345363665089

@martin_casado https://t.co/YkYfaKzq18

### 2. 2026-10-05 15:15 北京时间 · https://x.com/poteto/status/2107006658769752206

@karenseah @martin_casado it's romaji for ポテト

## 2026-10-05 15:07 北京时间 · 回复 · 赞 140
- 链接：https://x.com/poteto/status/2107004618115002569
- 是否有全文：是（post.text）

@moby763canary21 👀

## 2026-10-05 16:00 北京时间 · 回复 · 赞 117
- 链接：https://x.com/poteto/status/2107018066345468319
- 是否有全文：是（post.text）

@Dr_Gingerballs not reinventing anything dr gingerballs https://t.co/fcA3D07Peo

## 2026-10-05 23:25 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107130012554191319
- 是否有全文：是（post.text）

RT @DanielLockyer: Shoutout to pstack and Opus 5.5 for optimizing production deploy time by ~30%

Give your agent full access to deploy log…

## 2026-10-05 23:39 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107133649149899121
- 是否有全文：是（post.text）

RT @housecor: Excellent agentic coding interview. 

Key points:

Build a “trust ladder”. The more you can constrain the agent’s output, the…

## 2026-10-05 23:58 北京时间 · 回复 · 赞 76
- 链接：https://x.com/poteto/status/2107138303401357759
- 是否有全文：是（post.text）

@morganlinton working on it

## 2026-10-05 23:58 北京时间 · 回复 · 赞 132
- 链接：https://x.com/poteto/status/2107138445772812721
- 是否有全文：是（post.text）

@jpschroeder still lots to improve! thanks for your support

## 2026-10-05 23:59 北京时间 · 回复 · 赞 49
- 链接：https://x.com/poteto/status/2107138562122776849
- 是否有全文：是（post.text）

@jkup @OpenAI congrats!

## 2026-10-06 00:02 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107139403600797882
- 是否有全文：是（post.text）

RT @DanielLockyer: I've shipped 19 performance-related PRs solely with pstack so far today

## 2026-10-06 01:17 北京时间 · 长帖 · 赞 2624
- 链接：https://x.com/poteto/status/2107158163145576902
- 线程帖数：8

### 1. 2026-10-06 01:17 北京时间 · https://x.com/poteto/status/2107158163145576902

new pstack skill: /poteto-help in v0.15.13!

i should've made this one sooner, but if you're ever wondering how pstack can help you, you can now ask /poteto-help! i fed it all the guides i've written, so anytime you're not sure if a pstack skill or poteto-mode would help - just ask! 

https://t.co/nqeRdY62ee

### 2. 2026-10-06 01:23 北京时间 · https://x.com/poteto/status/2107159719433650470

@Treynor87 it is not but maybe i can distill myself into the skill 🤔

### 3. 2026-10-06 01:23 北京时间 · https://x.com/poteto/status/2107159837301981640

@PedroAnibarro it is auto updated!

### 4. 2026-10-06 01:24 北京时间 · https://x.com/poteto/status/2107159949487034872

@EmilioSchwaiger poteted

### 5. 2026-10-06 01:31 北京时间 · https://x.com/poteto/status/2107161688265113630

@altryne its auto updated! just type /poteto-help

### 6. 2026-10-06 02:24 北京时间 · https://x.com/poteto/status/2107175192078553224

maybe i should've called this skill /grill-poteto

### 7. 2026-10-06 04:05 北京时间 · https://x.com/poteto/status/2107200432217157674

@voidxy2k thank you! 🙏

### 8. 2026-10-06 07:26 北京时间 · https://x.com/poteto/status/2107251208188756137

@TilburyCody checking

## 2026-10-06 01:27 北京时间 · 回复 · 赞 105
- 链接：https://x.com/poteto/status/2107160642016903502
- 是否有全文：是（post.text）

@0xCodez wow u decorated my office

## 2026-10-06 01:27 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107160733167583621
- 是否有全文：是（post.text）

RT @MrSage: pstack going brrrrr https://t.co/79Tr0Jb3Rm

## 2026-10-06 01:30 北京时间 · 长线程 · 赞 141
- 链接：https://x.com/poteto/status/2107161410216280348
- 线程帖数：3

### 1. 2026-10-06 01:30 北京时间 · https://x.com/poteto/status/2107161410216280348

@its_jeremy_hon not true, you can adopt these skills incrementally

### 2. 2026-10-06 02:04 北京时间 · https://x.com/poteto/status/2107170147979125135

@lumirth @its_jeremy_hon for example you can just start with using one skill like https://t.co/L843nC14l4

### 3. 2026-10-06 05:06 北京时间 · https://x.com/poteto/status/2107216001955999852

@andrestaltz @its_jeremy_hon yes! the best part of skills are that it's just markdown, and you can mold it into whatever form works best for you to let you trust your agents

## 2026-10-06 02:12 北京时间 · 回复 · 赞 206
- 链接：https://x.com/poteto/status/2107172156081881539
- 是否有全文：是（post.text）

@thsottiaux @ai_for_success https://t.co/8KvTK7n7vD

## 2026-10-06 02:33 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2107177282548933024
- 是否有全文：是（post.text）

@MKassabov @MichaelArnaldi i love type systems

## 2026-10-06 02:34 北京时间 · 回复 · 赞 18
- 链接：https://x.com/poteto/status/2107177609117552910
- 是否有全文：是（post.text）

@pappapez @clojure_conj would love to watch! please share when its up

## 2026-10-06 02:41 北京时间 · 回复 · 赞 816
- 链接：https://x.com/poteto/status/2107179322335535340
- 是否有全文：是（post.text）

@thsottiaux Now you can eat french fries 50% faster

## 2026-10-06 03:06 北京时间 · 长线程 · 赞 4
- 链接：https://x.com/poteto/status/2107185764232806641
- 线程帖数：3

### 1. 2026-10-06 03:06 北京时间 · https://x.com/poteto/status/2107185764232806641

@Mikewatson_real looking

### 2. 2026-10-06 03:07 北京时间 · https://x.com/poteto/status/2107186049135022138

@douglastweets yeah lots to improve there! we will have an answer for this very soon

### 3. 2026-10-06 06:40 北京时间 · https://x.com/poteto/status/2107239628323561538

@happynino22 we don't need cringe gimmicks, our team is already shipping daily

## 2026-10-06 03:10 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107186699692659138
- 是否有全文：是（post.text）

RT @johnbai: Someone pointed out that voice call demos should probably have sound.
So here’s another exploration, this time with audio http…

## 2026-10-06 03:23 北京时间 · 长线程 · 赞 5
- 链接：https://x.com/poteto/status/2107189952413073504
- 线程帖数：4

### 1. 2026-10-06 03:23 北京时间 · https://x.com/poteto/status/2107189952413073504

@finebutwhy what we can improve? cc @parker__conrad

### 2. 2026-10-06 03:31 北京时间 · https://x.com/poteto/status/2107191880572395580

@YanqingCheng we do show the transcript, it opens up a bottom sheet if you click on this voice call row https://t.co/WCeXBdGfAl

### 3. 2026-10-06 03:31 北京时间 · https://x.com/poteto/status/2107191975078511035

@YanqingCheng maybe we can make it more obvious though, cc @parker__conrad

### 4. 2026-10-06 04:03 北京时间 · https://x.com/poteto/status/2107199937243136066

@Layton_Gott he's taking notes

## 2026-10-06 03:25 北京时间 · 回复 · 赞 443
- 链接：https://x.com/poteto/status/2107190449077444943
- 是否有全文：是（post.text）

@matteing Space is incredible https://t.co/HURF26FtEY

## 2026-10-06 03:44 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2107195282995995126
- 是否有全文：是（post.text）

@zkwentz congrats!!

## 2026-10-06 03:48 北京时间 · 回复 · 赞 258
- 链接：https://x.com/poteto/status/2107196241910394897
- 是否有全文：是（post.text）

@lennysan @thsottiaux what an incredibly brave thing to say 👏👏👏

## 2026-10-06 03:56 北京时间 · 线程 · 赞 32
- 链接：https://x.com/poteto/status/2107198145587519714
- 线程帖数：2

### 1. 2026-10-06 03:56 北京时间 · https://x.com/poteto/status/2107198145587519714

@nayshins huge! first of many

### 2. 2026-10-06 03:57 北京时间 · https://x.com/poteto/status/2107198626481221987

@nayshins just a humble poteto

## 2026-10-06 03:59 北京时间 · 回复 · 赞 273
- 链接：https://x.com/poteto/status/2107198992941768976
- 是否有全文：是（post.text）

@iruletheworldmo where reset

## 2026-10-06 04:04 北京时间 · 回复 · 赞 27
- 链接：https://x.com/poteto/status/2107200209868714344
- 是否有全文：是（post.text）

@KINGiTAJ welcome!

## 2026-10-06 04:17 北京时间 · 线程 · 赞 823
- 链接：https://x.com/poteto/status/2107203501881532523
- 线程帖数：2

### 1. 2026-10-06 04:17 北京时间 · https://x.com/poteto/status/2107203501881532523

@KatieMiller the dots are finally connecting https://t.co/6XIiNRZZ6I

### 2. 2026-10-06 08:58 北京时间 · https://x.com/poteto/status/2107274175891329526

@dagostpro @KatieMiller i was raised on the internet

## 2026-10-06 04:41 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2107209706309837151
- 是否有全文：是（post.text）

@aarondevs @jacobgold try the new /poteto-help skill in pstack! will teach you everything you need to know

## 2026-10-06 04:43 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2107209984392270037
- 是否有全文：是（post.text）

@adriandmitroca @DanielLockyer me

## 2026-10-06 05:27 北京时间 · 长线程 · 赞 318
- 链接：https://x.com/poteto/status/2107221225387041251
- 线程帖数：4

### 1. 2026-10-06 05:27 北京时间 · https://x.com/poteto/status/2107221225387041251

@samarthap_ good one https://t.co/590r757pXv

### 2. 2026-10-06 05:47 北京时间 · https://x.com/poteto/status/2107226186883670189

@samarthap_ @larsencc its okay Semarth

### 3. 2026-10-06 05:58 北京时间 · https://x.com/poteto/status/2107228925978104241

@samarthap_ @larsencc https://t.co/imEyfBD4oJ

### 4. 2026-10-06 12:58 北京时间 · https://x.com/poteto/status/2107334574758117425

@OSSCody @samarthap_ https://t.co/21mRvVJvtj

## 2026-10-06 05:32 北京时间 · 回复 · 赞 120
- 链接：https://x.com/poteto/status/2107222415789146478
- 是否有全文：是（post.text）

@myfear a whole new world we live in

## 2026-10-06 05:44 北京时间 · 回复 · 赞 37
- 链接：https://x.com/poteto/status/2107225510963273943
- 是否有全文：是（post.text）

@UziObi much more to improve!

## 2026-10-06 06:33 北京时间 · 回复 · 赞 1279
- 链接：https://x.com/poteto/status/2107237777914187852
- 是否有全文：是（post.text）

@stalkermustang 28 days of hype

## 2026-10-06 06:47 北京时间 · 长线程 · 赞 14
- 链接：https://x.com/poteto/status/2107241169294090288
- 线程帖数：4

### 1. 2026-10-06 06:47 北京时间 · https://x.com/poteto/status/2107241169294090288

@thecsguy i dont think you need to be invited, just make a template and post! instructions are in the quoted post

### 2. 2026-10-06 06:47 北京时间 · https://x.com/poteto/status/2107241362085347400

@dkfiander terms are here: https://t.co/OhwrxyTCQU

### 3. 2026-10-06 07:17 北京时间 · https://x.com/poteto/status/2107248811106251064

@NickADobos lfg!!

### 4. 2026-10-06 07:37 北京时间 · https://x.com/poteto/status/2107253925481259023

@NickADobos i believe we are working on allowing community plugins in, just pending some design work

## 2026-10-06 06:51 北京时间 · 长线程 · 赞 1741
- 链接：https://x.com/poteto/status/2107242190477095401
- 线程帖数：3

### 1. 2026-10-06 06:51 北京时间 · https://x.com/poteto/status/2107242190477095401

@beginbot dots

### 2. 2026-10-06 07:02 北京时间 · https://x.com/poteto/status/2107245110048272602

@meltingdiodes @beginbot just doing it for the love of the game

### 3. 2026-10-06 08:52 北京时间 · https://x.com/poteto/status/2107272652104864055

@sunrao @beginbot https://t.co/u4vHwQz5on

## 2026-10-06 07:01 北京时间 · 长帖 · 赞 887
- 链接：https://x.com/poteto/status/2107244768917172618
- 线程帖数：3

### 1. 2026-10-06 07:01 北京时间 · https://x.com/poteto/status/2107244768917172618

love t3code! Projects in cursor are just too good though. you don't need to see threads cluttering up your sidebar if you have a smart coordinator managing them for you. it's entirely changed how i use agents. you'll find that threads and side chats just become busy work for you to manage - when an agent could do it for you

### 2. 2026-10-06 07:04 北京时间 · https://x.com/poteto/status/2107245492874977790

@kr0der @t3dotcodes @theo @maria_rcks pls copy projects

### 3. 2026-10-06 07:38 北京时间 · https://x.com/poteto/status/2107254021115515349

@altryne @kr0der @t3dotcodes ack

## 2026-10-06 08:00 北京时间 · 回复 · 赞 100
- 链接：https://x.com/poteto/status/2107259729634566342
- 是否有全文：是（post.text）

@chrispark we will miss you!

## 2026-10-06 08:05 北京时间 · 回复 · 赞 36
- 链接：https://x.com/poteto/status/2107260973489016898
- 是否有全文：是（post.text）

@uzairansar nice

## 2026-10-06 08:16 北京时间 · 回复 · 赞 119
- 链接：https://x.com/poteto/status/2107263806401622366
- 是否有全文：是（post.text）

@Sauers_ concerning

## 2026-10-06 08:59 北京时间 · 回复 · 赞 50
- 链接：https://x.com/poteto/status/2107274622484000959
- 是否有全文：是（post.text）

@zeeg @theo

## 2026-10-06 09:34 北京时间 · 长线程 · 赞 1120
- 链接：https://x.com/poteto/status/2107283395831357610
- 线程帖数：3

### 1. 2026-10-06 09:34 北京时间 · https://x.com/poteto/status/2107283395831357610

@RoundtableSpace https://t.co/MamWNB9tUl

### 2. 2026-10-06 13:40 北京时间 · https://x.com/poteto/status/2107345337514152075

@jbeebae @RoundtableSpace maybe

### 3. 2026-10-06 13:41 北京时间 · https://x.com/poteto/status/2107345511720366505

@xpcharan @johnsonfzzz @RoundtableSpace @thsottiaux bruh look at the post above it

## 2026-10-06 09:42 北京时间 · 回复 · 赞 432
- 链接：https://x.com/poteto/status/2107285390415802385
- 是否有全文：是（post.text）

@TimJayas i post for the love of the game

## 2026-10-06 10:01 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2107290149969371391
- 是否有全文：是（post.text）

@andrewingram love it!

## 2026-10-06 10:51 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107302799415583124
- 是否有全文：是（post.text）

RT @michaelnicollsx: Congrats to @reflection_ai - trained on @spacexai compute!

## 2026-10-06 11:05 北京时间 · 回复 · 赞 84
- 链接：https://x.com/poteto/status/2107306183405249012
- 是否有全文：是（post.text）

@jacobgold if only there were a place to do that

## 2026-10-06 11:54 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2107318462154674303
- 是否有全文：是（post.text）

@ryanthawks very cool!

## 2026-10-06 11:55 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2107318868314374547
- 是否有全文：是（post.text）

@third_street like for writing code?

## 2026-10-06 11:56 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2107319010102820903
- 是否有全文：是（post.text）

@ChuongPhanVinh its recorded, sign up and you'll get it sent to your inbox!

## 2026-10-06 11:56 北京时间 · 回复 · 赞 22
- 链接：https://x.com/poteto/status/2107319110799708453
- 是否有全文：是（post.text）

@StevenA50510698 @thsottiaux he already knows our product very well

## 2026-10-06 11:58 北京时间 · 引用帖 · 赞 979
- 链接：https://x.com/poteto/status/2107319565969707185
- 是否有全文：是（post.text）

.@parkersmith is a 🐐ed engineer, give him a follow and don't miss this workshop! https://t.co/UkM3xogfER

## 2026-10-06 12:03 北京时间 · 回复 · 赞 848
- 链接：https://x.com/poteto/status/2107320698381504664
- 是否有全文：是（post.text）

@thsottiaux meh

## 2026-10-06 12:13 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2107323393842552934
- 是否有全文：是（post.text）

@Deep_Alpha_af @beginbot the duality of poteto

## 2026-10-06 12:25 北京时间 · 回复 · 赞 27
- 链接：https://x.com/poteto/status/2107326353712509096
- 是否有全文：是（post.text）

@johnsonfzzz @RoundtableSpace @thsottiaux started it

## 2026-10-06 12:32 北京时间 · 长线程 · 赞 550
- 链接：https://x.com/poteto/status/2107328104733774070
- 线程帖数：3

### 1. 2026-10-06 12:32 北京时间 · https://x.com/poteto/status/2107328104733774070

@aarnogau bro is hardstuck

### 2. 2026-10-06 13:27 北京时间 · https://x.com/poteto/status/2107341938320122025

@pokehaz98 @aarnogau when i used to play rivals with my duo https://t.co/nAIC01fcwm

### 3. 2026-10-06 15:41 北京时间 · https://x.com/poteto/status/2107375595458105520

@aarnogau aoe dmg

## 2026-10-06 13:00 北京时间 · 长线程 · 赞 9
- 链接：https://x.com/poteto/status/2107335106641973356
- 线程帖数：3

### 1. 2026-10-06 13:00 北京时间 · https://x.com/poteto/status/2107335106641973356

@HeyEyds yes that's possible! just ask your bot to watch over your cloud agent

### 2. 2026-10-06 13:50 北京时间 · https://x.com/poteto/status/2107347786429870149

@alecneon team is working on it!

### 3. 2026-10-06 13:50 北京时间 · https://x.com/poteto/status/2107347827194245425

@TilburyCody you should have a response now!

## 2026-10-06 13:07 北京时间 · 回复 · 赞 82
- 链接：https://x.com/poteto/status/2107337004375748744
- 是否有全文：是（post.text）

@Deepusleepy absolute cinema

## 2026-10-06 13:07 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107337017470353775
- 是否有全文：是（post.text）

RT @Deepusleepy: made an anime music video of @poteto vs OpenAI 

ft. The Reset Company and The Ship Company

gg ferkin ez (with love to bo…

## 2026-10-06 13:10 北京时间 · 线程 · 赞 687
- 链接：https://x.com/poteto/status/2107337615116763441
- 线程帖数：2

### 1. 2026-10-06 13:10 北京时间 · https://x.com/poteto/status/2107337615116763441

🥔🥔🥔 https://t.co/jg6RZ5bjJl

### 2. 2026-10-06 14:45 北京时间 · https://x.com/poteto/status/2107361550529069341

@goncabecinha @RayFernando1337 has a lot of great content!

## 2026-10-06 13:56 北京时间 · 回复 · 赞 71
- 链接：https://x.com/poteto/status/2107349229224206346
- 是否有全文：是（post.text）

@injaneity @thsottiaux try using cloud agents (and projects) with bots - just ask it to spawn a project or cloud agent on any supported model

## 2026-10-06 14:24 北京时间 · 回复 · 赞 13
- 链接：https://x.com/poteto/status/2107356179030802739
- 是否有全文：是（post.text）

@third_street hmm check out @lingxi's guide! https://t.co/XXORTdVM8F

## 2026-10-06 14:31 北京时间 · 回复 · 赞 28
- 链接：https://x.com/poteto/status/2107358187741741555
- 是否有全文：是（post.text）

@Dimillian cool! did something similar for our lil card game https://t.co/4kNXzAHKhn

## 2026-10-06 14:43 北京时间 · 回复 · 赞 62
- 链接：https://x.com/poteto/status/2107361171779281099
- 是否有全文：是（post.text）

@thsottiaux @DhruvJain08 hi

## 2026-10-06 14:56 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2107364363413901571
- 是否有全文：是（post.text）

@Skaigie @TheGeorgePu yeah true im kinda sleepy

## 2026-10-06 16:07 北京时间 · 线程 · 赞 263
- 链接：https://x.com/poteto/status/2107382250451153158
- 线程帖数：2

### 1. 2026-10-06 16:07 北京时间 · https://x.com/poteto/status/2107382250451153158

@thsottiaux https://t.co/L9Y1b7pwyb

### 2. 2026-10-06 16:13 北京时间 · https://x.com/poteto/status/2107383850083230000

@thsottiaux just put the reset in the bag bro

## 2026-10-06 16:16 北京时间 · 长线程 · 赞 157
- 链接：https://x.com/poteto/status/2107384501328601469
- 线程帖数：3

### 1. 2026-10-06 16:16 北京时间 · https://x.com/poteto/status/2107384501328601469

@ai_for_success @thsottiaux https://t.co/Qq21Zu7Q6d

### 2. 2026-10-06 16:23 北京时间 · https://x.com/poteto/status/2107386299720351880

@D_Is_Purple @ai_for_success @thsottiaux he literally tagged me

### 3. 2026-10-06 16:31 北京时间 · https://x.com/poteto/status/2107388350714053062

@ai_for_success alright @thsottiaux im going to bed you can post without fear now

## 2026-10-06 16:19 北京时间 · 回复 · 赞 569
- 链接：https://x.com/poteto/status/2107385148463608216
- 是否有全文：是（post.text）

@stepango @thsottiaux @X he will never eat french fries again

## 2026-10-06 23:48 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107498315919319448
- 是否有全文：是（post.text）

RT @DanielLockyer: pstack just autonomously found and fixed a chronic event loop stall caused by an O(n^3) issue in code

160x speedup 🤠 ht…

## 2026-10-07 00:02 北京时间 · 回复 · 赞 99
- 链接：https://x.com/poteto/status/2107501837293338742
- 是否有全文：是（post.text）

@KSimback We recently launched Team Bots! Just hit the + and create one and your bot can be shared with your whole team. You can even add them to Slack

## 2026-10-07 00:45 北京时间 · 长线程 · 赞 6
- 链接：https://x.com/poteto/status/2107512616314925146
- 线程帖数：7

### 1. 2026-10-07 00:45 北京时间 · https://x.com/poteto/status/2107512616314925146

@KaranRBeghi absolutely! the primary bot is also the one with proactivity, so it's quite powerful to use as your main coordinator as it can suggest things to you with its own initiative

### 2. 2026-10-07 00:50 北京时间 · https://x.com/poteto/status/2107513933838065821

@gocronk yes this is where you might want to connect an issue tracker as a queue and as a form of memory, so your bots can dedupe / search for related issues first

### 3. 2026-10-07 00:53 北京时间 · https://x.com/poteto/status/2107514676401893740

it looks different in every domain but for engineering for example it's shipping it, whether its a bugfix or new feature. another e2e example:

- customer has a feature request or a bug report
- the issue is high pri and highly requested by many other customers
- bots use cloud agents to build, test, and verify the work
- the PR is shipped and your customers use them
- repeat!

### 4. 2026-10-07 00:54 北京时间 · https://x.com/poteto/status/2107514896774795463

@shiroyasha9_ we have a free trial! 

https://t.co/l2tHbsHHIP

### 5. 2026-10-07 00:57 北京时间 · https://x.com/poteto/status/2107515523034726588

@KaranRBeghi definitely check our workshops out today!

https://t.co/HgvRUt0EUN

### 6. 2026-10-07 01:01 北京时间 · https://x.com/poteto/status/2107516529722208311

@paulkruegel shipping

### 7. 2026-10-07 09:13 北京时间 · https://x.com/poteto/status/2107640440908595699

@caiopizzol i get a couple of agents to run the app on their own computer, using a test account against our prod environment and click around like a real user to find issues

## 2026-10-07 01:07 北京时间 · 回复 · 赞 104
- 链接：https://x.com/poteto/status/2107518148949995905
- 是否有全文：是（post.text）

@alxfazio this is solved 

https://t.co/fVVFg4T5R8

## 2026-10-07 01:15 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2107520037666136125
- 是否有全文：是（post.text）

@paulenzCH i think high quality unit tests still have their place and will save you time and money! but yeah agents tend to write a lot of slop tests, so you will want to have some skills created to teach them to write better ones

## 2026-10-07 01:15 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2107520157920936245
- 是否有全文：是（post.text）

@DaveVanStory try this

https://t.co/5hKGpR9DvP

## 2026-10-07 01:16 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2107520417078653277
- 是否有全文：是（post.text）

@jeremybosma_ you tell it

## 2026-10-07 01:16 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2107520478856487350
- 是否有全文：是（post.text）

@donniecornwell pacing the poteto frontier

## 2026-10-07 01:17 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2107520739645726845
- 是否有全文：是（post.text）

@0xtomdaniel many ways to split:

- create specialist bots that do one part of your workflow
- or a cursor cloud agent
- ask your bot to create skills

## 2026-10-07 01:29 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2107523759926321172
- 是否有全文：是（post.text）

@farzeenilya not really, the overlap between people who do knowledge work and those who also do coding as part of their job isn't super high. personally i don't think creating a "super app" is the way to go, you just get a big complicated mess

## 2026-10-07 01:49 北京时间 · 回复 · 赞 18
- 链接：https://x.com/poteto/status/2107528644398854576
- 是否有全文：是（post.text）

@CBiermannQ we use @linear

## 2026-10-07 01:49 北京时间 · 回复 · 赞 30
- 链接：https://x.com/poteto/status/2107528806361895280
- 是否有全文：是（post.text）

@johnsonfzzz so i'm no longer the bottleneck

## 2026-10-07 01:51 北京时间 · 长线程 · 赞 217
- 链接：https://x.com/poteto/status/2107529149355319657
- 线程帖数：3

### 1. 2026-10-07 01:51 北京时间 · https://x.com/poteto/status/2107529149355319657

this was all possible because we have a high quality verification skill (https://t.co/LTkFSzFc4n)! create one of your own using pstack

https://t.co/lOpojdZtT2

### 2. 2026-10-07 05:30 北京时间 · https://x.com/poteto/status/2107584297351970839

@andrestaltz we use this to make a verification skill for our apps, then fuzzing just means running through all the features like an e2e test on a real test user account against the prod backend. the agent will click around and try to use features like a real user

https://t.co/LTkFSzFc4n

### 3. 2026-10-07 20:20 北京时间 · https://x.com/poteto/status/2107808299634839885

@thsottiaux Bro is taking “I don’t write code anymore” too literally

## 2026-10-07 01:52 北京时间 · 回复 · 赞 21
- 链接：https://x.com/poteto/status/2107529532144234937
- 是否有全文：是（post.text）

@Xanares yup, they run your code in their own VM and take videos and screenshots. those artifacts are what i primarily review these days

try this skill to make your own high quality verification skill 
https://t.co/LTkFSzFc4n

## 2026-10-07 02:10 北京时间 · 回复 · 赞 43
- 链接：https://x.com/poteto/status/2107533903133348174
- 是否有全文：是（post.text）

@msfeldstein @shaoruu thank you for everything https://t.co/8P5DDsl70B

## 2026-10-07 02:27 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2107538297509777871
- 是否有全文：是（post.text）

@aapakari it would notify me and pause the release!

## 2026-10-07 02:29 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2107538850344296622
- 是否有全文：是（post.text）

@brophdawg11 @AlemTuzlak most of my PRs are refactoring, performance improvements, bug fixes. i try to focus more on things that help my teammates move faster and with more confidence

## 2026-10-07 03:37 北京时间 · 长帖 · 赞 8
- 链接：https://x.com/poteto/status/2107555957584937373
- 是否有全文：是（note_tweet）

i work on more than one thing! i also make PRs to our mobile apps, our backends, CI infra, etc. also these are not like thousand-line PRs each, they're maybe in the few hundred LOC

just think about all the things that go into maintaining great products - it's not just feature development, there's a lot of things you can improve about how the work gets done too

## 2026-10-07 03:54 北京时间 · 回复 · 赞 853
- 链接：https://x.com/poteto/status/2107560191130829243
- 是否有全文：是（post.text）

@thsottiaux What if dots weren't mid

## 2026-10-07 03:56 北京时间 · 回复 · 赞 613
- 链接：https://x.com/poteto/status/2107560645524901926
- 是否有全文：是（post.text）

@nicdunz bot or temu knockoff?

## 2026-10-07 03:57 北京时间 · 回复 · 赞 30
- 链接：https://x.com/poteto/status/2107560874441597430
- 是否有全文：是（post.text）

@0hmslice @thsottiaux hey im tryna be nice

## 2026-10-07 04:20 北京时间 · 回复 · 赞 1416
- 链接：https://x.com/poteto/status/2107566574735651107
- 是否有全文：是（post.text）

@thsottiaux Is this why your 28 days are full of nothingburgers https://t.co/9KIvAHjELr

## 2026-10-07 04:23 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2107567417316831523
- 是否有全文：是（post.text）

@brophdawg11 @AlemTuzlak i give plenty of direction to my agents in the beginning, then i let them run with pstack and self verification

## 2026-10-07 05:26 北京时间 · 回复 · 赞 1760
- 链接：https://x.com/poteto/status/2107583353562280074
- 是否有全文：是（post.text）

@thsottiaux yeah i can see why shipping is such a big event for you https://t.co/ZjOyzep34Z

## 2026-10-07 05:51 北京时间 · 回复 · 赞 344
- 链接：https://x.com/poteto/status/2107589610784370949
- 是否有全文：是（post.text）

@thsottiaux @vipinxtwt you know what to do https://t.co/LCTE9yoSfl

## 2026-10-07 06:05 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2107593186453684532
- 是否有全文：是（post.text）

@johnnymoseley_X it needs to be a Team Bot

## 2026-10-07 06:17 北京时间 · 回复 · 赞 920
- 链接：https://x.com/poteto/status/2107596077524500767
- 是否有全文：是（post.text）

@thsottiaux https://t.co/VsSHzS0IG9

## 2026-10-07 06:20 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2107596774164852962
- 是否有全文：是（post.text）

@imsorryindustry @KSimback @thsottiaux we support Teams 
https://t.co/FLvXJomCdL

## 2026-10-07 06:23 北京时间 · 回复 · 赞 42
- 链接：https://x.com/poteto/status/2107597744647127500
- 是否有全文：是（post.text）

@B_doong2daddy much more to improve! @lingxi @7cezmusic @JeffHurray are cooking

## 2026-10-07 06:24 北京时间 · 回复 · 赞 54
- 链接：https://x.com/poteto/status/2107597889124114748
- 是否有全文：是（post.text）

@metapreston release it!

## 2026-10-07 06:32 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2107599946958737733
- 是否有全文：是（post.text）

@imsorryindustry @KSimback @thsottiaux and if you also happen to use any @Atlassian products 

https://t.co/D1KTy4PtKd

## 2026-10-07 06:33 北京时间 · 长线程 · 赞 81
- 链接：https://x.com/poteto/status/2107600193185292582
- 线程帖数：4

### 1. 2026-10-07 06:33 北京时间 · https://x.com/poteto/status/2107600193185292582

@MicrosoftTeams and we also support @Atlassian 

https://t.co/D1KTy4PtKd

### 2. 2026-10-07 11:21 北京时间 · https://x.com/poteto/status/2107672655180824672

@apearson415 @MicrosoftTeams heard!

### 3. 2026-10-07 11:21 北京时间 · https://x.com/poteto/status/2107672731483537693

@smarzban @MicrosoftTeams team only for now but we will make this so individual users can add too

### 4. 2026-10-07 11:25 北京时间 · https://x.com/poteto/status/2107673584101642389

@paulchapman @MicrosoftTeams @Xero we do have a plugin for Xero 
https://t.co/1Pz7B7jjIn

## 2026-10-07 06:39 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2107601625804378182
- 是否有全文：是（post.text）

@tmr31337 we don't do anything that sophisticated, because we have a monorepo we do prefilter directories so we only run a subset of our full CI on each PR (unless you touch everything, in which case all of it runs in parallel)

## 2026-10-07 06:41 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2107602055456276975
- 是否有全文：是（post.text）

@ALL_Jonah i haven't made any new templates yet but let me ask around

## 2026-10-07 06:42 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2107602532549956055
- 是否有全文：是（post.text）

@Lord_Seagull91 yeah they have their own VMs (and you can provide secrets) so they can install whatever CLIs you need

## 2026-10-07 06:44 北京时间 · 回复 · 赞 28
- 链接：https://x.com/poteto/status/2107602834367848667
- 是否有全文：是（post.text）

@mrcosmicpancake oh yeah sick idea! cc @larsencc

## 2026-10-07 07:05 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2107608138388279689
- 是否有全文：是（post.text）

@Mattmaximo @thsottiaux join us

## 2026-10-07 07:21 北京时间 · 回复 · 赞 633
- 链接：https://x.com/poteto/status/2107612296549937334
- 是否有全文：是（post.text）

@theo 🥺

## 2026-10-07 07:23 北京时间 · 回复 · 赞 435
- 链接：https://x.com/poteto/status/2107612784653742422
- 是否有全文：是（post.text）

@theo it will get much smarter

## 2026-10-07 08:02 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107622452515971155
- 是否有全文：是（post.text）

RT @cursor_ai: You can now control agents on your computer from your phone.

Check in, reply, or start new tasks from the Cursor iOS app. h…

## 2026-10-07 09:03 北京时间 · 回复 · 赞 21
- 链接：https://x.com/poteto/status/2107637958971125922
- 是否有全文：是（post.text）

@rudrank enjoy your holiday!!

## 2026-10-07 09:23 北京时间 · 长线程 · 赞 94
- 链接：https://x.com/poteto/status/2107642909340430539
- 线程帖数：6

### 1. 2026-10-07 09:23 北京时间 · https://x.com/poteto/status/2107642909340430539

@RhysSullivan @theo t3 tots

### 2. 2026-10-07 09:23 北京时间 · https://x.com/poteto/status/2107642995327869292

@EthanSDE @theo working hard to make it smarter

### 3. 2026-10-07 15:03 北京时间 · https://x.com/poteto/status/2107728535825912009

@theo https://t.co/1fWukMUzRv

### 4. 2026-10-07 15:06 北京时间 · https://x.com/poteto/status/2107729146566836453

@EthanSDE @theo https://t.co/1fWukMUzRv

### 5. 2026-10-07 15:11 北京时间 · https://x.com/poteto/status/2107730591617884205

@theo it just got even better https://t.co/1fWukMUzRv

### 6. 2026-10-07 15:18 北京时间 · https://x.com/poteto/status/2107732224129020331

@chainoflack @theo it's already rolling out!

## 2026-10-07 10:47 北京时间 · 线程 · 赞 31
- 链接：https://x.com/poteto/status/2107664192631455970
- 线程帖数：2

### 1. 2026-10-07 10:47 北京时间 · https://x.com/poteto/status/2107664192631455970

@chsrbrts @cursor_ai yes! love Projects

### 2. 2026-10-07 13:15 北京时间 · https://x.com/poteto/status/2107701402093113772

@thegermandoc @chsrbrts @cursor_ai yep just ask your bot to make a project agent

## 2026-10-07 11:19 北京时间 · 回复 · 赞 815
- 链接：https://x.com/poteto/status/2107672040136466888
- 是否有全文：是（post.text）

@kirtandopamine what could it be https://t.co/WyRAtQKJZt

## 2026-10-07 11:20 北京时间 · 回复 · 赞 176
- 链接：https://x.com/poteto/status/2107672450431651890
- 是否有全文：是（post.text）

@thsottiaux @nicdunz interesting

## 2026-10-07 14:26 北京时间 · 回复 · 赞 25
- 链接：https://x.com/poteto/status/2107719210319385010
- 是否有全文：是（post.text）

@chantastic true

## 2026-10-07 15:11 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2107730400584114649
- 是否有全文：是（post.text）

@nicdunz https://t.co/1fWukMUzRv

## 2026-10-07 15:18 北京时间 · 回复 · 赞 151
- 链接：https://x.com/poteto/status/2107732334405697970
- 是否有全文：是（post.text）

@DiademUTD try it! we have a free trial

## 2026-10-07 15:21 北京时间 · 长线程 · 赞 90
- 链接：https://x.com/poteto/status/2107733097731231970
- 线程帖数：4

### 1. 2026-10-07 15:21 北京时间 · https://x.com/poteto/status/2107733097731231970

@sillydarket team is still cooking

### 2. 2026-10-07 15:31 北京时间 · https://x.com/poteto/status/2107735520885584135

@Deepusleepy automatic!

### 3. 2026-10-07 15:56 北京时间 · https://x.com/poteto/status/2107741771891687497

@kr0der @Tenkaizen8 yup

### 4. 2026-10-08 10:21 北京时间 · https://x.com/poteto/status/2108019899335667799

@thsottiaux I think we might need more resets

https://t.co/2sC83cqlQB

## 2026-10-07 15:40 北京时间 · 回复 · 赞 158
- 链接：https://x.com/poteto/status/2107737798925287756
- 是否有全文：是（post.text）

@tetsuoai 💀

## 2026-10-07 15:58 北京时间 · 回复 · 赞 33
- 链接：https://x.com/poteto/status/2107742313699217815
- 是否有全文：是（post.text）

@trq212 great change!

## 2026-10-07 15:59 北京时间 · 回复 · 赞 153
- 链接：https://x.com/poteto/status/2107742474336907595
- 是否有全文：是（post.text）

@jacobgold brought to you by The Ship Company

## 2026-10-07 16:27 北京时间 · 回复 · 赞 27
- 链接：https://x.com/poteto/status/2107749612752883894
- 是否有全文：是（post.text）

@KingBootoshi yup

## 2026-10-07 20:25 北京时间 · 长线程 · 赞 1486
- 链接：https://x.com/poteto/status/2107809560388108392
- 线程帖数：3

### 1. 2026-10-07 20:25 北京时间 · https://x.com/poteto/status/2107809560388108392

@TokenGremlin roast away!

personally i only care about building the best product for our users. whether its our model or someone else’s doesn’t really bother me. this is my own opinion of course

but i do hope that our next models will be competitive. let’s see what happens

### 2. 2026-10-07 20:42 北京时间 · https://x.com/poteto/status/2107813779438448894

@TokenGremlin i have not used them yet, let’s see what happens

### 3. 2026-10-07 20:53 北京时间 · https://x.com/poteto/status/2107816638431297835

@ChelmsDeep @TokenGremlin 100% grok 4.7 is a solid workhorse and very underrated

## 2026-10-07 21:14 北京时间 · 回复 · 赞 20
- 链接：https://x.com/poteto/status/2107821988635173179
- 是否有全文：是（post.text）

@TheSameCat @ChelmsDeep @TokenGremlin we will serve the best model for the task, so it can change

## 2026-10-08 01:49 北京时间 · 回复 · 赞 95
- 链接：https://x.com/poteto/status/2107890972797682154
- 是否有全文：是（post.text）

@DemetriusZhomir @thsottiaux 💀 it’s a golden potato

## 2026-10-08 02:28 北京时间 · 回复 · 赞 36
- 链接：https://x.com/poteto/status/2107900858931564978
- 是否有全文：是（post.text）

@kr0der mine are all food related 🤣

## 2026-10-08 02:39 北京时间 · 回复 · 赞 95
- 链接：https://x.com/poteto/status/2107903751176769802
- 是否有全文：是（post.text）

@ai_for_success 👀

## 2026-10-08 02:49 北京时间 · 回复 · 赞 163
- 链接：https://x.com/poteto/status/2107906102889464229
- 是否有全文：是（post.text）

@NathanLands we will keep making it better for everyone!

## 2026-10-08 03:18 北京时间 · 长帖 · 赞 1753
- 链接：https://x.com/poteto/status/2107913381751730352
- 线程帖数：5

### 1. 2026-10-08 03:18 北京时间 · https://x.com/poteto/status/2107913381751730352

something I have been thinking about is a way to approximate how well you’ve setup your codebase for agents. think of it as a thought experiment and rough heuristic, not a real number that can be compared

it’s not a fully formed idea yet, but i think there’s something to the idea of “time to (fully automated, hands off) rewrite” or ttr

as a thought experiment, lets say you decided to rewrite your code in a different language/framework/architecture. how long would it take a single engineer to do it?
 
the number itself isn’t that important, but it leads you to more questions that can help you directionally figure out how to make your codebase more legible and productive for agents. 

for example, maybe you think your ttr is high because you wouldn’t trust the final result - because your agents don’t have a way to verify their work and convince you that their output is identical in user visible behavior to the original. well, that inability is likely also a problem today and slows you and your agents down 

there’s also a more subtle question of the quality of the rewrite that would be produced. is perf better, the same, or regressed? is the code easy to delete and extend? and how much do you trust the rewritten version to be able to maintain its quality over time as PRs start flowing into it?

what do you think?

### 2. 2026-10-08 03:41 北京时间 · https://x.com/poteto/status/2107919330931609601

@BowieHole but few codebases have genuinely good test suites

### 3. 2026-10-08 03:53 北京时间 · https://x.com/poteto/status/2107922229711585334

well you can also think of it as token efficiency. for example if your agents can’t verify their work, chances are there will be a lot of bugs and rework that needs to happen later, which also requires more tokens (and unhappy customers)

there’s also many ways to improve ttr deterministically, like with a high quality test suite, using libraries like XState (from @DavidKPiano) or @EffectTS_ to make it easier to enforce business logic invariants, etc. your codebase is a form of memory and an input to agents

### 4. 2026-10-08 04:29 北京时间 · https://x.com/poteto/status/2107931446942007366

@Ackerhon yup good engineering still matters!

### 5. 2026-10-08 04:48 北京时间 · https://x.com/poteto/status/2107936215513329852

@Deepusleepy yeah! had some ideas here too https://t.co/41tqtuzvud

## 2026-10-08 03:25 北京时间 · 回复 · 赞 187
- 链接：https://x.com/poteto/status/2107915158601535885
- 是否有全文：是（post.text）

@chribjel it’s the best! especially with cursor Projects

## 2026-10-08 03:31 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2107916741435429360
- 是否有全文：是（post.text）

@yasinkavakliat sounds like you didn’t read my post 🙃 I said it’s just a thought experiment

## 2026-10-08 03:37 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2107918163111477487
- 是否有全文：是（post.text）

@BowieHole yeah it would be the cheapest way to lower it

## 2026-10-08 03:43 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2107919688969994558
- 是否有全文：是（post.text）

@dpshde ooh interesting will take a look

## 2026-10-08 03:45 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2107920188494709220
- 是否有全文：是（post.text）

@SaiYalamarty yeah good engineering still matters! but there’s something about imagining that you need to do a rewrite and thinking through how you would go about it as a way to work backwards to identify improvements to your existing legacy code

## 2026-10-08 03:55 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2107922718729588956
- 是否有全文：是（post.text）

@JoshRob44028286 the penguins are cute! that’s super cool though to hear how you’ve learned

## 2026-10-08 03:57 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2107923381001781362
- 是否有全文：是（post.text）

@Phyo_KoKo oh yeah good point, could maybe be measured with 

- % of agent written code that gets merged
- revert / rework rate
- # of human messages per accepted PR (less is better)

## 2026-10-08 04:01 北京时间 · 回复 · 赞 1243
- 链接：https://x.com/poteto/status/2107924217606049991
- 是否有全文：是（post.text）

@argofowl font size increased by 2px

## 2026-10-08 04:05 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2107925381340905809
- 是否有全文：是（post.text）

@vkryukov ooh i love Elixir! miss it a lot, been a long time since i wrote any

but yeah my post was really just about doing the thought experiment and seeing if it leads you to interesting questions about how to improve what you have today

## 2026-10-08 04:28 北京时间 · 线程 · 赞 5
- 链接：https://x.com/poteto/status/2107931085191729639
- 线程帖数：2

### 1. 2026-10-08 04:28 北京时间 · https://x.com/poteto/status/2107931085191729639

@zmtn_o @argofowl chill big dog i am just having fun

### 2. 2026-10-08 08:55 北京时间 · https://x.com/poteto/status/2107998161143034298

@BarryATurner @argofowl welcome!

## 2026-10-08 04:37 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107933263755124994
- 是否有全文：是（post.text）

RT @theo: I got some issues with this.

The $132m/year is not real at all. Closer to $3m at today's prices, and as low as $1.2k within a ye…

## 2026-10-08 05:00 北京时间 · 线程 · 赞 1
- 链接：https://x.com/poteto/status/2107939119058088281
- 线程帖数：2

### 1. 2026-10-08 05:00 北京时间 · https://x.com/poteto/status/2107939119058088281

@altryne @chribjel yes! try asking your bot to spawn a project agent

### 2. 2026-10-08 06:01 北京时间 · https://x.com/poteto/status/2107954395979944361

@bobbstacks @altryne @chribjel i use cloud agents for one off smaller things (fix this bug here, change this thing) and projects for a group of things (fix all the bugs users have reported on slack)

## 2026-10-08 05:03 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2107939896468070425
- 是否有全文：是（post.text）

RT @mike_mcconnon12: Super excited to be growing the creator team at SpaceXAI. I’m looking for an experienced influencer marketer to join u…

## 2026-10-08 05:42 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2107949669695582437
- 是否有全文：是（post.text）

@julian_le_roux @theo you can specify a budget now with /setup-pstack!

## 2026-10-08 06:27 北京时间 · 线程 · 赞 150
- 链接：https://x.com/poteto/status/2107961069864202383
- 线程帖数：2

### 1. 2026-10-08 06:27 北京时间 · https://x.com/poteto/status/2107961069864202383

@unclebobmartin let us know how we can we make it better!

### 2. 2026-10-08 06:51 北京时间 · https://x.com/poteto/status/2107967072001200256

@aiSignalDrift @unclebobmartin team is improving this!

## 2026-10-08 06:28 北京时间 · 线程 · 赞 31
- 链接：https://x.com/poteto/status/2107961265176142007
- 线程帖数：2

### 1. 2026-10-08 06:28 北京时间 · https://x.com/poteto/status/2107961265176142007

@davis7 cat

### 2. 2026-10-08 06:43 北京时间 · https://x.com/poteto/status/2107965135713427478

@davis7 thanks for the video, very balanced! and appreciate the support, more to come

## 2026-10-08 07:02 北京时间 · 回复 · 赞 239
- 链接：https://x.com/poteto/status/2107969790942073132
- 是否有全文：是（post.text）

@luciascarlet reset guy ost

## 2026-10-08 08:18 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2107989021649743884
- 是否有全文：是（post.text）

@kwuchu @jsneedles @fr4nnyp4ck @fatih forwarded to review team!

## 2026-10-08 08:46 北京时间 · 回复 · 赞 37
- 链接：https://x.com/poteto/status/2107995909380579462
- 是否有全文：是（post.text）

@vinvan 🔥

## 2026-10-08 08:54 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2107997946268836237
- 是否有全文：是（post.text）

@Da7_Tech @leviath criticism makes us better! we always appreciate the honesty and feedback

## 2026-10-08 09:02 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2108000083468067199
- 是否有全文：是（post.text）

RT @vinvan: merged 145 prs so far today! would recommend the @poteto playbook:

1. get a lot of tokens
2. create a project (orchestrator) f…

## 2026-10-08 09:38 北京时间 · 回复 · 赞 20
- 链接：https://x.com/poteto/status/2108009147560272268
- 是否有全文：是（post.text）

@adhamuxi welcome!

## 2026-10-08 11:36 北京时间 · 回复 · 赞 43
- 链接：https://x.com/poteto/status/2108038886022934908
- 是否有全文：是（post.text）

@CasJam the work continues!

## 2026-10-08 11:52 北京时间 · 回复 · 赞 89
- 链接：https://x.com/poteto/status/2108042827007656059
- 是否有全文：是（post.text）

@melvindvivas dr eggbot can also do this for you!
https://t.co/AZIdKxbgFS

## 2026-10-08 13:10 北京时间 · 线程 · 赞 28
- 链接：https://x.com/poteto/status/2108062545936572550
- 线程帖数：2

### 1. 2026-10-08 13:10 北京时间 · https://x.com/poteto/status/2108062545936572550

@yerzhansa you can do Help &gt; Send feedback!

### 2. 2026-10-08 13:11 北京时间 · https://x.com/poteto/status/2108062601955676670

@yerzhansa or you can ask your bot to send us feedback too

## 2026-10-08 13:15 北京时间 · 回复 · 赞 381
- 链接：https://x.com/poteto/status/2108063722925355068
- 是否有全文：是（post.text）

@trq212 💯 
https://t.co/JRLI31ThqG

## 2026-10-08 14:19 北京时间 · 回复 · 赞 302
- 链接：https://x.com/poteto/status/2108079910946472168
- 是否有全文：是（post.text）

@Cayden970207 https://t.co/U1p5TB1YXd

## 2026-10-08 15:02 北京时间 · 回复 · 赞 106
- 链接：https://x.com/poteto/status/2108090666186342655
- 是否有全文：是（post.text）

@RealFlyingHigh @thsottiaux https://t.co/hnaQqIJa7E

## 2026-10-08 15:27 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2108096995164602506
- 是否有全文：是（post.text）

@Luca_Hagenmayer @argofowl what didn't work?

## 2026-10-08 15:30 北京时间 · 回复 · 赞 108
- 链接：https://x.com/poteto/status/2108097692249498007
- 是否有全文：是（post.text）

@aiZttt__ lol oops

## 2026-10-08 15:33 北京时间 · 回复 · 赞 46
- 链接：https://x.com/poteto/status/2108098335152521311
- 是否有全文：是（post.text）

@ankit794 just makes it easier for your agents to understand all the features available in your app and how to get to them from a user pov. think of it like docs

## 2026-10-08 15:33 北京时间 · 回复 · 赞 441
- 链接：https://x.com/poteto/status/2108098506875613370
- 是否有全文：是（post.text）

@Cayden970207 oh noo you shouldn't have! save your money lol

## 2026-10-08 15:35 北京时间 · 回复 · 赞 19
- 链接：https://x.com/poteto/status/2108098887978500306
- 是否有全文：是（post.text）

@gabusch it's there, long press the bubble https://t.co/nRZS3ZhEEX

## 2026-10-08 15:36 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2108099135228510453
- 是否有全文：是（post.text）

@Luca_Hagenmayer @argofowl ah yeah that's what i meant, it's still wip. but it can run shell commands and use CLIs installed on your machine

## 2026-10-08 15:42 北京时间 · 回复 · 赞 179
- 链接：https://x.com/poteto/status/2108100714769854898
- 是否有全文：是（post.text）

@zack_overflow hi

## 2026-10-08 16:10 北京时间 · 回复 · 赞 238
- 链接：https://x.com/poteto/status/2108107817324605559
- 是否有全文：是（post.text）

@trq212 just having fun https://t.co/f3pohGfIim

## 2026-10-08 19:24 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2108156668878205116
- 是否有全文：是（post.text）

RT @dhh: Thrilled to welcome @spacexai as a Founding Corporate Patron for the Omacom Foundation. That's $1,500,000 in @grok tokens for the…

## 2026-10-08 19:25 北京时间 · 线程 · 赞 273
- 链接：https://x.com/poteto/status/2108156902358323665
- 线程帖数：2

### 1. 2026-10-08 19:25 北京时间 · https://x.com/poteto/status/2108156902358323665

@dhh @spacexai @grok exciting!

### 2. 2026-10-08 20:07 北京时间 · https://x.com/poteto/status/2108167374797156490

@ncfrontiersman @dhh @spacexai @grok yeah I’ve installed in on my MacBook!

## 2026-10-08 19:44 北京时间 · 线程 · 赞 612
- 链接：https://x.com/poteto/status/2108161535990517941
- 线程帖数：2

### 1. 2026-10-08 19:44 北京时间 · https://x.com/poteto/status/2108161535990517941

this is happening today in a few hours! join in and check out some our new features https://t.co/UkM3xogfER

### 2. 2026-10-08 19:55 北京时间 · https://x.com/poteto/status/2108164314012205396

https://t.co/7XtEJBypVH

## 2026-10-08 20:12 北京时间 · 回复 · 赞 46
- 链接：https://x.com/poteto/status/2108168671420182770
- 是否有全文：是（post.text）

@rezoundous let us know how it goes!

## 2026-10-08 23:49 北京时间 · 回复 · 赞 789
- 链接：https://x.com/poteto/status/2108223372945674609
- 是否有全文：是（post.text）

@thsottiaux @GergelyOrosz gg https://t.co/t3IkKIINLJ

## 2026-10-08 23:57 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2108225177716928906
- 是否有全文：是（post.text）

@sean_moriarity 🤍

## 2026-10-08 23:57 北京时间 · 回复 · 赞 144
- 链接：https://x.com/poteto/status/2108225322294644936
- 是否有全文：是（post.text）

@morganlinton @parkersmith has done some great work with proactivity!

## 2026-10-09 01:04 北京时间 · 回复 · 赞 142
- 链接：https://x.com/poteto/status/2108242064643371044
- 是否有全文：是（post.text）

@chrispark absolutely love that we made this free for everyone!

## 2026-10-09 02:40 北京时间 · 回复 · 赞 1662
- 链接：https://x.com/poteto/status/2108266322216075460
- 是否有全文：是（post.text）

@thdxr @trq212 season 2 begins https://t.co/ixsv02x9a9

## 2026-10-09 02:51 北京时间 · 长线程 · 赞 1
- 链接：https://x.com/poteto/status/2108269178360901858
- 线程帖数：4

### 1. 2026-10-09 02:51 北京时间 · https://x.com/poteto/status/2108269178360901858

@timothywright cc @dhh

### 2. 2026-10-09 02:52 北京时间 · https://x.com/poteto/status/2108269409680912587

@badenpiland ack, looks like there's a PR for this https://t.co/Wp3HQcbZmN

### 3. 2026-10-09 02:53 北京时间 · https://x.com/poteto/status/2108269584612835520

@west_linux @grok https://t.co/Wp3HQcbZmN

### 4. 2026-10-09 03:19 北京时间 · https://x.com/poteto/status/2108276177190461575

@thecsguy 👀

## 2026-10-09 03:05 北京时间 · 回复 · 赞 150
- 链接：https://x.com/poteto/status/2108272613965631512
- 是否有全文：是（post.text）

@Deepusleepy lol i meant season 2 between dax and thariq

## 2026-10-09 03:39 北京时间 · 长线程 · 赞 10
- 链接：https://x.com/poteto/status/2108281063852413046
- 线程帖数：7

### 1. 2026-10-09 03:39 北京时间 · https://x.com/poteto/status/2108281063852413046

@msdGYT @emilkowalski this type of work has long existed at big companies even before agents. why do you think they hire so many engineers? 

when you work on a large team, this is the cost of maintaining software

### 2. 2026-10-09 03:44 北京时间 · https://x.com/poteto/status/2108282476938633325

@20minCode @emilkowalski the new job of the software engineer is to figure this out :) i don't claim to have a perfect workflow, i just share what i've learned and continue to learn as we use and trust agents more

### 3. 2026-10-09 03:47 北京时间 · https://x.com/poteto/status/2108283057581195413

@emilkowalski we have agentic code review, so every PR gets assessed for risk. low-medium risk ones don't require a review so you just merge it. also bugbot of course

there's many more interesting ideas we have for the agentic forge that we've been discussing cc @jacobgold

### 4. 2026-10-09 04:18 北京时间 · https://x.com/poteto/status/2108291054135136538

@ExcanatorGames @emilkowalski that's what i share in my tweets and articles!

### 5. 2026-10-09 04:22 北京时间 · https://x.com/poteto/status/2108291875853803562

@emilkowalski @jacobgold wrote more thoughts on this here https://t.co/PEHJB2d4Ex

### 6. 2026-10-09 16:21 北京时间 · https://x.com/poteto/status/2108472800289915096

well for one we get a lot of user feedback both internally and externally so there’s plenty of bugs to fix and things to polish. also with the rate that others are contributing it’s easy for me to identify agent footguns with our APIs, which gives me an opportunity to think about lint rules or refactoring

### 7. 2026-10-09 23:18 北京时间 · https://x.com/poteto/status/2108577890904535372

Agreed! But i think people are only looking at the tip of the iceberg. Products that are used at scale require a lot of maintenance to keep running for millions of users. And keeping it performant is a constant effort and team culture. So most of my work is not feature development

## 2026-10-09 04:17 北京时间 · 长帖 · 赞 4047
- 链接：https://x.com/poteto/status/2108290818746528017
- 线程帖数：7

### 1. 2026-10-09 04:17 北京时间 · https://x.com/poteto/status/2108290818746528017

volume does matter
look, i get it. if you were an engineer before agents came along, you're rightfully skeptical about lines of code and number of PRs being used as a metric for any kind of productivity. and i agree! or at least, i used to. for ease of explanation i will talk about this from the perspective as being an engineer on a large team of at least 50. 

volume didn't matter before because we focused on impact. you could have high impact even with a few PRs: for example you could make a one line config change and save the company millions of dollars.  

but before agents, the times where i saw volume come into the conversation were for the outliers. on the negative end you might have someone who is struggling to perform, on the other end you might have someone who was a "coding machine" archetype. a coding machine was someone who could just lock themselves in a room and emerge with a stack of PRs that solve a huge number of problems. so volume did matter, but only at the tail ends of the distribution, and combined with impact.

if you've ever worked at a large tech company before, you'll get what i mean. the thing about agents is that big tech co problems are now small-medium co problems as well. 

how do agents change this calculus? well, everyone now has the ability to become a coding machine. you have incredibly capable frontier models that can write code better than any of us, at a rate much faster than we can. in this world, if you're still producing the same number of PRs as before, why wouldn't you pause to wonder why you're not being more productive? alien intelligence is here, and yet you can't outship a human coding machine?

this brings me back to why i keep talking about trust (https://t.co/7fzYZV8LGH). if you haven't put in the work to trust your agent's output, it is very difficult to scale up your productivity. 

and yes, this approach does require more tokens, but i think about this in terms of cost per intelligence. before agents, this cost was very high - you needed to hire many software engineers with high 6 figure salaries to do the work. tokens are still expensive today, but are likely to get cheaper over time (https://t.co/gTBZx7pl14) factoring in the cost of intelligence. what looks exorbitant today will likely be affordable in 6 moths to a year. a single engineer with agents can do the work of tens if not hundreds of engineers, at a fraction of the cost.

the reality that i don't think has hit yet is that job of the software engineer has truly changed. our job is not merely to produce software any longer (well tbh it was never only about the code, but bear with me for the sake of the explanation), but the machine that writes the software. this idea of a software factory, or a Michelin kitchen as i like to call it, is still a topic of research. and it's the type of stuff i like to share, not to flex, but to show you what's possible when you put a lot of rigor into using agents at scale

### 2. 2026-10-09 04:29 北京时间 · https://x.com/poteto/status/2108293717555908763

here’s where all my PRs come from (as of today) https://t.co/5mYrf16mqN

### 3. 2026-10-09 04:36 北京时间 · https://x.com/poteto/status/2108295500067901758

also see @GergelyOrosz’s article on human coding machines for more background 

https://t.co/dBVPaxxey2

### 4. 2026-10-09 04:57 北京时间 · https://x.com/poteto/status/2108300758605320594

my prioritization hasn’t really changed since before agents:

1. the user and their experience is the most important
2. then anything else that helps me and my team move faster

but i find that i am able to do everything in parallel now, so i just keep trying to do more and seeing where the limit is

### 5. 2026-10-09 06:17 北京时间 · https://x.com/poteto/status/2108320890333388854

@tangiblelogic @GergelyOrosz if you're open to it and have 30 mins to spare (or 15 if you watch at 2x) you can check out my talk https://t.co/T3TkdEJvYR where i share my journey going from a human sized amount of PRs to whatever it is now. it took me 6~ months to get here and a lot of refactoring

### 6. 2026-10-09 07:30 北京时间 · https://x.com/poteto/status/2108339376933700019

@onlytuhinkanti @GergelyOrosz figuring it out is the job

### 7. 2026-10-09 16:01 北京时间 · https://x.com/poteto/status/2108467914282275069

why does the consumer need to understand the work for it to be valuable? there’s a lot of work that goes into maintaining software at scale. none of these are new problems, big cos have faced this forever - creating and maintaining their own infra, tooling, libraries, observability. users don’t see them but they are still valuable

## 2026-10-09 04:23 北京时间 · 回复 · 赞 39
- 链接：https://x.com/poteto/status/2108292150060613973
- 是否有全文：是（post.text）

@Deepusleepy @thsottiaux 👀

## 2026-10-09 04:30 北京时间 · 回复 · 赞 29
- 链接：https://x.com/poteto/status/2108294013589852213
- 是否有全文：是（post.text）

@lumirth it’s the new job of the software engineer to figure out how to produce high quality code at scale, and is what im trying to do

## 2026-10-09 04:34 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2108294999377113571
- 是否有全文：是（post.text）

@nichochar @emilkowalski I talk about this in my pinned tweet!

## 2026-10-09 04:37 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2108295734873473320
- 是否有全文：是（post.text）

@meta_alchemist this is the way

## 2026-10-09 04:37 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2108295780553703511
- 是否有全文：是（post.text）

@h_ghandour96 love it!

## 2026-10-09 04:38 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2108295872052359290
- 是否有全文：是（post.text）

@guraya_parneet you design the machine and the conveyor belts

## 2026-10-09 04:39 北京时间 · 回复 · 赞 214
- 链接：https://x.com/poteto/status/2108296341898330316
- 是否有全文：是（post.text）

@trq212 @thdxr lmaooooo

## 2026-10-09 04:45 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2108297694561394852
- 是否有全文：是（post.text）

@notneeel not being sarcastic but ask your agent! they can come up with all sorts of visualizations and diagrams to help you understand

## 2026-10-09 04:45 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2108297859309388282
- 是否有全文：是（post.text）

@made_by_apex you can get a more affordable version of me if you use pstack :p

## 2026-10-09 04:51 北京时间 · 长线程 · 赞 15274
- 链接：https://x.com/poteto/status/2108299315764777171
- 线程帖数：6

### 1. 2026-10-09 04:51 北京时间 · https://x.com/poteto/status/2108299315764777171

you should be more ambitious 
way more ambitious

### 2. 2026-10-09 06:21 北京时间 · https://x.com/poteto/status/2108322008304124254

🫪
https://t.co/H2HTdOJXRl

### 3. 2026-10-09 07:11 北京时间 · https://x.com/poteto/status/2108334594613535169

@cjbtweetz @cjbtweets fixed

### 4. 2026-10-09 07:12 北京时间 · https://x.com/poteto/status/2108334731012280380

@loccoai that's the spirit

### 5. 2026-10-09 07:13 北京时间 · https://x.com/poteto/status/2108334925682553301

@0xsoul_ unironically yes

### 6. 2026-10-09 07:13 北京时间 · https://x.com/poteto/status/2108335093496606894

@mechintwerp it is my real name

## 2026-10-09 05:00 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2108301417538859388
- 是否有全文：是（post.text）

@Deepusleepy i honestly have no idea what even the next 6 months looks like let alone 1-2 years. we are accelerating rapidly

## 2026-10-09 05:03 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2108302358321217965
- 是否有全文：是（post.text）

@uv_jacob @emilkowalski yep

## 2026-10-09 05:06 北京时间 · 回复 · 赞 17
- 链接：https://x.com/poteto/status/2108302985801724184
- 是否有全文：是（post.text）

@IntrepidDev1988 just got merged! https://t.co/Wp3HQcbZmN

## 2026-10-09 05:10 北京时间 · 回复 · 赞 40
- 链接：https://x.com/poteto/status/2108304000059908327
- 是否有全文：是（post.text）

@ryanvogel i think it's up to you how you want to see it. i saw it as a challenge 8 months ago when my productivity was much lower. how do i go faster without compromising on quality? and that's where the learning began

## 2026-10-09 05:10 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2108304148009730244
- 是否有全文：是（post.text）

@VerlindenStijn very much so. software engineering principles are still relevant

## 2026-10-09 05:12 北京时间 · 回复 · 赞 17
- 链接：https://x.com/poteto/status/2108304472783106383
- 是否有全文：是（post.text）

@01wileUproars capital preservation

## 2026-10-09 05:26 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2108308145353478310
- 是否有全文：是（post.text）

@harderthanfire https://t.co/6E9XfuYfoI

## 2026-10-09 05:35 北京时间 · 回复 · 赞 123
- 链接：https://x.com/poteto/status/2108310261224677576
- 是否有全文：是（post.text）

@ryanvogel around 6 or 7

## 2026-10-09 05:46 北京时间 · 回复 · 赞 46
- 链接：https://x.com/poteto/status/2108313091943600251
- 是否有全文：是（post.text）

@nichochar true!

## 2026-10-09 05:58 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2108316078619427024
- 是否有全文：是（post.text）

@tangiblelogic @GergelyOrosz well that's the challenge of the job now! we have to figure out how

## 2026-10-09 06:06 北京时间 · 回复 · 赞 80
- 链接：https://x.com/poteto/status/2108318207207669877
- 是否有全文：是（post.text）

@GergelyOrosz yup basically this 
https://t.co/GeP3ZE0KYW

## 2026-10-09 06:19 北京时间 · 回复 · 赞 16
- 链接：https://x.com/poteto/status/2108321491108708725
- 是否有全文：是（post.text）

@hareemmannan @AnthropicAI congrats!

## 2026-10-09 06:51 北京时间 · 回复 · 赞 148
- 链接：https://x.com/poteto/status/2108329348600381660
- 是否有全文：是（post.text）

@sahilsaitn figure out how to make human code review obsolete

## 2026-10-09 07:08 北京时间 · 回复 · 赞 105
- 链接：https://x.com/poteto/status/2108333764363657324
- 是否有全文：是（post.text）

@jacobgold @grok summarize this post as a cheesy and extremely dense 90s style powerpoint slide

## 2026-10-09 07:15 北京时间 · 回复 · 赞 44
- 链接：https://x.com/poteto/status/2108335434388668882
- 是否有全文：是（post.text）

@steveruizok https://t.co/KxESP8PjrR

## 2026-10-09 07:49 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2108344034444148812
- 是否有全文：是（post.text）

RT @daradoescode: I've been testing my own "software factory" after watching @poteto n @mattpocockuk's video and it's literally life changi…

## 2026-10-09 08:05 北京时间 · 回复 · 赞 401
- 链接：https://x.com/poteto/status/2108348211136246250
- 是否有全文：是（post.text）

@badlogicgames ok let's keep it realistic

## 2026-10-09 09:24 北京时间 · 回复 · 赞 548
- 链接：https://x.com/poteto/status/2108367914730770614
- 是否有全文：是（post.text）

@rudrank r u ok?

## 2026-10-09 11:11 北京时间 · 回复 · 赞 156
- 链接：https://x.com/poteto/status/2108394806548566459
- 是否有全文：是（post.text）

@jacobgold anything requiring a human review step is ngmi

## 2026-10-09 14:01 北京时间 · 回复 · 赞 292
- 链接：https://x.com/poteto/status/2108437623316644266
- 是否有全文：是（post.text）

@ronykax no

## 2026-10-09 14:24 北京时间 · 线程 · 赞 1073
- 链接：https://x.com/poteto/status/2108443581384135109
- 线程帖数：2

### 1. 2026-10-09 14:24 北京时间 · https://x.com/poteto/status/2108443581384135109

just do the thing anon https://t.co/DxNGGoN22H

### 2. 2026-10-09 14:31 北京时间 · https://x.com/poteto/status/2108445187613827261

@EmilioSchwaiger will include in the battlepass

## 2026-10-09 15:06 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2108454075138548016
- 是否有全文：是（post.text）

@lakergreat1 hmm i think my talk is probably the closest thing to a compressed form of these ideas. i may eventually write this down

https://t.co/T3TkdEJvYR

## 2026-10-09 15:07 北京时间 · 回复 · 赞 10
- 链接：https://x.com/poteto/status/2108454192457429013
- 是否有全文：是（post.text）

@NookTanukichi agi is here

## 2026-10-09 15:17 北京时间 · 回复 · 赞 20
- 链接：https://x.com/poteto/status/2108456781953577353
- 是否有全文：是（post.text）

@daniel_eubankk true

## 2026-10-09 15:46 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2108464227065487495
- 是否有全文：是（post.text）

@alramalh0 it’s your job to figure that out

## 2026-10-09 15:49 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2108464956165554477
- 是否有全文：是（post.text）

@cosmastech non-frontier models (ie not Fable) get smarter over time and their costs are affordable. you don’t need frontier intelligence for every single task

## 2026-10-09 15:55 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2108466267644735925
- 是否有全文：是（post.text）

@judotmo never said that

## 2026-10-09 16:05 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2108468915802431533
- 是否有全文：是（post.text）

@BehavioralValue yes of course. but if you are no more productive with agents than you were before, something is seriously wrong

## 2026-10-09 16:06 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2108469041484730480
- 是否有全文：是（post.text）

@RonoaldoPereira did you read my post?

## 2026-10-09 16:06 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2108469208032137261
- 是否有全文：是（post.text）

@jmarroyo what would you do if you had infinite tokens?

## 2026-10-09 16:07 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2108469410587685055
- 是否有全文：是（post.text）

@jessearmand yes a lot of this hinges on verifiability

## 2026-10-09 16:15 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2108471414122815799
- 是否有全文：是（post.text）

@edtoh @emilkowalski hey Edwin!! 

- cursor projects make context switching much easier for me
- I rely on videos / screenshots a lot although some interactions are hard for the agent to capture

## 2026-10-09 16:28 北京时间 · 回复 · 赞 616
- 链接：https://x.com/poteto/status/2108474671071166556
- 是否有全文：是（post.text）

@benhylak delet this

## 2026-10-09 23:23 北京时间 · 回复 · 赞 1209
- 链接：https://x.com/poteto/status/2108579109127454938
- 是否有全文：是（post.text）

@0x45o trillion 🫪

## 2026-10-09 23:48 北京时间 · 回复 · 赞 158
- 链接：https://x.com/poteto/status/2108585446443991255
- 是否有全文：是（post.text）

@kr0der but the one on the left is better

## 2026-10-09 23:52 北京时间 · 回复 · 赞 71
- 链接：https://x.com/poteto/status/2108586289922740299
- 是否有全文：是（post.text）

@deno_land wowow huge congrats!!!

## 2026-10-09 23:54 北京时间 · 回复 · 赞 36
- 链接：https://x.com/poteto/status/2108587012966195593
- 是否有全文：是（post.text）

@jplhomer what ergonomic chair is this

## 2026-10-09 23:56 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2108587495504138346
- 是否有全文：是（post.text）

@DanielLockyer true

## 2026-10-09 23:58 北京时间 · 回复 · 赞 35
- 链接：https://x.com/poteto/status/2108587914838106461
- 是否有全文：是（post.text）

@swyx 👀

## 2026-10-10 00:15 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2108592090175406119
- 是否有全文：是（post.text）

@madewithv @jediahkatz has been cooking

## 2026-10-10 00:16 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2108592347051364502
- 是否有全文：是（post.text）

@danielhung add my bot and ask it to make you an engineer bot that uses cloud and project agents!

https://t.co/AZIdKxbgFS

## 2026-10-10 00:18 北京时间 · 长线程 · 赞 427
- 链接：https://x.com/poteto/status/2108592835046101383
- 线程帖数：3

### 1. 2026-10-10 00:18 北京时间 · https://x.com/poteto/status/2108592835046101383

if you’re new to coding, download my bot and ask it:

“make me an engineer bot that uses cloud agents and pstack for coding work. it should make a project to group together related tasks”

https://t.co/AZIdKxbgFS

### 2. 2026-10-10 00:31 北京时间 · https://x.com/poteto/status/2108596143437557931

@wiiiimm you can use both! bot will spawn cloud agents that you can open in cursor if you want more detail

### 3. 2026-10-10 00:51 北京时间 · https://x.com/poteto/status/2108601188644192389

@sirstripy cloud agents run on fairly beefy machines, no GPU though

## 2026-10-10 00:19 北京时间 · 回复 · 赞 1114
- 链接：https://x.com/poteto/status/2108593282829996327
- 是否有全文：是（post.text）

@Rasmic @spacexai @elonmusk thanks for flagging don’t click on anything in it! also protip but turn off images in Gmail, they often are used as pixel trackers so they know you’ve read the email and are an active account

## 2026-10-10 00:29 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2108595620852416631
- 是否有全文：是（post.text）

@AndersonWes5 if it’s connected to your machine you could install tailscale on bot’s computer and forward proxy

## 2026-10-10 00:29 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2108595707024417203
- 是否有全文：是（post.text）

@danielmriley cloud agents can be of any model! just tell bot which ones to use

## 2026-10-10 00:30 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2108595867469172908
- 是否有全文：是（post.text）

@fengjhui cloud agents can be spawned with any model available in Cursor

## 2026-10-10 00:35 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2108597278500131221
- 是否有全文：是（post.text）

@nathan_tulu @Rasmic @spacexai @elonmusk yup

## 2026-10-10 00:47 北京时间 · 回复 · 赞 852
- 链接：https://x.com/poteto/status/2108600346360918475
- 是否有全文：是（post.text）

@maria_rcks hey @trq212 you could do the funniest thing rn

## 2026-10-10 01:11 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2108606196378972500
- 是否有全文：是（post.text）

@am_a_r__ @kr0der ooh i see i didnt know!

## 2026-10-10 01:31 北京时间 · 线程 · 赞 1
- 链接：https://x.com/poteto/status/2108611407076069566
- 线程帖数：2

### 1. 2026-10-10 01:31 北京时间 · https://x.com/poteto/status/2108611407076069566

@macmodeirl @GeorgeJeffersn https://t.co/pbqVWqbk89

### 2. 2026-10-10 01:31 北京时间 · https://x.com/poteto/status/2108611444300538222

@softmaxed @niklaslenz_ai @GeorgeJeffersn yup!

## 2026-10-10 01:38 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2108612996104904811
- 是否有全文：是（post.text）

RT @omarchy: We can fix everything.

We can build the perfect machine.

## 2026-10-10 01:38 北京时间 · 回复 · 赞 487
- 链接：https://x.com/poteto/status/2108613046436561016
- 是否有全文：是（post.text）

@omarchy nice X handle!

## 2026-10-10 02:16 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2108622647026454600
- 是否有全文：是（post.text）

RT @viticci: I'm working on two apps.

For members this week, I wrote about my setup based on @t3dotcodes and @poteto's amazing pstack syst…

## 2026-10-10 02:44 北京时间 · 回复 · 赞 175
- 链接：https://x.com/poteto/status/2108629708963528732
- 是否有全文：是（post.text）

@_ak_111 🌏👨‍🚀🔫👨‍🚀🌌

## 2026-10-10 02:50 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2108631151879528919
- 是否有全文：是（post.text）

RT @GeoffreyHuntley: 🗞️ if your team is too busy doing their 'normal job' to experiment with AI, you're preparing them to be replaced

http…

## 2026-10-10 02:50 北京时间 · 回复 · 赞 303
- 链接：https://x.com/poteto/status/2108631273610805660
- 是否有全文：是（post.text）

@GeoffreyHuntley 💯 it's shocking how many people have yet to wake up

## 2026-10-10 03:12 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2108636736746328209
- 是否有全文：是（post.text）

RT @jediahkatz: To whom it may concern,

I will be speaking at @aiDotEngineer next wednesday about the state of the agent harness and where…

## 2026-10-10 04:42 北京时间 · 回复 · 赞 54
- 链接：https://x.com/poteto/status/2108659455386906898
- 是否有全文：是（post.text）

@joelhooks i just use cursor Projects and it manages it for me

## 2026-10-10 04:43 北京时间 · 回复 · 赞 129
- 链接：https://x.com/poteto/status/2108659636517949463
- 是否有全文：是（post.text）

@sophiamyang it's all agentic! you can build one if you really want

## 2026-10-10 05:45 北京时间 · 回复 · 赞 172
- 链接：https://x.com/poteto/status/2108675292508361112
- 是否有全文：是（post.text）

@Ananth7e bots

## 2026-10-10 05:52 北京时间 · 回复 · 赞 52
- 链接：https://x.com/poteto/status/2108676917805371404
- 是否有全文：是（post.text）

@Big_E ♥️ let us know if you have feedback

## 2026-10-10 05:53 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2108677329669267721
- 是否有全文：是（post.text）

RT @dotta: looking at pstack by @poteto and it's a goldmine of prompt engineering 

even her example prompt is the best template i've seen…

## 2026-10-10 06:42 北京时间 · 长帖 · 赞 6448
- 链接：https://x.com/poteto/status/2108689504811012135
- 线程帖数：2

### 1. 2026-10-10 06:42 北京时间 · https://x.com/poteto/status/2108689504811012135

i feel like swe interviews could probably collapse into just 2 technical rounds:

• system design (how well can you articulate your ideas, do you actually know how to engineer something)
• onsite project to build a real thing with agents (can you translate your intent into high quality outcomes)

everything else we used to ask is no longer necessary

### 2. 2026-10-10 06:44 北京时间 · https://x.com/poteto/status/2108689995460723068

bonus: show me your factorio/satisfactory save file

## 2026-10-10 06:48 北京时间 · 回复 · 赞 34
- 链接：https://x.com/poteto/status/2108690990970380650
- 是否有全文：是（post.text）

@nayshins @GeoffreyHuntley yeah you can save the chat transcript

## 2026-10-10 06:52 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2108691980238950564
- 是否有全文：是（post.text）

@GeoffreyHuntley @nayshins hear me out https://t.co/iNcXueFy0G

## 2026-10-10 06:52 北京时间 · 回复 · 赞 49
- 链接：https://x.com/poteto/status/2108692104553898409
- 是否有全文：是（post.text）

@morrillt yeah we still want these soft skill interviews, i meant just the technical rounds

## 2026-10-10 06:53 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2108692326214455418
- 是否有全文：是（post.text）

@SolipC2 i mean either of these would be impressive to me if a candidate really did have them

## 2026-10-10 06:56 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2108693123547414819
- 是否有全文：是（post.text）

@aarnogau 👀 this is elite ball knowledge

## 2026-10-10 07:15 北京时间 · 长帖 · 赞 3810
- 链接：https://x.com/poteto/status/2108697834581340358
- 线程帖数：3

### 1. 2026-10-10 07:15 北京时间 · https://x.com/poteto/status/2108697834581340358

on a related note, there's been some chatter recently about software engineering skills (eg the ruby/rust/elixir drama). i'm a bit torn because while i do feel like they're software engineering principles and patterns are still important, at the same time i wonder if there will come a point in time when they just won't matter anymore. not that they're no longer useful, but that your own intuition can fill in the gaps as you use agents in an intuitive sense rather than knowing explicitly what they're doing

if that doesn't make sense, the analogy i have is the first iphone. 20 years ago you had to be a professional with expensive equipment, now just with a phone and some creativity you can film content that's compelling to a new audience. i don't know if there's a term for this but i want to call it "skill compression". where what used to be gatekept and prohibitive to experts becomes accessible to a new audience of creators with a whole new meta. the details have sort of faded away and now the craft is not in knowing the equipment and how to use it, but how you use it creatively

we're going to see a whole new generation of builders who've never seen or written a line of code build incredible things

### 2. 2026-10-10 07:20 北京时间 · https://x.com/poteto/status/2108699190180352178

help im turning into @threepointone

### 3. 2026-10-10 08:32 北京时间 · https://x.com/poteto/status/2108717389240287359

my take is that what we deem as high end will change. in the same way that people may spend more time watching their favorite creator on ig/yt/tiktok than they would going to the movies

it's something like alien chess (https://t.co/AohRaopuwP). the game itself will change. the principles will still be relevant but they won't be the differentiator

## 2026-10-10 07:24 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2108700226173476994
- 是否有全文：是（post.text）

@whichsteveyp @threepointone yo welcome back!!

## 2026-10-10 07:35 北京时间 · 回复 · 赞 23
- 链接：https://x.com/poteto/status/2108702996024692835
- 是否有全文：是（post.text）

@thecsguy I think so (movies still exist) but maybe people watch tiktok and ig instead so it doesn’t matter

## 2026-10-10 07:50 北京时间 · 回复 · 赞 162
- 链接：https://x.com/poteto/status/2108706792733868241
- 是否有全文：是（post.text）

@larsencc idk if it's dead but i think over time it will not be a factor in someone's ability to build something cool and has high quality code. the meta will shift

## 2026-10-10 07:52 北京时间 · 回复 · 赞 96
- 链接：https://x.com/poteto/status/2108707153259475095
- 是否有全文：是（post.text）

@TristanMarcus yeah software engineering and computer science isn't going away, i think they just stop being required

## 2026-10-10 08:11 北京时间 · 回复 · 赞 34
- 链接：https://x.com/poteto/status/2108712022745711034
- 是否有全文：是（post.text）

@n_filzi @dhh yeah that's a much better term!

## 2026-10-10 08:26 北京时间 · 回复 · 赞 120
- 链接：https://x.com/poteto/status/2108715837486219712
- 是否有全文：是（post.text）

@GeoffreyHuntley https://t.co/iibp6JUCuN

## 2026-10-10 08:28 北京时间 · 回复 · 赞 303
- 链接：https://x.com/poteto/status/2108716166210539824
- 是否有全文：是（post.text）

@zack_overflow agent ui of the future will look like factorio

## 2026-10-10 08:39 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2108718928310780372
- 是否有全文：是（post.text）

@n_filzi @dhh im well aware :p

## 2026-10-10 08:40 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2108719165398036489
- 是否有全文：是（post.text）

@Joedefendre @TristanMarcus i agree! but i think a lot of people will pick them up intuitively, like i did (did not study CS in college)

## 2026-10-10 08:49 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2108721513335758909
- 是否有全文：是（post.text）

@TristanMarcus @Joedefendre finance

## 2026-10-10 08:54 北京时间 · 回复 · 赞 121
- 链接：https://x.com/poteto/status/2108722878699225426
- 是否有全文：是（post.text）

@mikepat711 can you describe more how this setup works?

## 2026-10-10 09:16 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2108728382490021949
- 是否有全文：是（post.text）

@edtoh i gotchu https://t.co/AZIdKxbgFS

## 2026-10-10 09:48 北京时间 · 回复 · 赞 26
- 链接：https://x.com/poteto/status/2108736326824816843
- 是否有全文：是（post.text）

@ALL_Jonah @mikepat711 feel free to send my bot some details too

## 2026-10-10 09:53 北京时间 · 回复 · 赞 10
- 链接：https://x.com/poteto/status/2108737768780353831
- 是否有全文：是（post.text）

@therookiehacker @mikepat711 yep go for it

## 2026-10-10 10:22 北京时间 · 回复 · 赞 73
- 链接：https://x.com/poteto/status/2108744885323100200
- 是否有全文：是（post.text）

@loco_coder you can still suss that out in the system design interview whether this person knows anything at all about eng. you can tell a lot by just talking to people (assuming a competent interviewer)

## 2026-10-10 10:27 北京时间 · 回复 · 赞 581
- 链接：https://x.com/poteto/status/2108746123448049824
- 是否有全文：是（post.text）

@mikepat711 okay everyone i know what's going on here, it may be tricky to fix (tldr it has to do with cost) but i will try my best!

## 2026-10-10 10:34 北京时间 · 回复 · 赞 99
- 链接：https://x.com/poteto/status/2108747940542173257
- 是否有全文：是（post.text）

@plaguefps it's my comment sicko. love him

## 2026-10-10 10:45 北京时间 · 回复 · 赞 98
- 链接：https://x.com/poteto/status/2108750736649802207
- 是否有全文：是（post.text）

@ANT_1515 @mikepat711 i cant change it anymore 😭

## 2026-10-10 11:17 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2108758810336936278
- 是否有全文：是（post.text）

@NathanJBarnes @mikepat711 no, emails don’t wake your bot

## 2026-10-10 11:30 北京时间 · 回复 · 赞 133
- 链接：https://x.com/poteto/status/2108761968438030666
- 是否有全文：是（post.text）

@davis7 i built this! thanks for helping us make the product better

## 2026-10-10 11:40 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2108764697440956648
- 是否有全文：是（post.text）

@refreshinga @davis7 my bot is working on it

## 2026-10-10 11:46 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2108765981518754128
- 是否有全文：是（post.text）

@ariccio @TristanMarcus @Joedefendre excel was just the gateway drug into programming, i realized i liked working on my little sheets more than the internship i did lol

## 2026-10-10 12:25 北京时间 · 回复 · 赞 2620
- 链接：https://x.com/poteto/status/2108775790553051180
- 是否有全文：是（post.text）

@ConnorTalksAI im switching seats

## 2026-10-10 12:37 北京时间 · 回复 · 赞 101
- 链接：https://x.com/poteto/status/2108778882413531236
- 是否有全文：是（post.text）

@adelwu_ this is @theo

## 2026-10-10 12:41 北京时间 · 回复 · 赞 175
- 链接：https://x.com/poteto/status/2108780015445999619
- 是否有全文：是（post.text）

@poldidawg GF 

https://t.co/8osbHqe3Vg

## 2026-10-10 13:04 北京时间 · 线程 · 赞 543
- 链接：https://x.com/poteto/status/2108785822950653973
- 线程帖数：2

### 1. 2026-10-10 13:04 北京时间 · https://x.com/poteto/status/2108785822950653973

fish dead
gill issue https://t.co/dNdKY1e4tD

### 2. 2026-10-10 16:23 北京时间 · https://x.com/poteto/status/2108835742894243841

@GeoffreyHuntley @kenwheeler ken looks like he would eat the beef

## 2026-10-10 14:08 北京时间 · 回复 · 赞 83
- 链接：https://x.com/poteto/status/2108801932139880618
- 是否有全文：是（post.text）

@poldidawg https://t.co/FixRkW4q8s

## 2026-10-10 14:13 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2108803014844961059
- 是否有全文：是（post.text）

@poldidawg happy to help

## 2026-10-10 14:30 北京时间 · 回复 · 赞 30
- 链接：https://x.com/poteto/status/2108807395610870085
- 是否有全文：是（post.text）

@brockpierson same

## 2026-10-10 14:38 北京时间 · 回复 · 赞 92
- 链接：https://x.com/poteto/status/2108809459447545950
- 是否有全文：是（post.text）

@_jayyy18_13k bot

## 2026-10-10 14:46 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2108811399128609195
- 是否有全文：是（post.text）

@threepointone 😭😭

## 2026-10-10 15:02 北京时间 · 回复 · 赞 130
- 链接：https://x.com/poteto/status/2108815506782507471
- 是否有全文：是（post.text）

@GeoffreyHuntley it was like https://t.co/8ammZ7H3GN

## 2026-10-10 15:05 北京时间 · 回复 · 赞 17
- 链接：https://x.com/poteto/status/2108816258032664811
- 是否有全文：是（post.text）

@GeoffreyHuntley my bot will be in touch

## 2026-10-10 15:09 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2108817086609080518
- 是否有全文：是（post.text）

@notquantized @GeoffreyHuntley is this what they mean by "taste is the only moat left"

## 2026-10-10 15:09 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2108817147573232011
- 是否有全文：是（post.text）

@GeoffreyHuntley check dms!!

## 2026-10-10 15:23 北京时间 · 长线程 · 赞 3545
- 链接：https://x.com/poteto/status/2108820703793545553
- 线程帖数：7

### 1. 2026-10-10 15:23 北京时间 · https://x.com/poteto/status/2108820703793545553

he's a 10 but he says opus like gpus

### 2. 2026-10-10 15:27 北京时间 · https://x.com/poteto/status/2108821769293529143

yeah i'll take 5.5 opus

### 3. 2026-10-10 16:09 北京时间 · https://x.com/poteto/status/2108832190574530631

@SoloOrTroll i kinda like it acutally

### 4. 2026-10-10 16:09 北京时间 · https://x.com/poteto/status/2108832237773107436

@dragosroua ick

### 5. 2026-10-10 16:10 北京时间 · https://x.com/poteto/status/2108832571803177103

@LeoBrierR 💔 🥀 🔪 🪦

### 6. 2026-10-10 16:25 北京时间 · https://x.com/poteto/status/2108836330818109685

@0xbl33p fine

### 7. 2026-10-10 16:28 北京时间 · https://x.com/poteto/status/2108836976644534441

@Al41611876 it's worth it but don't go too hard with it on that plan

## 2026-10-10 15:25 北京时间 · 回复 · 赞 53
- 链接：https://x.com/poteto/status/2108821110066446586
- 是否有全文：是（post.text）

@alexworks opus

## 2026-10-10 15:28 北京时间 · 回复 · 赞 24
- 链接：https://x.com/poteto/status/2108822014089891864
- 是否有全文：是（post.text）

@third_street 😭 he's tryin (will be better soon trust)

## 2026-10-10 15:32 北京时间 · 回复 · 赞 211
- 链接：https://x.com/poteto/status/2108822988074487979
- 是否有全文：是（post.text）

@Deepusleepy https://t.co/nLu6WsPMRH

## 2026-10-10 15:37 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2108824131965988999
- 是否有全文：是（post.text）

@embw_l0x https://t.co/kyyA83ujOK

## 2026-10-10 15:37 北京时间 · 回复 · 赞 26
- 链接：https://x.com/poteto/status/2108824234395115721
- 是否有全文：是（post.text）

@AIHeartICU gg ferkin ez

## 2026-10-10 15:38 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2108824381166416182
- 是否有全文：是（post.text）

@jcooperkai he's just a lil guy

## 2026-10-10 15:40 北京时间 · 回复 · 赞 80
- 链接：https://x.com/poteto/status/2108824972693307542
- 是否有全文：是（post.text）

@GaurangKaria https://t.co/QtPWcTzBbi

## 2026-10-10 15:45 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2108826248915169527
- 是否有全文：是（post.text）

@jacobgold whats a loader

## 2026-10-10 16:32 北京时间 · 回复 · 赞 46
- 链接：https://x.com/poteto/status/2108838169689178123
- 是否有全文：是（post.text）

@fjzeit try it

## 2026-10-10 16:40 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2108839995377377654
- 是否有全文：是（post.text）

@krish_n_0925 @brockpierson did i stutter

## 2026-10-10 23:58 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2108950264850104518
- 是否有全文：是（post.text）

RT @mattpocockuk: Considering adding a recommendation to /retro to turn repeated tasks into custom tooling (i.e. a CLI + skill)

Talking to…

## 2026-10-11 01:05 北京时间 · 回复 · 赞 95
- 链接：https://x.com/poteto/status/2108967094054457517
- 是否有全文：是（post.text）

@ai_for_success it’s goated

## 2026-10-11 01:14 北京时间 · 回复 · 赞 41
- 链接：https://x.com/poteto/status/2108969514981593142
- 是否有全文：是（post.text）

@billykyle @jediahkatz 🐐

## 2026-10-11 02:33 北京时间 · 回复 · 赞 184
- 链接：https://x.com/poteto/status/2108989343532720544
- 是否有全文：是（post.text）

@mattpocockuk the trick is to get the tactical tornado to work on gardening

## 2026-10-11 02:51 北京时间 · 帖子 · 赞 1108
- 链接：https://x.com/poteto/status/2108993937101000795
- 是否有全文：是（post.text）

san francisco ikigai https://t.co/ZsglkzoVIc

## 2026-10-11 03:34 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2109004736590655820
- 是否有全文：是（post.text）

@GeoffreyHuntley @thorstenball a new breed of engineers will take their place

## 2026-10-11 03:39 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2109005851805860088
- 是否有全文：是（post.text）

@refreshinga @mattpocockuk i have ascended into the astral plane

## 2026-10-11 04:24 北京时间 · 回复 · 赞 43
- 链接：https://x.com/poteto/status/2109017184777462232
- 是否有全文：是（post.text）

@sbilstein it's the equivalent of a mech suit, enhances the abilities of the pilot to the 1000x degree

## 2026-10-11 04:31 北京时间 · 回复 · 赞 138
- 链接：https://x.com/poteto/status/2109018942891282938
- 是否有全文：是（post.text）

@theo see you at 1m

## 2026-10-11 04:38 北京时间 · 回复 · 赞 286
- 链接：https://x.com/poteto/status/2109020765240860874
- 是否有全文：是（post.text）

@jacobgold https://t.co/h8wFLc3yfp

## 2026-10-11 04:41 北京时间 · 回复 · 赞 34
- 链接：https://x.com/poteto/status/2109021528834912644
- 是否有全文：是（post.text）

@jacobgold nice and small pr

## 2026-10-11 04:52 北京时间 · 长线程 · 赞 4322
- 链接：https://x.com/poteto/status/2109024196760305861
- 线程帖数：9

### 1. 2026-10-11 04:52 北京时间 · https://x.com/poteto/status/2109024196760305861

i have so many cursor Projects running in parallel (16 right now) that my most used prompt has become

"/bro catch me up on everything since my last message, and if there are any action items for me give me enough context (exec summary) to make a call"

### 2. 2026-10-11 05:00 北京时间 · https://x.com/poteto/status/2109026215013343372

@alextash good thing it's oss

https://t.co/SxilBe4Diu

### 3. 2026-10-11 05:01 北京时间 · https://x.com/poteto/status/2109026625564368991

@carloscastrodev i've been working like this for almost a year so i think i just got used to it

16 projects each with hundreds of subagents

https://t.co/sO2diYsD3D

### 4. 2026-10-11 05:02 北京时间 · https://x.com/poteto/status/2109026724147298603

@jacobgold my brain has adapted, i don't need no stinking app

### 5. 2026-10-11 05:04 北京时间 · https://x.com/poteto/status/2109027298523721979

@jacobgold i dont scroll up, hence my post above

### 6. 2026-10-11 05:07 北京时间 · https://x.com/poteto/status/2109027957658595612

@jacobgold i just /lauren-mode full autopilot most things so i don't have to be the blocker. if its fuzzed it ships

### 7. 2026-10-11 05:15 北京时间 · https://x.com/poteto/status/2109030035315364212

@grovr_au lately i just make a new project every time i get an idea

### 8. 2026-10-11 05:59 北京时间 · https://x.com/poteto/status/2109041043324973208

@naoufal_elh yes good idea

### 9. 2026-10-11 13:24 北京时间 · https://x.com/poteto/status/2109153122526662682

@TheNicholasNick try /poteto-help

## 2026-10-11 05:12 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2109029395927351794
- 是否有全文：是（post.text）

@finebutwhy @jacobgold best day to ship

## 2026-10-11 05:20 北京时间 · 回复 · 赞 340
- 链接：https://x.com/poteto/status/2109031323184828885
- 是否有全文：是（post.text）

@B_doong2daddy @spacexai that's why we're The Ship Company

## 2026-10-11 05:31 北京时间 · 线程 · 赞 18
- 链接：https://x.com/poteto/status/2109034028984926302
- 线程帖数：2

### 1. 2026-10-11 05:31 北京时间 · https://x.com/poteto/status/2109034028984926302

@davis7 this is fixed btw

### 2. 2026-10-11 08:37 北京时间 · https://x.com/poteto/status/2109080974378324259

@julian_le_roux @davis7 it gets fixed pretty fast, just needs a new release

## 2026-10-11 06:47 北京时间 · 回复 · 赞 13
- 链接：https://x.com/poteto/status/2109053180785107221
- 是否有全文：是（post.text）

@iruletheworldmo @NICKIMINAJ ur secret is safe with me

## 2026-10-11 06:50 北京时间 · 线程 · 赞 528
- 链接：https://x.com/poteto/status/2109053944916042090
- 线程帖数：2

### 1. 2026-10-11 06:50 北京时间 · https://x.com/poteto/status/2109053944916042090

@maria_rcks i am trying to stay calm and zen https://t.co/uBocQbU5rC

### 2. 2026-10-11 07:37 北京时间 · https://x.com/poteto/status/2109065838896824813

@rushikkkk @maria_rcks 😏

## 2026-10-11 07:10 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2109058936204931292
- 是否有全文：是（post.text）

@jkup @steveruizok @tldraw @seflless wait i always thought it was tldr-aw

## 2026-10-11 07:20 北京时间 · 回复 · 赞 20
- 链接：https://x.com/poteto/status/2109061564355727587
- 是否有全文：是（post.text）

@kinopee_ai congrats!!

## 2026-10-11 08:26 北京时间 · 回复 · 赞 157
- 链接：https://x.com/poteto/status/2109078251763356013
- 是否有全文：是（post.text）

@rayzhudev why am i so invested in this

## 2026-10-11 10:35 北京时间 · 长帖 · 赞 5609
- 链接：https://x.com/poteto/status/2109110547824378140
- 线程帖数：25

### 1. 2026-10-11 10:35 北京时间 · https://x.com/poteto/status/2109110547824378140

codebases have always contained slop. we have always been okay with this because code rarely needs to be perfect, outside of mission critical "hard" (eg embedded) software. 

swe is a unique form of engineering because you're often building something that constantly evolves and is almost organic - user tastes change, your mental models evolve, and features come and go.

admittedly, i and many others who've been coding for a long time were initially (like back in 2024) skeptical that agents would write production code. "but what about all the slop that would enter our beautiful codebase?". 

well, even before, we had human slop, and there was a lot of it! if we're being truthful, most people call "code i didn't write" slop. the reality is that 99% of people (i include myself in that number) don't even know what Good Code looks like, let alone be capable of writing it. i would propose that Good Code is:

• correct
• bug free
• fast and cost efficient to run

it has always been exceedingly difficult and expensive to write truly Good Code, because for the longest time (maybe @bendlang will change that), code was not something you could cheaply and formally guarantee to have all 3 of these properties. this is why writing hard software is much more difficult and expensive, because depending on the use case, you may only get one chance and so you have to be right from the start.

but the vast majority of software we use does not need to be Good Code to provide value to users. in fact, it is very likely that most software we use is not formally verifiable! we accepted some bugs in exchange for velocity and progress, so we rely on tests and o11y instead and have adopted a more incremental approach. this is a good thing! 

agents help us move faster, and if you're open to the idea, are capable of helping us write better code. it won't be Good Code (that is still expensive), but it is likely to be much better on average at scale. 

the new craft of swe is to figure out how to do this. it's your job now! if your productivity with and without agents is not significantly different, you're doing something wrong. but it's not too late to embrace it and use it as an opportunity to learn a whole new skill tree

### 2. 2026-10-11 11:02 北京时间 · https://x.com/poteto/status/2109117493134672339

@kunchenguid funny you say that, I actually had that as my 4th initially but i concluded that with agents it really doesn’t matter all that much anymore. code is easy to change now

### 3. 2026-10-11 11:04 北京时间 · https://x.com/poteto/status/2109117942382399691

@vishalsingh2972 wrong

### 4. 2026-10-11 11:05 北京时间 · https://x.com/poteto/status/2109118133617545414

@GrowlerEnjooyer i meant more like pacemakers and medical devices lol

### 5. 2026-10-11 11:06 北京时间 · https://x.com/poteto/status/2109118373259087924

@slopmonkey the same way we did before

### 6. 2026-10-11 11:06 北京时间 · https://x.com/poteto/status/2109118445585604739

@QSncV6Zi9580297 yes!

### 7. 2026-10-11 11:08 北京时间 · https://x.com/poteto/status/2109118848704418151

@SudoLabsNZ i could definitely see a market for some kind of agentic OS that generates everything on the fly

### 8. 2026-10-11 11:10 北京时间 · https://x.com/poteto/status/2109119317090738281

@lukenneth_ @kunchenguid i am assuming that cost per unit of intelligence will keep driving down

### 9. 2026-10-11 11:26 北京时间 · https://x.com/poteto/status/2109123442712994148

tldr all code is slop

### 10. 2026-10-11 11:38 北京时间 · https://x.com/poteto/status/2109126438561763632

@MoiTrades @kunchenguid those were principles that made sense when humans wrote the code though

### 11. 2026-10-11 11:39 北京时间 · https://x.com/poteto/status/2109126675644723245

@slopmonkey i wasn't being sarcastic, you still need to do all the testing you did before

### 12. 2026-10-11 11:40 北京时间 · https://x.com/poteto/status/2109126857002197325

@compuficial @Bots how did you trust it before when humans wrote it?

### 13. 2026-10-11 11:41 北京时间 · https://x.com/poteto/status/2109127188566118601

@undef_obj in a functional programming sense, the code is total

### 14. 2026-10-11 11:46 北京时间 · https://x.com/poteto/status/2109128375545757777

@lukenneth_ @kunchenguid https://t.co/wmrShy2ocX

### 15. 2026-10-11 11:56 北京时间 · https://x.com/poteto/status/2109131080628646151

except mine of course

### 16. 2026-10-11 11:56 北京时间 · https://x.com/poteto/status/2109131122185818458

https://t.co/Tkx89u0byv

### 17. 2026-10-11 12:42 北京时间 · https://x.com/poteto/status/2109142529035870265

also another interesting post i always come back to ever since @tomocchino shared it with me https://t.co/jFTiJ11byY

### 18. 2026-10-11 22:54 北京时间 · https://x.com/poteto/status/2109296524777967881

@andrestaltz my posts are all 100% organic poteto

### 19. 2026-10-11 22:59 北京时间 · https://x.com/poteto/status/2109297906620723673

@followbl @bendlang lol rip Ben Dlang

### 20. 2026-10-11 23:01 北京时间 · https://x.com/poteto/status/2109298326718050736

@stephenandstuff usually no, you just delete it and if you need it back there’s git history

### 21. 2026-10-11 23:05 北京时间 · https://x.com/poteto/status/2109299324983370061

@Donny_V it’s our job now to figure out how to get agents to write better code

### 22. 2026-10-11 23:06 北京时间 · https://x.com/poteto/status/2109299685982929063

@CoderCarl if your agent is writing bad code, that’s on you

### 23. 2026-10-11 23:07 北京时间 · https://x.com/poteto/status/2109299942988890141

@PEpigone i did: I think people use slop more as a slur. it has no real definition

### 24. 2026-10-11 23:10 北京时间 · https://x.com/poteto/status/2109300499153555513

@friedglue in my pinned tweet i talk about how we should use agents to pay down debt!

### 25. 2026-10-12 01:36 北京时间 · https://x.com/poteto/status/2109337296470495443

@maria_fibonacci yes! absolutely. but i feel like what i said still applies, we have always relied on imperfect understanding of both code and distributed systems

## 2026-10-11 10:44 北京时间 · 回复 · 赞 87
- 链接：https://x.com/poteto/status/2109112964502659509
- 是否有全文：是（post.text）

@maria_rcks good

## 2026-10-11 11:09 北京时间 · 线程 · 赞 29
- 链接：https://x.com/poteto/status/2109119085007257692
- 线程帖数：2

### 1. 2026-10-11 11:09 北京时间 · https://x.com/poteto/status/2109119085007257692

@GitMaxd less tokens

### 2. 2026-10-11 12:01 北京时间 · https://x.com/poteto/status/2109132333140091244

@plaguefps i do have evals! also see https://t.co/UzPsAquJYy

## 2026-10-11 11:19 北京时间 · 回复 · 赞 51
- 链接：https://x.com/poteto/status/2109121747845099843
- 是否有全文：是（post.text）

@jacobgold only my slop is good

## 2026-10-11 11:52 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2109129877303730520
- 是否有全文：是（post.text）

@ScriptedAlchemy yeah just ask dr eggbot to make you one https://t.co/AZIdKxbgFS

## 2026-10-11 12:22 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2109137640377512370
- 是否有全文：是（post.text）

@asmirkn @mattpocockuk this not a real risk, agents will just update the scripts as they use it

## 2026-10-11 12:36 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109141136564764733
- 是否有全文：是（post.text）

RT @18jeffreyma: super refreshing take! i think the "software engineering is solved" perspective forgets that one of the most core parts of…

## 2026-10-11 13:07 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2109148787604345145
- 是否有全文：是（post.text）

@amuldotexe 🙏

## 2026-10-11 13:08 北京时间 · 回复 · 赞 517
- 链接：https://x.com/poteto/status/2109149021613051912
- 是否有全文：是（post.text）

@ConnorTalksAI thats my seat

## 2026-10-11 13:13 北京时间 · 回复 · 赞 164
- 链接：https://x.com/poteto/status/2109150349462482985
- 是否有全文：是（post.text）

@bobjones https://t.co/RnmV1Fds1D

## 2026-10-11 13:29 北京时间 · 回复 · 赞 24
- 链接：https://x.com/poteto/status/2109154423952036272
- 是否有全文：是（post.text）

@dbocar12 doubt

## 2026-10-11 13:30 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2109154546455117930
- 是否有全文：是（post.text）

@thecsguy @ConnorTalksAI 👀

## 2026-10-11 13:30 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2109154725421871392
- 是否有全文：是（post.text）

@oxfrancesco_ @noah_z_zhang this has been deleted

## 2026-10-11 13:31 北京时间 · 回复 · 赞 60
- 链接：https://x.com/poteto/status/2109154943240483110
- 是否有全文：是（post.text）

@dhruvalgolakiya webhooks are already available

## 2026-10-11 13:31 北京时间 · 回复 · 赞 156
- 链接：https://x.com/poteto/status/2109155016640758071
- 是否有全文：是（post.text）

@mariusfanu this might be considered abuse

## 2026-10-11 13:32 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2109155056134357222
- 是否有全文：是（post.text）

@oxfrancesco_ we do

## 2026-10-11 13:32 北京时间 · 回复 · 赞 59
- 链接：https://x.com/poteto/status/2109155099616624657
- 是否有全文：是（post.text）

@lypnv fixed

## 2026-10-11 13:55 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109161032837124357
- 是否有全文：是（post.text）

RT @bradzacher: Speaking as someone whose career mission has been linting, guardrails, and code quality at massive scales -- I can whole-he…

## 2026-10-11 14:44 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109173263159202265
- 是否有全文：是（post.text）

RT @poteto: here's how i shipped 2,500 PRs last month to production

this was originally supposed to be for Cursor Compile in London. i cou…

## 2026-10-11 23:20 北京时间 · 长帖 · 赞 3
- 链接：https://x.com/poteto/status/2109303139224698943
- 是否有全文：是（note_tweet）

i actually intentionally left out maintainability/complexity as properties of good code. not that I don’t think they’re relevant, but they’re properties of the syntax not properties of the output, which are the 3 I landed on. it’s also weird for me to say this (as i do take care with my agents to write maintainable code), but my hypothesis is that it was only good because humans wrote the code. the real goal with those best practices was to make “code easy to change” (by humans). 

well, agents, especially those running on the latest frontier models, can work in any codebase. code is easy to change! you can simply refactor and rewrite code trivially by just telling it to. therefore the only properties that matter are the runtime aspects: correctness, bug free, fast and efficient

put another way: when agents write everything, does it matter if the code is concise or clean if the other 3 properties are true?

## 2026-10-11 23:28 北京时间 · 回复 · 赞 33
- 链接：https://x.com/poteto/status/2109305125781299432
- 是否有全文：是（post.text）

@karlhorky i do talk about the drawbacks and how I solve them, that’s my whole thing lol. check out my pinned tweet

## 2026-10-11 23:32 北京时间 · 长帖 · 赞 821
- 链接：https://x.com/poteto/status/2109306052495946239
- 线程帖数：11

### 1. 2026-10-11 23:32 北京时间 · https://x.com/poteto/status/2109306052495946239

my hypothesis is that maintainability is not as important as it used to be. the whole point of “making code easy to change” was because it took a lot of human effort to change code. well, agents make it trivial! 

thought experiment: if the code is correct, bug free, fast and efficient with resources, and the agent is always easily able to change it, why does it matter?

not to mention that agents will continue getting more and more capable. my argument is that the definition of Good Code has changed

### 2. 2026-10-11 23:43 北京时间 · https://x.com/poteto/status/2109308950952980816

@waldekm @bendee983 yeah I’d agree with that

### 3. 2026-10-11 23:47 北京时间 · https://x.com/poteto/status/2109309931761664451

@PBaleztena @bendee983 fair point! i think my hope is that the unit cost of intelligence continues going down over time. just consider the value of a token from
opus 5.5 vs something from 2 years ago

### 4. 2026-10-11 23:50 北京时间 · https://x.com/poteto/status/2109310646085107987

yeah but my point is that Good Code is correct, but free, fast and efficient on resources. what you’re saying is upstream of that. maintainability doesn’t actually 1:1 improve these, as sometimes you need to tradeoff vs performance. an agent can simply write low level imperative code if it needs to, even if it may be unreadable to humans

### 5. 2026-10-11 23:50 北京时间 · https://x.com/poteto/status/2109310755355181108

@psam_7 @bendee983 read my post

### 6. 2026-10-11 23:51 北京时间 · https://x.com/poteto/status/2109310940235870634

@cryptostarter9 @bendee983 https://t.co/Q88BfKKpAh

### 7. 2026-10-11 23:52 北京时间 · https://x.com/poteto/status/2109311213574529158

@ALL_Jonah @bendee983 models will continue getting smarter and more capable

### 8. 2026-10-12 00:02 北京时间 · https://x.com/poteto/status/2109313653086523479

@bendee983 yeah it will be interesting to see! it does look like models will continue getting smarter and smarter. there are no signs of slowing down, if anything we could be said to be accelerating now

### 9. 2026-10-12 00:22 北京时间 · https://x.com/poteto/status/2109318644970967149

@Jon_jjs @bendee983 yeah i think we have historically traded off performance for maintainability because of Moore’s Law. now we can write much better performing code, but it does require a well and thoughtfully designed agent loop to produce

### 10. 2026-10-12 02:26 北京时间 · https://x.com/poteto/status/2109350001126359287

@pappapez @bendee983 it definitely is, but also i think the unit cost of intelligence will go down over time. one token from opus 5.5 is far more valuable than it was from models 2 years ago.

### 11. 2026-10-12 02:27 北京时间 · https://x.com/poteto/status/2109350301530730586

@mcheatham13 @bendee983 clean code comes at the cost of performance. it was a tradeoff we were okay with making because it was difficult for humans to understand and change code. that is no longer true, we have agents now

## 2026-10-11 23:33 北京时间 · 长帖 · 赞 702
- 链接：https://x.com/poteto/status/2109306518869008470
- 线程帖数：16

### 1. 2026-10-11 23:33 北京时间 · https://x.com/poteto/status/2109306518869008470

my argument is that all code is slop. slop is simply a slur and not a real objective definition. everyone considers code they wrote good and what others wrote that they don’t understand slop 

it’s not a useful term for a true discussion on the topic. I’d maybe ask you to define what you mean when you say slop

### 2. 2026-10-11 23:58 北京时间 · https://x.com/poteto/status/2109312672143737290

it is very hard for humans to fully understand all the code even on human written codebases. I’ll share a real example from a codebase i helped maintain: React

no one, even the OG team members can fit the whole thing in their head. we have always relied on code archaeology and imperfect/JIT understanding to deal with complex software

### 3. 2026-10-12 00:15 北京时间 · https://x.com/poteto/status/2109317049122238602

@andrewingram @rockatanescu that’s kinda proving my point though that slop is subjective. what you might consider clean is not universally true. also clean code sometimes comes at the cost of trading off performance for readability, so arguably it’s worse in other areas

### 4. 2026-10-12 00:18 北京时间 · https://x.com/poteto/status/2109317770450206796

yes, and humans wrote that in great amounts too. agent code on average is much better than your average human coder. 

ultimately complexity is more of a property of syntax, not the output. if the output is Good Code, and it’s maintainable by agents, complexity (as defined by humans) is no longer relevant

### 5. 2026-10-12 00:23 北京时间 · https://x.com/poteto/status/2109319007228837997

@andrewingram @rockatanescu ah gotcha! yeah fair callout, I agree

### 6. 2026-10-12 00:26 北京时间 · https://x.com/poteto/status/2109319716225585577

@ptntlbyrnths @rockatanescu what happens if that person leaves?

### 7. 2026-10-12 01:49 北京时间 · https://x.com/poteto/status/2109340678904012964

@_intrstellar_ @rockatanescu what is the point of your argument?

### 8. 2026-10-12 01:50 北京时间 · https://x.com/poteto/status/2109340848433606968

@tangiblelogic @ptntlbyrnths @rockatanescu what's the difference? if an agent can explain to me, i would understand it too

### 9. 2026-10-12 02:17 北京时间 · https://x.com/poteto/status/2109347580388012138

the point is that it's okay and expected to not fully understand the code. this is how it's always been, we build on top of abstractions. do you understand every line of code in your human written codebase? what about all the dependencies you use, the hardware instructions they generate?

### 10. 2026-10-12 02:19 北京时间 · https://x.com/poteto/status/2109348180555104669

@stevesecreti @rockatanescu either way it's still just a prompt to get the agent to change it. all these clean code principles also come at a cost (performance) and were useful when humans read and write code. that is no longer true

### 11. 2026-10-12 02:20 北京时间 · https://x.com/poteto/status/2109348513729695934

@_marwanad @rockatanescu it's a fair point, but i will maybe add that there's necessary and unnecessary complexity. the former is unavoidable, the real world is messy

### 12. 2026-10-12 02:22 北京时间 · https://x.com/poteto/status/2109348856915968225

@tangiblelogic @ptntlbyrnths @rockatanescu you can have your agent build up your understanding through the socratic method

### 13. 2026-10-12 02:23 北京时间 · https://x.com/poteto/status/2109349105508200568

@adnan_8204 @ptntlbyrnths @rockatanescu you have never written any code that was important then

### 14. 2026-10-12 02:30 北京时间 · https://x.com/poteto/status/2109351026981810443

@ptntlbyrnths @rockatanescu why are you unable to understand code now? you can still read what your agent wrote. better yet, you can ask it to explain it to you, it has infinite patience and ability to teach

### 15. 2026-10-12 02:38 北京时间 · https://x.com/poteto/status/2109352915534336460

you should re-read my post, i literally say:

> agents help us move faster, and if you're open to the idea, are capable of helping us write better code. it won't be Good Code (that is still expensive), but it is likely to be much better on average at scale. 

> the new craft of swe is to figure out how to do this. it's your job now! if your productivity with and without agents is not significantly different, you're doing something wrong. but it's not too late to embrace it and use it as an opportunity to learn a whole new skill tree

and at no point do i say that i don't read or try to understand the code. if you read my other posts/videos you will see that i do it very often so i can design a better environment for my agents

### 16. 2026-10-12 02:40 北京时间 · https://x.com/poteto/status/2109353503181430831

@stevesecreti @rockatanescu yeah i do recognize i'm speaking from a position of token abundance, so i'm really more pointing to a future where token abundance and cheaper intelligence is affordable for everyone. i am hopeful that we will get there in the next year!

## 2026-10-11 23:36 北京时间 · 长帖 · 赞 23
- 链接：https://x.com/poteto/status/2109307096152092880
- 线程帖数：2

### 1. 2026-10-11 23:36 北京时间 · https://x.com/poteto/status/2109307096152092880

i think my point is that agents are like a mirror. If you guide it and constrain it well, it can produce code you consider good. so that point doesn’t change, if the code is slop it’s because the pilot doesn’t recognize what good code is and how to design a system that produces the good stuff

### 2. 2026-10-11 23:37 北京时间 · https://x.com/poteto/status/2109307380605595996

@enjoyingthewind i will also add that there are many human written codebases no one fully understands. you simply cannot fit all the details in your brain when the code has grown large enough. we have always needed to deal with imperfect understanding

## 2026-10-11 23:39 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2109307800367337744
- 是否有全文：是（post.text）

@RaresPortan humans are still responsible, but they effect change by designing a better agent loop, not hand editing the code. in that sense i think agents are just tools, the wielder is still on the hook

## 2026-10-12 00:06 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2109314590647677032
- 是否有全文：是（post.text）

@TheSeaMouse @GeoffreyHuntley @DavidKPiano came to the comments to find this

## 2026-10-12 00:30 北京时间 · 线程 · 赞 447
- 链接：https://x.com/poteto/status/2109320638448201917
- 线程帖数：2

### 1. 2026-10-12 00:30 北京时间 · https://x.com/poteto/status/2109320638448201917

@bryan_johnson can entropy be reversed?

### 2. 2026-10-12 01:27 北京时间 · https://x.com/poteto/status/2109335089742328264

@bryan_johnson https://t.co/nG45WBZKSx

## 2026-10-12 00:41 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109323519901512092
- 是否有全文：是（post.text）

RT @compuficial: I've been thinking more about the this reply and I think I figured it out. 

&gt; how did you trust it before when humans wro…

## 2026-10-12 00:41 北京时间 · 回复 · 赞 47
- 链接：https://x.com/poteto/status/2109323548510896310
- 是否有全文：是（post.text）

@compuficial beautifully put

## 2026-10-12 01:15 北京时间 · 线程 · 赞 362
- 链接：https://x.com/poteto/status/2109331984346652941
- 线程帖数：2

### 1. 2026-10-12 01:15 北京时间 · https://x.com/poteto/status/2109331984346652941

@sasajuric it’s our job to design the environment so agents write good code! you are not simply a helpless bystander

### 2. 2026-10-12 01:41 北京时间 · https://x.com/poteto/status/2109338732713447790

@sasajuric also interestingly i feel like the Erlang philosophy is so relevant here to designing a good agent loop. "let it crash" -&gt; "let it write slop" and then designing both the codebase and constraints to make it so that on average the agent generated code is of high quality

## 2026-10-12 01:21 北京时间 · 长线程 · 赞 3412
- 链接：https://x.com/poteto/status/2109333675271934296
- 线程帖数：6

### 1. 2026-10-12 01:21 北京时间 · https://x.com/poteto/status/2109333675271934296

me getting ready to read my replies https://t.co/OJGKAvbTL0

### 2. 2026-10-12 02:11 北京时间 · https://x.com/poteto/status/2109346283144319142

@mvanhorn ポテト
https://t.co/bgisxkLnJ2

### 3. 2026-10-12 06:16 北京时间 · https://x.com/poteto/status/2109407902226342098

@notjazii kekteto

### 4. 2026-10-12 06:20 北京时间 · https://x.com/poteto/status/2109408934486474905

@NATE9169 @notjazii yes good luck hope u get a cool knife

### 5. 2026-10-12 08:58 北京时间 · https://x.com/poteto/status/2109448567572324772

@bybydev nope! organic poteto posting only

### 6. 2026-10-14 14:34 北京时间 · https://x.com/poteto/status/2110257947930685869

@amorriscode i have a cat personality

## 2026-10-12 01:55 北京时间 · 长帖 · 赞 7
- 链接：https://x.com/poteto/status/2109342169786196264
- 是否有全文：是（note_tweet）

ooc how old are those papers and what models were under test? i feel like opus 5.5 has given us a step function change from previous models. and that models will continue to get more and more capable.

i'm not saying we need to drop the discussion btw, i think we (collective) just need to stop using a subjective notion of "slop" as a reason to just give up entirely.

my hope with my original post was to help people move on from that tired discussion and on to something more productive: how do we actually design systems where agents produce good code consistently, no matter who the human pilot is

## 2026-10-12 01:56 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2109342367644057961
- 是否有全文：是（post.text）

@iruletheworldmo @arcangel3ac hell yeah welcome!

## 2026-10-12 02:36 北京时间 · 回复 · 赞 135
- 链接：https://x.com/poteto/status/2109352412771467272
- 是否有全文：是（post.text）

@SuddenlyJon i like to think of myself more as a cat that likes to eat potatoes

## 2026-10-12 02:39 北京时间 · 长线程 · 赞 209
- 链接：https://x.com/poteto/status/2109353192844865728
- 线程帖数：4

### 1. 2026-10-12 02:39 北京时间 · https://x.com/poteto/status/2109353192844865728

@Samhanknr be more concrete, what do you mean by that

### 2. 2026-10-12 02:43 北京时间 · https://x.com/poteto/status/2109354249381630187

@optimistengr @Samhanknr 1. define vibe coded codebase
2. how do you debug a p0 issue in a large monorepo (eg Facebook) where you have no idea how the code works?

### 3. 2026-10-12 02:56 北京时间 · https://x.com/poteto/status/2109357459995586598

you are in fact describing a large 100% human written codebase! nothing has changed. companies like Meta, Google, etc have dealt with these problems for many years and we have techniques for dealing with imperfect understanding of the code. now, we all have to deal with them as the volume of code is only going to increase for all codebases

### 4. 2026-10-12 05:09 北京时间 · https://x.com/poteto/status/2109391077736427628

code reviews never prevented production defects completely. my point is that we as swes have always needed to operate without perfect information, that is the entire job. nothing about that has changed with agents, the people that are pearl clutching about craft and whatever are putting forward a tired argument that has 0 merit because code has always sucked and we've dealt with it

i do think that you can use agents effectively to reduce defects, but it involves using a lot of tokens, and a lot of refactoring and designing constraints. but it will still only ever be a best effort, we will still need to use all the tricks and techniques we already know when dealing with large systems

## 2026-10-12 02:46 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109355039286595946
- 是否有全文：是（post.text）

RT @thorstenball: There's some senior engineers on here who, in the face of AI changing the very structures this industry is built on, pres…

## 2026-10-12 02:54 北京时间 · 长帖 · 赞 4367
- 链接：https://x.com/poteto/status/2109356992032817621
- 线程帖数：7

### 1. 2026-10-12 02:54 北京时间 · https://x.com/poteto/status/2109356992032817621

it's very interesting how many replies i've gotten about maintainability and clean code being still important. i would argue that that is no longer true and we all need to update our priors on what Good Code really means in 2026.

clean code has always come at a cost - performance. indirection and making code readable/understandable for a human is not free, it often comes at the cost of worse performance. we have historically been okay with this because of Moore's Law and the fact that most code is not on the hot path. 

these principles also came from a time where humans maintained code. it made sense to optimize for humans then, but it makes less sense now when agents are already writing all the code. we will in fact probably discover and come up with new principles: principles of agent friendly architecture (i plan to write more thoughts about this soon)

### 2. 2026-10-12 02:58 北京时间 · https://x.com/poteto/status/2109358027015111078

@jacobgold yeah, maintainable by who

### 3. 2026-10-12 03:11 北京时间 · https://x.com/poteto/status/2109361189071499640

@WallisDev yeah that's why i said in my original post that Good Code is: correct, bug free, fast, and resource efficient. how you get there feels less important now

but yeah i also 100% agree that codebase is memory, that's why most of the volume of PRs i land are refactoring

### 4. 2026-10-12 03:19 北京时间 · https://x.com/poteto/status/2109363191482622108

https://t.co/KXKGgmmBdk

### 5. 2026-10-12 04:43 北京时间 · https://x.com/poteto/status/2109384476707168646

i am definitely aware!

i did mean maintainability as defined by humans, i think agent maintainability is very important, both for token efficiency and otherwise. i think there will be some similarities for sure, but there will also be some new principles that will emerge that will seem foreign to us

### 6. 2026-10-12 05:51 北京时间 · https://x.com/poteto/status/2109401462526951717

there's some nuance here that i'm probably not doing a good job of explaining. human maintainability is about optimizing for us to read and write code. 

the agent maintainability i currently care about is more about keeping the code fast and bug free. incidentally, that often does mean making the code somewhat clean by human standards, but the point is not about readability

### 7. 2026-10-12 06:38 北京时间 · https://x.com/poteto/status/2109413252237275384

@lexodamus real world is anything but clean

## 2026-10-12 03:01 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2109358758996668621
- 是否有全文：是（post.text）

@EmilioSchwaiger yep

## 2026-10-12 03:02 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2109359022507970892
- 是否有全文：是（post.text）

@GamerToTrader let's let go of things we no longer need

## 2026-10-12 03:05 北京时间 · 回复 · 赞 435
- 链接：https://x.com/poteto/status/2109359679747010632
- 是否有全文：是（post.text）

@Samhanknr use your own words

## 2026-10-12 03:12 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2109361426108440875
- 是否有全文：是（post.text）

@thecsguy @jacobgold for now, who knows what next year's models will be capable of

## 2026-10-12 03:37 北京时间 · 回复 · 赞 90
- 链接：https://x.com/poteto/status/2109367874196578381
- 是否有全文：是（post.text）

@GeoffreyHuntley ah yes, the classic directed butthole graph

## 2026-10-12 03:44 北京时间 · 回复 · 赞 352
- 链接：https://x.com/poteto/status/2109369479683776656
- 是否有全文：是（post.text）

@kinglycrow these aren't new problems! is there a single person at Facebook/Google who understands the whole codebase and all the various distributed systems at play?

## 2026-10-12 04:02 北京时间 · 长帖 · 赞 23
- 链接：https://x.com/poteto/status/2109374197873189147
- 线程帖数：4

### 1. 2026-10-12 04:02 北京时间 · https://x.com/poteto/status/2109374197873189147

I would argue that there are mental models and reality and that even the best of us only have an approximation for what is truly going on. you can be familiar with one part but a sev0 might be caused in a layer of the stack you don’t understand. my point is that we have always operated in a fog of war and we have techniques for dealing with it. nothing changes because agents write the code, it’s still just code

### 2. 2026-10-12 04:48 北京时间 · https://x.com/poteto/status/2109385748017561642

i don't think it's rare, it's the norm for any real production app with a large amount of users. no one truly understands a full distributed system, we approach them more like scientists and we build up approximations sure. my point is that the fog of war has always existed and we have done fine.

we will continue to be fine, we will figure it out. i just want people to move past the tired discussion of "but agents write slop" and more to the how do we design agent loops that produce high quality code at scale part

### 3. 2026-10-12 04:55 北京时间 · https://x.com/poteto/status/2109387378570010812

yep, but it's still a lossy mental model at the end of the day. we rely on experiments, root causing, observability to deal with systems we don't understand. and many real production apps are necessarily complex where it's become very difficult to fit it all in your head. my point is that none of this has changed even with agents, we have always operated under a fog of war and we have dealt with it. 

if anything, agents can help us clear that fog faster

### 4. 2026-10-12 05:13 北京时间 · https://x.com/poteto/status/2109392034612343062

@kabamdork @kinglycrow i am hoping that if enough of us talk about it, it will become more accepted

## 2026-10-12 04:09 北京时间 · 回复 · 赞 23
- 链接：https://x.com/poteto/status/2109375791788433866
- 是否有全文：是（post.text）

@Samhanknr @championswimmer yes but how do you define poorly architected? if the software meets my 3 properties that I propose for Good Code: correct, bug free, fast, resource efficient, is it still poorly architected?

## 2026-10-12 04:12 北京时间 · 回复 · 赞 16
- 链接：https://x.com/poteto/status/2109376687628796206
- 是否有全文：是（post.text）

@garybernhardt New Jersey style

## 2026-10-12 04:14 北京时间 · 回复 · 赞 78
- 链接：https://x.com/poteto/status/2109377059185398121
- 是否有全文：是（post.text）

@ryanvogel true too! referrals are definitely on the rise

## 2026-10-12 04:18 北京时间 · 回复 · 赞 66
- 链接：https://x.com/poteto/status/2109378134756007970
- 是否有全文：是（post.text）

@infinterenders this is kinda rude towards the people who write and maintain the docs

## 2026-10-12 04:23 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2109379497812488665
- 是否有全文：是（post.text）

@Maverick4407 @Samhanknr how is it different? be concrete

## 2026-10-12 04:35 北京时间 · 回复 · 赞 21
- 链接：https://x.com/poteto/status/2109382470760305146
- 是否有全文：是（post.text）

@Maverick4407 @Samhanknr no one understands all code and all distributed systems at Facebook or Google. yet it works. how is that possible?

## 2026-10-12 04:37 北京时间 · 回复 · 赞 10
- 链接：https://x.com/poteto/status/2109382840475660380
- 是否有全文：是（post.text）

@Maverick4407 @ryanvogel oh i see, you're stupid

## 2026-10-12 04:41 北京时间 · 回复 · 赞 107
- 链接：https://x.com/poteto/status/2109383966088364530
- 是否有全文：是（post.text）

@C_H_Wood would like to see evidence

## 2026-10-12 04:44 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109384567090274521
- 是否有全文：是（post.text）

RT @addyosmani: Agents write code "much better on average at scale" is right. The "at scale" part comes from verification. Agents make chec…

## 2026-10-12 04:51 北京时间 · 回复 · 赞 19
- 链接：https://x.com/poteto/status/2109386349870797114
- 是否有全文：是（post.text）

@maelguimet @C_H_Wood so it should be easy to produce evidence! would love to see some code that opus 5.5 cannot make any sense of whatsoever (that a human can)

## 2026-10-12 05:04 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2109389671176544393
- 是否有全文：是（post.text）

@adnan_8204 @ptntlbyrnths @rockatanescu lmao go back to your cave and eat rocks dumbass

## 2026-10-12 06:46 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109415485355999481
- 是否有全文：是（post.text）

RT @dhh: @poteto Agree. Most of software architecture and design needs a grounds-up rethink. Impossible that what we were doing when every…

## 2026-10-12 06:59 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2109418709106471280
- 是否有全文：是（post.text）

@mdamore9 @astroex_ @davidsenra https://t.co/BCTyMwpv2L

## 2026-10-12 08:09 北京时间 · 长帖 · 赞 2916
- 链接：https://x.com/poteto/status/2109436202554372476
- 是否有全文：是（note_tweet）

okay now that we're past that tired discussion, let's talk about how we get agents to write more correct code (note: this won't mean the code will be Good, but it should at least work)

this is the entrypoint into your most basic agentic loop: verification. it means giving your agent the ability to verify its own work, most commonly by actually running and interacting with it like a real user would. whether your interface is a cli/api/ui/whatever, you want to start here so that your agents can close the loop. if you want you can even have your agents model the problem in TLA+ and attempt to verify if you have things like state machine bugs.

the point is to give yourself confidence in the agents' work by them producing some kind of artifact that proves that 1) that the work is correct, 2) that it matches what you intended, and 3) is easier to review than reading the whole PR. most commonly this would be a video and/or screenshots for UI work.

everything else like skill packs are really bonus and optional, all you need is a way for your agents to verify their own work to start using them more autonomously. some caveats are that not all domains can be verified easily yet, and that verification is just approximation and can still be wrong. it's no different than trusting that a human actually ran the code they wrote and trusting it

so start here!

## 2026-10-12 08:16 北京时间 · 长线程 · 赞 1878
- 链接：https://x.com/poteto/status/2109437986870100379
- 线程帖数：8

### 1. 2026-10-12 08:16 北京时间 · https://x.com/poteto/status/2109437986870100379

this is fixed and released in 0.70.2! rolling out now https://t.co/E4WsZnvHid

### 2. 2026-10-12 08:52 北京时间 · https://x.com/poteto/status/2109447114807992338

@mikepat711 just having fun!

https://t.co/H9VqZyeDdM

### 3. 2026-10-12 08:53 北京时间 · https://x.com/poteto/status/2109447232458285378

@jessethanley there is a button now to remove them in the settings

### 4. 2026-10-12 08:54 北京时间 · https://x.com/poteto/status/2109447603155034520

@dkfiander it just rolled out, please update

### 5. 2026-10-12 08:54 北京时间 · https://x.com/poteto/status/2109447676995740080

@WG_Mojo yessir

### 6. 2026-10-12 09:01 北京时间 · https://x.com/poteto/status/2109449412888216028

@sjanus_pl do you mean share as a template or as a shared bot? if you’re on a team plan you can create the latter

### 7. 2026-10-12 11:06 北京时间 · https://x.com/poteto/status/2109480774131155263

@amitgandhi Can you click update computer too in your settings?

### 8. 2026-10-12 12:54 北京时间 · https://x.com/poteto/status/2109507886758203764

found a few smaller bugs also which i am fixing, but the fix in 0.70.2 was the biggest contributor to your desktop client going to sleep

## 2026-10-12 08:16 北京时间 · 回复 · 赞 105
- 链接：https://x.com/poteto/status/2109438034844520879
- 是否有全文：是（post.text）

@mikepat711 https://t.co/IMRJqnyEsY

## 2026-10-12 09:48 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109461075192369301
- 是否有全文：是（post.text）

RT @mikepat711: FYI -- If you see a really long X post or article about something complicated, and you don't understand what the person is…

## 2026-10-12 09:50 北京时间 · 线程 · 赞 313
- 链接：https://x.com/poteto/status/2109461778455527677
- 线程帖数：2

### 1. 2026-10-12 09:50 北京时间 · https://x.com/poteto/status/2109461778455527677

@rayzhudev https://t.co/ubov4IaPIY

### 2. 2026-10-12 09:52 北京时间 · https://x.com/poteto/status/2109462204475195814

@rayzhudev i am obsessed pls post more of these

## 2026-10-12 11:07 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2109480927806280183
- 是否有全文：是（post.text）

@T3X4N_ Can you click update computer too in your settings?

## 2026-10-12 11:07 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2109481035356618783
- 是否有全文：是（post.text）

@jtr2342 Can you click update computer too in your settings?

## 2026-10-12 11:08 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2109481422843199647
- 是否有全文：是（post.text）

@WesleyDodds5 update your client and also click update computer too in your settings

## 2026-10-12 11:56 北京时间 · 回复 · 赞 54
- 链接：https://x.com/poteto/status/2109493363724697610
- 是否有全文：是（post.text）

@telmudic that's brilliant lmao

## 2026-10-12 12:03 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2109495115396079823
- 是否有全文：是（post.text）

@T3X4N_ oh i see, sounds like a vpn issue? can you try without it?

## 2026-10-12 12:03 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2109495247650836744
- 是否有全文：是（post.text）

@jtr2342 yeah you need the desktop app updated, lmk if you're still seeing it

## 2026-10-12 12:37 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2109503787522261048
- 是否有全文：是（post.text）

@nithinkd @thejayesh took me 6 months to get to this point!

## 2026-10-12 12:43 北京时间 · 回复 · 赞 445
- 链接：https://x.com/poteto/status/2109505170333892681
- 是否有全文：是（post.text）

@gen_tt lol i'll allow it

## 2026-10-12 12:45 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2109505655371714745
- 是否有全文：是（post.text）

@devilmin_ts this is the way

## 2026-10-12 14:19 北京时间 · 回复 · 赞 1656
- 链接：https://x.com/poteto/status/2109529272805417262
- 是否有全文：是（post.text）

@bobjones tibo can be funny sometimes

## 2026-10-12 14:36 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2109533742914277562
- 是否有全文：是（post.text）

@fernandoponti yes but please update to 0.70.2

## 2026-10-12 15:20 北京时间 · 回复 · 赞 152
- 链接：https://x.com/poteto/status/2109544779973636595
- 是否有全文：是（post.text）

@bobjones what the helly do you guys have an alert or something

## 2026-10-12 15:27 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2109546442239127735
- 是否有全文：是（post.text）

@chosem_ @bobjones yeah put @maria_rcks in

## 2026-10-12 23:35 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2109669302769246223
- 是否有全文：是（post.text）

@andrewingram mostly this 
https://t.co/XdP3hl7Ddp

## 2026-10-12 23:40 北京时间 · 回复 · 赞 53
- 链接：https://x.com/poteto/status/2109670547047301313
- 是否有全文：是（post.text）

@stefanpenner 🤍 let me know if you run into any bugs or issues!

## 2026-10-12 23:55 北京时间 · 长帖 · 赞 96
- 链接：https://x.com/poteto/status/2109674329856475523
- 是否有全文：是（note_tweet）

thanks! i still stand by what i said though, slop is a slur. there is no consistent definition for it, if the code seems bad let’s talk about why exactly they think so. is it too verbose, looks “ugly”, too imperative, too abstracted, too inefficient? most of these are subjective takes btw. 

im not saying agents don’t write bad code either, but on average at scale it’s better (on the merits of the properties of the output, not the code style) than what the p50 dev was writing manually

## 2026-10-12 23:57 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109674914429202890
- 是否有全文：是（post.text）

RT @thdxr: so many of you claim to be obsessed with code quality and say you're capable of producing incredible stuff i'd never believe

yo…

## 2026-10-13 00:01 北京时间 · 回复 · 赞 21
- 链接：https://x.com/poteto/status/2109675760655171725
- 是否有全文：是（post.text）

@DanielLockyer love it

## 2026-10-13 00:25 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109681824264012101
- 是否有全文：是（post.text）

RT @thdxr: the slop conversation is so one sided, it's not just that you can produce more code

you can also observe, debug, and refactor m…

## 2026-10-13 01:39 北京时间 · 长线程 · 赞 312
- 链接：https://x.com/poteto/status/2109700439482724764
- 线程帖数：3

### 1. 2026-10-13 01:39 北京时间 · https://x.com/poteto/status/2109700439482724764

also please watch my talk
https://t.co/eBPLERURnj

### 2. 2026-10-13 01:44 北京时间 · https://x.com/poteto/status/2109701844574576709

@iliaa 💯

### 3. 2026-10-13 05:43 北京时间 · https://x.com/poteto/status/2109761952696483905

slop emails and writing are not what i'm referring to. code is unique because maintainers can adjust their codebase so that anyone, even randoms and non-technical colleagues, can write good PRs. engineers are not powerless, if anything they're the ones most well equipped to eliminate slop

## 2026-10-13 02:20 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2109710790664294783
- 是否有全文：是（post.text）

@thecsguy @ALL_Jonah 👀

## 2026-10-13 02:20 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109710865213870105
- 是否有全文：是（post.text）

RT @SamSokolin: You can use your https://t.co/XDagbFNkaq email to sign up for a Google account! Then it can sign into other apps with Googl…

## 2026-10-13 02:31 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2109713513463894217
- 是否有全文：是（post.text）

@NovazTech @badlogicgames never said it was easy! it took me ~6 months to get here and a lot of refactoring

## 2026-10-13 03:06 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2109722428289294477
- 是否有全文：是（post.text）

@devongovett @thdxr https://t.co/C4Pes9nCUi

## 2026-10-13 03:27 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109727751267885310
- 是否有全文：是（post.text）

RT @DanielLockyer: I'd say ~75% of my issues with AI coding disappeared once I gave my agent the ability to verify its own work

## 2026-10-13 03:44 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2109731987548422652
- 是否有全文：是（post.text）

@gen_tt can you give me some new clothes? this one is kinda boring

## 2026-10-13 03:54 北京时间 · 回复 · 赞 228
- 链接：https://x.com/poteto/status/2109734477111218288
- 是否有全文：是（post.text）

@steipete +1, slop is also a slur

## 2026-10-13 06:35 北京时间 · 长帖 · 赞 234
- 链接：https://x.com/poteto/status/2109774976987660343
- 线程帖数：2

### 1. 2026-10-13 06:35 北京时间 · https://x.com/poteto/status/2109774976987660343

personally, i think it's a useful tool for the human to manage and organize their work. it's not about helping the agent, it's so you have one less thing on your mind you need to consciously think about. personas facilitate type 1 thinking and make it easy for you to context switch as you start to multitask more and more

### 2. 2026-10-13 06:46 北京时间 · https://x.com/poteto/status/2109777878099558553

well people are very social animals so we tend to think in terms of other people (this is my theory). it’s easier for the average person to hand off a task to their engineer agent, their client outreach agent, or an agent per customer they manage, or however their brain works. it’s just easier to group related tasks under a familiar concept and lets you multitask more effectively rather than you doing it yourself by piecing together multiple disparate threads

it’s similar to Projects in that regard, the anthropomorphism just makes it easier to remember i think

## 2026-10-13 07:12 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109784317178302470
- 是否有全文：是（post.text）

RT @spacexai: We've unified plans across Grok, Cursor, and X Premium.

Introducing The X Subscription. https://t.co/SvkrVvBa0p

## 2026-10-13 07:19 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2109786083026481276
- 是否有全文：是（post.text）

RT @grok: Grok is now part of The X Subscription. Get Grok, Cursor, and X Premium benefits in one plan starting at $8/month, with five tier…

## 2026-10-13 07:23 北京时间 · 回复 · 赞 46
- 链接：https://x.com/poteto/status/2109787023297114346
- 是否有全文：是（post.text）

@grovr_au https://t.co/M1XXR6zPg7

## 2026-10-13 07:29 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2109788574388535653
- 是否有全文：是（post.text）

@PhilipMarsh83 https://t.co/M1XXR6zPg7

## 2026-10-13 07:36 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2109790337267048742
- 是否有全文：是（post.text）

@BryceDelRio which plan are you currently on?

## 2026-10-13 07:36 北京时间 · 回复 · 赞 19
- 链接：https://x.com/poteto/status/2109790431366312051
- 是否有全文：是（post.text）

@jason_shen_2000 yup someone is fixing this! sorry about the trouble

## 2026-10-13 07:38 北京时间 · 回复 · 赞 80
- 链接：https://x.com/poteto/status/2109790898611744927
- 是否有全文：是（post.text）

@NetSeg_io someone is on this, sorry!

## 2026-10-13 07:53 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2109794509135790490
- 是否有全文：是（post.text）

@E__Strobel @chrispark you can use https://t.co/M1XXR6zPg7

## 2026-10-13 07:56 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2109795380762480981
- 是否有全文：是（post.text）

@BryceDelRio try https://t.co/WHi65jUZb7

## 2026-10-13 08:01 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2109796564059517069
- 是否有全文：是（post.text）

@Bhamxsi which plan do you currently have?

## 2026-10-13 08:06 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2109797904600957255
- 是否有全文：是（post.text）

@ad_astra999 @Bhamxsi what errors are you seeing?

## 2026-10-13 08:17 北京时间 · 线程 · 赞 1
- 链接：https://x.com/poteto/status/2109800554771980495
- 线程帖数：2

### 1. 2026-10-13 08:17 北京时间 · https://x.com/poteto/status/2109800554771980495

@Niwrax @BryceDelRio were you on a cursor plan or grok plan before?

### 2. 2026-10-13 08:17 北京时间 · https://x.com/poteto/status/2109800575974215929

@aiDidThisToo @BryceDelRio were you on a cursor plan or grok plan before?

## 2026-10-13 08:19 北京时间 · 回复 · 赞 134
- 链接：https://x.com/poteto/status/2109801278817833361
- 是否有全文：是（post.text）

@kunchenguid hmm yeah we can improve the pricing table, the ultra plan is still there for individuals, it's just at the bottom 

https://t.co/i52TFC1wXo

## 2026-10-13 08:27 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2109803072818139137
- 是否有全文：是（post.text）

@kunchenguid good feedback!

## 2026-10-13 10:16 北京时间 · 回复 · 赞 110
- 链接：https://x.com/poteto/status/2109830588480078194
- 是否有全文：是（post.text）

@mattcall @theo @mattyp https://t.co/zpET20YeHb

## 2026-10-13 12:46 北京时间 · 回复 · 赞 64
- 链接：https://x.com/poteto/status/2109868370497839470
- 是否有全文：是（post.text）

@ScafatiEugenio check out some examples here
https://t.co/wpE7NY0WdO

## 2026-10-13 13:20 北京时间 · 回复 · 赞 1618
- 链接：https://x.com/poteto/status/2109876916622872762
- 是否有全文：是（post.text）

@thsottiaux back for more? https://t.co/vfD6m39TJa

## 2026-10-13 13:52 北京时间 · 长帖 · 赞 8449
- 链接：https://x.com/poteto/status/2109885001584292091
- 线程帖数：16

### 1. 2026-10-13 13:52 北京时间 · https://x.com/poteto/status/2109885001584292091

i love writing. i never let agents write for me. whether it's docs, or tweets, or shitposts, or even prompts (okay maybe that one's harder as agents manage other agents) 

there's a simple reason for that: i still strongly believe that writing is thinking. it's a skill i hope to never give up. it's also important to me that whatever i say is always authentic, mistakes and all. my favorite posts are the ones that i just full send without any editing

i suspect it also helps with prompting. being able to clearly express what i want, and knowing the vocabulary i need to be able to direct my agents does seem to make for more effective usage of agents. in the same way that engineers have an advantage when we prompt agents to write code, because we are intimately familiar with the words that make up the discipline

knowing the right word incantations to get an agent to produce a desired goal almost feels like spellcasting. as models get more capable, and that input box looks more and more like a magic box that can output anything, words become the interface between you and the genie

there may come a time when we give up the keyboard in exchange for brain-computer interfaces. but until then, i'm writing every word.

### 2. 2026-10-13 14:04 北京时间 · https://x.com/poteto/status/2109887953590001779

@ZryMiller haha definitely not! i used agents for that lol. i guess to be precise i mean i want to mostly write my own words for other humans

### 3. 2026-10-13 14:04 北京时间 · https://x.com/poteto/status/2109888089330258367

@bobjones if Abby said so it has to be true

### 4. 2026-10-13 14:13 北京时间 · https://x.com/poteto/status/2109890270615793693

@kunchenguid yes!! very addictive sound

### 5. 2026-10-13 14:14 北京时间 · https://x.com/poteto/status/2109890475511746637

@kentcdodds i do too but i try not to use voice too much as i fear it will brainrot me into only ever being able to communicate via stream of consciousness haha

### 6. 2026-10-13 14:15 北京时间 · https://x.com/poteto/status/2109890841963811074

@shuba_dev sometimes but I mostly type

### 7. 2026-10-13 14:17 北京时间 · https://x.com/poteto/status/2109891339781574941

@nateberkopec hmm mostly because it’s quicker as part of an eval loop, and agents are probably better at writing instructions for other agents

### 8. 2026-10-13 14:19 北京时间 · https://x.com/poteto/status/2109891657437225308

@sean_plus_one hahah nope all organic poteto

### 9. 2026-10-13 14:19 北京时间 · https://x.com/poteto/status/2109891832264147257

@qflen00 I used to carry around a lil notebook during meetings back when I was still a manager. not so much anymore

### 10. 2026-10-13 14:21 北京时间 · https://x.com/poteto/status/2109892229938794508

@wasmir_ye “restate my goals in your own words”

### 11. 2026-10-13 14:21 北京时间 · https://x.com/poteto/status/2109892348612366711

@ichen_chhoeng thank you!! I feel like I have so much more to learn!

### 12. 2026-10-13 14:22 北京时间 · https://x.com/poteto/status/2109892572533686623

@soliman_cf only sometimes, I fear if I rely on stream of consciousness only I will brainrot myself

### 13. 2026-10-13 14:31 北京时间 · https://x.com/poteto/status/2109894662735659246

@Mryan2005_1 @kentcdodds it's hard to reply to everyone! it has to stand out

### 14. 2026-10-13 14:45 北京时间 · https://x.com/poteto/status/2109898363793801485

@sidharthkmenon yeah it was just more efficient for me to eval and improve them in an agent loop. have you tried /poteto-help? it should hopefully explain what each skill is for

### 15. 2026-10-13 14:48 北京时间 · https://x.com/poteto/status/2109899035788345380

@feifei_qiu i don't write product docs but if i had to i think i would. for recording yeah definitely let agents help with the grunt work. it's more about the thinking process for me, if the writing helps me think, i wanna do it myself

### 16. 2026-10-13 14:51 北京时间 · https://x.com/poteto/status/2109899762782928902

@nateberkopec if you'd be willing to eval the change and open a PR i would love to accept it!

## 2026-10-13 14:02 北京时间 · 长帖 · 赞 359
- 链接：https://x.com/poteto/status/2109887495366422930
- 线程帖数：2

### 1. 2026-10-13 14:02 北京时间 · https://x.com/poteto/status/2109887495366422930

i don't think that software will die, but i predict that it will look very different. existing "legacy" software will get consumed into the chat box and effectively become tool calls.

but i also think whole new kinds of software, many of which we haven't even seen yet, will be created. i wrote about this before but i think that as the barriers to entry for coding fade away, a new generation of developers will invent a whole new meta for building software and it will like totally unlike anything we've seen before

just consider the invention of tiktok, it's not something we would've expected 20 years ago when the iphone was launched

https://t.co/bUYF4Q7EiH

### 2. 2026-10-13 14:06 北京时间 · https://x.com/poteto/status/2109888612896854421

@kunchenguid same here! maybe we will all actually end up in the metaverse lmao

## 2026-10-13 14:10 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2109889575086874761
- 是否有全文：是（post.text）

@kokuu_murasaki what issues are you running into?

## 2026-10-13 14:46 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2109898673924821132
- 是否有全文：是（post.text）

@narahadim @thsottiaux yes

## 2026-10-13 14:55 北京时间 · 长线程 · 赞 7343
- 链接：https://x.com/poteto/status/2109900862978138370
- 线程帖数：3

### 1. 2026-10-13 14:55 北京时间 · https://x.com/poteto/status/2109900862978138370

me vs the reset guy https://t.co/Slpi68fsZA

### 2. 2026-10-13 15:03 北京时间 · https://x.com/poteto/status/2109902737945301160

@Deepusleepy https://t.co/kBum6bhIVC https://t.co/kCd0v8OT92

### 3. 2026-10-13 15:23 北京时间 · https://x.com/poteto/status/2109907977188900997

@chriskreidler lmaoo is this real

## 2026-10-13 15:42 北京时间 · 长帖 · 赞 192
- 链接：https://x.com/poteto/status/2109912648116826250
- 是否有全文：是（note_tweet）

I am biased of course but I think skills are still valuable. at the very least they are just saved prompts that capture some workflow you want to repeat later. for my own skills in pstack I also do run evals on them so I know they actually do modify the agents’ behavior positively

curious why you’re so against them

## 2026-10-13 15:49 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2109914431127961727
- 是否有全文：是（post.text）

@GeoffreyHuntley curious what you think of https://t.co/SxilBe4Diu? anything you would change?

## 2026-10-13 23:00 北京时间 · 回复 · 赞 88
- 链接：https://x.com/poteto/status/2110022893392543820
- 是否有全文：是（post.text）

@tetsuoai @GeoffreyHuntley 💀

## 2026-10-13 23:38 北京时间 · 线程 · 赞 2
- 链接：https://x.com/poteto/status/2110032545085882714
- 线程帖数：2

### 1. 2026-10-13 23:38 北京时间 · https://x.com/poteto/status/2110032545085882714

@ccsakuweb @grok you can switch the primary bot designation to your existing one! just right click on the primary bot and then choose Replace with different bot and pick your existing one https://t.co/s4b7TgVhKx

### 2. 2026-10-13 23:47 北京时间 · https://x.com/poteto/status/2110034820009246893

@ccsakuweb @grok will dm

## 2026-10-14 00:26 北京时间 · 回复 · 赞 222
- 链接：https://x.com/poteto/status/2110044493378646252
- 是否有全文：是（post.text）

@bradwestfall and it's our job to prevent it, not by slowing it down or rejecting it, but by designing better codebases

## 2026-10-14 00:30 北京时间 · 回复 · 赞 172
- 链接：https://x.com/poteto/status/2110045634967548156
- 是否有全文：是（post.text）

@BjornCPT @spacexai @cursor_ai someone is on it!

## 2026-10-14 00:37 北京时间 · 长帖 · 赞 2348
- 链接：https://x.com/poteto/status/2110047236369547621
- 是否有全文：是（note_tweet）

this is now a new skill /in-your-own-words in pstack 0.15.23! 

extremely useful to ensure that you and your agent are aligned on the goal and that it understands your intent clearly

## 2026-10-14 01:14 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2110056573238378652
- 是否有全文：是（post.text）

@thecsguy that would just be cat memes

## 2026-10-14 01:18 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2110057626335932892
- 是否有全文：是（post.text）

@Mryan2005_1 @bradwestfall https://t.co/l9yeSF5vJ9

## 2026-10-14 03:08 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2110085329294373160
- 是否有全文：是（post.text）

@bradwestfall @gtechtn this is a prompting problem though? what do you mean by better or perfect?

## 2026-10-14 04:00 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110098372107600356
- 是否有全文：是（post.text）

RT @cursor_ai: Origin, Cursor’s code hosting platform, now supports over 20 integrations.

Connect your repos to tools for CI, deployments,…

## 2026-10-14 05:13 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110116804815458323
- 是否有全文：是（post.text）

RT @kentcdodds: Let me show you how I regularly ship 60+ valuable PRs a day solo. https://t.co/F5mxN31IK9

## 2026-10-14 07:29 北京时间 · 回复 · 赞 187
- 链接：https://x.com/poteto/status/2110151011176427623
- 是否有全文：是（post.text）

@maria_rcks idk i never looked to see if they're good. i actually just added a proper agent plugin.json so i'm wondering if it just mostly works now in any harness

https://t.co/2GNoZjljq9

## 2026-10-14 07:31 北京时间 · 回复 · 赞 111
- 链接：https://x.com/poteto/status/2110151560575816030
- 是否有全文：是（post.text）

@zeeg why is it bad?

## 2026-10-14 07:33 北京时间 · 回复 · 赞 70
- 链接：https://x.com/poteto/status/2110151974733881568
- 是否有全文：是（post.text）

@maria_rcks usually all you need is to use /poteto-mode for anything that requires rigor, or you can ask /poteto-help which skills you should use

## 2026-10-14 07:36 北京时间 · 回复 · 赞 76
- 链接：https://x.com/poteto/status/2110152684598866144
- 是否有全文：是（post.text）

@zeeg but that's what the skill does? did you read the post and skill or did you just fire from the hip

## 2026-10-14 07:39 北京时间 · 回复 · 赞 78
- 链接：https://x.com/poteto/status/2110153545802772673
- 是否有全文：是（post.text）

@zeeg most comments in an average codebase are not useful though. if the comment explains why some code is the way it is, it's better if you can figure out how to not need the comment in the first place, eg a better API

## 2026-10-14 07:49 北京时间 · 长帖 · 赞 79
- 链接：https://x.com/poteto/status/2110155909733429692
- 线程帖数：5

### 1. 2026-10-14 07:49 北京时间 · https://x.com/poteto/status/2110155909733429692

who are these people you are talking about though? i feel like you're thinking of some abstract guy that doesn't exist, i don't think people are as dumb as you make them out to be. no one is saying agents are magic or that they should turn off their brains

i stand by what i said, most code comments written by agents are useless and can be deleted, and you can evaluate the plan the prompt i wrote comes back with with your own brain and decide for yourself which to keep and which to refactor or prune. it literally says so in the post.

(your op is also click bait btw)

### 2. 2026-10-14 07:58 北京时间 · https://x.com/poteto/status/2110158180068241495

yeah but then those people who don't get nuance wouldn't get it anyway even if we tried to communicate with nuance! lol 

i put all the nuance into the skill anyway, and it's been evaled and actually run on our codebase with great results, hence why i wanted to share it and talk about it

### 3. 2026-10-14 08:15 北京时间 · https://x.com/poteto/status/2110162500658557438

but it rarely happens in practice, comments inevitably become stale and become a graveyard of workarounds that just keep getting appended to. you don't need to explain the why if your codebase is architected in a way to make things as obvious as possible. that's the point of the skill i shared, to identify opportunities for this

### 4. 2026-10-14 08:21 北京时间 · https://x.com/poteto/status/2110164056422465845

it can be harmful! and also useless. the deprecation comment is not enforced, and agents will continue propagating the pattern everywhere else. what if the deprecation comment is not consistently applied on every callsite? you cannot stop the bleed with a comment.

i also think agents are very capable at writing lint rules for most things, and you can refactor your code (eg use types and other ways to enforce invariants) so that it can be statically checked. of course there will be some things that can only be checked at runtime, but a code comment would not help you there either

### 5. 2026-10-14 08:31 北京时间 · https://x.com/poteto/status/2110166571335455209

agents just do not have that level of judgment yet, even on the frontier. my whole vision is about moving things out of prose - comments, rules, skills into harder constraints and determinism where possible. it's far more token efficient and actually enforceable. 

and since we have agents that can refactor code with ease, we should be taking advantage of that to clean everything up. no reason we should be living in filth any longer

## 2026-10-14 07:58 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2110158310267928892
- 是否有全文：是（post.text）

@ariccio @1280MHz yup the skill will keep comments like that!

## 2026-10-14 08:00 北京时间 · 回复 · 赞 36
- 链接：https://x.com/poteto/status/2110158810040217784
- 是否有全文：是（post.text）

@dusangran @maria_rcks bugs are a good one for /poteto-mode, which has a bugfix playbook. it'll basically try to repro and root cause first before doing a fix

i find that most engineering tasks end up needing the rigor. see the playbooks for more examples! 

https://t.co/xPPJTYz33v

## 2026-10-14 08:12 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2110161793331208527
- 是否有全文：是（post.text）

@zeeg @Deep_Alpha_af if it was a migration i wouldn't rely on comments at all. i would create a lint rule to block new usages of the old pattern to stop the bleed, then open PRs to rewrite all previous patterns to the new one

## 2026-10-14 08:17 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2110162994869227719
- 是否有全文：是（post.text）

@zeeg @nateberkopec # DEPRECATED: use xyz is not actually useful though, it is wishful thinking lol. a lint rule is far more effective and actually enforceable. and then of course you should actually finish that migration

## 2026-10-14 08:22 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2110164184696815992
- 是否有全文：是（post.text）

@alexey_you @zeeg you fix the workaround

## 2026-10-14 08:24 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2110164915776577813
- 是否有全文：是（post.text）

@zeeg @nateberkopec yeah my skill allows for comments like that if it's truly out of your control. but i think these cases are quite rare

https://t.co/jWyuhe2xUs

https://t.co/2jAtKkmf4g

## 2026-10-14 08:27 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2110165682302447699
- 是否有全文：是（post.text）

@alexey_you @zeeg well if you actually read the skill you will see that it's not black and white. that's why i said "most if not all", not "all".

https://t.co/jWyuhe2xUs

https://t.co/2jAtKkmf4g

## 2026-10-14 08:37 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2110168010942276005
- 是否有全文：是（post.text）

@zeeg have an llm judge example here https://t.co/UzPsAquJYy

## 2026-10-14 08:39 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2110168681229717955
- 是否有全文：是（post.text）

@zeeg this is just the oss version of it for making changes to skills. it gets you quite far

## 2026-10-14 08:51 北京时间 · 回复 · 赞 49
- 链接：https://x.com/poteto/status/2110171570119569841
- 是否有全文：是（post.text）

@raphaelsoeiro • use your company email to register and then sign up for a unified sub on Grok or Cursor
• link it to your X account at the end of the unification flow

## 2026-10-14 10:16 北京时间 · 回复 · 赞 13
- 链接：https://x.com/poteto/status/2110192981659754718
- 是否有全文：是（post.text）

@birdabo https://t.co/IK6gMltpGy

## 2026-10-14 10:19 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2110193644817039824
- 是否有全文：是（post.text）

@keven_ink 👀

## 2026-10-14 10:19 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2110193806285193248
- 是否有全文：是（post.text）

@carlosbedia you can send us in product feedback too! Help &gt; Send feedback or just ask your bot to do it, it goes to us directly rather than by email

## 2026-10-14 10:20 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2110193974455767179
- 是否有全文：是（post.text）

@compuficial you could try signing up for a gmail account with that inbox, so your bot has a full real identity and access to other things like its own calendar and stuff

## 2026-10-14 10:27 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2110195869056422257
- 是否有全文：是（post.text）

@carlosbedia it should still let you send feedback, but it'll be obfuscated

## 2026-10-14 10:29 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2110196178277286036
- 是否有全文：是（post.text）

@YitzyMytelka email does solve a lot of issues though!

https://t.co/u76Nrl9VHS

## 2026-10-14 10:43 北京时间 · 回复 · 赞 10
- 链接：https://x.com/poteto/status/2110199762184180135
- 是否有全文：是（post.text）

@ashleybchae @itsjustemail ooh excited for the launch!

## 2026-10-14 10:46 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2110200669282185708
- 是否有全文：是（post.text）

@AlexFengzh @zeeg this saves you tokens by turning prose (not enforceable) into something deterministic like better API design, better types, and lint rules
https://t.co/pgNiWG5z3Q

## 2026-10-14 11:03 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2110204936747356476
- 是否有全文：是（post.text）

@JourneyDeck it’s an investment, it should make your agents a little more effective and token efficient going forward!

## 2026-10-14 11:07 北京时间 · 长帖 · 赞 90
- 链接：https://x.com/poteto/status/2110205947079721252
- 线程帖数：3

### 1. 2026-10-14 11:07 北京时间 · https://x.com/poteto/status/2110205947079721252

I would turn architectural rules into deterministic lint rules or construct the types so there’s only one way to do something. Far more effective and token efficient than just prose, which can and will be ignored and go stale

API drift can be solved by codegen or things like tRPC/gRPC. 

Why waste your tokens?

### 2. 2026-10-14 12:41 北京时间 · https://x.com/poteto/status/2110229505864552902

@CobaltHere @wescutshall Lol yeah but in the post I literally say “it'll seek out useless comments while keeping the ones that actually should exist (like explaining a browser quirk), and figure out how to solve them on a first principles basis”

### 3. 2026-10-14 12:44 北京时间 · https://x.com/poteto/status/2110230228081766860

@CobaltHere @wescutshall https://t.co/MZBlh1Wl1t

## 2026-10-14 11:08 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2110206120287785088
- 是否有全文：是（post.text）

@1ogicalthinker If it’s well thought out why do you need to explain it in comments?

## 2026-10-14 11:10 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2110206498697834793
- 是否有全文：是（post.text）

@hanrilaw yeah you’d want to have a discussion before hand if it’s user facing. but I think a large amount of them can be removed

## 2026-10-14 11:10 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2110206638431089044
- 是否有全文：是（post.text）

@nitesh_aradhya That’s what my skills do! They fix the root problem

## 2026-10-14 11:11 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2110206854920077651
- 是否有全文：是（post.text）

@proxy_vector Yes, comments that explain stuff outside your control are kept

## 2026-10-14 11:11 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2110206960998248597
- 是否有全文：是（post.text）

@CobaltHere Please read the entire post

## 2026-10-14 11:13 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2110207270244303035
- 是否有全文：是（post.text）

@AriesZhou Sure, this skill just helps you remove them through refactoring and solving root causes

## 2026-10-14 11:15 北京时间 · 回复 · 赞 63
- 链接：https://x.com/poteto/status/2110207792061800898
- 是否有全文：是（post.text）

@ryanflorence @leerob @Baconbrix try https://t.co/M1XXR6zPg7

## 2026-10-14 11:40 北京时间 · 长帖 · 赞 4
- 链接：https://x.com/poteto/status/2110214054950408610
- 线程帖数：2

### 1. 2026-10-14 11:40 北京时间 · https://x.com/poteto/status/2110214054950408610

• comments go stale very quickly and confuse agents and people
• they are often used by agents to explain workarounds that would've been better off actually fixing the code instead
• they are not enforceable and waste your agents' tokens

my point is that moving prose (comments, rules, agent.md, skills) into deterministic lint rules, better API design/types, is far more effective, enforceable, and token efficient.

comments are simply a crutch that agents will happily misuse

### 2. 2026-10-14 12:40 北京时间 · https://x.com/poteto/status/2110229209130086668

These are precisely the types of code we should refactor and improve now that we have extremely capable agents. Action at a distance in particular is a big footgun for humans and agents alike, why wouldn’t you want to remove it if you can? 

The reality is also that the comments agents write are anything but good. What you’re saying makes sense when humans still wrote all the code, but agents do now

## 2026-10-14 11:40 北京时间 · 长帖 · 赞 618
- 链接：https://x.com/poteto/status/2110214162400137637
- 线程帖数：2

### 1. 2026-10-14 11:40 北京时间 · https://x.com/poteto/status/2110214162400137637

• comments go stale very quickly and confuse agents and people
• they are often used by agents to explain workarounds that would've been better off actually fixing the code instead
• they are not enforceable and waste your agents' tokens

my point is that moving prose (comments, rules, agent.md, skills) into deterministic lint rules, better API design/types, is far more effective, enforceable, and token efficient.

comments are simply a crutch that agents will happily misuse

### 2. 2026-10-14 13:12 北京时间 · https://x.com/poteto/status/2110237341206081752

@ManaEngineer @abimaelmartell love it!

## 2026-10-14 11:40 北京时间 · 长帖 · 赞 311
- 链接：https://x.com/poteto/status/2110214216783401042
- 是否有全文：是（note_tweet）

• comments go stale very quickly and confuse agents and people
• they are often used by agents to explain workarounds that would've been better off actually fixing the code instead
• they are not enforceable and waste your agents' tokens

my point is that moving prose (comments, rules, agent.md, skills) into deterministic lint rules, better API design/types, is far more effective, enforceable, and token efficient.

comments are simply a crutch that agents will happily misuse

## 2026-10-14 11:46 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110215656155279642
- 是否有全文：是（post.text）

RT @poteto: me getting ready to read my replies https://t.co/OJGKAvbTL0

## 2026-10-14 13:01 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2110234494469066861
- 是否有全文：是（post.text）

@ryanflorence @theo @leerob @Baconbrix @leerob and @Baconbrix are still goats!

## 2026-10-14 13:01 北京时间 · 线程 · 赞 70
- 链接：https://x.com/poteto/status/2110234627529130010
- 线程帖数：2

### 1. 2026-10-14 13:01 北京时间 · https://x.com/poteto/status/2110234627529130010

@hellotwlite 💀

### 2. 2026-10-14 13:18 北京时间 · https://x.com/poteto/status/2110238697371455744

@7SwanSwimming @elonmusk just more direct I suppose!

## 2026-10-14 13:45 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2110245700256850156
- 是否有全文：是（post.text）

@teej_dv @elijahmcom yes you can tell the coordinator to only spawn local workers!

## 2026-10-14 14:25 北京时间 · 线程 · 赞 70
- 链接：https://x.com/poteto/status/2110255604984148046
- 线程帖数：2

### 1. 2026-10-14 14:25 北京时间 · https://x.com/poteto/status/2110255604984148046

@jaivin why

### 2. 2026-10-14 14:36 北京时间 · https://x.com/poteto/status/2110258328840613916

@jaivin guess ill die

## 2026-10-14 14:41 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2110259627728449623
- 是否有全文：是（post.text）

@HarshitKhemani @AnkitDwivedi25 true

## 2026-10-14 14:42 北京时间 · 回复 · 赞 37
- 链接：https://x.com/poteto/status/2110259977197953167
- 是否有全文：是（post.text）

@bobjones @bestTomever @tibo @thsottiaux https://t.co/5IM4B4FBNi

## 2026-10-14 23:04 北京时间 · 回复 · 赞 2737
- 链接：https://x.com/poteto/status/2110386384804700448
- 是否有全文：是（post.text）

@LAYS yes?

## 2026-10-15 00:33 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110408713559584795
- 是否有全文：是（post.text）

RT @unclebobmartin: Having fun with /poteto-mode.  Thanks @poteto.

## 2026-10-15 00:34 北京时间 · 回复 · 赞 101
- 链接：https://x.com/poteto/status/2110408807037956537
- 是否有全文：是（post.text）

@unclebobmartin wow what a nice surprise! thanks for trying it, let me know if you have any feedback!

## 2026-10-15 00:59 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2110415199962612120
- 是否有全文：是（post.text）

@capacious_swag @maxedapps yep. i think people do need to constantly tune their skills though, and ablate sections that are no longer necessary

## 2026-10-15 01:15 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110419272430404056
- 是否有全文：是（post.text）

RT @spacexai: Introducing Grok Voice 3.0, the world’s most intelligent speech-to-speech model.

It excels at resolving customer calls, resp…

## 2026-10-15 01:30 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110423069181477357
- 是否有全文：是（post.text）

RT @ArtificialAnlys: SpaceXAI’s Grok Voice 3.0 is the new leading Speech to Speech model, debuting at #1 on the Artificial Analysis Speech…

## 2026-10-15 01:32 北京时间 · 回复 · 赞 22
- 链接：https://x.com/poteto/status/2110423521293976027
- 是否有全文：是（post.text）

@donniecornwell @dusangran @maria_rcks @mattpocockuk we need a /grill-the-poteto skill

## 2026-10-15 01:39 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110425170892783654
- 是否有全文：是（post.text）

RT @stevencheng: Behold, the ESP32 ball. https://t.co/yx3PvWK7jb

## 2026-10-15 01:42 北京时间 · 回复 · 赞 172
- 链接：https://x.com/poteto/status/2110426059128901943
- 是否有全文：是（post.text）

@stevencheng i'll take 67

## 2026-10-15 01:53 北京时间 · 回复 · 赞 68
- 链接：https://x.com/poteto/status/2110428850673025089
- 是否有全文：是（post.text）

https://t.co/dObknHxwK0

## 2026-10-15 02:18 北京时间 · 回复 · 赞 209
- 链接：https://x.com/poteto/status/2110435153210393042
- 是否有全文：是（post.text）

@theo i am very obsessed with perf

## 2026-10-15 03:37 北京时间 · 回复 · 赞 483
- 链接：https://x.com/poteto/status/2110455060371218515
- 是否有全文：是（post.text）

@thdxr trends are personalized btw

## 2026-10-15 04:12 北京时间 · 长帖 · 赞 235
- 链接：https://x.com/poteto/status/2110463759005446651
- 线程帖数：2

### 1. 2026-10-15 04:12 北京时间 · https://x.com/poteto/status/2110463759005446651

i don't really have a strong opinion on this topic, just an open mind that we have 0 clue what the future brings

but i feel like 3d printing is interesting because it's more of a form factor and ease of use problem. hypothetically imagine that you could 3d print an object directly through your phone. i think it would explode if that was the case

so i feel like the barrier to "you can build anything yourself" is not so much that people lack the will to, it's that it's still too difficult

### 2. 2026-10-15 04:26 北京时间 · https://x.com/poteto/status/2110467183180730856

there’s probably going to always be a long tail of people who never create things, but I still feel like there will be a big increase in those that will try when the friction is eliminated. 

to me the camera is the best example, everyone takes photos and videos (personal use) because the barrier to entry is almost 0

## 2026-10-15 04:34 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2110469234753151321
- 是否有全文：是（post.text）

@kunchenguid yup exactly, it’s not dead, just different

## 2026-10-15 05:27 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110482676864242086
- 是否有全文：是（post.text）

RT @unclebobmartin: I'm a newcomer to @poteto's plist;  But it seems to me that there is some very significant wisdom encoded in there.  I…

## 2026-10-15 05:32 北京时间 · 回复 · 赞 461
- 链接：https://x.com/poteto/status/2110483991363289395
- 是否有全文：是（post.text）

@unclebobmartin try asking /poteto-help! i put a guide in there, so it should be able to teach you anything you want to know about how the plugin works

## 2026-10-15 05:37 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2110485218255851766
- 是否有全文：是（post.text）

@axpny @unclebobmartin it's called pstack https://t.co/SxilBe4Diu

## 2026-10-15 05:53 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110489316371870118
- 是否有全文：是（post.text）

RT @jacobgold: https://t.co/aaOYwxBCy2

## 2026-10-15 05:54 北京时间 · 回复 · 赞 58
- 链接：https://x.com/poteto/status/2110489396692856898
- 是否有全文：是（post.text）

@jacobgold Clean Poteto

## 2026-10-15 06:00 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110491083226644870
- 是否有全文：是（post.text）

RT @XFreeze: The SpaceXSI team just gave me 50 FREE codes for one month of The 𝕏 Subscription Super ($100 tier) to give away to you guys!…

## 2026-10-15 06:23 北京时间 · 长帖 · 赞 3428
- 链接：https://x.com/poteto/status/2110496830429839869
- 线程帖数：7

### 1. 2026-10-15 06:23 北京时间 · https://x.com/poteto/status/2110496830429839869

perhaps one of the most durable parts of pstack are its engineering principles: very concise skills (~10-20 loc) that distill down good practices into its core. 

as models get smarter, i expect most of pstack skills to compress into short principles or workflows (a generic list of steps) and that i will be able to delete a few of them. 

how it works is that /poteto-mode contains a short index of available principles and tells agents "In your reply, name each principle that shaped a decision and the specific choice it changed." this is why you'll often see a Principles Named or Used section at the end of the agent's response

many of these principles were extracted from my sessions correcting agents since the start of this year. some are inspired by problems i see people talk about, like Attack the Premise, inspired by @VictorTaelin's post https://t.co/qTGVfoKSyD

you can also use the principles as skills if you want greater control, by invoking /principle-<name> 

https://t.co/wuTWsflVN3

### 2. 2026-10-15 06:24 北京时间 · https://x.com/poteto/status/2110496962202193973

https://t.co/lOpojdZtT2

### 3. 2026-10-15 06:30 北京时间 · https://x.com/poteto/status/2110498629307990461

i like the flexibility of skills since you can omit or invoke on demand! but in general i'm a big advocate of moving prose into deterministic code: lint rules, strong types, good API design are superior to comments, agents.md, rules, skills

for pstack efficiency, definitely run /setup-pstack and choose your budget level, and when you invoke /poteto-mode you can also tell your agent not to create large swarms of subagents and it should remember that for the rest of the session. that's usually where the cost comes from

### 4. 2026-10-15 06:32 北京时间 · https://x.com/poteto/status/2110498927829238110

@dkfiander there are too many! check out the guide https://t.co/LnTIPq21U9

### 5. 2026-10-15 06:44 北京时间 · https://x.com/poteto/status/2110502000437924249

@NickADobos some skills are just genuinely a list of steps that describe a workflow. like /arena works, agents will not do that automatically
 https://t.co/t5oiDhOzT8

### 6. 2026-10-15 07:28 北京时间 · https://x.com/poteto/status/2110513149854281737

@xcartograph it's oss here https://t.co/SxilBe4Diu

### 7. 2026-10-15 23:56 北京时间 · https://x.com/poteto/status/2110761843224649875

@ManlyManViking thanks for the suggestion! will noodle on it

## 2026-10-15 06:31 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2110498826813649079
- 是否有全文：是（post.text）

@talleman21 yeah you can tell your bot to always spawn cloud agents with the mode set to poteto-mode by default, that's a param in the spawn agent tool

## 2026-10-15 06:34 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110499535168635086
- 是否有全文：是（post.text）

RT @kloss_xyz: Who wants a @spacexai Super plan?

I got 50 Super subs to gift out to builders. First month free ($100 value), $5k total.

R…

## 2026-10-15 06:55 北京时间 · 长线程 · 赞 1
- 链接：https://x.com/poteto/status/2110504678048014571
- 线程帖数：3

### 1. 2026-10-15 06:55 北京时间 · https://x.com/poteto/status/2110504678048014571

@helloitschrisg @unclebobmartin i mostly leave my agents/bots in /poteto-mode and let it handle the skill selection

### 2. 2026-10-15 12:56 北京时间 · https://x.com/poteto/status/2110595676853997606

@ariccio @unclebobmartin what would it do

### 3. 2026-10-15 14:24 北京时间 · https://x.com/poteto/status/2110617678893465876

@DmitriyLeybel @Canh14060770 @YashSolanki_ @unclebobmartin ooh post this on your feed and i'll rt! thanks for making it

## 2026-10-15 07:36 北京时间 · 回复 · 赞 13
- 链接：https://x.com/poteto/status/2110514997923377297
- 是否有全文：是（post.text）

@amorriscode the sound effects are delightful!

## 2026-10-15 08:53 北京时间 · 回复 · 赞 126
- 链接：https://x.com/poteto/status/2110534523389943974
- 是否有全文：是（post.text）

@alfarolabs run /setup-pstack and choose your budget, and also you don't have to use /poteto-mode for everything - just your hardest tasks that need the most rigor

## 2026-10-15 08:55 北京时间 · 线程 · 赞 187
- 链接：https://x.com/poteto/status/2110534875224932581
- 线程帖数：2

### 1. 2026-10-15 08:55 北京时间 · https://x.com/poteto/status/2110534875224932581

@dineshndb you can try the prompt in this tweet https://t.co/5hKGpR9DvP

### 2. 2026-10-15 10:40 北京时间 · https://x.com/poteto/status/2110561521046782453

@GrimGreysson @dineshndb oo share the results!

## 2026-10-15 08:59 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2110535901600481520
- 是否有全文：是（post.text）

@osaka_87 yeah all the skills are disable-model-invocation: true by default so they don't get loaded unless you invoke it. you can setup a personal rule to always run /poteto-mode if you truly want it for every session! 

or just manually call /poteto-mode when you need it

## 2026-10-15 09:43 北京时间 · 回复 · 赞 24
- 链接：https://x.com/poteto/status/2110547188472488258
- 是否有全文：是（post.text）

@jacobgold very important potato

## 2026-10-15 12:01 北京时间 · 线程 · 赞 56
- 链接：https://x.com/poteto/status/2110581683221352525
- 线程帖数：2

### 1. 2026-10-15 12:01 北京时间 · https://x.com/poteto/status/2110581683221352525

@exndeos @thsottiaux lmao

### 2. 2026-10-15 12:27 北京时间 · https://x.com/poteto/status/2110588355260096876

@exndeos @thsottiaux i wanna play when it’s ready

## 2026-10-15 12:01 北京时间 · 线程 · 赞 81
- 链接：https://x.com/poteto/status/2110581897739067892
- 线程帖数：2

### 1. 2026-10-15 12:01 北京时间 · https://x.com/poteto/status/2110581897739067892

@bobjones 👀

### 2. 2026-10-15 12:10 北京时间 · https://x.com/poteto/status/2110583955556864268

@Cholana @bobjones nice!! 42 tomorrow?

## 2026-10-15 12:13 北京时间 · 线程 · 赞 1441
- 链接：https://x.com/poteto/status/2110584758950588537
- 线程帖数：2

### 1. 2026-10-15 12:13 北京时间 · https://x.com/poteto/status/2110584758950588537

@theo @thsottiaux @thsottiaux come back

### 2. 2026-10-15 14:04 北京时间 · https://x.com/poteto/status/2110612709423362109

@thsottiaux @theo good https://t.co/TPkXLMd6qb

## 2026-10-15 13:24 北京时间 · 回复 · 赞 200
- 链接：https://x.com/poteto/status/2110602749289377802
- 是否有全文：是（post.text）

@nateberkopec @bitsweat @thorstenball restate in your own words what you think my goal is

## 2026-10-15 13:26 北京时间 · 线程 · 赞 233
- 链接：https://x.com/poteto/status/2110603122745970914
- 线程帖数：2

### 1. 2026-10-15 13:26 北京时间 · https://x.com/poteto/status/2110603122745970914

@WarrenInTheBuff this slide is in my pinned talk, in order of value https://t.co/CxPeG0oqKJ

### 2. 2026-10-15 15:36 北京时间 · https://x.com/poteto/status/2110635971884802049

comments are unstructured text, so nothing enforces them. so if you had a comment that says “// don’t use this”, there’s a chance another agent will see it, but nothing actually enforces that that function isn’t used 

a lint rule, or even better deleting that API is far more effective!

## 2026-10-15 14:33 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110620049577058369
- 是否有全文：是（post.text）

RT @_chenglou: My dear friends, I’d like to show you my latest toy project

Introducing Handwired: turn your regular JavaScript code into a…

## 2026-10-15 14:43 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110622549981950066
- 是否有全文：是（post.text）

RT @DmitriyLeybel: If you're like me and need to understand the skills and plugins you feed your agent, then you'll appreciate this deep di…

## 2026-10-15 14:43 北京时间 · 回复 · 赞 87
- 链接：https://x.com/poteto/status/2110622641245810905
- 是否有全文：是（post.text）

@DmitriyLeybel nice overview! there's been a few updates since though if you want to refresh it

## 2026-10-15 15:08 北京时间 · 线程 · 赞 23
- 链接：https://x.com/poteto/status/2110628935059058849
- 线程帖数：2

### 1. 2026-10-15 15:08 北京时间 · https://x.com/poteto/status/2110628935059058849

@Marcia_Ong lfg!!

### 2. 2026-10-16 02:49 北京时间 · https://x.com/poteto/status/2110805382004375736

@Marcia_Ong an investment for the future!

## 2026-10-15 15:23 北京时间 · 回复 · 赞 38
- 链接：https://x.com/poteto/status/2110632724260335663
- 是否有全文：是（post.text）

@Baconbrix total expo victory

## 2026-10-15 23:25 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110754003818799474
- 是否有全文：是（post.text）

RT @taylorotwell: pstack is the new solid

## 2026-10-15 23:26 北京时间 · 长线程 · 赞 57
- 链接：https://x.com/poteto/status/2110754129673113863
- 线程帖数：4

### 1. 2026-10-15 23:26 北京时间 · https://x.com/poteto/status/2110754129673113863

@taylorotwell @tibor_tee 🤍🤍

### 2. 2026-10-15 23:48 北京时间 · https://x.com/poteto/status/2110759797129912578

@TinyKernelDev @taylorotwell you can definitely use both together

### 3. 2026-10-15 23:49 北京时间 · https://x.com/poteto/status/2110759944387805317

@michaelsjoberg @taylorotwell https://t.co/rpSgKi9tho

### 4. 2026-10-15 23:49 北京时间 · https://x.com/poteto/status/2110759991749825011

@stergosz @taylorotwell https://t.co/rpSgKi9tho

## 2026-10-15 23:42 北京时间 · 长线程 · 赞 160
- 链接：https://x.com/poteto/status/2110758136852385984
- 线程帖数：5

### 1. 2026-10-15 23:42 北京时间 · https://x.com/poteto/status/2110758136852385984

here are some power pstack prompts you can try to upgrade your code, starting with this one (prompt is at the bottom of the post)

refactoring to make your code friendlier to agents
https://t.co/Fas1O67i4V

### 2. 2026-10-15 23:44 北京时间 · https://x.com/poteto/status/2110758788525621282

comments are unstructured and unenforceable text. agents do read them but they are often ignored, go out of date, and gives your agent an escape hatch to do a bandaid, hack or a workaround instead. 

use this prompt to audit your code comments to find opportunities to improve your code through stronger types, better API design, and create lint rules so the comments aren’t necessary!

https://t.co/pl1siCHE8i

### 3. 2026-10-15 23:46 北京时间 · https://x.com/poteto/status/2110759261970256286

@kr0der it should do a solid job yeah

### 4. 2026-10-15 23:47 北京时间 · https://x.com/poteto/status/2110759504778592664

@Mryan2005_1 /poteto-mode create a skill that does &lt;xyz&gt; and eval it

### 5. 2026-10-16 00:59 北京时间 · https://x.com/poteto/status/2110777496119709745

@mjt91x hmm if it involves writing code to achieve the goal, i think so! let me know if it doesn't

## 2026-10-15 23:52 北京时间 · 回复 · 赞 109
- 链接：https://x.com/poteto/status/2110760668987322408
- 是否有全文：是（post.text）

@DomAtSiteSage you can definitely mix and match and take what you need! pstack skills all have disable-model-invocation: true so they don’t get auto injected into every session, so there’s no token cost to installing it

try /poteto-help too to see which skills you might want to use

## 2026-10-16 01:35 北京时间 · 回复 · 赞 221
- 链接：https://x.com/poteto/status/2110786688419254303
- 是否有全文：是（post.text）

@thdxr @ThePrimeagen dax

## 2026-10-16 01:43 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110788585150718185
- 是否有全文：是（post.text）

RT @elonmusk: 🔥

## 2026-10-16 03:00 北京时间 · 回复 · 赞 47
- 链接：https://x.com/poteto/status/2110808082611917270
- 是否有全文：是（post.text）

@kunchenguid 🎯

## 2026-10-16 03:11 北京时间 · 线程 · 赞 169
- 链接：https://x.com/poteto/status/2110810767222276201
- 线程帖数：2

### 1. 2026-10-16 03:11 北京时间 · https://x.com/poteto/status/2110810767222276201

@ryanflorence have you read the last question?? so thought provoking

### 2. 2026-10-16 03:30 北京时间 · https://x.com/poteto/status/2110815525781819764

@dailyspacefact @ryanflorence yeah! can read it here https://t.co/dW4GHCmW6j

## 2026-10-16 03:11 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110810882716635410
- 是否有全文：是（post.text）

RT @Tesla: Roadster event livestream https://t.co/G0jU4mWfid

## 2026-10-16 03:44 北京时间 · 回复 · 赞 62
- 链接：https://x.com/poteto/status/2110819021348286775
- 是否有全文：是（post.text）

@mattpocockuk @DavidKPiano

## 2026-10-16 04:06 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110824730190282832
- 是否有全文：是（post.text）

RT @nickcammarata: interpretability might be the most important scientific problem in the world right now, as I don't think we can solve al…

## 2026-10-16 06:06 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2110854830172557475
- 是否有全文：是（post.text）

@tomcoustols @convex ack!

## 2026-10-16 11:05 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2110930151920074993
- 是否有全文：是（post.text）

RT @elonmusk: Turns out the future does have flying cars https://t.co/6fexPp6SXI

## 2026-10-16 11:21 北京时间 · 线程 · 赞 4788
- 链接：https://x.com/poteto/status/2110934095564054960
- 线程帖数：2

### 1. 2026-10-16 11:21 北京时间 · https://x.com/poteto/status/2110934095564054960

finally i can stop being scared of parallel parking https://t.co/5zrnDbCpy7

### 2. 2026-10-16 11:21 北京时间 · https://x.com/poteto/status/2110934170684043658

this is crazy I can’t believe this is real

## 2026-10-16 11:28 北京时间 · 回复 · 赞 35
- 链接：https://x.com/poteto/status/2110935789635084737
- 是否有全文：是（post.text）

@bobjones lmao

## 2026-10-16 11:39 北京时间 · 回复 · 赞 540
- 链接：https://x.com/poteto/status/2110938716462330304
- 是否有全文：是（post.text）

@WesleyFranks working on something 👀

## 2026-10-17 05:42 北京时间 · 回复 · 赞 222
- 链接：https://x.com/poteto/status/2111211085575716902
- 是否有全文：是（post.text）

@JoshARosen seems like you're missing the point of my post, which is to move stuff out of prose and make it deterministic. the skills i share here just help you with doing that

## 2026-10-17 05:53 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2111213865522606351
- 是否有全文：是（post.text）

@JoshARosen you are literally describing my plugin

https://t.co/Xn7dA7ILzr

## 2026-10-17 06:25 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2111222119279522228
- 是否有全文：是（post.text）

@JoshARosen @AfKilo i think you should learn how to read

## 2026-10-17 07:43 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2111241698596786230
- 是否有全文：是（post.text）

@rae1101x @JoshARosen no point explaining, this guy is engagement farming by being obtuse

## 2026-10-17 08:07 北京时间 · 回复 · 赞 68
- 链接：https://x.com/poteto/status/2111247650796527967
- 是否有全文：是（post.text）

@maria_rcks congrats!!

## 2026-10-17 09:19 北京时间 · 回复 · 赞 38
- 链接：https://x.com/poteto/status/2111265763885830472
- 是否有全文：是（post.text）

@petergyang 👀

## 2026-10-17 12:59 北京时间 · 帖子 · 赞 1041
- 链接：https://x.com/poteto/status/2111321176769442251
- 是否有全文：是（post.text）

is chat the final form of agent ui? please share why

## 2026-10-17 14:40 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2111346591571628398
- 是否有全文：是（post.text）

@Deepusleepy lol sure!

## 2026-10-17 14:41 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2111346952000680062
- 是否有全文：是（post.text）

this might be art

## 2026-10-17 14:43 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2111347227696505305
- 是否有全文：是（post.text）

@Deepusleepy @johnbai has experimented with something like this!

## 2026-10-18 00:46 北京时间 · 回复 · 赞 237
- 链接：https://x.com/poteto/status/2111499219186139508
- 是否有全文：是（post.text）

@mvanhorn it’s been a wild journey! very grateful to everyone for the support, thanks for documenting it @mvanhorn

## 2026-10-18 00:55 北京时间 · 回复 · 赞 548
- 链接：https://x.com/poteto/status/2111501279281479852
- 是否有全文：是（post.text）

@mvanhorn @elonmusk i owe my entire professional life to @X tbh

## 2026-10-18 01:21 北京时间 · 引用帖 · 赞 5069
- 链接：https://x.com/poteto/status/2111507917644222496
- 是否有全文：是（post.text）

not to get too sentimental, but i am truly humbled and grateful that so many of you have decided to follow me. i've said it before, i truly owe my professional career and all the opportunities that have come my way by just posting on @X 

thanks @mvanhorn for the nostalgia trip! https://t.co/HKVulok8xy

## 2026-10-18 01:52 北京时间 · 回复 · 赞 1127
- 链接：https://x.com/poteto/status/2111515828978171905
- 是否有全文：是（post.text）

@thsottiaux https://t.co/T6eWoYajXx

## 2026-10-18 02:01 北京时间 · 回复 · 赞 651
- 链接：https://x.com/poteto/status/2111517891657093281
- 是否有全文：是（post.text）

@thsottiaux https://t.co/GxA0476hk9

## 2026-10-18 02:02 北京时间 · 回复 · 赞 41
- 链接：https://x.com/poteto/status/2111518208297668926
- 是否有全文：是（post.text）

@steveruizok we also have the tldraw plugin, but let me see what i can do...

https://t.co/2pC93Wtgs9

## 2026-10-18 02:51 北京时间 · 回复 · 赞 1254
- 链接：https://x.com/poteto/status/2111530572799689194
- 是否有全文：是（post.text）

@BigTechAlert @alexandr_wang @yunta_tsai @photomatt @michaelnicollsx @jeiting @garrytan damn the king of shitposting noticed me 😭

## 2026-10-18 03:00 北京时间 · 回复 · 赞 27
- 链接：https://x.com/poteto/status/2111532864999477319
- 是否有全文：是（post.text）

@ajambrosino @petergyang @amorriscode https://t.co/K7E0D9K0Q6

## 2026-10-18 05:40 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2111573020695511078
- 是否有全文：是（post.text）

@felixrieseberg @X @mvanhorn the good ol days lol

## 2026-10-18 06:25 北京时间 · 回复 · 赞 17
- 链接：https://x.com/poteto/status/2111584529773392022
- 是否有全文：是（post.text）

@josephm95500426 @cu30rry_ fixing

## 2026-10-18 07:13 北京时间 · 帖子 · 赞 3185
- 链接：https://x.com/poteto/status/2111596610836955561
- 是否有全文：是（post.text）

working on a new verification skill for pstack 👀

## 2026-10-18 07:20 北京时间 · 回复 · 赞 27
- 链接：https://x.com/poteto/status/2111598324486939090
- 是否有全文：是（post.text）

@josephm95500426 @cu30rry_ https://t.co/tcIG47HqgN

## 2026-10-18 07:25 北京时间 · 回复 · 赞 65
- 链接：https://x.com/poteto/status/2111599555427139812
- 是否有全文：是（post.text）

@traceIsRed my bots are working! i am going to watch you can see everything

## 2026-10-18 07:47 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2111604948731609235
- 是否有全文：是（post.text）

RT @addyosmani: Give your agent a way to verify its work. This can dramatically improve the quality of output.

With this process in place,…

## 2026-10-18 11:57 北京时间 · 帖子 · 赞 1439
- 链接：https://x.com/poteto/status/2111667941171466566
- 是否有全文：是（post.text）

You Can See Everything is like The Prestige if it was about master manipulators 

you should watch it

## 2026-10-18 12:47 北京时间 · 回复 · 赞 24
- 链接：https://x.com/poteto/status/2111680482656371039
- 是否有全文：是（post.text）

@maria_rcks rip 😭

## 2026-10-19 01:21 北京时间 · 回复 · 赞 233
- 链接：https://x.com/poteto/status/2111870347419254956
- 是否有全文：是（post.text）

@Deepusleepy 😭 thanks for all the support!!

## 2026-10-19 01:24 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2111871057326182562
- 是否有全文：是（post.text）

@naoufal_elh @FritzenCaspar yup!

## 2026-10-19 01:25 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2111871310712414674
- 是否有全文：是（post.text）

@mikepat711 @chagaman_sam I believe we’ve fixed but waiting for approval cc @7cezmusic

## 2026-10-19 04:03 北京时间 · 长帖 · 赞 1193
- 链接：https://x.com/poteto/status/2111911178503082422
- 是否有全文：是（note_tweet）

these results are really interesting! i can see two sides forming: one that sees agents as an extension of their own mind - like a cyborg, and the other that sees a future version of them as independent artificial beings, capable of making their own decisions and working alongside us.

with that framing, i can see why ~70% of people said no: they imagine a future where you have brain computer interfaces that remove the need to type words into an input box. there may come a time where it no longer feels like you're chatting with another entity, agents augment you in a way that feels like an intuitive system 1 extension of your body, removing the barrier between thought and action. 

i can see the argument for why chat might be final too: just think about how we collaborate with our colleagues, friends, and family: we just talk to them. you don't need anything else. i think voice chat and text chat are actually the same thing in this sense. in this category you see an agent as more of an "other", it's own entity, rather than a part of you.

which side are you on? or are you somewhere in the middle?

## 2026-10-19 05:05 北京时间 · 长帖 · 赞 3187
- 链接：https://x.com/poteto/status/2111926622278521253
- 线程帖数：2

### 1. 2026-10-19 05:05 北京时间 · https://x.com/poteto/status/2111926622278521253

pstack v0.15.27 ships with a new skill /create-formal-verification-skill! 

it's still in beta, and similar to /create-verification-skill, this is a meta-skill that creates a new skill and formal verification suite based on the characteristics you want to verify. for example, you may want to model state machines and systems with concurrency using TLA+, or use kani in rust to check for undefined behavior. 

if you're new to formal verification, think of it as mathematically proving properties and invariants (something that must always be true) or "laws" of your system. usually, this means modeling your programs in a separate language like with TLA+ and then running the solver on that spec. newer approaches like with kani and @bendlang take a different approach where there is no separate language: you write kani in rust, and bend in bend (it's also a programming language, and the proofs are written as laws and expressed in its type system).

historically formal verification never reached mainstream status because of the difficulty in modeling and writing proofs. it's quite difficult to model your business requirements and keep them in sync! but i expect that we will see more innovation in formal verification in the future as being able to formally verifiy that the code does what you intended gives your agents superpowers in writing correct software.

in the meantime though, i've been experimenting with modeling our code with TLA+ and have already found several bugs with the skill created by /create-formal-verification-skill. 

try it out and let me know how it goes!

### 2. 2026-10-19 05:05 北京时间 · https://x.com/poteto/status/2111926733985444085

https://t.co/lOpojdZtT2

## 2026-10-19 05:06 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2111926912960610463
- 是否有全文：是（post.text）

@julianlehr very good point

## 2026-10-19 05:39 北京时间 · 回复 · 赞 13
- 链接：https://x.com/poteto/status/2111935166134501592
- 是否有全文：是（post.text）

@Zeez0321 yes!

## 2026-10-19 06:59 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2111955414166474838
- 是否有全文：是（post.text）

RT @pengzheng_: spent way too much time on this scrollbar on my website.

- long ticks are months, short ticks are dates
- snaps to your cu…

## 2026-10-19 13:45 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2112057428728778947
- 是否有全文：是（post.text）

@zig_andreas latest update should fix

## 2026-10-19 22:55 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2112196028372017264
- 是否有全文：是（post.text）

RT @elonmusk: Next year, I will give one of my SpaceX shares to every kid in America.

This will be the first of many.

## 2026-10-20 00:43 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2112223063794487410
- 是否有全文：是（post.text）

RT @benjitaylor: Pumpkin Bot is coming (for a limited time) https://t.co/u5uIfNcqnX

## 2026-10-20 01:55 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2112241217698480262
- 是否有全文：是（post.text）

RT @n2parko: what are the biggest bugs, annoyances, or issues we should fix in @cursor_ai this week?

## 2026-10-20 04:25 北京时间 · 回复 · 赞 115
- 链接：https://x.com/poteto/status/2112278987661881540
- 是否有全文：是（post.text）

@runwayml you can install the plugin here!

https://t.co/beLHy09G5i

## 2026-10-20 06:03 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2112303622285668402
- 是否有全文：是（post.text）

@Livenadav @n2parko @cursor_ai @swe you can tell your bot to message your cloud agent or project agent

## 2026-10-20 06:25 北京时间 · 回复 · 赞 130
- 链接：https://x.com/poteto/status/2112309305487810797
- 是否有全文：是（post.text）

@rvivek @hackerrank 👀 https://t.co/oEkXXjuQxY

## 2026-10-20 06:59 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2112317822533763290
- 是否有全文：是（post.text）

RT @aiDotEngineer: First AIE Code Summit speakers:

@poteto, Principal Engineer @ SpaceX
@steve_yegge, Engineer, Writer, Advisor
@zachbrugg…

## 2026-10-20 09:33 北京时间 · 线程 · 赞 3140
- 链接：https://x.com/poteto/status/2112356481597317544
- 线程帖数：2

### 1. 2026-10-20 09:33 北京时间 · https://x.com/poteto/status/2112356481597317544

You Can Ship Everything

### 2. 2026-10-20 09:39 北京时间 · https://x.com/poteto/status/2112358119829577826

but should you?

## 2026-10-20 10:58 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2112377930919870477
- 是否有全文：是（post.text）

@nikorasu_pro it does already auto focus! also you can use the : syntax like :name_of_emoji: if you want to use it in a reply

## 2026-10-20 11:40 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2112388465723879833
- 是否有全文：是（post.text）

@nikorasu_pro oh so weird, it works perfectly for me. what os are you on? i will try and see if we can repro

## 2026-10-20 12:27 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2112400347759280327
- 是否有全文：是（post.text）

@nikorasu_pro oh interesting! i was actually able to repro on main. in any case, it will be properly fixed

## 2026-10-20 23:40 北京时间 · 引用帖 · 赞 1363
- 链接：https://x.com/poteto/status/2112569721216442856
- 是否有全文：是（post.text）

the shipping continues! https://t.co/ZtAts41x96

## 2026-10-20 23:45 北京时间 · 回复 · 赞 45
- 链接：https://x.com/poteto/status/2112570923496992784
- 是否有全文：是（post.text）

@mattyp get ready im doing another cut soon cc @ericzakariasson

## 2026-10-20 23:52 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2112572758085525524
- 是否有全文：是（post.text）

@thecsguy it’s just Tuesday for us

## 2026-10-21 00:58 北京时间 · 回复 · 赞 400
- 链接：https://x.com/poteto/status/2112589311191433477
- 是否有全文：是（post.text）

@GeoffreyHuntley what did i do https://t.co/vWf1RgnfGC

## 2026-10-21 02:40 北京时间 · 回复 · 赞 99
- 链接：https://x.com/poteto/status/2112615011139105197
- 是否有全文：是（post.text）

@Ionkosm 🫡

## 2026-10-21 04:16 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2112639205012869346
- 是否有全文：是（post.text）

RT @joelhooks: exploring the latent space with @mattpocockuk is always a treat

we discuss matt's archaic use of paper products, buuilding…

## 2026-10-21 06:23 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2112670982687297565
- 是否有全文：是（post.text）

RT @jediahkatz: I spoke about how after a period of stagnation in coding agent harnesses due to smarter models, we're now at the beginning…

## 2026-10-21 09:31 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2112718275859923305
- 是否有全文：是（post.text）

RT @poteto: Part 2 is here! Let's learn the art of supervising someone smarter than you. https://t.co/UeV4pJ4NFx

## 2026-10-21 10:44 北京时间 · 长帖 · 赞 5280
- 链接：https://x.com/poteto/status/2112736749281759566
- 是否有全文：是（note_tweet）

there's something really cool about asking your agent to draw a statechart (hypothetical example in this image), then using the /create-formal-verification-skill you made with pstack to find bugs through something like TLA+. you can both understand your code better and how the user flow should work, and fix issues users would otherwise see

## 2026-10-21 10:52 北京时间 · 回复 · 赞 47
- 链接：https://x.com/poteto/status/2112738672777068772
- 是否有全文：是（post.text）

@maria_rcks the only answer is "looking"

## 2026-10-21 10:53 北京时间 · 回复 · 赞 38
- 链接：https://x.com/poteto/status/2112739047080923640
- 是否有全文：是（post.text）

@jaivin how do i boost my stats
https://t.co/6M7ImO9BXK

## 2026-10-21 10:58 北京时间 · 回复 · 赞 26
- 链接：https://x.com/poteto/status/2112740373349232979
- 是否有全文：是（post.text）

@beffjezos omg

## 2026-10-21 23:55 北京时间 · 回复 · 赞 62
- 链接：https://x.com/poteto/status/2112935920727142586
- 是否有全文：是（post.text）

@swyx @jediahkatz it will be hard to beat the harness 🐐

## 2026-10-22 02:06 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2112968754531594422
- 是否有全文：是（post.text）

RT @hd_nvim: -----BEGIN RSA PRIVATE KEY-----
4
-----END RSA PRIVATE KEY-----

## 2026-10-22 02:08 北京时间 · 帖子 · 赞 1597
- 链接：https://x.com/poteto/status/2112969303318561214
- 是否有全文：是（post.text）

4 https://t.co/nhy6XK8CcK

## 2026-10-22 02:13 北京时间 · 回复 · 赞 51
- 链接：https://x.com/poteto/status/2112970623408537934
- 是否有全文：是（post.text）

@nayshins yep

## 2026-10-22 03:28 北京时间 · 回复 · 赞 53
- 链接：https://x.com/poteto/status/2112989299058868351
- 是否有全文：是（post.text）

@emilkowalski amazing run!

## 2026-10-22 07:08 北京时间 · 帖子 · 赞 1881
- 链接：https://x.com/poteto/status/2113044830196769164
- 是否有全文：是（post.text）

every security engineer this week https://t.co/O3dnpKRYjU

## 2026-10-22 07:40 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2113052733959999664
- 是否有全文：是（post.text）

@thesickpancake 💀 https://t.co/JybEWxSe5m

## 2026-10-22 09:38 北京时间 · 回复 · 赞 214
- 链接：https://x.com/poteto/status/2113082517859528928
- 是否有全文：是（post.text）

@CatMeowkingdom what the heck

## 2026-10-22 09:57 北京时间 · 回复 · 赞 995
- 链接：https://x.com/poteto/status/2113087210115551237
- 是否有全文：是（post.text）

@santiagomed try /technical-writing

https://t.co/IVidtoiues

## 2026-10-22 14:14 北京时间 · 回复 · 赞 30
- 链接：https://x.com/poteto/status/2113152070098591973
- 是否有全文：是（post.text）

@eriktorenberg 👀

## 2026-10-23 02:13 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2113332820034867328
- 是否有全文：是（post.text）

RT @benjitaylor: Pumpkin Bot has been achieved internally (restart your app) https://t.co/RFI0f9BQk7

## 2026-10-23 02:58 北京时间 · 回复 · 赞 195
- 链接：https://x.com/poteto/status/2113344256605880601
- 是否有全文：是（post.text）

@CoachDanGo true

## 2026-10-23 06:33 北京时间 · 长帖 · 赞 5523
- 链接：https://x.com/poteto/status/2113398433977659654
- 是否有全文：是（note_tweet）

i've been a bit quiet - working on a new companion skill that will help your agents draw these beautiful statecharts/diagrams + check them against the specs you made with /create-formal-verification-skill in pstack! 

it now uses Pele from @kepano too which is why they look so good. 

will release soon!

## 2026-10-23 08:42 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2113430805804671464
- 是否有全文：是（post.text）

RT @mdamore9: damn @poteto https://t.co/JCaJH70wBI

## 2026-10-23 08:42 北京时间 · 引用帖 · 赞 1882
- 链接：https://x.com/poteto/status/2113430923857527080
- 是否有全文：是（post.text）

many such cases https://t.co/ahYGPFtFFT

## 2026-10-23 08:43 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2113431133111337189
- 是否有全文：是（post.text）

@6ummy our releases are so fast @ericzakariasson can't keep up 🤣

## 2026-10-23 09:11 北京时间 · 回复 · 赞 23
- 链接：https://x.com/poteto/status/2113438224886767859
- 是否有全文：是（post.text）

@LuckyPhelps just shipped! https://t.co/KKwu3XAYJX

## 2026-10-23 09:15 北京时间 · 回复 · 赞 435
- 链接：https://x.com/poteto/status/2113439106273562909
- 是否有全文：是（post.text）

@ThePrimeagen it is very cool! you should make a video about it

## 2026-10-23 09:20 北京时间 · 回复 · 赞 276
- 链接：https://x.com/poteto/status/2113440410442072232
- 是否有全文：是（post.text）

@aidenybai yup, very hard problem but hopefully we will see more innovation in formal verification (+ keeping code/spec in sync, ideally in same lang like @bendlang)

## 2026-10-23 09:49 北京时间 · 回复 · 赞 10
- 链接：https://x.com/poteto/status/2113447713065124103
- 是否有全文：是（post.text）

@MobiusHub @thsottiaux https://t.co/uv6vg6nOsl

## 2026-10-23 09:57 北京时间 · 回复 · 赞 104
- 链接：https://x.com/poteto/status/2113449752142696644
- 是否有全文：是（post.text）

@ThePrimeagen https://t.co/qLpcsiWeSY

## 2026-10-23 10:14 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2113454107566674075
- 是否有全文：是（post.text）

@spenserskates thank you Spenser!! lots more to improve

## 2026-10-23 10:20 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2113455431045763510
- 是否有全文：是（post.text）

@stewnight truege

## 2026-10-23 11:36 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2113474657747902531
- 是否有全文：是（post.text）

@LuckyPhelps i was mistaken

## 2026-10-23 12:19 北京时间 · 回复 · 赞 67
- 链接：https://x.com/poteto/status/2113485549415850384
- 是否有全文：是（post.text）

@Truthful_ast 🤍

## 2026-10-23 12:34 北京时间 · 回复 · 赞 696
- 链接：https://x.com/poteto/status/2113489284229710174
- 是否有全文：是（post.text）

@rywalker yes

## 2026-10-23 14:43 北京时间 · 回复 · 赞 74
- 链接：https://x.com/poteto/status/2113521633189417315
- 是否有全文：是（post.text）

@zohanlin @shaoruu the 🐐

## 2026-10-23 23:58 北京时间 · 回复 · 赞 67
- 链接：https://x.com/poteto/status/2113661410551218620
- 是否有全文：是（post.text）

@GergelyOrosz 🤍

## 2026-10-24 00:05 北京时间 · 回复 · 赞 58
- 链接：https://x.com/poteto/status/2113662995607978333
- 是否有全文：是（post.text）

@trashh_dev @trq212 ban him

## 2026-10-24 00:20 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2113666771026846038
- 是否有全文：是（post.text）

RT @cursor_ai: Cursor can now control your computer.

Agents can drive desktop apps like the iOS Simulator to test the features they build.…

## 2026-10-24 02:05 北京时间 · 回复 · 赞 144
- 链接：https://x.com/poteto/status/2113693206009528726
- 是否有全文：是（post.text）

@krea_ai install it here! 

https://t.co/9UfC5kllNt

## 2026-10-24 02:21 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2113697450200601084
- 是否有全文：是（post.text）

RT @kiaraplds: Want to know how a top 1% Cursor user actually uses the platform?

An AI software factory: 10 Cloud Agents, a GitHub board,…

## 2026-10-24 02:23 北京时间 · 回复 · 赞 89
- 链接：https://x.com/poteto/status/2113697790799048968
- 是否有全文：是（post.text）

@ryangrowthh share it as a bot template!

## 2026-10-24 03:16 北京时间 · 回复 · 赞 359
- 链接：https://x.com/poteto/status/2113711173837439450
- 是否有全文：是（post.text）

@threepointone wow legendary run! can't wait to see what's next 👀

## 2026-10-24 03:36 北京时间 · 帖子 · 赞 357
- 链接：https://x.com/poteto/status/2113716185384784018
- 是否有全文：是（post.text）

hey @AldiUK can you hook me up with one of these potato jackets 👀 https://t.co/kSL8jOQqn9

## 2026-10-24 05:02 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2113737858972541119
- 是否有全文：是（post.text）

@naoufal_elh @AldiUK yes!!

## 2026-10-24 05:15 北京时间 · 回复 · 赞 163
- 链接：https://x.com/poteto/status/2113741003131887997
- 是否有全文：是（post.text）

@threepointone tell us how you really feel

## 2026-10-24 05:18 北京时间 · 回复 · 赞 19
- 链接：https://x.com/poteto/status/2113741910124982371
- 是否有全文：是（post.text）

@0xluffy @capydotai cc @ericzakariasson 👀

## 2026-10-24 05:33 北京时间 · 引用帖 · 赞 880
- 链接：https://x.com/poteto/status/2113745636382343364
- 是否有全文：是（post.text）

🚢🚢🚢 https://t.co/lPkYpZzJFd

## 2026-10-24 09:20 北京时间 · 回复 · 赞 163
- 链接：https://x.com/poteto/status/2113802710248288641
- 是否有全文：是（post.text）

@JackEllis i love projects so much! i'm up to 27 right now

## 2026-10-24 10:05 北京时间 · 回复 · 赞 74
- 链接：https://x.com/poteto/status/2113814195787702326
- 是否有全文：是（post.text）

@SIGKITTEN ok

## 2026-10-24 11:41 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2113838206559146283
- 是否有全文：是（post.text）

@AriesZhou we have a new full screen view for tables coming soon!

## 2026-10-24 12:12 北京时间 · 回复 · 赞 1251
- 链接：https://x.com/poteto/status/2113846001996013952
- 是否有全文：是（post.text）

@trq212 enjoy the break!

## 2026-10-24 12:54 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2113856519532171504
- 是否有全文：是（post.text）

@jacobgold come play botworld

## 2026-10-24 12:54 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2113856688155713933
- 是否有全文：是（post.text）

RT @dhh: China has a Programmers' Day? No wonder they're thriving. The focus on engineering there is unbelievable. So many of the top compa…

## 2026-10-24 15:33 北京时间 · 回复 · 赞 1288
- 链接：https://x.com/poteto/status/2113896737773617607
- 是否有全文：是（post.text）

@thsottiaux be a potato instead

## 2026-10-24 15:35 北京时间 · 回复 · 赞 224
- 链接：https://x.com/poteto/status/2113897149687816252
- 是否有全文：是（post.text）

@shydev69 nice

## 2026-10-24 22:52 北京时间 · 回复 · 赞 196
- 链接：https://x.com/poteto/status/2114007159281496458
- 是否有全文：是（post.text）

@amorriscode 🫡

## 2026-10-25 03:07 北京时间 · 帖子 · 赞 1483
- 链接：https://x.com/poteto/status/2114071326411690209
- 是否有全文：是（post.text）

one of my favorite things to do is to have our bots collaborate with each other! just add your bots to slack and work alongside them like teammates 🤍 https://t.co/NK5mKtEJLL

## 2026-10-25 04:42 北京时间 · 引用帖 · 赞 2151
- 链接：https://x.com/poteto/status/2114095305910280363
- 是否有全文：是（post.text）

wrote about this in my pstack guide!

https://t.co/1GFcCE1aUT https://t.co/SbYAK9O0tz

## 2026-10-25 04:58 北京时间 · 回复 · 赞 56
- 链接：https://x.com/poteto/status/2114099131845423142
- 是否有全文：是（post.text）

@PawelJLisowski yeah i am constantly updating and simplifying pstack. the more capable models get, the less instructions they need. over time i expect the skills to shrink more and more, until they're basically just saved prompts

## 2026-10-25 05:03 北京时间 · 回复 · 赞 62
- 链接：https://x.com/poteto/status/2114100490820796684
- 是否有全文：是（post.text）

@Yudh9662 @spacexai welcome!

## 2026-10-25 05:04 北京时间 · 回复 · 赞 1501
- 链接：https://x.com/poteto/status/2114100762234266036
- 是否有全文：是（post.text）

@hd_nvim poteto

## 2026-10-25 05:41 北京时间 · 回复 · 赞 247
- 链接：https://x.com/poteto/status/2114110155646505084
- 是否有全文：是（post.text）

@trq212 lfg!! would love feedback

## 2026-10-25 07:52 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2114143067859304888
- 是否有全文：是（post.text）

RT @wvo: Goose: my latest programming language. Safer, faster and less memory than Rust/C++ for algorithms where tightly packed, flat data…

## 2026-10-25 08:31 北京时间 · 回复 · 赞 2160
- 链接：https://x.com/poteto/status/2114152764549021711
- 是否有全文：是（post.text）

@thsottiaux @alexandr_wang https://t.co/3mhD9KDjfG

## 2026-10-25 08:44 北京时间 · 回复 · 赞 458
- 链接：https://x.com/poteto/status/2114156115445612983
- 是否有全文：是（post.text）

@alexmichael interesting

## 2026-10-25 08:56 北京时间 · 回复 · 赞 54
- 链接：https://x.com/poteto/status/2114159153673580557
- 是否有全文：是（post.text）

@johnbai @alexmichael @elonmusk @ryanwashburne we should collab

## 2026-10-25 10:18 北京时间 · 回复 · 赞 707
- 链接：https://x.com/poteto/status/2114179647571398772
- 是否有全文：是（post.text）

@alexandr_wang @thsottiaux https://t.co/rxh1IJ0cNh

## 2026-10-25 13:35 北京时间 · 回复 · 赞 51
- 链接：https://x.com/poteto/status/2114229261997314556
- 是否有全文：是（post.text）

@amorriscode @maria_rcks its good for you

## 2026-10-26 02:29 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2114424121878774271
- 是否有全文：是（post.text）

RT @ianzelbo: https://t.co/VoHSwTnMAM

## 2026-10-26 02:35 北京时间 · 回复 · 赞 132
- 链接：https://x.com/poteto/status/2114425609044791579
- 是否有全文：是（post.text）

@unclebobmartin nice

## 2026-10-26 09:53 北京时间 · 线程 · 赞 2648
- 链接：https://x.com/poteto/status/2114535806199275809
- 线程帖数：2

### 1. 2026-10-26 09:53 北京时间 · https://x.com/poteto/status/2114535806199275809

seems like i broke my record https://t.co/pV8DDOiTMD

### 2. 2026-10-26 15:15 北京时间 · https://x.com/poteto/status/2114616897715228911

@aksheyd lfg!

## 2026-10-26 10:00 北京时间 · 引用帖 · 赞 1931
- 链接：https://x.com/poteto/status/2114537688347054558
- 是否有全文：是（post.text）

few know this https://t.co/ytQBrCLzib https://t.co/9fwiHwHi2E

## 2026-10-26 10:21 北京时间 · 帖子 · 赞 1338
- 链接：https://x.com/poteto/status/2114542876055216191
- 是否有全文：是（post.text）

the only moat left is sybau 💔 https://t.co/h2R61lWSSW

## 2026-10-26 10:28 北京时间 · 回复 · 赞 60
- 链接：https://x.com/poteto/status/2114544578078601291
- 是否有全文：是（post.text）

@varmanpwp dont worry kitten

## 2026-10-26 10:51 北京时间 · 回复 · 赞 22
- 链接：https://x.com/poteto/status/2114550558854119778
- 是否有全文：是（post.text）

@ALL_Jonah will escalate

## 2026-10-26 12:48 北京时间 · 回复 · 赞 779
- 链接：https://x.com/poteto/status/2114579911142965683
- 是否有全文：是（post.text）

@neogoose_btw are you obsessed with me or what? don’t be creepy

## 2026-10-26 13:05 北京时间 · 长线程 · 赞 5985
- 链接：https://x.com/poteto/status/2114584198468272349
- 线程帖数：6

### 1. 2026-10-26 13:05 北京时间 · https://x.com/poteto/status/2114584198468272349

glad i blocked this toxic guy a while ago when he was being condescending to someone else. also meta has its own scm and my commits aren’t all public 🤡 https://t.co/PvAg5GsSNe

### 2. 2026-10-26 14:26 北京时间 · https://x.com/poteto/status/2114604660254458333

@shipwithstef he has done this many times to people i know

### 3. 2026-10-26 14:27 北京时间 · https://x.com/poteto/status/2114604839049347120

@manufaktor that was sooo long ago

### 4. 2026-10-26 14:34 北京时间 · https://x.com/poteto/status/2114606586543079577

@vibecodeguild we are glad you're here! 🤍

### 5. 2026-10-26 15:21 北京时间 · https://x.com/poteto/status/2114618420507656538

@Samueltates hey!! hope you've been well!

### 6. 2026-10-26 15:24 北京时间 · https://x.com/poteto/status/2114619209640718517

he deleted his posts now but of course doubled down 🤣 https://t.co/IzvPzyFaWt

## 2026-10-26 13:50 北京时间 · 回复 · 赞 54
- 链接：https://x.com/poteto/status/2114595621151944816
- 是否有全文：是（post.text）

@stephenandstuff yep! excel was my gateway to programming haha

## 2026-10-26 13:51 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2114595846155329785
- 是否有全文：是（post.text）

@elix3rX @Zeez0321 do you think meta has its giant monorepo on github?

## 2026-10-26 13:52 北京时间 · 回复 · 赞 57
- 链接：https://x.com/poteto/status/2114596065433534494
- 是否有全文：是（post.text）

@camperaigg someone tagged me in a comment on it

## 2026-10-26 14:04 北京时间 · 回复 · 赞 263
- 链接：https://x.com/poteto/status/2114598947557982609
- 是否有全文：是（post.text）

@rye613 一点点

## 2026-10-26 14:10 北京时间 · 回复 · 赞 20
- 链接：https://x.com/poteto/status/2114600632703459740
- 是否有全文：是（post.text）

@stephenandstuff i built a lot of overengineered spreadsheets haha. i think excel is interesting because you see the data and the functions are hidden, while in coding you see the functions but the data is hidden

## 2026-10-26 14:24 北京时间 · 回复 · 赞 63
- 链接：https://x.com/poteto/status/2114603940893573391
- 是否有全文：是（post.text）

@yamazakijim definitely not

## 2026-10-26 14:24 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2114604029518946599
- 是否有全文：是（post.text）

@Mryan2005_1 lol i posted that one too early

## 2026-10-26 14:25 北京时间 · 回复 · 赞 163
- 链接：https://x.com/poteto/status/2114604317089177622
- 是否有全文：是（post.text）

@vibecodeguild yeah! i realized i had more fun making overengineered spreadsheets and a miserable internship steered me away from finance

## 2026-10-26 14:29 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2114605258685243423
- 是否有全文：是（post.text）

@MortisExile yeah almost done 💀 hate it

## 2026-10-26 14:43 北京时间 · 长线程 · 赞 2650
- 链接：https://x.com/poteto/status/2114608724312752550
- 线程帖数：5

### 1. 2026-10-26 14:43 北京时间 · https://x.com/poteto/status/2114608724312752550

i am really excited to see all the innovation that's going to happen with programming languages in the next few years https://t.co/Gcm7SQtQRR

### 2. 2026-10-26 14:53 北京时间 · https://x.com/poteto/status/2114611298222875042

it's a good question! my prediction is yes. there are decades of research into compiler backends like llvm, gcc, cranelift, etc that i don't think will just go away, and its still necessary for some domains for humans to understand the code (eg medical devices). i could certainly see new system languages with interesting properties and less high level semantics being more popular since agents make writing such code less painful

### 3. 2026-10-26 15:02 北京时间 · https://x.com/poteto/status/2114613597515190666

im not a deep expert in formal verification but from my experiments so far, i think we're still really early and some of these new languages need time to mature and an ecosystem built around them to succeed. i think Bend is very promising and hope it thrives! 

in terms of production readiness i think the closest thing you might have for a strict and somewhat verifiable language for agents is rust + something like verus, but that's also not complete

### 4. 2026-10-26 15:26 北京时间 · https://x.com/poteto/status/2114619779080237331

@enrub_en &gt; It's about how much you can constrain the environment toward the right behavior when you have a large, heterogeneous mix of collaborators

right, exactly!

### 5. 2026-10-26 15:28 北京时间 · https://x.com/poteto/status/2114620076494311796

@dorjelu @venkatvemuri28 yeah true, i know the Jane Street folks are doing interesting things with OxCaml and were also interested in formal verification. i'd be interested to see what they come up with

## 2026-10-26 15:54 北京时间 · 长帖 · 赞 2692
- 链接：https://x.com/poteto/status/2114626630429913383
- 线程帖数：2

### 1. 2026-10-26 15:54 北京时间 · https://x.com/poteto/status/2114626630429913383

so many gems and great tips in this talk from @yminsky about how to improve your codebase for agents

• agents thrive on feedback, and types are one of the best kinds 
• make illegal states unrepresentable with types, and it enforces global rules across your codebase
• property based tests, fuzzing, and even full-system deterministic simulation testing
• expect tests: just print stuff out and capture it in the test. makes behavior legible. it's very similar to how compilers have fixture tests, it reduces the review surface area
• formal methods used to be very expensive: seL4 is about 8,700 lines of C and took around 25 person-years, with 23 lines of proof for every line of C code, but agents change the roi 

https://t.co/0zDb5euxhr

### 2. 2026-10-26 16:08 北京时间 · https://x.com/poteto/status/2114630175040348590

@yminsky here's one example of expect tests, we used these rigorously for react compiler: https://t.co/MyQPk4wPA0

## 2026-10-26 16:23 北京时间 · 线程 · 赞 23
- 链接：https://x.com/poteto/status/2114633917399732238
- 线程帖数：2

### 1. 2026-10-26 16:23 北京时间 · https://x.com/poteto/status/2114633917399732238

@Yash456k @theo 💀

### 2. 2026-10-26 16:25 北京时间 · https://x.com/poteto/status/2114634530674164215

@theo nice!! they're very clean

## 2026-10-26 23:49 北京时间 · 回复 · 赞 33
- 链接：https://x.com/poteto/status/2114746339141816336
- 是否有全文：是（post.text）

@chrissev have a good flight!

## 2026-10-27 02:07 北京时间 · 回复 · 赞 47
- 链接：https://x.com/poteto/status/2114781093174149264
- 是否有全文：是（post.text）

@kentcdodds yes

## 2026-10-27 02:18 北京时间 · 线程 · 赞 6
- 链接：https://x.com/poteto/status/2114783664865489266
- 线程帖数：2

### 1. 2026-10-27 02:18 北京时间 · https://x.com/poteto/status/2114783664865489266

@Deepusleepy 👀

### 2. 2026-10-27 02:20 北京时间 · https://x.com/poteto/status/2114784316236657145

@thecsguy @Phil_Holland ooh nice! there's a bit of jank when you switch between light and dark mode btw

## 2026-10-27 03:19 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2114799127209115648
- 是否有全文：是（post.text）

RT @cursor_ai: The Agent SDK is now available.

Define agents as code, with prompts in Markdown and tools in TypeScript. Deploy them on our…

## 2026-10-27 03:29 北京时间 · 回复 · 赞 275
- 链接：https://x.com/poteto/status/2114801608802648244
- 是否有全文：是（post.text）

@ShannonJean oof sorry, we will make this better

## 2026-10-27 04:31 北京时间 · 回复 · 赞 229
- 链接：https://x.com/poteto/status/2114817124858507417
- 是否有全文：是（post.text）

@petersellis @X @SpaceX welcome!

## 2026-10-27 05:04 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2114825415143625128
- 是否有全文：是（post.text）

RT @petersellis: I’m joining the team at @X to lead Product.

I am a huge believer in @SpaceX's mission to extend human consciousness to th…

## 2026-10-28 01:43 北京时间 · 回复 · 赞 93
- 链接：https://x.com/poteto/status/2115137324065681795
- 是否有全文：是（post.text）

@theo https://t.co/PE8gqwfrwm

## 2026-10-28 03:20 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2115161726928961949
- 是否有全文：是（post.text）

RT @cursor_ai: New in Cursor design mode: Annotate.

Give agents visual prompts: edit elements, draw on the page, and review your designs a…

## 2026-10-28 03:29 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2115163933934071877
- 是否有全文：是（post.text）

RT @matthewcanham: For the past 6 months openclaw has been my go-to agent running huge parts of my daily life. I forced myself to give grok…

## 2026-10-28 03:29 北京时间 · 回复 · 赞 110
- 链接：https://x.com/poteto/status/2115164044151951858
- 是否有全文：是（post.text）

@matthewcanham let us know how we can make it better!

## 2026-10-28 03:31 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2115164385790644248
- 是否有全文：是（post.text）

RT @mntruell: Early days, but we're beginning to hire Bots onto our team.

## 2026-10-28 06:21 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2115207170488926318
- 是否有全文：是（post.text）

@harris_p10 it can if you give it the X api, but does use api credits

## 2026-10-28 06:26 北京时间 · 回复 · 赞 3222
- 链接：https://x.com/poteto/status/2115208436816445477
- 是否有全文：是（post.text）

here's a profile picture you can use for tibot https://t.co/fbJS98kuiV

## 2026-10-28 06:26 北京时间 · 回复 · 赞 24
- 链接：https://x.com/poteto/status/2115208571084534199
- 是否有全文：是（post.text）

@Elphax89 that was a long time ago!

## 2026-10-28 06:41 北京时间 · 回复 · 赞 170
- 链接：https://x.com/poteto/status/2115212424131592271
- 是否有全文：是（post.text）

@ryanlanciaux cc @johnbai

## 2026-10-28 06:57 北京时间 · 回复 · 赞 70
- 链接：https://x.com/poteto/status/2115216225521610795
- 是否有全文：是（post.text）

@Rolliness i stg

## 2026-10-28 06:57 北京时间 · 回复 · 赞 92
- 链接：https://x.com/poteto/status/2115216315615195579
- 是否有全文：是（post.text）

@pluoki yes you can

## 2026-10-28 07:01 北京时间 · 回复 · 赞 732
- 链接：https://x.com/poteto/status/2115217460836422061
- 是否有全文：是（post.text）

@felixrieseberg love it! thanks for leading the way

## 2026-10-28 07:02 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2115217617522966855
- 是否有全文：是（post.text）

@JaeTask @yminsky yes! https://t.co/S26uD8UhaB

## 2026-10-28 07:18 北京时间 · 回复 · 赞 36
- 链接：https://x.com/poteto/status/2115221557153038741
- 是否有全文：是（post.text）

@hazlijohar this was a poteto original

## 2026-10-28 08:07 北京时间 · 回复 · 赞 1069
- 链接：https://x.com/poteto/status/2115234046653710728
- 是否有全文：是（post.text）

@Xanderwow_A 💀

## 2026-10-28 08:11 北京时间 · 回复 · 赞 59
- 链接：https://x.com/poteto/status/2115234842707444197
- 是否有全文：是（post.text）

@KrypticXtm thanks for the sweet potato

## 2026-10-28 08:18 北京时间 · 回复 · 赞 37
- 链接：https://x.com/poteto/status/2115236792136094035
- 是否有全文：是（post.text）

@birdabo @OpenAI @spacexai @Apple @nvidia wow pstack irl

## 2026-10-28 08:41 北京时间 · 引用帖 · 赞 1070
- 链接：https://x.com/poteto/status/2115242399312290040
- 是否有全文：是（post.text）

the shipping intensifies https://t.co/DCn3dNXwq7

## 2026-10-28 08:43 北京时间 · 回复 · 赞 99
- 链接：https://x.com/poteto/status/2115242947717570583
- 是否有全文：是（post.text）

@edtadros this is art

## 2026-10-28 08:58 北京时间 · 回复 · 赞 449
- 链接：https://x.com/poteto/status/2115246885309165930
- 是否有全文：是（post.text）

@4A4133 https://t.co/NIfvUDvLV8

## 2026-10-28 09:52 北京时间 · 回复 · 赞 198
- 链接：https://x.com/poteto/status/2115260431602426178
- 是否有全文：是（post.text）

@Baconbrix y is he so tired

## 2026-10-28 12:13 北京时间 · 回复 · 赞 1660
- 链接：https://x.com/poteto/status/2115295962948370741
- 是否有全文：是（post.text）

@thsottiaux @TokenGremlin https://t.co/RNpsc2XJvo

## 2026-10-28 12:49 北京时间 · 回复 · 赞 4752
- 链接：https://x.com/poteto/status/2115305034393252197
- 是否有全文：是（post.text）

@thsottiaux 💀💀💀 i cant afford https://t.co/jFbbOGZjag

## 2026-10-28 13:28 北京时间 · 帖子 · 赞 6525
- 链接：https://x.com/poteto/status/2115314718370054312
- 是否有全文：是（post.text）

i bought a new domain too https://t.co/9x7MpajALI

## 2026-10-28 14:12 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2115325704149885124
- 是否有全文：是（post.text）

RT @brian_armstrong: https://t.co/CaoqAH4W1c

## 2026-10-28 22:32 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2115451616375791850
- 是否有全文：是（post.text）

RT @clairevo: 🥁 INTRODUCING: The How I AI Personal Agent Bench

I test 4 agents against 9 tasks to figure out which really is the best.

Th…

## 2026-10-28 22:43 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2115454501226451353
- 是否有全文：是（post.text）

RT @theo: Day 29/

You can now control your whole fleet through a single MCP server in T3 Code. Here's me spinning up 8 threads on differen…

## 2026-10-28 23:13 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2115461890193359151
- 是否有全文：是（post.text）

@jdan embrace cringe

## 2026-10-29 01:11 北京时间 · 回复 · 赞 2064
- 链接：https://x.com/poteto/status/2115491614777069746
- 是否有全文：是（post.text）

@thsottiaux i guess potetos are just more popular than all your other posts

## 2026-10-29 01:15 北京时间 · 回复 · 赞 110
- 链接：https://x.com/poteto/status/2115492618931151002
- 是否有全文：是（post.text）

@nathanbarry yes! you'll need to make a team bot for now, but soon you'll be able to add any bot to slack. and the bots can even collaborate with each other!

https://t.co/75TbfQuLPP

## 2026-10-29 01:16 北京时间 · 回复 · 赞 313
- 链接：https://x.com/poteto/status/2115492981927223786
- 是否有全文：是（post.text）

@beginbot Poteto = Nondeterministic Poteto

## 2026-10-29 01:48 北京时间 · 回复 · 赞 107
- 链接：https://x.com/poteto/status/2115500996659122327
- 是否有全文：是（post.text）

@MelkeyDev it's easier to distribute and keep updated, and they're meant to be composed together rather than be used piecemeal (although they can)

## 2026-10-29 07:48 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2115591577133564392
- 是否有全文：是（post.text）

@Alykkat sorry about that should be all good now!

## 2026-10-29 08:46 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2115606243645755527
- 是否有全文：是（post.text）

@LukeDiebold @cursor_ai cc @SirajChokshi

## 2026-10-29 11:18 北京时间 · 线程 · 赞 1557
- 链接：https://x.com/poteto/status/2115644484226777581
- 线程帖数：2

### 1. 2026-10-29 11:18 北京时间 · https://x.com/poteto/status/2115644484226777581

@erikdunteman this is why we just banned comments in our codebase. agents love justifying their lazy hacks with comments, and before you know it the hack spreads everywhere

### 2. 2026-10-29 12:39 北京时间 · https://x.com/poteto/status/2115664844863201667

@BryceDelRio @erikdunteman some are still allowed

• if it contains a url to an issue upstream (eg some bug in a dependency), rfc, issue, etc
• legal/licenses

## 2026-10-29 11:31 北京时间 · 回复 · 赞 7584
- 链接：https://x.com/poteto/status/2115647561965113421
- 是否有全文：是（post.text）

@alexandr_wang https://t.co/i2TF7W3hmK

## 2026-10-29 15:55 北京时间 · 引用帖 · 赞 2945
- 链接：https://x.com/poteto/status/2115714174026436832
- 是否有全文：是（post.text）

day 28 https://t.co/6ccjdW5Vn5

## 2026-10-30 01:52 北京时间 · 回复 · 赞 727
- 链接：https://x.com/poteto/status/2115864481691763112
- 是否有全文：是（post.text）

@thesobercoder 👋

## 2026-10-30 02:55 北京时间 · 长帖 · 赞 7220
- 链接：https://x.com/poteto/status/2115880102601101414
- 线程帖数：5

### 1. 2026-10-30 02:55 北京时间 · https://x.com/poteto/status/2115880102601101414

the /statechart skill in pstack v0.15.36 is now stable and ready for use! it's best combined with /create-formal-verification-skill to abstractly model state machines and distributed systems to find bugs.

the skill contains a mini tlc compiler that parses, lowers to a small IR, and has a backend that outputs mmd syntax. if you want you can also ask your agent to create charts in whatever style you like, the skills tells it to use https://t.co/bbZicR5ePc which is very themeable so you can make blueprints, hand drawn encyclopedia illustrations or whatever you like

here's a chart of the /statechart skill and 2 real bugs i just found. try it out and let me know what you think!

### 2. 2026-10-30 06:01 北京时间 · https://x.com/poteto/status/2115926914531819595

@aidenybai will take a look at supporting tla-ts!

### 3. 2026-10-30 06:02 北京时间 · https://x.com/poteto/status/2115927216366506354

@danglybowls hmm can you ask your agent to debug and share any details with me?

### 4. 2026-10-30 06:04 北京时间 · https://x.com/poteto/status/2115927811131310346

@aidenybai that'd be sick! source is here

https://t.co/iYvH01rq4C

### 5. 2026-10-30 10:39 北京时间 · https://x.com/poteto/status/2115996933072601574

@rsms 🤍 and yeah this is just my poor prompting for the example chart

## 2026-10-30 04:24 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2115902687300780543
- 是否有全文：是（post.text）

RT @DavidKPiano: I found my new favorite skill

## 2026-10-30 04:24 北京时间 · 回复 · 赞 28
- 链接：https://x.com/poteto/status/2115902733761105948
- 是否有全文：是（post.text）

@DavidKPiano 🙏

## 2026-10-30 04:33 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2115904912899088675
- 是否有全文：是（post.text）

@thecsguy @SuddenlyJon nice!

## 2026-10-30 22:48 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116180359297859837
- 是否有全文：是（post.text）

RT @cursor_ai: We identified a security incident affecting a modified Claude Code VS Code extension accessed through our Cursor IDE extensi…

## 2026-10-30 23:34 北京时间 · 长帖 · 赞 6004
- 链接：https://x.com/poteto/status/2116191971714953262
- 是否有全文：是（note_tweet）

we will need to rebuild and rewrite much of software to adapt to a new, faster pace. 

code used to arrive one drop at a time. soon, if not already, code will be written as if it were a continuous stream, like a violent river twisting and turning as it pleases. 

this is not a new thing: big tech cos have had to deal with this with the enormous scale of their engineering teams. but now ai has brought an incredibly elastic and capable workforce wielded by every engineer. this is your problem now, and the only way to adapt is to evolve your systems so agents - even and especially the ones with little context about the right way of doing things - can thrive. make the easy thing the right thing. 

your codebase is becoming organic architecture. agent contributions grow around the constraints and guardrails you’ve designed. good software engineering matters even more now! and no, the continuous stream of code is not something you have to watch helplessly. be more ambitious and design systems, frameworks, and languages to control the chaos. 

the time for mourning coding is long over

## 2026-10-31 01:16 北京时间 · 回复 · 赞 319
- 链接：https://x.com/poteto/status/2116217625554698569
- 是否有全文：是（post.text）

@bryan_king software needs to be maintained. people’s tastes change over time. outside of utilities and libraries, software designed for human use is ever changing

## 2026-10-31 04:16 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116262889728438288
- 是否有全文：是（post.text）

RT @garrytan: Creators of PStack and GStack 

Can’t wait to share our lightcone ep with @poteto and @romanugarte_ https://t.co/2RMakgoh9L

## 2026-10-31 04:21 北京时间 · 回复 · 赞 441
- 链接：https://x.com/poteto/status/2116264260804452374
- 是否有全文：是（post.text）

@garrytan @romanugarte_ thanks for having us!! was super fun

## 2026-10-31 05:21 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116279332897431653
- 是否有全文：是（post.text）

RT @Gwynne_Shotwell: Robert and I are thrilled that our gift of over 2 million shares of SpaceX stock will be distributed to children’s Tru…

## 2026-10-31 06:03 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116289809354498521
- 是否有全文：是（post.text）

RT @kevin_t_ngo: Diagrams drawn in JavaScript, made with @poteto's /statechart skill. The business of a boba shop

Open source. Made with C…

## 2026-10-31 06:03 北京时间 · 回复 · 赞 51
- 链接：https://x.com/poteto/status/2116289998622486734
- 是否有全文：是（post.text）

@kevin_t_ngo love it!

## 2026-10-31 06:04 北京时间 · 回复 · 赞 24
- 链接：https://x.com/poteto/status/2116290178239340756
- 是否有全文：是（post.text）

@ericjingyang @garrytan @romanugarte_ 💀

## 2026-10-31 06:52 北京时间 · 引用帖 · 赞 2468
- 链接：https://x.com/poteto/status/2116302165702783320
- 是否有全文：是（post.text）

show me the all the cool charts you've made with /statechart! and bugs that you've found using the /create-formal-verification skill

you can install pstack here: https://t.co/SxilBe4Diu https://t.co/tItiUiR1DV

## 2026-10-31 06:55 北京时间 · 回复 · 赞 1169
- 链接：https://x.com/poteto/status/2116303009575748087
- 是否有全文：是（post.text）

@Zen_with_AI i decided to wear contacts today 🫪

## 2026-10-31 06:57 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116303548870963560
- 是否有全文：是（post.text）

RT @sundarpichai: A ‘hello world’ milestone for Project Suncatcher 🚀

After launching our prototype satellite a few weeks ago, we’ve now su…

## 2026-10-31 08:19 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2116324251666100544
- 是否有全文：是（post.text）

@donniecornwell are you making a rocket game? 👀

## 2026-10-31 12:11 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116382474909683828
- 是否有全文：是（post.text）

RT @Aprilzz423: Made mine with /statechart + Colorfigures, then made them walk around ☕

A metro station whose floors fold, a coffee bean f…

## 2026-10-31 12:11 北京时间 · 回复 · 赞 44
- 链接：https://x.com/poteto/status/2116382598713024795
- 是否有全文：是（post.text）

@Aprilzz423 so cool!

## 2026-10-31 14:27 北京时间 · 回复 · 赞 484
- 链接：https://x.com/poteto/status/2116416854193308052
- 是否有全文：是（post.text）

@thsottiaux @ajambrosino https://t.co/D9jQHwGtTJ

## 2026-10-31 15:02 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116425508280045806
- 是否有全文：是（post.text）

RT @kevin_t_ngo: A diagram drawn in JavaScript using @poteto's /statechart skill. The life of one animal cell

Open source. Made with Claud…

## 2026-10-31 22:47 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116542510910849529
- 是否有全文：是（post.text）

RT @DavidKPiano: What is a "statechart"? State machines, but better.

Another hand-written 2-minute read ⬇️ https://t.co/Qfv2dqHKWG

## 2026-11-01 00:47 北京时间 · 回复 · 赞 106
- 链接：https://x.com/poteto/status/2116572784390549654
- 是否有全文：是（post.text）

@petergyang 💀 you can ask it to hide the reason lol and just auto block

## 2026-11-01 01:01 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116576402195747005
- 是否有全文：是（post.text）

RT @kevin_t_ngo: A 3D interactive diagram of Starship's booster catch

Built in three.js with @poteto's /statechart skill. Open source. Mad…

## 2026-11-01 01:02 北京时间 · 回复 · 赞 47
- 链接：https://x.com/poteto/status/2116576535914455117
- 是否有全文：是（post.text）

@kevin_t_ngo i see a @kevin_t_ngo post, i retweet

## 2026-11-01 01:18 北京时间 · 长帖 · 赞 643
- 链接：https://x.com/poteto/status/2116580481236115933
- 是否有全文：是（note_tweet）

more tips:

• routines help your bot be more proactive. you can setup a scheduled one, like “check our issue tracker every morning for new bugs”, or a subscription routine that responds to something happening, like “whenever i get an email from client X, automatically summarize and add their feedback and suggestions to my notion doc”
• routines can be expensive if they fire too often. hourly is the most frequent interval i would recommend for scheduled ones, and for a subscription you should filter the events first
• ask your bot to write code for you to automate tasks! code is much more efficient as it doesn’t require as many tokens as the bot doing the task itself. just ask your bot which parts of your workflows could be turned into scripts and skills instead. and tell it to store the scripts in a private github repo
• if you work on a team plan, share your bot in slack! it’s a great way to share workflows with your colleagues, and to reuse high quality bots your team already maintains
• think like a manager: how do you get bots to do your tasks with the same or even better quality than you can? if you can setup your bots this way, this frees you up to do much more ambitious things

## 2026-11-01 01:35 北京时间 · 回复 · 赞 25
- 链接：https://x.com/poteto/status/2116584749556965580
- 是否有全文：是（post.text）

@brian_d_vaughn welcome back!!

## 2026-11-01 03:01 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116606592032575507
- 是否有全文：是（post.text）

RT @benjitaylor: Stageshow: a skill that helps your agent make better faux UI stills, animations, bento grids, and more. 

npx skills add b…

## 2026-11-01 03:59 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2116621125426008409
- 是否有全文：是（post.text）

RT @chriszeuch: Just used dr eggbot to take a look at all my bots as well as my internal data sync system and it made super important updat…

## 2026-11-01 06:45 北京时间 · 引用帖 · 赞 2393
- 链接：https://x.com/poteto/status/2116662792631746861
- 是否有全文：是（post.text）

this is gonna be really fun! look out for it some time tomorrow 👀 https://t.co/6ccjdW5Vn5

## 2026-11-01 12:51 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2116754884376826068
- 是否有全文：是（post.text）

@terechee @kevin_t_ngo will fix!

## 2026-11-02 05:29 北京时间 · 回复 · 赞 763
- 链接：https://x.com/poteto/status/2117006144195764393
- 是否有全文：是（post.text）

@aidenybai i used pstack 😎

## 2026-11-02 05:35 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2117007585912189139
- 是否有全文：是（post.text）

RT @orcdev: This is so sick!

Zombies attacking Tibo asking for resets 😂 https://t.co/ZWZLLI3CYr

## 2026-11-02 05:36 北京时间 · 回复 · 赞 1087
- 链接：https://x.com/poteto/status/2117007794536890391
- 是否有全文：是（post.text）

@thsottiaux i swear this was not planned: https://t.co/diV7PyPaqv

https://t.co/NVMX4qLiEU

## 2026-11-02 05:37 北京时间 · 回复 · 赞 662
- 链接：https://x.com/poteto/status/2117008219432538217
- 是否有全文：是（post.text）

@MyCrazyIdeal i swear it was not planned lmao

## 2026-11-02 05:45 北京时间 · 回复 · 赞 630
- 链接：https://x.com/poteto/status/2117010079002382679
- 是否有全文：是（post.text）

@dan_zh18 yup, wanted to let everyone play

## 2026-11-02 05:51 北京时间 · 回复 · 赞 113
- 链接：https://x.com/poteto/status/2117011746070356447
- 是否有全文：是（post.text）

@serhiyhvala 🤣

## 2026-11-02 05:52 北京时间 · 回复 · 赞 29
- 链接：https://x.com/poteto/status/2117012002807988592
- 是否有全文：是（post.text）

@itzKashan2912 yep

## 2026-11-02 05:56 北京时间 · 回复 · 赞 91
- 链接：https://x.com/poteto/status/2117012997512261642
- 是否有全文：是（post.text）

@d4m1n now you can play the real game!

## 2026-11-02 07:24 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2117035185426612498
- 是否有全文：是（post.text）

@udiWertheimer https://t.co/FYqiu2AzOs

## 2026-11-02 07:25 北京时间 · 长线程 · 赞 112
- 链接：https://x.com/poteto/status/2117035435889410301
- 线程帖数：4

### 1. 2026-11-02 07:25 北京时间 · https://x.com/poteto/status/2117035435889410301

@jaivin ur minecraft game was my inspo!!

### 2. 2026-11-02 07:57 北京时间 · https://x.com/poteto/status/2117043478140276847

trivia:

• started working on the game as a side project 4 days ago, landing ~1,150 PRs 
• every time i found an issue in the code i asked bot to make a lint rule against it
• used TLA+ heavily to find bugs in the game's various state machines: the story, cutscenes, the game's systems. there are many formal verification skills, one for each major system
• i put context into the filepaths: code that runs every frame or every tick gets a .hot.ts extension, and a lint rule bans allocating in it (no object literals, closures, new, etc.), so the game loop creates almost no garbage and GC doesn't cause stutters
• game engine is mostly custom. three.js draws the 3D scene, but the simulation, post-processing and audio are all ours
• the simulation is fully deterministic, so every run replays exactly from its inputs. when you post a high score, the server replays your whole run to check it isn't cheated
• we generate dynamic og:images for every run based on your final stats, and it's all localized too! the game supports 10 languages
• my favorite feature: the music seamlessly transitions into different music for the various biomes, continuing the previous melody
• no audio files. all the music and sound effects are synthesized live in the browser by a custom Game Boy-style chip (two pulse voices, a wave voice, noise) plus a synthwave layer. the songs are written as text in code
• all the pixel art is code. every sprite is a file drawn with one shared palette and packed into a sprite atlas at build time
• it runs inside an X post, from the 245px card up to full screen. the bar is 60 fps with 500 enemies on a mid-range phone
• the build fails if the first download goes over budget. it's about 124 KB gzipped right now
• bots play the game headless to tune each difficulty against target survival rates
• comments are banned by a lint rule. if code needs explaining, the fix is a better name or a test

### 3. 2026-11-02 08:00 北京时间 · https://x.com/poteto/status/2117044040621584423

cc @DavidKPiano i think u will like these charts

### 4. 2026-11-06 10:23 北京时间 · https://x.com/poteto/status/2118529558945403204

Update 1 coming soon https://t.co/HKidmzjU1r

## 2026-11-02 08:08 北京时间 · 回复 · 赞 92
- 链接：https://x.com/poteto/status/2117046188684017783
- 是否有全文：是（post.text）

@thsottiaux @MyCrazyIdeal https://t.co/lp2l63WzNB

## 2026-11-02 08:12 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2117047084289511445
- 是否有全文：是（post.text）

@easinxarafat it's all versioned and backwards compatible

## 2026-11-02 08:12 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2117047133346189671
- 是否有全文：是（post.text）

@aiSignalDrift never half ass anything

## 2026-11-02 08:15 北京时间 · 回复 · 赞 85
- 链接：https://x.com/poteto/status/2117047942494433327
- 是否有全文：是（post.text）

@k1euu i love megabonk!

## 2026-11-02 08:22 北京时间 · 回复 · 赞 50
- 链接：https://x.com/poteto/status/2117049671185313884
- 是否有全文：是（post.text）

@thdxr try it

## 2026-11-02 08:38 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2117053798275563970
- 是否有全文：是（post.text）

@monday_chen thanks! 🤍

## 2026-11-02 08:56 北京时间 · 回复 · 赞 32
- 链接：https://x.com/poteto/status/2117058123693523286
- 是否有全文：是（post.text）

@SIGKITTEN @bughuntergeek thanks kitten

## 2026-11-02 09:22 北京时间 · 回复 · 赞 16
- 链接：https://x.com/poteto/status/2117064701532389629
- 是否有全文：是（post.text）

@AludaSalia 80% of my time was spent playtesting the game 🤣 then every run i would spam a lot of feedback to my bot which was orchestrating the cursor project. i would say i really only started focusing on it on Fri evening

## 2026-11-02 09:36 北京时间 · 回复 · 赞 51
- 链接：https://x.com/poteto/status/2117068184478179427
- 是否有全文：是（post.text）

@sean_plus_one @aidenybai good idea!

## 2026-11-02 09:37 北京时间 · 回复 · 赞 47
- 链接：https://x.com/poteto/status/2117068631309996120
- 是否有全文：是（post.text）

@zeeg https://t.co/rajZD7fjv0 by @hillelogram

## 2026-11-02 10:04 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2117075390128968097
- 是否有全文：是（post.text）

@dudemanji looking

## 2026-11-02 10:22 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2117079839224332794
- 是否有全文：是（post.text）

@gyboi11111 it's intentional for the story mode, try the real game!

## 2026-11-02 11:07 北京时间 · 回复 · 赞 68
- 链接：https://x.com/poteto/status/2117091176239272138
- 是否有全文：是（post.text）

@GergelyOrosz @martin_casado glad you like it!! 🤍

## 2026-11-02 11:15 北京时间 · 回复 · 赞 10
- 链接：https://x.com/poteto/status/2117093151768998396
- 是否有全文：是（post.text）

@joeneldeasis @dan_zh18 lol sure

## 2026-11-02 12:12 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2117107568569106533
- 是否有全文：是（post.text）

RT @kloss_xyz: Want to vibe code better than almost all of your friends? The exact 5 steps you'll need ↓

1: Install pstack (open source on…

## 2026-11-02 12:38 北京时间 · 回复 · 赞 43
- 链接：https://x.com/poteto/status/2117114143480381917
- 是否有全文：是（post.text）

@Deepusleepy happy for you! keep cooking

## 2026-11-02 13:01 北京时间 · 回复 · 赞 255
- 链接：https://x.com/poteto/status/2117119937907192161
- 是否有全文：是（post.text）

@YxzRainy this was a bug, fixed it :D

## 2026-11-02 13:04 北京时间 · 回复 · 赞 190
- 链接：https://x.com/poteto/status/2117120570076934582
- 是否有全文：是（post.text）

@liujiayi1111 i made a few adjustments and buffed a few things!

## 2026-11-02 13:54 北京时间 · 回复 · 赞 17
- 链接：https://x.com/poteto/status/2117133338519773481
- 是否有全文：是（post.text）

@kevin_t_ngo @liujiayi1111 omggg i LOVE this!!

## 2026-11-02 15:00 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2117149752278298877
- 是否有全文：是（post.text）

@CesarMilagent @k1euu ofc

## 2026-11-02 16:38 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2117174438806643188
- 是否有全文：是（post.text）

@drakefire98 tell me more

## 2026-11-02 17:52 北京时间 · 回复 · 赞 1210
- 链接：https://x.com/poteto/status/2117193090280935895
- 是否有全文：是（post.text）

@thsottiaux &gt; Game so good

thanks https://t.co/6pbSKT3pqy

## 2026-11-02 17:57 北京时间 · 回复 · 赞 180
- 链接：https://x.com/poteto/status/2117194453043831108
- 是否有全文：是（post.text）

@thsottiaux yay

## 2026-11-03 02:03 北京时间 · 回复 · 赞 24
- 链接：https://x.com/poteto/status/2117316684092776632
- 是否有全文：是（post.text）

@pcstyle53 wow good attempt!!

## 2026-11-03 02:39 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2117325623299588480
- 是否有全文：是（post.text）

@pcstyle53 there's one more, you can check the encyclopedia in the pause menu

## 2026-11-03 02:51 北京时间 · 长帖 · 赞 2155
- 链接：https://x.com/poteto/status/2117328786555564192
- 线程帖数：2

### 1. 2026-11-03 02:51 北京时间 · https://x.com/poteto/status/2117328786555564192

wow, almost 100k non-story games have been played since https://t.co/sa18sM28uD launched! the real game is much more fun than the story mode btw

if you like the game and want me to continue adding some content, please let me know your ideas and feedback in the replies 🤍 

since launch i've added 17 new languages, made some balance adjustments so it's more fun while giving a challenge, and am upgrading all the visual effects. i have some ideas on a new gear system too! 

i will also find some time soon to share more details about how i built the game so quickly with lots of polish

### 2. 2026-11-03 02:51 北京时间 · https://x.com/poteto/status/2117328788438851750

play it now

https://t.co/diV7PyPaqv

## 2026-11-03 02:56 北京时间 · 回复 · 赞 13
- 链接：https://x.com/poteto/status/2117330090883453410
- 是否有全文：是（post.text）

@GargEtisha any suggestions on who?

## 2026-11-03 03:21 北京时间 · 回复 · 赞 575
- 链接：https://x.com/poteto/status/2117336320750301670
- 是否有全文：是（post.text）

@Nate_Esparza you can change your life with a post on X

## 2026-11-03 05:15 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2117364946627629275
- 是否有全文：是（post.text）

@ebetica will fix!

## 2026-11-03 05:15 北京时间 · 回复 · 赞 12
- 链接：https://x.com/poteto/status/2117365054731596175
- 是否有全文：是（post.text）

@qwoish coming soon

## 2026-11-03 05:18 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2117365837879554269
- 是否有全文：是（post.text）

RT @runwayml: Runway is now on Cursor

One plugin install gives Cursor everything it needs to build Runway’s API into your app. Describe wh…

## 2026-11-03 08:46 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2117418071128465901
- 是否有全文：是（post.text）

@rachelnabors haha yay!! look out for more content coming soon :D

## 2026-11-03 08:56 北京时间 · 回复 · 赞 137
- 链接：https://x.com/poteto/status/2117420710134263879
- 是否有全文：是（post.text）

@liujiayi1111 wow thanks for the feedback! will fix

## 2026-11-03 10:04 北京时间 · 长帖 · 赞 11211
- 链接：https://x.com/poteto/status/2117437607940681849
- 线程帖数：2

### 1. 2026-11-03 10:04 北京时间 · https://x.com/poteto/status/2117437607940681849

maybe a hot take but i now consider adversarial reviews mostly a waste of tokens. far better to use those tokens on empirical combined with formal verification. i have updated pstack to use the interrogate skill less, and eventually i think i may remove it altogether

i have found very little value with code review in the abstract, agents tend to just get lost in the nitpicks and yagnis

### 2. 2026-11-03 10:34 北京时间 · https://x.com/poteto/status/2117445316043825393

i think you can get into overfitting or "overcooking" a PR by going through multiple rounds of abstract code review from agents. the reviewers likely have 0 context around your goals and intent, and they tend to pick up things that don't matter or steer the authoring agent in the wrong direction. and the author agent is usually too sycophantic and will accept and all feedback without really thinking about whether it makes sense

## 2026-11-03 10:15 北京时间 · 回复 · 赞 103
- 链接：https://x.com/poteto/status/2117440510847803764
- 是否有全文：是（post.text）

@ncfrontiersman yeah, although the issue is the drift between the specs and the code. agents mostly do a good job keeping them in sync but it's not enforced

## 2026-11-03 10:16 北京时间 · 回复 · 赞 113
- 链接：https://x.com/poteto/status/2117440753551204735
- 是否有全文：是（post.text）

@Taran_Sidhu_ both, to clarify i mean just having agents review code without running it empirically or using a deterministic checker like with formal verification

## 2026-11-03 11:06 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2117453342477852824
- 是否有全文：是（post.text）

@uKnowWhoKnowu did not use CI at all. just got my agents to run the checks before merging.

## 2026-11-03 12:18 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2117471441788809635
- 是否有全文：是（post.text）

RT @Aprilzz423: I gathered my little drawings into one place: nine ways to draw how things work. An exploded street, a baggage machine, a c…

## 2026-11-04 03:34 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2117701932358025372
- 是否有全文：是（post.text）

@pcstyle53 there's more coming

## 2026-11-04 06:19 北京时间 · 回复 · 赞 129
- 链接：https://x.com/poteto/status/2117743465501163613
- 是否有全文：是（post.text）

@liujiayi1111 so cool!! i got lots more updates and content coming :D hope you'll enjoy them

## 2026-11-04 08:42 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2117779429107900647
- 是否有全文：是（post.text）

RT @emersonward: Team and I absolutely ripped on this. Designed and built it in 1 week, shipped it in 2. And the crazy part is it's actuall…

## 2026-11-04 11:46 北京时间 · 回复 · 赞 955
- 链接：https://x.com/poteto/status/2117825721221693902
- 是否有全文：是（post.text）

@798145343h it's my potato~ https://t.co/WvHdBTlKQH

## 2026-11-04 16:39 北京时间 · 回复 · 赞 546
- 链接：https://x.com/poteto/status/2117899425733554628
- 是否有全文：是（post.text）

@zeeg you don't need a new ui, you need to figure out how to not be the bottleneck

## 2026-11-05 00:32 北京时间 · 回复 · 赞 33
- 链接：https://x.com/poteto/status/2118018599541706761
- 是否有全文：是（post.text）

@AIresearchic8 @aiDotEngineer https://t.co/XPFFCvCjF9

## 2026-11-05 00:41 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2118020705099067517
- 是否有全文：是（post.text）

RT @michaelnicollsx: Excited to build Starlink Mobile with @Qualcomm !

## 2026-11-05 00:50 北京时间 · 回复 · 赞 387
- 链接：https://x.com/poteto/status/2118023068014752246
- 是否有全文：是（post.text）

@ajambrosino should i add you to https://t.co/diV7PyPaqv

## 2026-11-05 01:00 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2118025706609504662
- 是否有全文：是（post.text）

@SIGKITTEN @ajambrosino working on it!

## 2026-11-05 01:22 北京时间 · 回复 · 赞 26
- 链接：https://x.com/poteto/status/2118031047506210967
- 是否有全文：是（post.text）

@ccrisccris 👀

## 2026-11-05 01:59 北京时间 · 回复 · 赞 107
- 链接：https://x.com/poteto/status/2118040529657291194
- 是否有全文：是（post.text）

@ajambrosino https://t.co/7VmkVcmgwc

## 2026-11-05 02:00 北京时间 · 回复 · 赞 28
- 链接：https://x.com/poteto/status/2118040689342878174
- 是否有全文：是（post.text）

@SIGKITTEN @ajambrosino made you a hacker cat https://t.co/ic6u8rikEG

## 2026-11-05 02:34 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2118049241587409045
- 是否有全文：是（post.text）

RT @yagiznizipli: The web rewrite is working.

On a slow connection, the old X web took more than 22 seconds to show the first post on a pr…

## 2026-11-05 02:49 北京时间 · 线程 · 赞 5996
- 链接：https://x.com/poteto/status/2118053110203707701
- 线程帖数：2

### 1. 2026-11-05 02:49 北京时间 · https://x.com/poteto/status/2118053110203707701

you have 3 weeks left to ship something before gta 6

### 2. 2026-11-05 03:08 北京时间 · https://x.com/poteto/status/2118057708230423033

oops i mean 2 weeks

## 2026-11-05 02:58 北京时间 · 回复 · 赞 61
- 链接：https://x.com/poteto/status/2118055219431109042
- 是否有全文：是（post.text）

@thesobercoder try running /automate-me and make your own fork of poteto-mode!

## 2026-11-05 04:10 北京时间 · 回复 · 赞 287
- 链接：https://x.com/poteto/status/2118073519515025804
- 是否有全文：是（post.text）

@mbriggs @ncfrontiersman try the /statechart skill in pstack - i think it's important to understand the abstract model of your program, so you can check if the agent understands your goal and how the product should work. the skill draws you a diagram based on your TLA+ specs from your user's pov

## 2026-11-05 05:53 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2118099318603485316
- 是否有全文：是（post.text）

@mikeantoldi @liujiayi1111 yep i put my dogs in the game https://t.co/mFx32LcJNK

## 2026-11-05 06:50 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2118113783289987469
- 是否有全文：是（post.text）

@sebastiaanluca yeah i have a new update going live soon that makes the 20min mark just the start of the new end game content

## 2026-11-05 07:50 北京时间 · 回复 · 赞 116
- 链接：https://x.com/poteto/status/2118128821354496190
- 是否有全文：是（post.text）

@ajambrosino @_samirism https://t.co/lipArIX8j2

## 2026-11-05 08:55 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2118145196114546900
- 是否有全文：是（post.text）

@pcstyle53 your wiki is already out of date lol

## 2026-11-05 09:25 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2118152667625292100
- 是否有全文：是（post.text）

@mikepat711 i forgot how to do basic subtraction

## 2026-11-06 02:04 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2118404099851034728
- 是否有全文：是（post.text）

RT @thsottiaux: @ajambrosino Bunch of interesting buttons here: https://t.co/Qe9q3hPcGx

## 2026-11-06 02:52 北京时间 · 长帖 · 赞 2952
- 链接：https://x.com/poteto/status/2118416074601545968
- 线程帖数：2

### 1. 2026-11-06 02:52 北京时间 · https://x.com/poteto/status/2118416074601545968

while i'm quite bullish on formal methods, i think it's worth tempering expectations and doing your own research on it (disclaimer: i am not an expert in it). it cannot guarantee your code is bug free, only that it matches the spec under certain assumptions, and the specs come from what people want, not math. as long as we build software for humans, nothing can prove that your spec is right, only you can judge.

i created the /statechart skill in pstack primarily because it helps make the state machines implicit in your code more obvious and legible to you, so you can shrink the review surface and review the work at a higher level: does it actually match your intent and goal? i used this skill a ton while building my game https://t.co/sa18sM28uD, below you can see the statechart for story mode where i was able to find many bugs with it. 

in that sense, i think model checking (eg TLA+ with TLC) is quite useful for understanding and checking properties of your system e2e, and you don't have to write tons of new verification code for it. the spec isn't your actual code so there's always a risk of drift, but so far i've had good experiences finding actual bugs with it. i tend to pair it with empirical verification (running the code) also to confirm it's real 

other types of formal verification like proving theorems (eg Lean, Dafny), bounded model checking (eg CBMC, Kani) etc have their own tradeoffs. proofs cover every possible input, but only for the properties specified, and it takes a lot more code/work. bounded model checking can run on your actual code, which avoids drift, but it only checks up to a certain number of steps, so it's better at finding bugs than proving there aren't any

so i think in the near-medium term you'll still need to layer your codebase: constraints and guardrails (types, lint rules, api design, refactoring), empirical verification (tests, evals, real usage), and formal verification for the parts that really need it. none of these catch everything on their own, but layered  together, they catch a lot more and shrink what's left for you to review

but also maybe in the limit, the bitter lesson will prevail and flawless code will just be printed out perfectly every time with no bugs. even in that scenario, /statechart still seems very helpful in confirming that the agent understood your intent correctly. give it a try if you haven't already! 

https://t.co/9erGZLOzxO

### 2. 2026-11-06 03:29 北京时间 · https://x.com/poteto/status/2118425409276801121

these are different! i should have named /create-verification-skill haha, but that's the empirical verification skill, the one that teaches agents how to run your app 

the ones in my screenshot are made with /create-formal-verification-skill, which uses formal languages to prove/check certain things about your code

both types work great together!

## 2026-11-06 02:57 北京时间 · 回复 · 赞 17
- 链接：https://x.com/poteto/status/2118417550384255133
- 是否有全文：是（post.text）

@ncfrontiersman yeah exactly

## 2026-11-06 03:05 北京时间 · 回复 · 赞 58
- 链接：https://x.com/poteto/status/2118419507685544058
- 是否有全文：是（post.text）

@mattlam_ in my game, every subsystem has its own formal verification skill and the agents do a good job of keeping it up to date https://t.co/bZ7fpzJWFa

## 2026-11-06 03:26 北京时间 · 回复 · 赞 13
- 链接：https://x.com/poteto/status/2118424719355748702
- 是否有全文：是（post.text）

@TheBalkanHacker great quote

## 2026-11-06 05:57 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2118462789035717111
- 是否有全文：是（post.text）

RT @cursor_ai: You can now build live apps in Cursor and share them with a link.

Agents have made it easier to write code, but most apps n…

## 2026-11-06 06:31 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2118471222556340366
- 是否有全文：是（post.text）

RT @rauchg: SpaceXSI 🤝 Vercel
Grok and Cursor can now build, deploy, and scale
https://t.co/DSlgyVqzWA

## 2026-11-06 09:40 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2118518786043285710
- 是否有全文：是（post.text）

@theaidesk_ @SI5NAL 🥀🥀🥀

## 2026-11-06 09:47 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2118520737099399520
- 是否有全文：是（post.text）

@mlkirk12 its not?

## 2026-11-06 09:49 北京时间 · 回复 · 赞 136
- 链接：https://x.com/poteto/status/2118521042142736726
- 是否有全文：是（post.text）

@zachlloydtweets nice! totally agreed that evals are the way to make progress on improving your setup

## 2026-11-06 09:50 北京时间 · 回复 · 赞 62
- 链接：https://x.com/poteto/status/2118521374105051360
- 是否有全文：是（post.text）

@zachlloydtweets would be curious what the cost vs quality tradeoff is if you instead have the control be an agent with empirical/formal verification skills/tools

## 2026-11-06 10:13 北京时间 · 回复 · 赞 28
- 链接：https://x.com/poteto/status/2118527242108334113
- 是否有全文：是（post.text）

@pcstyle53 update 1 coming very soon!!!

## 2026-11-06 10:23 北京时间 · 回复 · 赞 115
- 链接：https://x.com/poteto/status/2118529668253118857
- 是否有全文：是（post.text）

@pcstyle53 https://t.co/zpqVK0pdrj

## 2026-11-06 10:30 北京时间 · 回复 · 赞 35
- 链接：https://x.com/poteto/status/2118531365914521622
- 是否有全文：是（post.text）

@zachlloydtweets try these 2 to create the skill(s) first, then have the control use them:

• https://t.co/RFg4uBejM0
• https://t.co/p7BexASdZJ

## 2026-11-06 10:31 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2118531739643793783
- 是否有全文：是（post.text）

@ncfrontiersman that's the part of the game i'm most proud of!

## 2026-11-06 10:39 北京时间 · 回复 · 赞 80
- 链接：https://x.com/poteto/status/2118533678167126314
- 是否有全文：是（post.text）

@copyconstruct would love to hear what kind of verification process you've setup!

## 2026-11-06 10:43 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2118534679360135401
- 是否有全文：是（post.text）

@pcstyle53 oh really? hmm let me see

## 2026-11-06 11:06 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2118540466539118700
- 是否有全文：是（post.text）

RT @copyconstruct: @poteto A mix of the techniques shown here, in short.

This has been my dream for nearly a decade now, and with agents I…

## 2026-11-06 11:20 北京时间 · 回复 · 赞 72
- 链接：https://x.com/poteto/status/2118544096709263753
- 是否有全文：是（post.text）

@thdxr yoink

## 2026-11-06 12:54 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2118567712452382806
- 是否有全文：是（post.text）

@_musecase @pcstyle53 lol true, will fix

## 2026-11-06 15:54 北京时间 · 线程 · 赞 8181
- 链接：https://x.com/poteto/status/2118613050462728659
- 线程帖数：2

### 1. 2026-11-06 15:54 北京时间 · https://x.com/poteto/status/2118613050462728659

hot take: you don't need a software factory, and i don't love the term. it's just marketing

all you need is good software engineering and investing your tokens in the right places. the more deterministic the better (and token efficient) https://t.co/k2Mm4Jl106 https://t.co/MYZZHfulQt

### 2. 2026-11-07 00:45 北京时间 · https://x.com/poteto/status/2118746525811753061

@GeoffreyHuntley @anthonyivn i like to think of skills as just saved prompts but yeah i know what you mean. the next models will continue to absorb what you need to specify in skills so over time i expect them to become very brief and just state some workflow preferences

## 2026-11-06 16:04 北京时间 · 回复 · 赞 138
- 链接：https://x.com/poteto/status/2118615601019265100
- 是否有全文：是（post.text）

@jamonholmgren @aphumphreys i dont know what a factory is atp lol, it's like web 2.0 but for agents

## 2026-11-06 16:07 北京时间 · 回复 · 赞 79
- 链接：https://x.com/poteto/status/2118616359190040959
- 是否有全文：是（post.text）

@theo team is on it!

## 2026-11-07 00:56 北京时间 · 回复 · 赞 64
- 链接：https://x.com/poteto/status/2118749358204367176
- 是否有全文：是（post.text）

@loccoai its web3 for agents

## 2026-11-07 06:59 北京时间 · 回复 · 赞 242
- 链接：https://x.com/poteto/status/2118840604566442136
- 是否有全文：是（post.text）

@EnoReyes i am automerging thousands of PRs already, no centralized factory needed

## 2026-11-07 07:41 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2118851390294708654
- 是否有全文：是（post.text）

@thenanyu @EnoReyes definitely an outlier, but there’s a growing amount of engs here like @jacobgold @alexeykozy also shipping thousands of PRs a month. i think cursor projects have had a lot to do with it

## 2026-11-07 11:26 北京时间 · 长帖 · 赞 8
- 链接：https://x.com/poteto/status/2118907880082690474
- 线程帖数：2

### 1. 2026-11-07 11:26 北京时间 · https://x.com/poteto/status/2118907880082690474

you can call it a factory, i call that an automation that runs on a trigger or schedule. we’ve had that in cursor since the beginning of this year, along with cloud agents, it’s a great building block but expensive if your solution is to just throw more and more agents at the problem

we do have automations that take in feedback and triage/repro/fix them of course, but we don’t call it a factory

### 2. 2026-11-07 12:09 北京时间 · https://x.com/poteto/status/2118918782924308716

is this supposed to be some kind of dunk? 🤣 i don’t think you have actually read what i said. if the solution to high stakes projects is throwing more agents at the problem, that’s larping

do you not believe that determinism and runtime/formal verification gives you stronger guarantees than just agents?

## 2026-11-07 11:35 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2118910281132978620
- 是否有全文：是（post.text）

@EnoReyes btw how do you define strict set of validation guidelines? what i see in your graphic is mostly agent driven, what does it cost to run a factory like this?

do you not consider determinism and runtime/formal verification stronger guarantees than agents?

## 2026-11-07 13:59 北京时间 · 回复 · 赞 1364
- 链接：https://x.com/poteto/status/2118946390638514181
- 是否有全文：是（post.text）

@thsottiaux where’s my guest appearance?

## 2026-11-07 14:45 北京时间 · 回复 · 赞 40
- 链接：https://x.com/poteto/status/2118958099751137391
- 是否有全文：是（post.text）

@EdGao326 looking

## 2026-11-07 14:49 北京时间 · 回复 · 赞 1615
- 链接：https://x.com/poteto/status/2118959023643148452
- 是否有全文：是（post.text）

@luojiuyue 看到大家在玩我的游戏, 我很开心！

## 2026-11-07 14:59 北京时间 · 回复 · 赞 19
- 链接：https://x.com/poteto/status/2118961467517263931
- 是否有全文：是（post.text）

@GeoffreyHuntley @thsottiaux @erd0xbc should've used pstack

## 2026-11-07 15:07 北京时间 · 回复 · 赞 143
- 链接：https://x.com/poteto/status/2118963569450704970
- 是否有全文：是（post.text）

@tspy @luojiuyue 我只是一个小土豆，没什么权力～

## 2026-11-07 16:54 北京时间 · 回复 · 赞 44
- 链接：https://x.com/poteto/status/2118990467648086141
- 是否有全文：是（post.text）

@BystAnd3rs @luojiuyue 第一次大更新刚上线啦，还有更多在路上哦～

## 2026-11-07 17:01 北京时间 · 回复 · 赞 61
- 链接：https://x.com/poteto/status/2118992103690875271
- 是否有全文：是（post.text）

@shawmakesmagic ooh neat thanks for sharing

## 2026-11-08 14:18 北京时间 · 长帖 · 赞 107
- 链接：https://x.com/poteto/status/2119313623155888626
- 是否有全文：是（note_tweet）

distilled into a prompt:

https://t.co/sa18sM28uD's music is synthesized live in an AudioWorklet. The chip is a Game Boy-style synth with two pulse voices, a 4-bit wave voice, a noise voice and two sound-effect voices, over a stereo synthwave bed: bass, pad, drums, sidechain ducking, ping-pong delay and reverb. The main thread turns game events into music and sound cues and posts them to the worklet, which renders every sample.

Melodies are written by hand as step-sequenced pattern lines, one token per step, played in an order list. Pulse 1 sings the lead. Pulse 2 plays the arp, a chord cycled at 60 Hz, such as C4:47 for C, E and G. The wave voice plays the counter-melody, and the bed carries the bass line and pad chords. Every song runs at 128 BPM, and the biome songs and the first boss song are versions of one main theme. Intensity brings the melody in by layers, with the lead entering at 0.5 and the counter at 0.85. Nothing generates or transposes notes at runtime.

Music plays on two decks. A plain song change is a two-bar crossfade that starts on a bar line. During a run, a DJ mixes songs like a live set. It holds each song for at least sixteen bars, starts a mix only on an eight-bar phrase, and overlaps the decks for four bars. Each song is split into stems (lead, arp, counter, bass, pad), and the stems trade decks on the swap bar. The DJ picks the mix by how closely the two songs match. Two versions of the same theme blend, layering both songs' lead, arp and pad while the bass and counter swap. Songs that share a bar grid duet, with both leads playing across the overlap while the backing changes songs. Any other pair gets a melody mix, which keeps the outgoing lead singing over the incoming backing. The lift and peak tracks are DJ takes. Each keeps its own lead, and its backing is rebuilt to match the current biome's version of the theme.

## 2026-11-08 15:01 北京时间 · 回复 · 赞 31
- 链接：https://x.com/poteto/status/2119324358216970529
- 是否有全文：是（post.text）

@_milanray_ @theo nice work!

## 2026-11-09 04:02 北京时间 · 长线程 · 赞 4965
- 链接：https://x.com/poteto/status/2119521036660314339
- 线程帖数：6

### 1. 2026-11-09 04:02 北京时间 · https://x.com/poteto/status/2119521036660314339

try this next “use /create-formal-verification-skill to model these state machines, one skill per subsystem. and use /statechart to visualize my most important user flows”

both skills are in pstack

https://t.co/SxilBe4Diu https://t.co/4arc9DYbjl

### 2. 2026-11-09 09:37 北京时间 · https://x.com/poteto/status/2119605348751548684

i think it will be interesting to see how the programming language & runtime community evolves over the next few years. i expect that we will see a renaissance in PL research and practitioners and perhaps someone will invent a language that would offer much more guarantees

in that world i don't think you need a fat harness. if we had this sufficiently smart lang, you would probably be able to write and hillclimb on "bug free"* apps assuming the specification matches your intent, even with the current state of models today

* something can still go wrong somewhere in the stack even if the application code is flawless

### 3. 2026-11-09 09:40 北京时间 · https://x.com/poteto/status/2119606119559782488

that will create a new skill for you, eg /verify-notifications. that skill will contain a formal spec of your notifications system, stating what properties must hold true, then it will do model checking against various possible states to confirm that it's always true

/statechart helps you visualize this state machine from your user's pov, so you can confirm that it's actually the right flow

### 4. 2026-11-09 09:42 北京时间 · https://x.com/poteto/status/2119606538054840602

where i've found this the most useful is when i'm trying to validate some end to end part of my app. for example, user notifications across multiple clients like desktop, iOS, android and making sure you don't duplicate notifications and mark them as read correctly

you can certainly do this upfront or also after the fact

### 5. 2026-11-09 09:44 北京时间 · https://x.com/poteto/status/2119606923700117568

@dkfiander i did add it to /setup-pstack but you can also run it independently

### 6. 2026-11-10 16:00 北京时间 · https://x.com/poteto/status/2120064145227981302

@ndh4hy they're all helpful in various situations! all of these have disable-model-invocation: true in the frontmatter too so they're not loaded by default. you can pick and choose when to use them, /poteto-help has more info

## 2026-11-09 04:06 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2119521857997246890
- 是否有全文：是（post.text）

@aaroncortes05 it should work with any model! just point your agent to this repo 

https://t.co/SxilBe4Diu

## 2026-11-09 04:08 北京时间 · 回复 · 赞 23
- 链接：https://x.com/poteto/status/2119522528842649949
- 是否有全文：是（post.text）

@spcxGOD we are working on it 

https://t.co/WSCcKFP758

## 2026-11-09 04:11 北京时间 · 回复 · 赞 38
- 链接：https://x.com/poteto/status/2119523322757325117
- 是否有全文：是（post.text）

@TheRealAdilP the formal one uses formal verification languages to model your systems and check it. the regular one teaches your agent how to run and debug your app. 

both work great together!

## 2026-11-09 04:12 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2119523374200500615
- 是否有全文：是（post.text）

@rainwaterJay https://t.co/DWX6wCXZ9M

## 2026-11-09 04:12 北京时间 · 回复 · 赞 52
- 链接：https://x.com/poteto/status/2119523566886785274
- 是否有全文：是（post.text）

@HimanshuRawal05 yup it’s being worked on! 

https://t.co/GdKa4IGUPj

## 2026-11-09 05:55 北京时间 · 回复 · 赞 1713
- 链接：https://x.com/poteto/status/2119549361323639139
- 是否有全文：是（post.text）

@maid_crypto lol where did you get this from? i’ve been writing code since i was in high school

## 2026-11-09 06:12 北京时间 · 回复 · 赞 49
- 链接：https://x.com/poteto/status/2119553608081719316
- 是否有全文：是（post.text）

@ajambrosino @maid_crypto can't let our friend @grok think this is real 💀

## 2026-11-09 07:04 北京时间 · 回复 · 赞 132
- 链接：https://x.com/poteto/status/2119566727310901670
- 是否有全文：是（post.text）

@maid_crypto don’t worry about it!

## 2026-11-09 07:15 北京时间 · 回复 · 赞 16
- 链接：https://x.com/poteto/status/2119569442908803536
- 是否有全文：是（post.text）

@thecsguy nice!

## 2026-11-09 09:43 北京时间 · 回复 · 赞 2
- 链接：https://x.com/poteto/status/2119606681743339774
- 是否有全文：是（post.text）

@YuriKushch yea it's just another tool to add to the toolbox

## 2026-11-09 09:43 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2119606813767385164
- 是否有全文：是（post.text）

@bckth34d that's what /statechart is for, it lets you visually verify that it's correct since only you know what your product is supposed to do

## 2026-11-09 09:45 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2119607350453776677
- 是否有全文：是（post.text）

@ASaltyVet we are working on the usage issue! i think these deterministic checks actually help you save on tokens in the long run, as the checks are done through code rather than through the agent. it's a one time token cost to create the skill

## 2026-11-09 09:48 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2119608110709198875
- 是否有全文：是（post.text）

@0xDataWolf yep! you can also try /poteto-help and ask questions about what skills might be helpful

## 2026-11-09 12:14 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2119644677276352758
- 是否有全文：是（post.text）

RT @mdamore9: We hear all your feedback, especially on usage limits and model routing and will be improving things overnight. Over the comi…

## 2026-11-09 13:48 北京时间 · 回复 · 赞 42
- 链接：https://x.com/poteto/status/2119668423617851876
- 是否有全文：是（post.text）

@ezyang great thread!

## 2026-11-10 00:02 北京时间 · 线程 · 赞 85
- 链接：https://x.com/poteto/status/2119823057800052804
- 线程帖数：2

### 1. 2026-11-10 00:02 北京时间 · https://x.com/poteto/status/2119823057800052804

@ccheever very cool! not sure how i feel about the indentation based syntax, but i do like everything else! will be checking it out

### 2. 2026-11-10 01:06 北京时间 · https://x.com/poteto/status/2119839103521059191

@ccheever true, would love to learn more about the choice though! blog post coming soon?

## 2026-11-10 00:08 北京时间 · 长线程 · 赞 10239
- 链接：https://x.com/poteto/status/2119824409087348984
- 线程帖数：4

### 1. 2026-11-10 00:08 北京时间 · https://x.com/poteto/status/2119824409087348984

we are entering a renaissance in programming language and runtime research, and a golden age of software testing and verification

it’s time to rewrite all software

### 2. 2026-11-10 00:15 北京时间 · https://x.com/poteto/status/2119826122464772109

@caiopizzol90 in new languages that will be invented soon

### 3. 2026-11-10 00:24 北京时间 · https://x.com/poteto/status/2119828543588983167

@jkup 👀

### 4. 2026-11-11 02:38 北京时间 · https://x.com/poteto/status/2120224546108375484

@sigaev maybe i have

## 2026-11-10 00:19 北京时间 · 回复 · 赞 22
- 链接：https://x.com/poteto/status/2119827130829906095
- 是否有全文：是（post.text）

@yminsky @JulesJacobs5 thanks for sharing!

## 2026-11-10 00:24 北京时间 · 长帖 · 赞 212
- 链接：https://x.com/poteto/status/2119828459728121925
- 是否有全文：是（note_tweet）

i think of it more as the evolution of software engineering, so personally i haven’t felt the need to use this term. i don’t disagree that the term can be a useful shorthand. but yeah i do think people make it sound more fancy than it actually is

hoping to demystify at my AIE talk this week!

## 2026-11-10 03:14 北京时间 · 回复 · 赞 43
- 链接：https://x.com/poteto/status/2119871171307180185
- 是否有全文：是（post.text）

@threepointone 👋

## 2026-11-10 03:32 北京时间 · 引用帖 · 赞 3635
- 链接：https://x.com/poteto/status/2119875790485741964
- 是否有全文：是（post.text）

reset rolling out! https://t.co/9qREQgV1wm

## 2026-11-10 04:04 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2119883956682432657
- 是否有全文：是（post.text）

RT @cursor_ai: Claude Fable 5.2 is now available in Cursor!

At max effort, it's the top model on CursorBench at 60%.

Fable 5.2 scores 56.…

## 2026-11-10 06:29 北京时间 · 回复 · 赞 92
- 链接：https://x.com/poteto/status/2119920237948858842
- 是否有全文：是（post.text）

@re_skob you win

## 2026-11-10 06:35 北京时间 · 线程 · 赞 546
- 链接：https://x.com/poteto/status/2119921913778905442
- 线程帖数：2

### 1. 2026-11-10 06:35 北京时间 · https://x.com/poteto/status/2119921913778905442

@Aluminumwraith i hear you! that was a poor product decision however, nothing to do with the code

### 2. 2026-11-10 07:12 北京时间 · https://x.com/poteto/status/2119931090232315928

@Aluminumwraith we can't always reply to every question, but we're definitely listening to feedback! i don't know the answer to your sub question off the top of my head but let me research and dm you

https://t.co/oKdmgcLUzW

## 2026-11-10 06:39 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2119922734553800878
- 是否有全文：是（post.text）

RT @ccheever: I want to share a preview of something I've been working on called Exact. It's a new Agent Native app framework written in Ru…

## 2026-11-10 09:25 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2119964752902541564
- 是否有全文：是（post.text）

@whichsteveyp yeah 100% agree, dm me your feedback!

## 2026-11-11 00:55 北京时间 · 回复 · 赞 3
- 链接：https://x.com/poteto/status/2120198672340361365
- 是否有全文：是（post.text）

@simeonGriggs will fix! seems like it think it’s a cc

## 2026-11-11 00:58 北京时间 · 回复 · 赞 73
- 链接：https://x.com/poteto/status/2120199352727785877
- 是否有全文：是（post.text）

@jkup yup

## 2026-11-11 02:37 北京时间 · 回复 · 赞 97
- 链接：https://x.com/poteto/status/2120224310724051159
- 是否有全文：是（post.text）

@jkup it will happen again

## 2026-11-11 02:40 北京时间 · 长线程 · 赞 4496
- 链接：https://x.com/poteto/status/2120225063060513064
- 线程帖数：3

### 1. 2026-11-11 02:40 北京时间 · https://x.com/poteto/status/2120225063060513064

poteto

### 2. 2026-11-11 04:16 北京时间 · https://x.com/poteto/status/2120249280615371089

@SIGKITTEN @artale93 kitten

### 3. 2026-11-11 04:17 北京时间 · https://x.com/poteto/status/2120249501864865913

@MariaMartinsPT ooo i wanna eat dis

## 2026-11-11 03:08 北京时间 · 线程 · 赞 3394
- 链接：https://x.com/poteto/status/2120232138603975020
- 线程帖数：2

### 1. 2026-11-11 03:08 北京时间 · https://x.com/poteto/status/2120232138603975020

it's quite a good model, give it a try! https://t.co/lKhJwrqfZu

### 2. 2026-11-11 03:58 北京时间 · https://x.com/poteto/status/2120244679124136233

@OfficialLoganK very nice work, congrats to the team on the launch!

## 2026-11-11 04:44 北京时间 · 回复 · 赞 2617
- 链接：https://x.com/poteto/status/2120256415185199411
- 是否有全文：是（post.text）

@unusual_whales have they tried rewriting it in rust

## 2026-11-11 07:06 北京时间 · 回复 · 赞 152
- 链接：https://x.com/poteto/status/2120292096628429074
- 是否有全文：是（post.text）

@m4lkxx https://t.co/9MgokPCik7

## 2026-11-11 07:08 北京时间 · 回复 · 赞 8
- 链接：https://x.com/poteto/status/2120292438619329010
- 是否有全文：是（post.text）

@shimabu_it @cu30rry_ wow is it going to be on youtube?

## 2026-11-11 07:25 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2120296928684781633
- 是否有全文：是（post.text）

RT @cursor_ai: Your agents can now coordinate with your teammates’ agents.

Projects has been rebuilt for multiplayer: every teammate and t…

## 2026-11-11 09:10 北京时间 · 回复 · 赞 280
- 链接：https://x.com/poteto/status/2120323171077554189
- 是否有全文：是（post.text）

@petergyang im always locked in

## 2026-11-11 09:52 北京时间 · 回复 · 赞 61
- 链接：https://x.com/poteto/status/2120333909674414106
- 是否有全文：是（post.text）

@KINGiTAJ you can use both! I mainly use projects for coding work

## 2026-11-11 12:37 北京时间 · 回复 · 赞 316
- 链接：https://x.com/poteto/status/2120375285724123578
- 是否有全文：是（post.text）

@robinebers it’s opt in for a reason! for me the speed gains come from parallelizing. while a single chat may take longer because of verification, I have to handhold it less, and so I can run multiple large projects simultaneously

## 2026-11-12 01:55 北京时间 · 长线程 · 赞 3328
- 链接：https://x.com/poteto/status/2120576177169637429
- 线程帖数：3

### 1. 2026-11-12 01:55 北京时间 · https://x.com/poteto/status/2120576177169637429

about to crocs mog @alexandr_wang at my AIE talk https://t.co/me4YoqCFLR

### 2. 2026-11-12 04:32 北京时间 · https://x.com/poteto/status/2120615648619577368

@whichsteveyp @alexandr_wang grocs

### 3. 2026-11-12 07:37 北京时间 · https://x.com/poteto/status/2120662276613324865

@jpbjello @alexandr_wang bruh 💀

## 2026-11-12 02:00 北京时间 · 帖子 · 赞 1216
- 链接：https://x.com/poteto/status/2120577296277119129
- 是否有全文：是（post.text）

going live in 10mins!

https://t.co/KZsqBEvu7l

## 2026-11-12 07:28 北京时间 · 长线程 · 赞 2851
- 链接：https://x.com/poteto/status/2120659959465783553
- 线程帖数：3

### 1. 2026-11-12 07:28 北京时间 · https://x.com/poteto/status/2120659959465783553

1.0 https://t.co/vF5BosyIYn

### 2. 2026-11-12 09:40 北京时间 · https://x.com/poteto/status/2120693062095831540

@SIGKITTEN thanks kitten~

### 3. 2026-11-12 09:43 北京时间 · https://x.com/poteto/status/2120693963950887237

@ajambrosino @SIGKITTEN not the leather jacket 💀💀💀

## 2026-11-12 07:33 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2120661111452397828
- 是否有全文：是（post.text）

RT @trq212: Swyx gave me the “closing keynote” of AIE code, aka everyone is tired or flying out

so if you’re not one of those please come…

## 2026-11-12 09:59 北京时间 · 回复 · 赞 9
- 链接：https://x.com/poteto/status/2120697993666211880
- 是否有全文：是（post.text）

@ajambrosino @SIGKITTEN i just ftp in and edit live and save now

## 2026-11-12 12:18 北京时间 · 回复 · 赞 385
- 链接：https://x.com/poteto/status/2120732891571458379
- 是否有全文：是（post.text）

@theo i mainly use it for reviews lol, it’s pretty good at reviewing code

## 2026-11-12 14:35 北京时间 · 回复 · 赞 133
- 链接：https://x.com/poteto/status/2120767454121283620
- 是否有全文：是（post.text）

@vela_gao 🤍🤍🤍

## 2026-11-12 14:51 北京时间 · 回复 · 赞 42
- 链接：https://x.com/poteto/status/2120771353322364934
- 是否有全文：是（post.text）

@kentcdodds @swyx @aiDotEngineer +10000000000

## 2026-11-13 02:13 北京时间 · 回复 · 赞 69
- 链接：https://x.com/poteto/status/2120943081038188969
- 是否有全文：是（post.text）

@mattpocockuk legendary

## 2026-11-13 04:14 北京时间 · 回复 · 赞 839
- 链接：https://x.com/poteto/status/2120973594025201852
- 是否有全文：是（post.text）

@ForwardEditor poteto

## 2026-11-13 04:38 北京时间 · 回复 · 赞 42
- 链接：https://x.com/poteto/status/2120979485654937798
- 是否有全文：是（post.text）

@ForwardEditor ポテト

## 2026-11-13 07:26 北京时间 · 回复 · 赞 558
- 链接：https://x.com/poteto/status/2121021824842727593
- 是否有全文：是（post.text）

@RespectfulMemes true

## 2026-11-13 13:40 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2121115992353091815
- 是否有全文：是（post.text）

@tejashaveridev I basically just helicopter between projects (have around 30), usually through my bots and a lot of /bro and /ketchup

## 2026-11-13 14:16 北京时间 · 回复 · 赞 105
- 链接：https://x.com/poteto/status/2121124921137074336
- 是否有全文：是（post.text）

@hellogabbo @aiDotEngineer @altryne @osanseviero @EvanOtero @vamsibatchuk @ericavaneee @nafisazizir 🤍

## 2026-11-14 03:25 北京时间 · 引用帖 · 赞 1177
- 链接：https://x.com/poteto/status/2121323671587606654
- 是否有全文：是（post.text）

bring your bot to meetings! 

it's a great way to let them gather their own context, making your bots smarter. or if you're about to board your flight without Starlink, your bot can still attend on your behalf and take notes

to get started, just ask your bot! https://t.co/NZrG52bOTH

## 2026-11-14 09:38 北京时间 · 引用帖 · 赞 9933
- 链接：https://x.com/poteto/status/2121417335055831368
- 是否有全文：是（post.text）

i learnt this lesson this year. it's helped me follow through on my ideas and not get stuck overthinking it

don't ask if you should do the thing. do it, then come back with a demo or something tangible

you can just do things https://t.co/u8HmafK1SB

## 2026-11-14 11:07 北京时间 · 线程 · 赞 1231
- 链接：https://x.com/poteto/status/2121439814277062685
- 线程帖数：2

### 1. 2026-11-14 11:07 北京时间 · https://x.com/poteto/status/2121439814277062685

come hang out with us! https://t.co/l0QbluYVhK

### 2. 2026-11-14 12:54 北京时间 · https://x.com/poteto/status/2121466726265282882

laptop mogging @mattyp

## 2026-11-14 23:37 北京时间 · 回复 · 赞 0
- 链接：https://x.com/poteto/status/2121628535186231533
- 是否有全文：是（post.text）

@ShashiKusuma very cool!

## 2026-11-15 00:49 北京时间 · 长帖 · 赞 5373
- 链接：https://x.com/poteto/status/2121646643124809848
- 线程帖数：2

### 1. 2026-11-15 00:49 北京时间 · https://x.com/poteto/status/2121646643124809848

quick fixes considered harmful: you might be making your agents write worse code when you ask for the smallest or quickest possible change

what seems like a harmless bandaid may lead to that pattern being copied by the next agent. before you know it that pattern has spread everywhere

we used to write bandaid fixes by hand because we rarely had the time to do the right thing. agents change this calculus. sometimes you want it to fix the root cause instead even if it’s more invasive

### 2. 2026-11-15 01:21 北京时间 · https://x.com/poteto/status/2121654756330610951

@harris_p10 exactly!

## 2026-11-15 01:45 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2121660711361486965
- 是否有全文：是（post.text）

RT @dexhorthy: a few days ago we published the "No AI Slop Manifesto" at @aiDotEngineer Code Summit in SF, written in collaboration with ma…

## 2026-11-15 01:46 北京时间 · 回复 · 赞 29
- 链接：https://x.com/poteto/status/2121661123510567014
- 是否有全文：是（post.text）

@SilasYeem hehe

## 2026-11-15 02:32 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2121672513524814311
- 是否有全文：是（post.text）

RT @aiDotEngineer: taking day 1 view count predictions for the @poteto talk launching in 30 mins

https://t.co/UbXuS2cTXj

hit the bell etc…

## 2026-11-15 04:31 北京时间 · 回复 · 赞 87
- 链接：https://x.com/poteto/status/2121702548667265295
- 是否有全文：是（post.text）

@aiDotEngineer 67

## 2026-11-15 05:29 北京时间 · 回复 · 赞 654
- 链接：https://x.com/poteto/status/2121717123265577072
- 是否有全文：是（post.text）

@SpaceX wow!

## 2026-11-15 05:51 北京时间 · 线程 · 赞 46
- 链接：https://x.com/poteto/status/2121722706429411739
- 线程帖数：2

### 1. 2026-11-15 05:51 北京时间 · https://x.com/poteto/status/2121722706429411739

@jacobmparis cc @jaismith

### 2. 2026-11-15 10:24 北京时间 · https://x.com/poteto/status/2121791390673973589

@jaismith @jacobmparis 🐐

## 2026-11-15 07:04 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2121741149140562131
- 是否有全文：是（post.text）

RT @SpaceX: Mechazilla catches Starship! Congratulations to the entire SpaceX team on this incredible achievement! https://t.co/YJzmGUZb2B

## 2026-11-15 12:25 北京时间 · 回复 · 赞 436
- 链接：https://x.com/poteto/status/2121821856068141377
- 是否有全文：是（post.text）

@swyx poteto

## 2026-11-16 02:06 北京时间 · 回复 · 赞 1261
- 链接：https://x.com/poteto/status/2122028538937397472
- 是否有全文：是（post.text）

@StephanieLEE_30 poteto

## 2026-11-16 04:42 北京时间 · 引用帖 · 赞 2478
- 链接：https://x.com/poteto/status/2122067662373269960
- 是否有全文：是（post.text）

interesting how well this post aged

what are your predictions 1 year from now? https://t.co/WrU1i18HcX

## 2026-11-16 09:09 北京时间 · 回复 · 赞 91
- 链接：https://x.com/poteto/status/2122134938824884451
- 是否有全文：是（post.text）

@felixrieseberg love these!

## 2026-11-16 09:14 北京时间 · 回复 · 赞 37
- 链接：https://x.com/poteto/status/2122136248160747914
- 是否有全文：是（post.text）

@mattyp @grok @cursor_ai @UnrealEngine sad i missed this!

## 2026-11-16 10:37 北京时间 · 回复 · 赞 17
- 链接：https://x.com/poteto/status/2122157129092239363
- 是否有全文：是（post.text）

@nichochar @dexhorthy where did i say that?

## 2026-11-16 11:53 北京时间 · 回复 · 赞 205
- 链接：https://x.com/poteto/status/2122176289440502016
- 是否有全文：是（post.text）

@DominikTornow yup! i didn't have enough time in my AIE talk (only 18 mins) but i also shared similar thoughts here

https://t.co/YYU98XKVmW

## 2026-11-17 00:24 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2122365192059428997
- 是否有全文：是（post.text）

RT @mattpocockuk: .@poteto's talk at AIE Code is excellent.

If I had to pick one still from that felt genuinely original, it would be this…

## 2026-11-17 00:36 北京时间 · 回复 · 赞 74
- 链接：https://x.com/poteto/status/2122368248385859699
- 是否有全文：是（post.text）

@industryiq yep! and xero too

## 2026-11-17 07:05 北京时间 · 帖子 · 赞 3181
- 链接：https://x.com/poteto/status/2122466044715642995
- 是否有全文：是（post.text）

the thrill of starting a new compiler project is absurd

## 2026-11-17 07:07 北京时间 · 回复 · 赞 95
- 链接：https://x.com/poteto/status/2122466726822674535
- 是否有全文：是（post.text）

@handotdev true

## 2026-11-17 08:43 北京时间 · 回复 · 赞 114
- 链接：https://x.com/poteto/status/2122490679121297782
- 是否有全文：是（post.text）

@thecsguy it’s called absurd :)

## 2026-11-17 09:01 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2122495388959810042
- 是否有全文：是（post.text）

RT @Keleesssss: If you wanted to spend your Friday evening reading about Bouba and Kiki software, I present to you
https://t.co/eJbshR52Kr

## 2026-11-17 09:11 北京时间 · 回复 · 赞 214
- 链接：https://x.com/poteto/status/2122497850898801132
- 是否有全文：是（post.text）

@willcb agree

## 2026-11-17 10:44 北京时间 · 回复 · 赞 66
- 链接：https://x.com/poteto/status/2122521351617753411
- 是否有全文：是（post.text）

@LSourcecoder will fix

## 2026-11-17 11:59 北京时间 · 回复 · 赞 291
- 链接：https://x.com/poteto/status/2122540032787620064
- 是否有全文：是（post.text）

@mattpocockuk opus 4.5 feels like an eternity ago. incredible how far things have progressed in just a year

## 2026-11-17 23:46 北京时间 · 回复 · 赞 140
- 链接：https://x.com/poteto/status/2122718075032400281
- 是否有全文：是（post.text）

@quxiaoyin nice

## 2026-11-18 01:09 北京时间 · 回复 · 赞 441
- 链接：https://x.com/poteto/status/2122738914079465895
- 是否有全文：是（post.text）

@jpschroeder i think it will take time for people to catch up with this (and why i try to cater my content towards people a couple months behind), but definitely directionally agreed

## 2026-11-18 01:35 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2122745512172609602
- 是否有全文：是（post.text）

@rachelnabors hahaha I have another update coming later today (i hope)

## 2026-11-18 03:56 北京时间 · 回复 · 赞 504
- 链接：https://x.com/poteto/status/2122780927466287345
- 是否有全文：是（post.text）

@ChrisVolkernick team is working on it! in the meantime try dr eggbot and ask it to help you optimize your usage

https://t.co/AZIdKxbgFS

## 2026-11-18 04:05 北京时间 · 回复 · 赞 62
- 链接：https://x.com/poteto/status/2122783128427352310
- 是否有全文：是（post.text）

@cb_doge 🤍

## 2026-11-18 07:01 北京时间 · 回复 · 赞 378
- 链接：https://x.com/poteto/status/2122827440758411386
- 是否有全文：是（post.text）

@mattyp poteto

## 2026-11-18 07:04 北京时间 · 回复 · 赞 57
- 链接：https://x.com/poteto/status/2122828169808158812
- 是否有全文：是（post.text）

@Baconbrix @lydiahallie oh man i hope you recover soon! get lots of rest

## 2026-11-18 08:49 北京时间 · 回复 · 赞 1527
- 链接：https://x.com/poteto/status/2122854754258989304
- 是否有全文：是（post.text）

@hereFelixK i was actually a really bad student until i went to uni and locked in 🤣 i couldn’t get into NUS/NTU so only australia would take me

## 2026-11-18 08:56 北京时间 · 回复 · 赞 18
- 链接：https://x.com/poteto/status/2122856351626035206
- 是否有全文：是（post.text）

@undefinedKi thanks but not cool reuploading

## 2026-11-18 09:06 北京时间 · 回复 · 赞 10
- 链接：https://x.com/poteto/status/2122858843189506499
- 是否有全文：是（post.text）

@graphtheory @shawmakesmagic @max_paperclips stay young beautiful and unique

## 2026-11-18 09:06 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2122859069774188684
- 是否有全文：是（post.text）

RT @mattyp: How to pronounce "poteto", straight from @poteto https://t.co/YrnN3ZdOJL

## 2026-11-18 12:24 北京时间 · 回复 · 赞 11
- 链接：https://x.com/poteto/status/2122908811598156016
- 是否有全文：是（post.text）

@sqs @JackEllis @michaeldyrynda @AmpCode give people what they want!

## 2026-11-18 14:30 北京时间 · 回复 · 赞 371
- 链接：https://x.com/poteto/status/2122940539612098627
- 是否有全文：是（post.text）

@LukeParkerDev you're right

i like expect tests

## 2026-11-18 23:12 北京时间 · 回复 · 赞 48
- 链接：https://x.com/poteto/status/2123071895457395124
- 是否有全文：是（post.text）

@owickstrom @GeoffreyHuntley exciting!

## 2026-11-19 00:28 北京时间 · 帖子 · 赞 7171
- 链接：https://x.com/poteto/status/2123090924406505846
- 是否有全文：是（post.text）

my first cybercab ride! so cool https://t.co/IzDl7iCBQU

## 2026-11-19 01:13 北京时间 · 回复 · 赞 70
- 链接：https://x.com/poteto/status/2123102335987757101
- 是否有全文：是（post.text）

@rsms wish we had it in california

## 2026-11-19 05:01 北京时间 · 长帖 · 赞 1667
- 链接：https://x.com/poteto/status/2123159763626430464
- 是否有全文：是（note_tweet）

There's also a new Dr Eggbot v2 bot template that you can install. It comes with new skills that help with automating your work and life. It's different from the old template, so reinstall this one and ask the old eggbot to transfer anything you want to preserve in the new bot!

https://t.co/wjUP052SmV

## 2026-11-19 08:13 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2123208038169673909
- 是否有全文：是（post.text）

RT @aiDotEngineer: If you keep correcting the same mistake, make it a check.

@poteto of @spacexai on turning corrections into deterministi…

## 2026-11-19 08:16 北京时间 · 回复 · 赞 963
- 链接：https://x.com/poteto/status/2123208699309347294
- 是否有全文：是（post.text）

@aiDotEngineer @spacexai there's also a /correct skill you can try that's a shortcut to make your agent reflect on its mistakes and then build the deterministic checks for you

https://t.co/qybiSBU2XO

## 2026-11-19 08:49 北京时间 · 回复 · 赞 58
- 链接：https://x.com/poteto/status/2123217163607580791
- 是否有全文：是（post.text）

@BowTiedDevil nice

## 2026-11-19 08:50 北京时间 · 回复 · 赞 45
- 链接：https://x.com/poteto/status/2123217428557758679
- 是否有全文：是（post.text）

@AugustCastilIo @nateliason excited to see what you build next!

## 2026-11-19 08:51 北京时间 · 回复 · 赞 28
- 链接：https://x.com/poteto/status/2123217503564472683
- 是否有全文：是（post.text）

@nateliason @PSkinnerTech @spacexai @Alphaschool was a blast!

## 2026-11-19 09:29 北京时间 · 回复 · 赞 15
- 链接：https://x.com/poteto/status/2123227123636719859
- 是否有全文：是（post.text）

@dexhorthy it’s okay tell us how you really feel

## 2026-11-19 12:44 北京时间 · 回复 · 赞 63
- 链接：https://x.com/poteto/status/2123276239679205558
- 是否有全文：是（post.text）

@bradzacher huge!!

## 2026-11-19 13:35 北京时间 · 回复 · 赞 247
- 链接：https://x.com/poteto/status/2123288922448965851
- 是否有全文：是（post.text）

@ericzakariasson just submitted dr eggbot 🙏 

https://t.co/zoR81NDv1u

## 2026-11-19 13:45 北京时间 · 回复 · 赞 180
- 链接：https://x.com/poteto/status/2123291467783549359
- 是否有全文：是（post.text）

@kitlangton bloody hell

## 2026-11-19 22:58 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2123430803963322559
- 是否有全文：是（post.text）

RT @owickstrom: https://t.co/A6sRRQPPbh

It's out people! Bombadil 0.8.0.

Up to 4x faster browser fuzzing and 2x faster for TUIs. Binary c…

## 2026-11-19 22:59 北京时间 · 回复 · 赞 34
- 链接：https://x.com/poteto/status/2123430873706152194
- 是否有全文：是（post.text）

@owickstrom very nice

## 2026-11-19 23:07 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2123432963450773754
- 是否有全文：是（post.text）

@owickstrom thanks for building it!

## 2026-11-20 00:40 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2123456390761001430
- 是否有全文：是（post.text）

RT @aiDotEngineer: 1 million views. Our fastest talk to get there.

@poteto of @spacexai on the engineering behind 11,000 production PRs in…

## 2026-11-20 00:40 北京时间 · 回复 · 赞 515
- 链接：https://x.com/poteto/status/2123456507622641876
- 是否有全文：是（post.text）

@aiDotEngineer @spacexai 🤍 thanks everyone for watching!

## 2026-11-20 11:00 北京时间 · 回复 · 赞 146
- 链接：https://x.com/poteto/status/2123612398989062284
- 是否有全文：是（post.text）

@i_love_mundays @theo @Willsquirrels 💀

## 2026-11-20 11:05 北京时间 · 回复 · 赞 298
- 链接：https://x.com/poteto/status/2123613573293498547
- 是否有全文：是（post.text）

@BigTechAlert 👀

## 2026-11-21 00:06 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2123810330602303659
- 是否有全文：是（post.text）

RT @aiDotEngineer: 11,000 PRs in one month, with a ~0.5% revert rate. https://t.co/XMgKG0ZBz1

## 2026-11-21 05:03 北京时间 · 线程 · 赞 1493
- 链接：https://x.com/poteto/status/2123884966300058055
- 线程帖数：2

### 1. 2026-11-21 05:03 北京时间 · https://x.com/poteto/status/2123884966300058055

@zeeg 100 PRs fixing 100 bugs obviously

### 2. 2026-11-21 05:38 北京时间 · https://x.com/poteto/status/2123893687319208147

@zeeg show me software with 0 bugs and ill show you software with 0 users

## 2026-11-21 05:58 北京时间 · 引用帖 · 赞 3266
- 链接：https://x.com/poteto/status/2123898792487576021
- 是否有全文：是（post.text）

give /no-comments from pstack a try! or better yet, ask your agent to turn it into a lint rule

https://t.co/jWyuhe2xUs https://t.co/M512If78TC

## 2026-11-21 06:12 北京时间 · 回复 · 赞 554
- 链接：https://x.com/poteto/status/2123902314608263411
- 是否有全文：是（post.text）

@neuralink so cool!

## 2026-11-21 06:48 北京时间 · 回复 · 赞 74
- 链接：https://x.com/poteto/status/2123911264061751491
- 是否有全文：是（post.text）

@sjgoedecke great post

## 2026-11-21 07:30 北京时间 · 回复 · 赞 29
- 链接：https://x.com/poteto/status/2123921886023426325
- 是否有全文：是（post.text）

@clairevo nice

## 2026-11-21 10:51 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2123972557120713098
- 是否有全文：是（post.text）

RT @ReactMiamiConf: We’re excited to announce our MCs for React Miami 2027 are none other than thee @poteto and @threepointone!! 🎉🎉 🎉 https…

## 2026-11-21 10:52 北京时间 · 线程 · 赞 1318
- 链接：https://x.com/poteto/status/2123972719272452221
- 线程帖数：2

### 1. 2026-11-21 10:52 北京时间 · https://x.com/poteto/status/2123972719272452221

see you in vice city https://t.co/iCipbft75Y

### 2. 2026-11-21 16:11 北京时间 · https://x.com/poteto/status/2124053046045163595

@loccoai yup just started last night!

## 2026-11-21 15:54 北京时间 · 回复 · 赞 244
- 链接：https://x.com/poteto/status/2124048704772739190
- 是否有全文：是（post.text）

@ReactMiamiConf @threepointone poteto pai

## 2026-11-22 02:02 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2124201740010770776
- 是否有全文：是（post.text）

RT @rachelnabors: If you haven't already, take 15 min out of your lifespan to see how Lauren builds a codebase for agentic coding: https://…

## 2026-11-22 23:27 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2124525170891411861
- 是否有全文：是（post.text）

RT @RayFernando1337: Sharing my pstack NSWF prompt. Your repo will never be the same...in a good way of course:

Use /poteto-mode on this r…

## 2026-11-22 23:28 北京时间 · 引用帖 · 赞 3177
- 链接：https://x.com/poteto/status/2124525336994177412
- 是否有全文：是（post.text）

it’s a good day to do some gardening of your codebase! https://t.co/u0Sg9iOHRQ

## 2026-11-24 03:10 北京时间 · 回复 · 赞 80
- 链接：https://x.com/poteto/status/2124943708160458785
- 是否有全文：是（post.text）

@yxw1092526 will look into it

## 2026-11-24 03:58 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2124955788313866476
- 是否有全文：是（post.text）

RT @ReactMiamiConf: Welcome to the React Miami 2027 stage, @rickyfm 🌴

Ricky Hanlon is a member of the React Core Team and is known for his…

## 2026-11-24 04:42 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2124966730351227248
- 是否有全文：是（post.text）

RT @ReactMiamiConf: Returning to Miami, please welcome @Madisonkanna !

Madison is a software developer, educator, and former React Miami M…

## 2026-11-24 05:08 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2124973419443949967
- 是否有全文：是（post.text）

RT @ReactMiamiConf: Bienvenido a Miami, @evilrabbit_ !

Evil Rabbit is the creative mastermind behind Vercel's iconic branding and its Head…

## 2026-11-24 08:50 北京时间 · 帖子 · 赞 5145
- 链接：https://x.com/poteto/status/2125029185379008573
- 是否有全文：是（post.text）

you can only prompt what you can imagine

try the new /reframe skill in pstack - for when you know what you want but are struggling to communicate it. works great with /sharpen! 

https://t.co/lOpojdZtT2

## 2026-11-25 03:54 北京时间 · 回复 · 赞 168
- 链接：https://x.com/poteto/status/2125317052089188511
- 是否有全文：是（post.text）

@loccoai @grok glad you like it! it's a feature i copied over from cursor :D

## 2026-11-25 05:26 北京时间 · 线程 · 赞 18045
- 链接：https://x.com/poteto/status/2125340394938593344
- 线程帖数：2

### 1. 2026-11-25 05:26 北京时间 · https://x.com/poteto/status/2125340394938593344

never thought i'd say this but i am now daily driving gemini neon in cursor

it's a good model

### 2. 2026-11-25 05:44 北京时间 · https://x.com/poteto/status/2125344778892292255

@davidgomes im using neon for both at the moment! with opus as a reviewer

## 2026-11-25 05:28 北京时间 · 回复 · 赞 93
- 链接：https://x.com/poteto/status/2125340734614380594
- 是否有全文：是（post.text）

@JinjingLiang yep

## 2026-11-25 06:50 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2125361344514003138
- 是否有全文：是（post.text）

RT @ericzakariasson: we're looking for small-medium business owners who are currently hiring for any role and want to take part in a hands…

## 2026-11-25 23:53 北京时间 · 回复 · 赞 378
- 链接：https://x.com/poteto/status/2125618997567885587
- 是否有全文：是（post.text）

@kr0der 🙏 lots more to improve

## 2026-11-26 01:28 北京时间 · 回复 · 赞 141
- 链接：https://x.com/poteto/status/2125642825387909580
- 是否有全文：是（post.text）

@rickyfm legendary

## 2026-11-26 02:04 北京时间 · 回复 · 赞 221
- 链接：https://x.com/poteto/status/2125651854877225455
- 是否有全文：是（post.text）

@anthony_barker @xai this has been fixed!

## 2026-11-26 02:07 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2125652543087010302
- 是否有全文：是（post.text）

RT @TonyChanBuilds: By 2030 every company will have more bots than employees.

## 2026-11-26 02:23 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2125656717728063491
- 是否有全文：是（post.text）

RT @Lethain: It took a while, but I finally got to 100 PRs deployed to production in a week of ~50% development time, albeit doing a fair n…

## 2026-11-26 02:27 北京时间 · 引用帖 · 赞 2085
- 链接：https://x.com/poteto/status/2125657724126138682
- 是否有全文：是（post.text）

this is a great read! it really comes down to periodically resurfacing and thinking about the bottlenecks or limiting step in your coding workflow where human review is still required, and then putting in the work to let the agent (or code) drive it https://t.co/aFuiXLKWGR

## 2026-11-27 09:05 北京时间 · 帖子 · 赞 5510
- 链接：https://x.com/poteto/status/2126120091318366369
- 是否有全文：是（post.text）

happy thanksgiving all who celebrate!

may your day be filled with gratitude, turkey, and mashed potetos

## 2026-11-28 01:57 北京时间 · 回复 · 赞 7
- 链接：https://x.com/poteto/status/2126374995098288438
- 是否有全文：是（post.text）

@vinvan depends on the skill. if it’s updating something that’s stale it’s fine, otherwise i will make it run an eval first

## 2026-11-28 03:06 北京时间 · 回复 · 赞 160
- 链接：https://x.com/poteto/status/2126392354332659958
- 是否有全文：是（post.text）

@messedupfoods me too

## 2026-11-28 08:16 北京时间 · 回复 · 赞 124
- 链接：https://x.com/poteto/status/2126470231921140097
- 是否有全文：是（post.text）

@dillon_mulroy congrats!

## 2026-11-29 01:32 北京时间 · 线程 · 赞 2733
- 链接：https://x.com/poteto/status/2126730970221236375
- 线程帖数：2

### 1. 2026-11-29 01:32 北京时间 · https://x.com/poteto/status/2126730970221236375

woah earthquake

### 2. 2026-11-29 03:51 北京时间 · https://x.com/poteto/status/2126766061781717219

@trashh_dev truege

## 2026-11-29 03:04 北京时间 · 帖子 · 赞 32346
- 链接：https://x.com/poteto/status/2126754224843473374
- 是否有全文：是（post.text）

your prompts should feel a little delusional

• make this 100x faster
• delete half the codebase without breaking anything
• turn every bug we've ever fixed into a property test
• find all implicit invariants, formally prove them or find counterexamples

## 2026-11-30 03:33 北京时间 · 回复 · 赞 69
- 链接：https://x.com/poteto/status/2127123838144287018
- 是否有全文：是（post.text）

@threepointone @kitlangton @opencode mogged by greg-fart

## 2026-11-30 07:32 北京时间 · 帖子 · 赞 8523
- 链接：https://x.com/poteto/status/2127183911050690606
- 是否有全文：是（post.text）

it’s kind of a cheat code to sprinkle in “empirical(ly)” into your prompts

• be empirical
• prove empirically

## 2026-11-30 09:25 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127212504225116259
- 是否有全文：是（post.text）

RT @kwuchu: Wow, the second one actually worked. https://t.co/zjbE4Ke6c0

## 2026-12-01 02:04 北京时间 · 回复 · 赞 40
- 链接：https://x.com/poteto/status/2127463815721660475
- 是否有全文：是（post.text）

@kwuchu hell yeah

## 2026-12-01 02:04 北京时间 · 回复 · 赞 113
- 链接：https://x.com/poteto/status/2127463876241359093
- 是否有全文：是（post.text）

@rickyfm congrats!!

## 2026-12-01 02:21 北京时间 · 回复 · 赞 32
- 链接：https://x.com/poteto/status/2127468049443737635
- 是否有全文：是（post.text）

@techtalkjp very nice!

## 2026-12-01 02:32 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127470915625553997
- 是否有全文：是（post.text）

RT @build: Today, Cursor becomes Grok Build.

We also rewrote it from scratch. It’s 3-10x faster and uses less memory. https://t.co/RhEnATs…

## 2026-12-01 02:56 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127476986209792017
- 是否有全文：是（post.text）

RT @mattyp: Today, Cursor becomes Grok @Build

I was a Cursor user long before I joined SpaceXSI, so I know what the name means to those of…

## 2026-12-01 03:04 北京时间 · 线程 · 赞 300
- 链接：https://x.com/poteto/status/2127478838208950574
- 线程帖数：2

### 1. 2026-12-01 03:04 北京时间 · https://x.com/poteto/status/2127478838208950574

@paulr_co also big shout out to @SirajChokshi for bringing grok build to web, it's so fast and good now

### 2. 2026-12-01 03:48 北京时间 · https://x.com/poteto/status/2127489897342906833

@dom_scholz @paulr_co no plans currently, i show you how you can build your own in my talk

https://t.co/0FUipYz58n

## 2026-12-01 04:03 北京时间 · 回复 · 赞 66
- 链接：https://x.com/poteto/status/2127493806669090994
- 是否有全文：是（post.text）

@emilkowalski estack wen? 👀

## 2026-12-01 04:40 北京时间 · 回复 · 赞 68
- 链接：https://x.com/poteto/status/2127503031344435384
- 是否有全文：是（post.text）

@robbdiazz @SpaceX welcome!

## 2026-12-01 06:09 北京时间 · 长线程 · 赞 7370
- 链接：https://x.com/poteto/status/2127525487660683349
- 线程帖数：3

### 1. 2026-12-01 06:09 北京时间 · https://x.com/poteto/status/2127525487660683349

you can learn a lot about managing agents by reading High Output Management https://t.co/6mqwf827Kq

### 2. 2026-12-01 06:11 北京时间 · https://x.com/poteto/status/2127525942105108961

https://t.co/baxNigM1mV

### 3. 2026-12-01 06:57 北京时间 · https://x.com/poteto/status/2127537601586598376

@ken100bands fair, i think i only did that for this post though

## 2026-12-01 06:17 北京时间 · 回复 · 赞 433
- 链接：https://x.com/poteto/status/2127527512507093271
- 是否有全文：是（post.text）

@ThePrimeagen pen and paper

## 2026-12-01 06:24 北京时间 · 回复 · 赞 447
- 链接：https://x.com/poteto/status/2127529291139432667
- 是否有全文：是（post.text）

@thdxr easy, be like @bryan_johnson and don't die

## 2026-12-01 07:43 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127549042041475578
- 是否有全文：是（post.text）

RT @spacexai: Coding at SpaceX is united as Grok Build. 

The Cursor desktop app - rewritten for 3-10x better performance - is now Grok Bui…

## 2026-12-01 08:38 北京时间 · 回复 · 赞 64
- 链接：https://x.com/poteto/status/2127562961346875693
- 是否有全文：是（post.text）

@gao_zibo 🤍

## 2026-12-01 08:41 北京时间 · 回复 · 赞 178
- 链接：https://x.com/poteto/status/2127563642908676392
- 是否有全文：是（post.text）

@mscccc yep 

https://t.co/Towr6qKdcs

## 2026-12-01 08:41 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127563736382910601
- 是否有全文：是（post.text）

RT @poteto: deleting the product
it's funny how you can sometimes tell if a team culture is dysfunctional just by looking at how their app…

## 2026-12-01 09:29 北京时间 · 回复 · 赞 285
- 链接：https://x.com/poteto/status/2127575698886021334
- 是否有全文：是（post.text）

@hnshah we have much more to improve! really grateful for all the support and patience 🤍 

and definitely heard on keeping it simple yet powerful. the team is a big fan of the idea of building blocks so you can build the bot team of your dreams

## 2026-12-01 12:51 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127626588909150219
- 是否有全文：是（post.text）

RT @paulr_co: We did most of our work for the Grok Build Agents Window rewrite inside of a single Team Project. https://t.co/fqTBfFwtEG

## 2026-12-01 12:52 北京时间 · 引用帖 · 赞 1881
- 链接：https://x.com/poteto/status/2127626859857002670
- 是否有全文：是（post.text）

some incredible stats from the grok @build team’s rewrite. it was almost all done with a single multiplayer project with ~30 people collaborating! https://t.co/teXFasdm0m

## 2026-12-01 16:38 北京时间 · 线程 · 赞 2709
- 链接：https://x.com/poteto/status/2127683668122710276
- 线程帖数：2

### 1. 2026-12-01 16:38 北京时间 · https://x.com/poteto/status/2127683668122710276

@ajambrosino PRs are so last month, i merge straight to main now

### 2. 2026-12-01 16:53 北京时间 · https://x.com/poteto/status/2127687523266949408

@callmerokas @ajambrosino if you’re not shipping 24/7 ure ngmi

## 2026-12-01 16:49 北京时间 · 长帖 · 赞 2290
- 链接：https://x.com/poteto/status/2127686467283714206
- 线程帖数：4

### 1. 2026-12-01 16:49 北京时间 · https://x.com/poteto/status/2127686467283714206

have some imagination!

• perf
• refactoring
• bug fixes 
• harness improvements and evals
• backend changes
• features and polish (mostly the latter)
• a new compiler and static analysis tool im working on
• rewriting some stuff in rust
• creating a new programming language
• improving our custom virtualization library
• improving the client framework all our apps now use

### 2. 2026-12-01 16:51 北京时间 · https://x.com/poteto/status/2127686980649832842

@krzyzanowskim also our team rewrote the entire grok @build app from scratch in a few weeks

https://t.co/vOIWn6zimD

### 3. 2026-12-01 16:56 北京时间 · https://x.com/poteto/status/2127688366926016618

no offense but I seriously question anyone who asks me this question if they’ve ever done any real software engineering before. software takes work to build and maintain my guy 

even before agents i could think of a hundred things to work on but didn’t have the time for. now i do

### 4. 2026-12-01 17:14 北京时间 · https://x.com/poteto/status/2127692732802207901

@NickADobos @krzyzanowskim Lots of Projects in @build and i think I’ve just gotten used to context switching lol

## 2026-12-02 00:34 北京时间 · 回复 · 赞 82
- 链接：https://x.com/poteto/status/2127803454659895796
- 是否有全文：是（post.text）

@emilkowalski nice

## 2026-12-02 00:40 北京时间 · 回复 · 赞 74
- 链接：https://x.com/poteto/status/2127805051305705979
- 是否有全文：是（post.text）

@mbvlabs yup

## 2026-12-02 02:17 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127829382798483919
- 是否有全文：是（post.text）

RT @mattyp: We rewrote the Cursor desktop app from scratch as Grok @Build

Switching chats is 10x faster. Each trip is one chat switch http…

## 2026-12-02 02:20 北京时间 · 回复 · 赞 51
- 链接：https://x.com/poteto/status/2127830221898301594
- 是否有全文：是（post.text）

@joshjcraddock @spacexai welcome!

## 2026-12-02 02:27 北京时间 · 回复 · 赞 104
- 链接：https://x.com/poteto/status/2127832003282153588
- 是否有全文：是（post.text）

@mrousavy congrats on the launch!

## 2026-12-02 02:54 北京时间 · 引用帖 · 赞 1247
- 链接：https://x.com/poteto/status/2127838730383663115
- 是否有全文：是（post.text）

this response time is incredible https://t.co/7mCwDnJIPt

## 2026-12-02 04:03 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127856192643043579
- 是否有全文：是（post.text）

RT @TeslaSI: Groktimus is a real-time computer use model jointly developed by the SpaceXSI &lt;&gt; Tesla SI teams. 

This model takes in real-ti…

## 2026-12-02 04:15 北京时间 · 回复 · 赞 203
- 链接：https://x.com/poteto/status/2127859166677217344
- 是否有全文：是（post.text）

@thomaspaulmann same

## 2026-12-02 05:22 北京时间 · 回复 · 赞 33
- 链接：https://x.com/poteto/status/2127875989221056643
- 是否有全文：是（post.text）

@cyanosite26 @mikepat711 @jmwilt21 @build 🐐

## 2026-12-02 05:33 北京时间 · 线程 · 赞 2214
- 链接：https://x.com/poteto/status/2127878696308822509
- 线程帖数：2

### 1. 2026-12-02 05:33 北京时间 · https://x.com/poteto/status/2127878696308822509

gta 6's (game of the century btw) incredibly rich world is proof that there is no substitute for giving a damn and sweating the details

especially in a world where anyone can build https://t.co/bEI362ftiz

### 2. 2026-12-02 05:38 北京时间 · https://x.com/poteto/status/2127879929073459208

@WarWren_ im like 80h in and still on chapter 3 lol

## 2026-12-02 05:59 北京时间 · 回复 · 赞 65
- 链接：https://x.com/poteto/status/2127885265943568452
- 是否有全文：是（post.text）

@5imian https://t.co/lmnhfCTVRw

## 2026-12-02 06:05 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127886738278260890
- 是否有全文：是（post.text）

RT @Codie_Sanchez: When i say me and "my team" are working on that... https://t.co/VguiUBzOBd

## 2026-12-02 08:08 北京时间 · 回复 · 赞 109
- 链接：https://x.com/poteto/status/2127917807690268842
- 是否有全文：是（post.text）

@vcoolish this is the way

## 2026-12-02 08:13 北京时间 · 回复 · 赞 141
- 链接：https://x.com/poteto/status/2127919115742429493
- 是否有全文：是（post.text）

@kenwheeler https://t.co/IdlLZJNQ6z

## 2026-12-02 09:17 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2127935100109090932
- 是否有全文：是（post.text）

RT @ReactMiamiConf: Can't wait until April for the talks?

Join us in early 2027 for a special, one-time-only online event where @yagiznizi…

## 2026-12-02 10:45 北京时间 · 回复 · 赞 23
- 链接：https://x.com/poteto/status/2127957195870326998
- 是否有全文：是（post.text）

@seldo @GoogleDeepMind @kaggle congrats!!
## 2026-12-04 06:05 北京时间 · 回复 · 赞 61
- 链接：https://x.com/poteto/status/2128611730171298301
- 是否有全文：是（post.text）

@bnj can it design me a personal site that's fun and actually unique

## 2026-12-04 08:13 北京时间 · 回复 · 赞 190
- 链接：https://x.com/poteto/status/2128643906560778388
- 是否有全文：是（post.text）

@joelwatsonfish i am not a mathematician, but what about the Curry-Howard correspondence?

## 2026-12-04 09:46 北京时间 · 回复 · 赞 75
- 链接：https://x.com/poteto/status/2128667178224197757
- 是否有全文：是（post.text）

@matt_feroz @mattyp cc @larsencc

## 2026-12-04 13:40 北京时间 · 引用帖 · 赞 1961
- 链接：https://x.com/poteto/status/2128726142148628828
- 是否有全文：是（post.text）

this was a ton of fun! https://t.co/8T6WFgy8PQ

## 2026-12-04 15:18 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2128750754047611190
- 是否有全文：是（post.text）

RT @davis7: This post and a couple of Lauren's other ones inspired a video...

Wanted to go through a couple actual agent sessions I've had…

## 2026-12-04 15:18 北京时间 · 回复 · 赞 55
- 链接：https://x.com/poteto/status/2128750810272256112
- 是否有全文：是（post.text）

@noah_z_zhang sick!!

## 2026-12-04 15:35 北京时间 · 回复 · 赞 40
- 链接：https://x.com/poteto/status/2128755154707226845
- 是否有全文：是（post.text）

@ptrschmdtnlsn interesting

## 2026-12-05 00:32 北京时间 · 回复 · 赞 48
- 链接：https://x.com/poteto/status/2128890110775369955
- 是否有全文：是（post.text）

@xuanwo 🔥🔥🔥

## 2026-12-05 00:33 北京时间 · 回复 · 赞 245
- 链接：https://x.com/poteto/status/2128890527332630664
- 是否有全文：是（post.text）

@thdxr https://t.co/SKoihcoi4l

## 2026-12-05 01:14 北京时间 · 回复 · 赞 3357
- 链接：https://x.com/poteto/status/2128900778551349327
- 是否有全文：是（post.text）

@adamhearn ran this on your code and it said nothing more to do here

## 2026-12-05 01:53 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2128910475153080726
- 是否有全文：是（post.text）

RT @ericzakariasson: today we're launching Grok for Builders!

it's a program for builders, developers and open source maintainers that wan…

## 2026-12-05 03:03 北京时间 · 回复 · 赞 174
- 链接：https://x.com/poteto/status/2128928178349682835
- 是否有全文：是（post.text）

@a16z nice

## 2026-12-05 03:10 北京时间 · 引用帖 · 赞 1568
- 链接：https://x.com/poteto/status/2128929963403247774
- 是否有全文：是（post.text）

keep the feedback coming! https://t.co/66jMBN2E6j

## 2026-12-05 03:13 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2128930783310094557
- 是否有全文：是（post.text）

RT @elonmusk: 𝕏 keeps reaching new all-time highs of usage!

## 2026-12-05 05:40 北京时间 · 回复 · 赞 165
- 链接：https://x.com/poteto/status/2128967693336301721
- 是否有全文：是（post.text）

@scotchmcclure ack, will DM

## 2026-12-05 08:21 北京时间 · 转帖 · 赞 0
- 链接：https://x.com/poteto/status/2129008215371464875
- 是否有全文：是（post.text）

RT @build: The NSA told organizations to migrate to post-quantum cryptography immediately.

We built a custom Project to help you migrate.…

## 2026-12-05 09:33 北京时间 · 回复 · 赞 50
- 链接：https://x.com/poteto/status/2129026322819055903
- 是否有全文：是（post.text）

@sundarpichai @antigravity congrats!

## 2026-12-09 03:14 北京时间 · 回复 · 赞 197
- 链接：https://x.com/poteto/status/2130380605074604506
- 是否有全文：是（post.text）

@southpolesteve im doing my part

## 2026-12-09 03:39 北京时间 · 回复 · 赞 33
- 链接：https://x.com/poteto/status/2130386717831999780
- 是否有全文：是（post.text）

@chrispark @foil @alain @nikitabier congrats! a very important problem to solve

## 2026-12-09 03:42 北京时间 · 回复 · 赞 49
- 链接：https://x.com/poteto/status/2130387630336667679
- 是否有全文：是（post.text）

@dedene true

## 2026-12-09 04:09 北京时间 · 回复 · 赞 77
- 链接：https://x.com/poteto/status/2130394434311254155
- 是否有全文：是（post.text）

@OfficialLoganK congrats!!

## 2026-12-09 04:32 北京时间 · 回复 · 赞 5
- 链接：https://x.com/poteto/status/2130400086610063457
- 是否有全文：是（post.text）

@AnujFulari @southpolesteve imagine an even better version of pstack but it’s fully integrated into the language itself and formally verified

## 2026-12-09 04:47 北京时间 · 回复 · 赞 2643
- 链接：https://x.com/poteto/status/2130403886582378900
- 是否有全文：是（post.text）

@luisbarragan guys the next version number after 1.9.0 is 1.10.0

## 2026-12-09 05:05 北京时间 · 回复 · 赞 159
- 链接：https://x.com/poteto/status/2130408343391076561
- 是否有全文：是（post.text）

@GergelyOrosz yes, it’s a golden age for software engineering and testing!

## 2026-12-09 05:37 北京时间 · 帖子 · 赞 879
- 链接：https://x.com/poteto/status/2130416612415328414
- 是否有全文：是（post.text）

help me name my new programming language

## 2026-12-09 05:48 北京时间 · 回复 · 赞 88
- 链接：https://x.com/poteto/status/2130419173142712498
- 是否有全文：是（post.text）

@FP_ASI lol the idea there was distilled poteto = vodka/soju

## 2026-12-09 06:19 北京时间 · 回复 · 赞 14
- 链接：https://x.com/poteto/status/2130427031381012924
- 是否有全文：是（post.text）

@Dayhaysoos not bad

## 2026-12-09 06:20 北京时间 · 回复 · 赞 1
- 链接：https://x.com/poteto/status/2130427201288057124
- 是否有全文：是（post.text）

@tziporarosie 💀

## 2026-12-09 06:25 北京时间 · 回复 · 赞 20
- 链接：https://x.com/poteto/status/2130428624067322362
- 是否有全文：是（post.text）

@DavidKPiano 💀

## 2026-12-09 07:40 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2130447437747703910
- 是否有全文：是（post.text）

@infinterenders 🤫

## 2026-12-09 09:04 北京时间 · 回复 · 赞 6
- 链接：https://x.com/poteto/status/2130468615451455917
- 是否有全文：是（post.text）

@kepano ooh cute one

## 2026-12-09 09:05 北京时间 · 回复 · 赞 4
- 链接：https://x.com/poteto/status/2130468737090486703
- 是否有全文：是（post.text）

@DenisLabelle what the heck

## 2026-12-09 09:15 北京时间 · 回复 · 赞 55
- 链接：https://x.com/poteto/status/2130471438939521262
- 是否有全文：是（post.text）

@InterTesla 감자 무시하지 마라 ㅋㅋ

## 2026-12-09 09:23 北京时间 · 回复 · 赞 108
- 链接：https://x.com/poteto/status/2130473257619149079
- 是否有全文：是（post.text）

@matanSF @factory but what do @lilpump and @clavicular think about software factories?

## 2026-12-09 09:32 北京时间 · 回复 · 赞 17
- 链接：https://x.com/poteto/status/2130475562875703367
- 是否有全文：是（post.text）

@teej_dv https://t.co/ymbohM5juA
