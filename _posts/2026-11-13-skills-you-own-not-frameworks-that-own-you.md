---
title: "Skills you own, not frameworks that own you"
date: 2026-11-13 10:43:48 +0530
category: "AI Engineering"
tags: []
description: "I use coding agents every day. The more I use them, the more I notice a split in how people set them up. On one side are frameworks that want to own the whole process."
read_time: "3 min read"
---

I use coding agents every day. The more I use them, the more I notice a split in how people set them up.

On one side are frameworks that want to own the whole process. They come with names, phases, and a prescribed path from idea to merge. They promise fewer messy conversations and a cleaner pipeline. Spec kits and “do the work this way” packs are in this category.

I understand the appeal. A blank agent session can wander. A process can keep it on the rails.

The problem shows up the first time the process is wrong for your repo.

Maybe the ticket shape doesn’t match how you ship. Maybe the review step looks at the wrong things. Maybe a phase invents work you didn’t ask for. When the framework owns the workflow, those bugs are hard to see and harder to fix. You end up debugging someone else’s process instead of your product.

I want the opposite.

I want skills that are small, easy to change, and easy to throw away. The kinds I care about are the ones that encode a practice I already use: how I want tests written, how I want a hard bug diagnosed, how I want a change reviewed against the spec, and how I want a conversation turned into tickets I can actually sequence. Each of those should be a file I can read, edit, and keep in git.

That is closer to how I already think about the work around the model. In [an earlier note](https://iamabdulaziz.com/blog/the-ai-harness-is-becoming-the-real-engineering-layer/) I called that layer the harness: context, tools, verification, retries, the decision of what to include and what to leave out. Skills are a way of putting pieces of that harness in the open, where you can change them.

They should be written so they are not tied to one model, even if the way you install them still depends on the agent you use. They should compose. A skill you invoke by name can call a smaller one the agent can pick up on its own. What they should not do is take the wheel for the entire project and hide the seams.

You can still learn from other people’s libraries. [Matt Pocock’s public skills repo](https://github.com/mattpocock/skills/) is a good example of this stance: small, composable skills for day-to-day engineering, even though it still has a preferred way of working. The useful move is not to install a second operating system. It is to take the pieces that fit, rewrite them for your codebase, and leave the rest.

If I cannot explain a step, I don’t want it running unattended. If I cannot change a step this afternoon, I don’t really own it.

Frameworks that own the process can look impressive in a demo. Skills you own will still be there when the demo is over, and when the work gets specific.
