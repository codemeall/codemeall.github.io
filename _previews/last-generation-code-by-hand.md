---
title: "We Might Be the Last Generation to Write Code by Hand"
category: AI Engineering
tags:
  - SoftwareEngineering
  - AIAgents
  - EngineeringPractice
description: "We might be the last generation to write code by hand. That is not the same as being the last generation of programmers."
read_time: "5 min read"
---

I keep seeing the claim that we are the last generation of programmers. I don't think that's right. The title above is the claim I do want to make: we might be the last generation to write code by hand.

Programming is not ending. What is fading is the habit of learning the craft by typing every line yourself. Plenty of engineers, me included some days, still write most of their code by hand. But the shift is far enough along that I don't want to pretend the old default will hold.

## The claim I actually believe

I still write code. I expect I'll keep writing code. Some problems are faster to solve with my own hands, and some changes are too risky or too strange to hand off.

But more of my week now looks like this. I write a spec for a feature. I break that spec into tickets, each with a clear outcome, the files it should touch, and what "done" means. An agent picks up one ticket, implements it, runs the tests, and commits. Then I review the diff, and I'm the one who decides whether it ships.

That loop is still early. Agents get stuck, tests get missed, and a green commit can still be wrong. Sometimes the tests never covered the case. Sometimes the agent wrote assertions that lock in its own mistake. None of that changes the direction. Less of the job is typing. More of it is deciding what to build and checking what came back.

I don't see this as a downgrade. The thinking that used to happen while I typed now has to happen before the agent starts, and again after it finishes.

## What stays human

A good agent can produce a plausible change in minutes. It cannot be accountable for that change.

When production breaks, nobody wants to hear that the model was confident. A lead still has to explain what happened, fix it, and decide what we will not ship that way again. That ownership does not transfer.

Ownership isn't the only part that stays human.

**Judgment.** What should we build, and what should we refuse? Which shortcut will hurt us later? An agent will happily implement a bad idea with tidy code.

**Systems thinking.** A change can be locally correct and still be wrong for the system. A mobile client, a backend, and a flaky dependency don't fail in isolation. Someone has to hold the whole path in their head.

**Taste.** Readable names, boring designs, the smallest change that solves the real problem. Taste is how you notice that a solution works and is still the wrong one.

**Debugging the unknown.** Agents are useful when the failure is already in the stack trace. In my experience they help much less when the system is lying to you, or the bug only happens on a real device, or you're looking at a failure you have never seen. That work still starts with a human who can form a hypothesis.

## We have been here before

I want to be careful with the history, because this is where essays like this usually overreach.

In 1955, Grace Hopper gave a talk on automatic coding, the work that became compilers. She said it "may, someday, replace the coder or release him to become a programmer." She was also clear about the limit: "these routines cannot define a problem nor adapt it to a computer. They only eliminate the clerical part of the job." ([Hopper, 1955](https://bitsavers.org/pdf/univac/HopperAutoCodingPaper_1955.pdf))

That split is almost too neat for a modern essay, so I won't claim she predicted large language models. "Coder" was a real job title then. Coders turned a program into machine instructions. Programmers and analysts defined the work. Automatic coding went after the first job. The second one remained.

Thirty years later, in 1986, Frederick Brooks made a related point. In [No Silver Bullet](https://www.cs.unc.edu/techreports/86-020.pdf) he wrote that the hard part of building software is "the specification, design, and testing of this conceptual construct, not the labor of representing it and testing the fidelity of the representation." High-level languages had already removed a huge amount of accidental work. The essential difficulty was still there.

Today's agents reach further than the compilers Brooks had in mind. They can propose designs and write tests, two of the essential tasks he listed. That doesn't make those tasks less essential. It means I have to own the definition of done, and the tests that prove it, not just read the diff.

Compilers didn't end programming. High-level languages didn't end it either. Each of those waves made it cheaper to produce software, and as far as I can tell, demand grew each time.

The pattern is not a law. This wave is broader. An agent can draft a whole feature, not just a snippet or a compiled instruction. Firms may try to skip the human part anyway. That can hollow out people who only ever practiced the typing, and it can produce fluent software nobody understands well enough to own. I still trust one lesson: when representation gets cheaper, someone still has to stand behind the result.

## What I would tell an engineer, especially a junior

First, still learn the fundamentals, deeply. You can't review a change you can't read. You can't own a production failure you can't debug. Languages, data structures, memory, networking, concurrency, how a request moves through your stack: this isn't nostalgia. This is the literacy the new workflow assumes.

Second, practice writing specs and tickets. If an agent can only succeed when you stand over it, the spec is not done. Say what should change, what must not change, how you will test it, and where the edges are. Check the tests as carefully as the code. This is design work. It used to be hidden in the way you typed. Now it has to be visible, or the agent will invent the design for you.

Third, read more code than you write. My first encounter with a change is often the diff. That's fine, as long as I don't stop there. Open the surrounding files. Trace the path. Ask why this approach, and what it will break. The engineers who stay useful will be the ones who can tell a good change from a merely fluent one.

Fourth, keep your hands in the code often enough that your intuition doesn't go soft. Use agents to go faster, and to learn, not to skip the understanding. I wrote about [that risk](https://iamabdulaziz.com/blog/ai-is-changing-our-relationship-with-code/) earlier this year. Let the agent type, but do not let it be the only one who has lived in the file.

If you're early in your career, this can feel unfair. You're being asked to review work you've had less time to learn how to write. The way through is to keep writing enough that review is earned, and to treat every agent diff as a lesson, not just a shortcut.

## The title, restated

We might be the last generation that learned this craft by writing every line by hand. That should change how we train people, and how we spend our own practice time.

We're not the last programmers. The job remains: decide what to build, describe it clearly, check the result, and stand behind it when it meets the real world. The hard part was never the typing. Code was always a tool. Engineering was the job, and AI is making that harder to ignore.
