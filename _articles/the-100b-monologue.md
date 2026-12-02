---
layout: default
title: "The Monologue"
image: /assets/cards/the-100b-monologue.png
description: "Reasoning models write out long trains of thought before they answer. That may not be the only way, and giving it up would cost something."
date: 2026-02-08
tags: [AI, reasoning, efficiency]
---
Ask a reasoning model a hard question and it may write several thousand words to itself before it gives you a paragraph. You wait for all those words, and you usually pay for them.

It's worth it for hard problems, because the answers are better. But it's a strange way to think. When you recognize a friend across the street, you don't reason your way to their name in sentences. People do plenty of thinking that never turns into words. Why should a model have to write everything down?

The reason is how the models are built. Each time one produces a word, it does a fixed amount of computation. Some of what we'd call thinking happens inside that, but if a problem needs more computation than fits, the model has to spread it over several words. Writing gives it more steps. It also gives it a place to keep intermediate results, the way paper does when you multiply large numbers. The words do real work, but it isn't obvious that they have to be words.

There are some early signs that they don't. In 2024 a group at Meta trained a model called [Coconut](https://arxiv.org/abs/2412.06769) that, in place of writing a word and reading it back, passes its internal state straight to the next step. On some logic problems that need a lot of searching, it did better than a model that reasoned in words, and used fewer steps. On grade-school math it did worse. [Another group](https://arxiv.org/abs/2502.05171) built a model of 3.5 billion parameters that repeats part of its own network as many times as a problem needs, without writing anything in between. It got better at reasoning tests as it was allowed more repetitions.

These are small models, the tests are narrow, and the results are mixed. But they do show that writing isn't the only way to give a model more time to think.

Would it be worth having? The clearest case is when there's no time to write. If you ask a question out loud, a pause of fifteen seconds feels like the line has gone dead. A robot reaching for a cup that has started to fall doesn't have time for a paragraph. In these cases the choice now is between a model that answers quickly and one that thinks, and it would be good not to have to choose.

Cost is the other reason. If a model writes five thousand words to give you an answer of two hundred, you're paying for the five thousand. On an easy problem most of them may not have been needed. On a hard one they may be what got you the answer, so how much there is to save depends on the problem.

There's a strong argument against all this. When a model thinks in words, we can read them. If it's planning to do something we don't want, the plan may be sitting there in English. A group of researchers from several labs [has argued](https://arxiv.org/abs/2507.11473) that this is a useful way to watch over AI systems, and one we could easily lose by accident. They say it's imperfect, since a model's written reasoning doesn't always show why it did something. But a model that thinks without words would take even that away.

I don't see a complete answer to this. You could imagine translating the hidden reasoning into words, but then you'd have to trust the translation. You could use hidden reasoning only where it can't do much harm. A robot catching a cup seems all right. An agent that can move money doesn't, at least until there's some other way to see what it's thinking.

So I still expect that models will do more of their thinking without words, because it's faster and it looks possible. But whoever does without the words will need some other way to check what the model is doing.

*Rewritten December 2026; first published as "The $100B Monologue." The dollar figure in that title had no source, so it's gone.*
