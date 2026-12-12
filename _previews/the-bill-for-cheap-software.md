---
title: "The Bill for Cheap Software"
category: AI Engineering
tags:
  - SoftwareEngineering
  - AIAgents
  - EngineeringPractice
description: "AI made producing software cheap and owning it expensive. Workslop and the SaaSpocalypse are two views of that same bill."
read_time: "5 min read"
---

In my last two posts I argued that [we might be the last generation to write code by hand](/blog/last-generation-code-by-hand/), and that [code was always the tool, while engineering was the job](/blog/code-was-the-tool/). Both came back to the same point: generating a change got cheaper, and reading it, verifying it, and owning it didn't.

This year that tension showed up in two places. Inside teams, people called it workslop. In the stock market, they called it the SaaSpocalypse. I don't think one caused the other, and the selloff had plenty of drivers that have nothing to do with code review. But I've found it useful to read them as two views of the same bill. AI made producing software cheap. It didn't make owning software cheap, and the cost of ownership has to land somewhere.

## Workslop is the cost moving downstream

The term comes from research by BetterUp Labs and the Stanford Social Media Lab, published in [Harvard Business Review in September 2025](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity). They describe workslop as AI-generated work that looks polished but lacks the substance to move a task forward, and BetterUp's report lists "code without context" among its forms.

Of the US desk workers they surveyed, 40% had received workslop in the past month. They estimated about 15.4% of the work people receive fits the description, and that each incident takes close to two hours to deal with, roughly $186 per employee per month.

What matters to me is who pays. The person who generated the work saved time. The person who received it spent that time, and usually more, figuring out what was missing. The cost moved from the author to the reader.

In software, the reader is the reviewer. In a [Linux Foundation survey from October 2026](https://www.linuxfoundation.org/press/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop), maintainers estimated that 25% of incoming pull requests are AI slop, and 31% on large projects. Only 35% of projects had a formal AI policy.

## What slop looks like in a diff

Slop in code rarely looks broken, which is why it's expensive. The tests pass and the diff is tidy. What's missing is context: why the system is shaped the way it is, and which behavior other parts of the product quietly depend on.

In my last post I wrote about two gaps I hit in my own tools. On my feature-docs skill, `check` did what its ticket asked. It inspected overview citations and skipped the local planning folders by design, and the tests stayed green. On a real record, about a hundred references still pointed at planning files and private IDs that only existed on my machine, so a teammate with a fresh clone couldn't follow the docs. In [agent-fleet](https://github.com/codemeall/agent-fleet), launch exited 0 when the worker's CLI was missing or died right away, and `wait` then returned a timeout without reporting that the worker had already died, so I kept treating a dead worker as running ([issue #69](https://github.com/codemeall/agent-fleet/issues/69)). In both cases the checks were green and the real failure mode was still sitting there.

Since then, I read every agent PR for three things:

- Tests that pass on paper and fail real use, because they were written for the same narrow ticket as the code.
- Silent assumptions, where the spec said nothing about an edge and the generated code picked a behavior anyway.
- Assertions that lock in the mistake, where the agent wrote both the code and the test that proves its own guess correct.

## The reviewer gets tired

There's some evidence that review quality slips as agent PRs become routine. A preprint, ["Habituation at the Gate"](https://arxiv.org/html/2606.22721), followed 400 repeat reviewers across 11,429 reviews of AI agent pull requests. As reviewers got used to agent PRs, approval rates rose from 30.1% to 36.8%, inline comments dropped by 22%, and review latency grew 3.5x. The authors don't establish causality, but the pattern suggests people were taking longer and saying less.

I recognize that pattern in myself. When the diffs keep coming and most of them look fine, reading turns into skimming. For me, review is a human control that gets thinner under volume.

## The SaaSpocalypse, seen from outside

The software selloff started around January 28, 2026, and accelerated after Anthropic released 11 plugins for Claude Cowork on January 30. By February 4, [Reuters reported](https://www.reuters.com/business/media-telecom/global-software-stocks-hit-by-anthropic-wake-up-call-ai-disruption-2026-02-04/) nearly $1 trillion wiped from global software and services stocks.

AI substitution wasn't the only reason. SaaS growth had been slowing, and seat-based pricing was already under pressure as teams did more with fewer people. [Foundation Capital](https://foundationcapital.com/ideas/taking-stock-of-the-saaspocalypse) describes pricing shifting from per-seat subscriptions toward usage and outcome models. Simon-Kucher's pricing research found that 41% of AI agents are still priced per seat, so that shift is far from done.

The substitution fear, that anyone could now generate the software they used to rent, is the part that connects to engineering. It prices the demo and forgets the ownership, which is the same step workslop skips.

[Jefferies' review of the year](https://www.jefferies.com/insights/markets/software-after-the-saaspocalypse-what-investors-learned-in-2026/) describes software revenue multiples falling from over 10x, a level set near the pandemic peak, to around 3.5 to 4x, then recovering to 5 to 6x. Security, data, and compliance-heavy software came back. Horizontal, SMB-focused, and thin workflow apps recovered slower and stayed under pressure.

That split matches what I see when I build. A thin wrapper around a form, a workflow, and a few API calls is close to what an agent can produce in an afternoon. A system of record has years of edge cases baked in, data that has to stay correct across migrations, audit trails, and security that has to hold against people trying to break it. You can generate a convincing demo of that quickly. Owning it correctly for five years is the product, and that part never got cheap.

## Who pays

When a teammate sends a polished document with no substance, the reader pays. When an agent opens a tidy PR with a silent assumption, the reviewer pays, and if the reviewer is tired, production pays later. When a company replaces a mature SaaS product with something it generated, it now owns the edge cases, security patches, compliance questions, and on-call rotation the vendor used to carry.

None of this argues against building with AI. I use agents every day. It argues for counting the whole cost. Habits I try to keep, in my own work and on client projects:

- Write the spec before the agent starts, including what must not change and what happens at the edges. If the spec is silent, the code will guess.
- Treat tests written by the same agent as the code as a draft, and check them as carefully as the change itself.
- Keep PRs small enough that a human can read them. Review capacity is the real limit.
- Have an explicit policy for AI-generated contributions, even a short one, so reviewers aren't inventing the standard each time.
- Before replacing a tool you pay for, list what the vendor owns today. Generation covers the initial build and very little of the rest.

Cheap generation is real and useful. But the bill for software was always mostly ownership, and it still arrives. The only question is whether you budgeted for it.
