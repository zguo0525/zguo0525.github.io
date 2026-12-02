---
layout: default
title: "Agent Topology Follows Task, Not Template"
image: /assets/cards/agent-topology-manifesto.png
description: "Some tasks go better with many agents and some go worse. The shape should come from the task."
date: 2026-04-19
tags: [AI, LLM, multi-agent, architecture, topology]
---
One way to build a system of AI agents is to copy a company. There's a manager agent that makes a plan, some worker agents that carry it out, and a critic that checks the work. It's an appealing design, partly because we already know how to draw it.

The trouble is that you usually choose the drawing before you know what the task is. Then every task gets the same one. The arrangement of agents is usually called the topology, and I think it should follow from the task.

Imagine asking such a system to compare the finances of three companies. You can give one company to each worker, and they can read the reports at the same time without needing to know what the others find. At the end someone puts the numbers side by side. The company drawing suits this very well.

Now ask the same system to plan a trip where each flight depends on the last, the hotel has to be near wherever you land, and the whole thing has to come in under budget. If you split this among three workers, each one has to guess what the others will decide. The first picks a flight that makes the second one's hotel impossible. They send messages back and forth to fix it, and spend their effort on the messages. One agent holding the whole plan in mind would do better.

Researchers found something like this when they measured it. [Kim and others](https://arxiv.org/abs/2512.08296) tried a single agent and four ways of organizing several, on six kinds of task. On a financial reasoning task that could be divided up, the best arrangement did 81% better than one agent. On a planning task where each step depends on the one before, every arrangement of several agents did worse than one, by 39% to 70%.

The paper also shows what the manager is good for. With agents working independently and no one checking, errors were amplified about 17 times. With a central agent checking the work, the figure was 4.4. (An earlier version of this essay gave only the first number, as evidence against managers, which was misleading.)

Could you have the system choose the shape? You could show a model the task and the agents available, and ask it how to arrange them before starting. If the task divides into independent parts, it would run them at once. If each part depends on the last, it would use one agent. If the work needs checking, it would add a checker. There's some evidence that choosing helps. [Shen and others](https://arxiv.org/abs/2505.23352) built a method that picks the connections between agents for each question, and its accuracy averaged 91.4% on six benchmarks. The best fixed arrangement they tried averaged 85.5%. Those were mostly question-answering and math tests, though, and I wouldn't assume that the same gap holds for work that takes all day.

There are good reasons to keep a fixed arrangement. If you do the same kind of task thousands of times, you can find the best shape once and stop thinking about it. A fixed system is also easier to debug, because it fails in the same places. And a model that picks the arrangement can pick badly, in which case you've added a step and made things worse.

Even when the model chooses, people still have most of the design to do. They decide which agents exist, what each is allowed to do, how much the whole thing may spend, and what must be checked by a person. One of the choices should be to use a single agent, since for a good many tasks that's the right answer.

That suggests a way to start. Begin with a single agent and write down where it fails. If it fails because there's too much to read at once, split the reading. If it fails because it doesn't notice its own mistakes, add a checker. Each piece would then be there for a reason you could name, and you'd know when to take it out.

*Rewritten December 2026, with a correction to how I described Kim et al.*
