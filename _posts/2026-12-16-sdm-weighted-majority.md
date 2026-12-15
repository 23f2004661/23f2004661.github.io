---
layout: post
title: SDM / Weighted Majority
date: 2026-12-16 00:10:00+0530
description: How to combine advice from many experts, and our first look at regret.
tags: online-learning experts regret
categories: SDM
giscus_comments: false
related_posts: false
pseudocode: true
toc:
  sidebar: left
---

**SDM series.** Start with [What is SDM?]({% post_url 2026-12-15-sdm-what-is-sdm %}).

## The Problem

Imagine you have several stock market experts to choose from, and you must decide whose advice to follow. Instead of trusting just one person blindly, how can you combine their opinions to make the smartest daily investment decisions?

## Setup

> **Note:** This is a simplified setup to build intuition for the topic.

Suppose we have **$N$ stock experts** and we play a game over **$T$ rounds** (days). We make **no statistical assumptions** about the data—the stock market could behave completely unpredictably.

Here is how each round works:

1. **Gather Advice:** Every expert predicts whether a specific stock will go up (`1` = invest) or down (`0` = do not invest).
2. **Make a Decision:** Our algorithm combines all the experts' advice to decide whether to invest (`1`) or not (`0`).
3. **Observe the Outcome:** At the end of the day, the true outcome is revealed (the stock either goes up or down), showing us which experts were right and which were wrong.
4. **Penalize Mistakes:** Every expert who predicted incorrectly gets penalized (their "weight" or trust score is reduced).

This cycle repeats for all $T$ rounds.

## Regret

Since we have no assumptions about the future, we cannot expect to make zero mistakes. Instead, we measure our performance by comparing ourselves to the **single best expert in hindsight**. 

The difference between the number of mistakes our algorithm makes and the number of mistakes the best expert made is called **regret**. Our goal is to design an algorithm that quickly learns who the reliable experts are, keeping our regret as small as possible over time.

## The Algoritm

```pseudocode
\begin{algorithm}
\caption{Weighted Majority}
\begin{algorithmic}
\REQUIRE $$N$$ experts, parameter $$\epsilon$$ between 0 and 1/2
\STATE Set $$w_i = 1$$ for every expert $$i$$
\FOR{$$t = 1$$ \TO $$T$$}
    \STATE Observe the prediction $$x_i^t$$ of every expert
    \STATE Let $$W_1$$ be the total weight of experts predicting 1, and $$W_0$$ for those predicting 0
    \STATE Predict 1 if $$W_1 \ge W_0$$, otherwise predict 0
    \STATE Observe the true outcome $$y_t$$
    \FORALL{experts $$i$$}
        \IF{$$x_i^t \ne y_t$$}
            \STATE $$w_i = (1 - \epsilon) \, w_i$$
        \ENDIF
    \ENDFOR
\ENDFOR
\end{algorithmic}
\end{algorithm}
```

