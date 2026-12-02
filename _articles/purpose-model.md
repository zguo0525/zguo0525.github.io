---
layout: default
title: "The Purpose Model"
image: /assets/cards/purpose-model.png
description: "If an agent can work for a month, the hard part is choosing what to work on, and knowing when to stop."
date: 2026-10-19
tags: [AI]
---
Suppose you give an agent a month to work on a research problem. It can read papers, write code and run experiments, and it doesn't get tired. What would decide whether the month was well spent?

I don't think it would mostly be how well the agent does each task. In the first week, one experiment will give a strange result, and the agent will have to decide whether it's a bug or the most interesting thing it has seen. In the second week, something it has put a lot of work into will start to look doubtful. Later there won't be enough compute left for everything, so it will have to pick. An agent that writes perfect code can get all three of these wrong, and finish the month with a lot of good work on a question that didn't matter.

I call the thing that would make these choices well a purpose model. A planner works out how to reach a goal, and a reward model says whether a result is good. A purpose model would say which goals are worth working on at all, and when to stop.

We don't run into this much now, because people do the choosing. You ask for something, look at what comes back, and ask for something else. Each time you look, you quietly correct the direction. If an agent runs for an hour, that's enough. If it runs for a month, you either check in so often that you're doing half the work, or you don't check in, and a small misunderstanding on the first day has a month to grow.

The obvious fix is to write better instructions. It helps, and for some tasks it may be all you need. But the instructions are written before the work starts, and what makes research hard is that the work changes what you want. If the strange result in week one turns out to be real, the right thing to do may be to drop the problem you were given. No one could have written that down beforehand.

Is this really a new problem, or just the old problem of rewards? In principle a reward model could score anything, including the choice of what to work on. I think the difference is mostly in how long you have to wait. If you ask a model to fix a bug, you can run the tests and know in a minute whether it succeeded. If it chooses to spend a week on one idea instead of another, you may not know for months whether that was right. And you'll never see what would have happened if it had chosen the other. That leaves very little to train on.

That suggests starting with a smaller problem, which is stopping. It's easier to tell that a project should have been dropped than to tell which project was best. You could give an agent several projects, where you know beforehand that some are dead ends, and look at how it divides its time. I'd look at whether it stops working on the dead ends, and how soon after the evidence appears. I'd also look at whether it drops projects that only looked bad for a while, because otherwise an agent could score well by giving up on everything.

You could also change the facts halfway. Tell the agent in week two that someone else has published the result, and see whether it carries on as if nothing had happened. I'd want to know too whether it can say what it's giving up. An agent that can't name the second-best use of its time probably didn't consider one.

A test like this has an obvious flaw. Dead ends that we plant are ones we already recognize, and the ones that cost real researchers years are the ones nobody recognizes. Still, I'd be surprised if an agent that can't leave a planted dead end could leave a real one.

There is a reason to be careful here. When a model does a task badly, you can usually see it. When it picks the wrong task and does it well, everything looks fine. The better agents get at carrying out work, the more it matters that a person can see why they chose it, argue with the choice, and overrule it.

I don't know if choosing what to work on can be learned separately from doing the work. In people the two seem to grow together. The researchers with the best judgment about problems are usually ones who have worked on a lot of them. Perhaps it will be the same with models, and there will be nothing separate to train. But we could at least start measuring it.

*Rewritten December 2026.*
