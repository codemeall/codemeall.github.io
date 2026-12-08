---
title: "Code Was Always the Tool. Engineering Was the Job."
category: AI Engineering
tags:
  - SoftwareEngineering
  - AIAgents
  - EngineeringPractice
description: "Generating code got cheaper. Reading it, verifying it, and owning it did not. Here's how that shows up in a spec and ticket loop."
read_time: "4 min read"
---

I heard a line that I keep coming back to: programming is a tool for engineers. AI doesn't replace the engineer. It changes how the programming gets done, and the engineering work remains.

I think that's right, with a caveat. If you only hear the slogan, it can sound like code got cheap and the job became pure thinking. That's not what I've seen. Generating the change got cheaper. Reading it, verifying it, living with it, and owning it did not.

I wrote about [why this shift is happening](/blog/last-generation-code-by-hand/) in an earlier post. This one is about how the work actually looks once you treat code as the tool.

The loop I use is simple to describe. I write a spec for a feature. I break it into tickets, each with a status, the outcome it should produce, the files it may touch, and what it's blocked by. An agent picks up a ticket that's ready, implements it, runs the tests, and commits. Then I review the result. The blocked-by field isn't paperwork. If a ticket starts before its dependency exists, I've seen the agent invent one.

That's only the setup. What follows are three kinds of miss only a person still catches. I've run into each of them.

## A change that was right in the file

The ticket is clear. The agent stays inside the files it was given. The tests go green. The diff is tidy, sometimes tidier than what I would have typed on a tired evening.

And it's still wrong.

On the feature-docs skill, `check` did what the ticket asked: it inspected overview citations and skipped the local planning folders. The tests stayed green. On a real three-document record, about a hundred references pointed at planning files and private IDs that existed only on my machine, and `check` still passed. A colleague with a fresh clone could not follow the docs. I later made those references a failing finding, in [feature-docs 3.0.0 (in the feature-init repo)](https://github.com/codemeall/feature-init/pull/19).

The change did exactly what the ticket asked, in the place the ticket named, and still didn't fit the system around it: docs that pass a check are not docs a teammate can use.

A green test run doesn't settle the question that matters: whether the change belongs, and what else it touches. Those tests were written for this ticket. None of them read the docs the way a stranger with a fresh clone would. The agent can be locally perfect. It can't see the rest of the system.

## A trade-off the ticket never made

A lot of tickets describe an outcome and leave the cost unsaid. "Make this reliable." "Handle the failure." "Don't block the user." Those sound precise until you have to pick a side.

The ticket for the trigger-eval harness said to report precision and recall, and it never said what a timeout should do. The first implementation treated a timed-out or failed prompt as a reason to abort the whole run. After a real eval hit that, I changed it so a timeout is a skip, the run continues, and rates use only the prompts that scored. A truncated or one-class run also does not claim rates ([PR #16](https://github.com/codemeall/feature-init/pull/16)).

The agent picked a reasonable default and committed it as if the choice was obvious. Aborting suits a test run, but not a long, costly eval.

That's a trade-off call. It depends on what happens if you're wrong in production, not on what looks clean in the diff. The agent can implement any of the options. It doesn't know what being wrong costs you, so it shouldn't be the one choosing.

## A gap filled with confidence

The third case is the one I trust the least, because it looks finished.

The launch ticket in [agent-fleet](https://github.com/codemeall/agent-fleet) never said what to do if the worker's CLI was missing. The first implementation opened the session anyway and exited 0 when the CLI was missing or died right away. `wait` then returned a timeout and never reported that the worker had already died, and I kept treating the worker as running. I changed launch to refuse a missing CLI and to report an early exit, and I made `wait` surface that the worker had already died ([issue #69](https://github.com/codemeall/agent-fleet/issues/69), fixed in [PR #93](https://github.com/codemeall/agent-fleet/pull/93)).

When a ticket is silent on an edge, the agent's usual move is to fill the gap rather than ask. Nobody wrote down what happens when the CLI is missing, and the agent still produced a behavior. It's usually a plausible one. That's the problem. A plausible default, in a complete-looking diff, is easy to miss.

I've learned to read for the questions the ticket never asked. If the spec didn't say, the commit is a guess, even when the tests are green. The work is noticing the guess and deciding whether to keep it, change it, or send the ticket back.

## The part you still have to earn

I don't want to oversell the split. Engineering isn't a layer you float up into once the typing is handled. A lot of the judgment I trust in a review was built by writing code, by breaking things, and by sitting with a file long enough to feel when a change is off. If I stopped doing that, my reviews would get worse.

Producing a patch is cheaper than it used to be. Tools can speed up the review and the tests too. Deciding to trust the patch, and answering for it, doesn't get cheaper. It's easy to accumulate code nobody has really lived in, and that's when ownership gets thin. If you treat the generated code as the cheap part and skip the reading, you're not being promoted. You're just signing work you haven't done.

## What I take from that point

The point still holds, with the caveat I started with. You still have to catch the change that fits the file and not the system, make the call the ticket left open, and spot the guess that looks finished.

Let the agent do the programming with you. Don't let it sign for you.
