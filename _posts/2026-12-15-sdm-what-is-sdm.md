---
layout: post
title: SDM / What is Sequential Decision Making?
date: 2026-12-15 23:30:00+0530
description: A quick tour of the three paradigms of sequential decision making - online learning, multi-armed bandits and reinforcement learning.
tags: online-learning bandits reinforcement-learning
categories: SDM
featured: true
giscus_comments: false
related_posts: false
---

Most of machine learning looks at a fixed dataset and makes a prediction. **Sequential decision making (SDM)** is different. You make a decision, see what happens, learn from it, and then decide again. The choices come one after another, and what you learn depends on what you chose.

There are three main paradigms, depending on what feedback you get and whether your actions change the world.

## 1. Online learning

Every round, you pick an action. Then you see how **every** option would have done, not just the one you picked. Think of following several weather forecasters and deciding each day whose advice to trust. Your choice doesn't change tomorrow's weather. The goal is to do almost as well as the best forecaster in hindsight.

## 2. Multi-armed bandits

Now you only see the result of the option **you picked**. If you show one ad, you learn how that ad did and nothing about the others. So you have to balance **exploring** (trying options to learn about them) with **exploiting** (using the best one you know). Your choice still doesn't change the world.

## 3. Reinforcement learning

Here your actions **change the situation you are in**. A move in a game changes the board, and a robot's step changes where it stands. Rewards can also arrive much later, so you have to think about long-term consequences, not just the next reward.

## Side by side

| | What you see | Do actions change the world? | Example |
|---|---|---|---|
| Online learning | Result of every option | No | Following weather forecasters |
| Bandits | Result of the chosen option only | No | Choosing which ad to show |
| Reinforcement learning | Result of the chosen option, often delayed | Yes | Playing a game |

## What's next

Each post in this series starts with `SDM /` in its title.
