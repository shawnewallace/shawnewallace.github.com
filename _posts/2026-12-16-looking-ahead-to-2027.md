---
layout: post
title: "I Keep Hearing It. I Don't See It."
subtitle: "The next model was supposed to change everything. A look back at 2026, and what I expect from 2027."
date: 2026-12-16 09:00:00 -0500
categories: [AI, Software Engineering]
tags: [ai, software-engineering, agentic-ai, careers, predictions]
description: "The dated predictions that AI would replace programmers have come due and missed. What I actually saw in 2026 was quieter: the hype cooled and the work started. Here's what I expect from 2027."
thumbnail-img: /assets/img/looking-ahead-to-2027.png
thumbnail-dimensions: "width: 600px; max-width: 100%; height: auto;"
---

All year I kept hearing that the end was close. The next model would change everything. Developers had a year left, maybe two. Learn something else.

I kept hearing it. I didn't see it.

That isn't denial. I use these tools every day, I teach workshops on them at [Centric](https://centricconsulting.com) ([GitHub Copilot](https://github.com/centricconsulting/ai-coding-workshop) and [Claude Code](https://github.com/centricconsulting/ai-coding-workshop-claude-code)), and I spend my working hours inside client teams trying to make them pay off. The tools changed how I work more in the last two years than anything else in my career. But the gloom-and-doom version, the one where the profession falls off a cliff after the next release, keeps getting pushed back.

I'm not a doomer. I'm also not claiming nothing will change. History says innovation creates opportunity, and I expect this wave to do the same. But that opportunity has never been spread evenly; it has always gone to the people who adapt.

So before making any predictions of my own, I went back and checked the old ones.

<figure class="post-figure">
  <img src="/assets/img/looking-ahead-to-2027.png" alt="A developer with graying hair and glasses sits at a desk at sunset, chin in hand, looking out a window. Torn paper notes on the wall to the left quote old predictions: &quot;A Mid-Level Engineer by 2025,&quot; &quot;90% of Code by March 2026,&quot; and &quot;Most Developers Not Coding by June 2026,&quot; each stamped MISSED, plus &quot;The Last Program You&#39;ll Ever Write (1981).&quot; The monitor shows code beside a checklist: Plan, Define, Build (with AI), Review, Iterate, all checked." />
  <figcaption class="fig-caption">The predictions on the wall came due and missed, while the day-to-day work of planning, building, and reviewing kept going.</figcaption>
</figure>

## The scoreboard

Most of the confident predictions about the end of programming were made in 2024 and 2025, with deadlines that landed in 2026. This was the year they came due:

- **End of 2025.** In January 2025, Mark Zuckerberg said that "probably in 2025" Meta and others would have an AI that could effectively be a mid-level engineer. That deadline passed just as 2026 started, and Meta still employs mid-level engineers.
- **March 2026.** In March 2025, Dario Amodei said AI would be writing 90% of the code within three to six months, and that in twelve months it "may" be writing essentially all of it. By late 2025 he was describing that as true at Anthropic "on many teams, you know, not uniformly." An outside estimate from Redwood Research put Anthropic's own share at more like 50% of merged code, and closer to 90% only if you count everything written. Industry-wide, it didn't happen on that schedule.
- **June 2026.** In June 2024, AWS CEO Matt Garman told employees that in 24 months or so, "it's possible that most developers are not coding." Developers are typing a lot less code, but they're still employed as developers.

And the launch that set the tone for all of it: in March 2024, Cognition announced Devin as "the first AI software engineer." An independent month-long test published in January 2025 found it completed 3 of 20 tasks.

The predictions made in 2026 haven't come due yet. I'll come back to those below.

Then there's the parallel outside software. In 2016 Geoffrey Hinton said we should stop training radiologists because deep learning would beat them within five years, ten at most. A decade later, the number of US radiologists is up about 10%, and Hinton has since conceded he got the timing wrong.

None of this is new, either. In 1981 a program generator shipped under the name *The Last One*, pitched as the last program a human would need to write. The next year James Martin published *Application Development Without Programmers*. In 1992 Ed Yourdon wrote *Decline and Fall of the American Programmer* about offshoring. In 1996 he followed it with *Rise and Resurrection of the American Programmer*.

The technology wasn't fake. COBOL, 4GLs, SQL, spreadsheets, offshoring, and now AI all changed the work. What the predictions got wrong was the speed and the conclusion. Each wave created more software and more demand for people who could reason about it. The jobs changed shape rather than disappearing, and the people who changed with them did well. The COBOL programmer who learned SQL, the mainframe developer who moved to the web, and the team that figured out how to work across time zones came out ahead because they adapted, not because the forecasts were wrong.

## What the numbers say

My view comes from my own corner of the industry, so I checked it against the broader data.

Software development job postings on Indeed climbed through 2026, from around 70 on the index in February to about 82 by mid-November. That's still below pre-pandemic levels, but it rose during the strongest year yet for coding agents. Anthropic's own head of economics said in July that they "don't see significant impact of AI on the U.S. labor market."

Productivity is murkier than either camp admits. METR's 2025 study found experienced developers were 19% *slower* with AI while believing they were faster. Their February 2026 follow-up suggests that has likely flipped to a speedup, but they call their own data "only very weak evidence" for how big it is. Meanwhile, Stack Overflow's 2026 survey found 73% of developers who use AI assistants use them daily. Adoption is high, but the dramatic productivity claims still aren't showing up when someone measures carefully.

## What I actually saw

The biggest change I noticed in 2026 was in the tone of the conversations. At the start of the year, most of them were about whether it would replace developers, whether senior engineers would ever take it seriously, and whether any of the productivity claims were believable. By the end of the year, far fewer of them were about that. The questions got duller and more useful: where do we keep the instructions, who reviews the agent's output, why does it work for one developer and not the rest of the team, how do we know it's helping.

**Adoption stopped being the question.** Most teams I worked with had developers using AI daily. The gap I wrote about in May, [your team isn't using AI, your developers are](/2026-05-26-operationalizing-ai-assisted-development/), is still the most common situation I walk into.

**The interesting work moved to the edges of the model.** My writing this year drifted from what the model can do toward everything around it: [artifacts](/2026-06-03-ai-dev-flow/), [instructions](/2026-06-10-the-instructions-are-the-process/), [harnesses](/2026-10-06-lets-talk-about-harnesses/), and [sharing them across a team](/2026-11-18-harness-for-teams/). I didn't plan that arc. It followed the questions clients were asking.

**Human review became the bottleneck.** When generating code got cheap, reviewing it became the constraint. The teams I worked with this year that adopted AI seriously tended to run into the same thing: more pull requests, bigger diffs, and the same number of people qualified to approve them.

**The workshop crowd changed.** Early in the year, a good chunk of each session went to convincing skeptics it was worth their time. By fall, far fewer needed convincing. More of them had hit the wall where a generic chat stops being enough and wanted to know how to [design agents properly](/2026-08-03-generic-vs-custom-agents/). The audience also changed. Early on it was almost all developers. As the year went on, more business analysts, product managers, and testers signed up, because AI was changing their part of the work too.

**Talks got practical.** [Agents Are Products, Not Prompts](https://github.com/shawnewallace/agents-are-products-talk), the talk I gave at CincyDeliver and Beer City Code, is about engineering discipline: named components, ownership, maintenance. The hallway questions afterward kept coming back to some version of "how do we keep these from rotting?" The full-day tooling workshop I co-led with [Michael Collier](https://www.michaelscollier.com) at Beer City Code had the same flavor. People wanted setup and practice, not a demo.

That's what the hype cooling looks like from the inside: teams working through practical problems instead of worrying about whether their jobs will exist.

## Where the doom is partly right

It would be dishonest to stop there, so here's what complicates my view.

**The work did change, a lot.** Some of the "AI writes most of the code" predictions are closer to true than their critics allow, because AI now produces a lot of code that would never have been written otherwise. What failed was the jump from "more code is AI-generated" to "fewer people are needed."

**Some companies are cutting and blaming AI.** Meta cut about 10% of its workforce in May with AI as part of the framing, and the number of announced layoffs attributed to AI more than doubled from 2025. How much of that is AI and how much is AI as a convenient explanation is an open question. Even Sam Altman has said some companies blame AI for cuts they'd make anyway.

**The junior pipeline is where it's showing up.** This was my biggest worry in [June](/2026-06-17-wishful-thinking/), and the data has gotten worse. Stanford's "Canaries in the Coal Mine" research found that employment of young workers in AI-exposed jobs keeps falling behind, mostly through companies hiring fewer of them rather than letting people go. Entry-level roles were just 4.5% of software postings on Indeed in early 2026. The Stanford researchers are careful to call their findings descriptive, not proven causation. But if you're looking for where the damage is happening, it's in fewer openings for people trying to get into the field, not in job losses for working developers.

So the predictions were wrong about the speed and about who would be affected, but not about whether anything would change.

## What's been promised for 2027

Before my own predictions, here are some of the ones made this year with deadlines in 2027, so we can check them a year from now:

- **Dario Amodei, Davos, January 2026:** "we might be 6 to 12 months away from when the model is doing most, maybe all of what SWEs do end-to-end." Due around January 2027.
- **Mustafa Suleyman, Microsoft AI, February 2026:** AI would reach "human-level performance on most, if not all professional tasks," with most computer-based office work fully automated within 12 to 18 months, according to Fortune's account of his Financial Times interview. Due between February and August 2027.
- **Elon Musk, August 2026:** "AI will be able to do anything digital (that doesn't require shaping atoms) at a superhuman level by the end of next year." Due at the end of 2027. He made versions of the same call for 2025 and for 2026.
- **AI Futures Project, November 2026:** the group behind the AI 2027 scenario put superhuman AI in 2027, then drifted later ("Previously, Daniel, the most bullish of us, assigned a 50% chance of Superhuman AI Researcher (SAR) before 2029"). In November they published "Looks Like the Intelligence Explosion Will Happen in 2027 After All": "all of us forecast that Superhuman AI Researcher (SAR) will likely arrive at some point in 2027," assuming no deliberate slowdown. That milestone is about AI doing AI research, not building business applications, but it's the most specific 2027 forecast I found, and the date has already moved out and back once.
- **Forrester, October 2026:** "Fifteen percent of staff will be looking for new roles," meaning developers who approve AI output without applying judgment, and "at least one big kitchen will go up in flames," a major failure caused by AI-generated code that reached production without enough review. Due during 2027.
- **Peter McCrory, Anthropic's head of economics, July 2026:** "I don't expect unemployment to be noticeably higher a year from now, at least not because of AI." Due around July 2027.

The Forrester calls are the ones I'd bet on, because they're about review and judgment rather than replacement. McCrory's is the one I'd bet on most, and it came from inside one of the labs.

## What I expect from 2027

With all of that in mind, I'll keep mine modest.

### 1. The next model won't change everything either

It'll be better, it'll make some things noticeably easier, and someone will say the profession has twelve months left. Of the predictions above, I'd bet against Amodei's, Suleyman's, and Musk's, for the same reason the others missed: the hard part of software was never typing the code.

### 2. "Show me what it changed" becomes the question

The hype phase ran on anecdotes and big numbers, but day-to-day practice needs baselines. I expect leadership to start asking for the link between AI investment and outcomes: cycle time, defect rates, review load, before and after. Teams that can't answer will trim their setups, and that will be healthy.

### 3. AI assets get treated like code

Rules files, skills, custom agents, and hooks are moving from personal dotfiles into repositories. Next year they'll pick up the rest of what code gets: owners, review, versioning, deprecation.

### 4. Teams start designing around the review bottleneck

Review is already the constraint, so the question for 2027 is what teams do about it. I expect a lot of the year's process work to go upstream: specs reviewed before any code is generated, smaller changes, automated checks that catch the obvious problems before a person looks, and clearer rules about which changes need a senior reviewer. The goal is for less to arrive at review needing a rewrite, because adding reviewers doesn't scale the way generating code does.

### 5. The junior pipeline gets harder to ignore

I don't expect 2027 to solve it. I do expect more organizations to notice that a hiring freeze at the entry level today is a shortage of senior judgment in five years, and I hope some of them try deliberate approaches like the preceptorship model instead of waiting for it to sort itself out.

## Plan for both

To be fair to the forecasters: everything could change. I don't know what's coming, and neither does anyone else. I'm not arguing the big shift will never happen, only that the specific things people keep saying haven't happened on any of the schedules they gave. A forecast with that track record shouldn't drive your decisions. But "they've been wrong so far" isn't a plan either.

So when I talk with teams about decisions they have to make now, here's how I frame it.

**Make the moves that pay off either way.** Clear specs, honest review, shared instructions checked into the repo, measuring before and after. If the next model is a big leap, those make it easier to adopt. If it isn't, they're making you better today. You don't have to know which future you're in to justify them.

**Be suspicious of decisions that are expensive to undo.** Freezing junior hiring because a CEO said engineers have twelve months left is a bet on a forecast with a bad record, and if it's wrong, the cost is a missing generation of senior engineers. The same goes for the other direction: a two-year platform commitment or a giant custom harness built around today's tools. Prefer decisions you can revisit in a quarter.

**Watch your own evidence, not the announcements.** Decide ahead of time what you'd need to see in your own teams to change course: cycle time, defect rates, how much of the work agents can finish without a rewrite. Then check those numbers rather than reacting to the latest keynote.

**Keep learning the tools, and keep the judgment.** The tools matter right now, and the developers who use them well are pulling ahead. The parts of the job that have survived every wave so far are judgment, problem framing, and knowing when something is done and correct. Invest in both. If everything does change, judgment is still what you'll want on hand.

Every year someone says the big change is one release away, and every year the teams that do well are the ones who kept working instead of waiting. I'm optimistic about where this goes, because innovation has always created more opportunity than it destroyed. But optimism only pays off if you adapt, and that work is worth doing whichever model shows up next.

---

*This is my personal read on the industry as of December 2026, and a follow-up to my mid-year take, [Wishful Thinking?](/2026-06-17-wishful-thinking/). Sources: Amodei at the [Council on Foreign Relations](https://www.cfr.org/event/ceo-speaker-series-dario-amodei-anthropic) (March 2025) and [at Davos](https://www.entrepreneur.com/business-news/ai-ceo-says-software-engineers-could-be-replaced-in-months/502087) (January 2026); [Redwood Research](https://blog.redwoodresearch.org/p/is-90-of-code-at-anthropic-being) on Anthropic's code share; [Zuckerberg](https://www.itpro.com/software/development/a-sign-of-things-to-come-in-software-development-mark-zuckerberg-says-ai-will-be-doing-the-work-of-mid-level-engineers-this-year-and-hes-not-the-only-big-tech-exec-predicting-the-end-of-the-profession); [Garman](https://www.entrepreneur.com/business-news/amazon-web-services-ceo-ai-will-code-for-software-engineers/478800); [Answer.AI's Devin evaluation](https://www.answer.ai/posts/2025-01-08-devin.html); [Hinton on radiologists](https://fortune.com/2026/05/04/godfather-of-ai-geoffrey-hinton-radiologists-future-of-work-tech-ai-job-anxiety/); [Yourdon](https://www.datamation.com/careers/american-programmers-still-alive-and-kicking/); [The Last One](https://en.wikipedia.org/wiki/The_Last_One_(software)); [FRED / Indeed software development postings](https://fred.stlouisfed.org/series/IHLIDXUSTPSOFTDEVE); [Anthropic's Peter McCrory in Fortune](https://www.fortune.com/2026/07/24/anthropic-peter-mccrory-dario-amodei-why-hasnt-it-killed-jobs/); [METR's 2026 update](https://metr.org/blog/2026-02-24-uplift-update/); [Stack Overflow 2026 Developer Survey](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/); [Stanford Digital Economy Lab, Canaries update](https://digitaleconomy.stanford.edu/news/canariesaug26/); [Indeed Hiring Lab on seniority](https://hiringlab.indeed.com/2026/07/23/the-labor-market-is-tilting-toward-seniority/); [Meta layoffs](https://fortune.com/2026/05/21/meta-10-percent-workforce-layoffs-ai-tech-success-is-not-a-given-8-thousand-employees-mark-zuckerberg/); [AI-attributed layoffs](https://www.hcamag.com/us/news/general/ai-blamed-for-121401-job-cuts-but-the-labor-data-isnt-buying-it/594129); [Altman on AI washing](https://fortune.com/2026/02/19/sam-altman-confirms-ai-washing-job-displacement-layoffs/); [Suleyman](https://fortune.com/2026/02/13/when-will-ai-kill-white-collar-office-jobs-18-months-microsoft-mustafa-suleyman/); [Musk](https://www.businesstoday.in/technology/artificial-intelligence/story/elon-musk-says-ai-could-become-superhuman-by-2027-perform-almost-anything-in-the-digital-world-552243-2026-08-31); [Forrester Predictions 2027: Software Development](https://www.forrester.com/blogs/predictions-2027-software-development/); [AI Futures Project, Q3.5 Timelines Update](https://blog.aifutures.org/p/q35-timelines-update-looks-like-the).*
