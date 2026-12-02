---
layout: default
title: "What I Learned During the Siri Makeover"
image: /assets/cards/what-i-learned-during-the-siri-makeover.png
description: "Summarizing notifications sounds easy. It turned out to be a good lesson in why AI features are hard to ship."
date: 2025-08-04
tags: [Apple Intelligence, Siri, AI, product, privacy, LLM, on-device, ChatGPT, OpenAI, growth]
---
Imagine a family group chat with fourteen unread messages. Your sister says the dinner is a disaster. Your brother says he's calling the police. Your mother sends a picture of a burnt pie. Anyone in the family knows what's going on, and could tell you in a few words.

Now ask a model to do it. It has the messages, but it doesn't know that your brother says things like that. It may not know who your mother is. The summary has to be very short, so it says something like "Dinner disaster; brother calling police," and you open your phone in a panic.

Summarizing notifications looks like one of the easiest things you could ask of a language model. When Apple shipped it in 2024, [a reviewer at Ars Technica found](https://arstechnica.com/apple/2024/11/apple-intelligence-notification-summaries-are-honestly-pretty-bad/) that the summaries were often wrong, usually odd and sometimes funny. From outside, the natural conclusion was that the model was too small. I don't think size was the main problem.

Much of the difficulty came from what the model was allowed to see. To get a joke you need to know the people. That means keeping some history of what they've said. But messages are about the most private thing on a phone, so there are good reasons to keep very little. And if the model runs on the phone, it can't read much at once or take long about it. Each of these limits is sensible. Together they mean that the model sees a few lines from the middle of a conversation and is asked what they mean. A stranger looking over your shoulder wouldn't do well either.

This suggests something about the order in which to do things. If you decide on the feature first and add the privacy limits afterward, you may end up with a feature that can't be done well within them. If you start from the limits, you can look for something that can. A summary of a delivery notice doesn't need to know who your brother is. A summary of a family chat does. You could ship the first and wait on the second.

The other thing that matters is being able to fix mistakes quickly. You can't predict in advance what people will write to each other. You have to look at where the summaries go wrong, make a test out of those cases, change the model, and check that nothing else broke. And then do it again, because people change what they write. How good the feature gets depends mostly on how fast you can go around this loop.

It's hard to go around quickly when several groups own parts of it. The Information [reported](https://www.theinformation.com/articles/apple-fumbled-siris-ai-makeover) that this was a problem for Siri, and that leaders changed their minds about whether to use small models on the device or a large one in the cloud. I won't add to that account. But anyone who has worked in a large company can see how it would happen. If one group trains the model, another owns the feature and a third decides what data may be used, then a single bad summary needs three groups to agree that it matters.

ChatGPT is the usual comparison, and it's not quite a fair one. OpenAI could release something rough, watch what people did, and improve it, because people who try a new website forgive a lot. Apple was changing something that a huge number of people already relied on. A wrong summary on your lock screen, under your mother's name, is worse than a wrong answer in a chat window, because you may act on it.

Still, Apple could have chosen a much smaller piece to begin with, say one kind of notification, and stayed there until the summaries were reliably right.

If I were starting such a feature now, the first thing I'd make would be a set of a few hundred real examples that people had agreed to share, with notes on what a good summary would say and what would be unforgivable. It's dull work, but without it you can't tell if you're getting better.

*These are my own views, not Apple's. I'm grateful for my time in the AIML Residency. Rewritten December 2026.*
