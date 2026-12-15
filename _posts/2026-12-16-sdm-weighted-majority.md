---
layout: post
title: SDM / Weighted Majority (Online Learning)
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

Here is how each round works (mathematically given below):

1. **Gather Advice:** Every expert predicts whether a specific stock will go up (`1` = invest) or down (`0` = do not invest).
2. **Make a Decision:** Our algorithm combines all the experts' advice to decide whether to invest (`1`) or not (`0`).
3. **Observe the Outcome:** At the end of the day, the true outcome is revealed (the stock either goes up or down), showing us which experts were right and which were wrong.
4. **Penalize Mistakes:** Every expert who predicted incorrectly gets penalized (their "weight" or trust score is reduced).

This cycle repeats for all $T$ rounds.

## The protocol (Mathematical notation for the above setting):

To formalize this game mathematically, suppose we have $d$ experts and play over $T$ rounds. In each round $t \in \{1, \dots, T\}$:

1. **Receive expert advice:** We observe a binary vector $\mathbf{x}^t \in \{0, 1\}^d$, where each entry $x_k^t \in \{0, 1\}$ represents the prediction of the $k$-th expert for round $t$. *(Note: If you prefer calling this advice vector $\mathbf{w}^t$, you can write $\mathbf{w}^t \in \{0, 1\}^d$ here—just keep in mind that $\mathbf{w}$ is commonly reserved for the experts' internal trust weights!)*
2. **Make a prediction:** Based on the advice received, our algorithm outputs a prediction $\hat{y}^t \in \{0, 1\}$.
3. **Observe the true outcome:** Nature (or the market) reveals the true label $y^t \in \{0, 1\}$ at the end of the day.
4. **Update internal state:** We compare each expert's prediction against $y^t$ and update our internal trust weights accordingly before moving to round $t + 1$.


## Regret

Since we have no assumptions about the future, we cannot expect to make zero mistakes. Instead, we measure our performance by comparing ourselves to the **single best expert in hindsight**. 

The difference between the number of mistakes our algorithm makes and the number of mistakes the best expert made is called **regret**. Our goal is to design an algorithm that quickly learns who the reliable experts are, keeping our regret as small as possible over time.

Mathematically this can be written as:
$$
R_T(\text{WA}) = \underbrace{\sum_{t=1}^{T} \mathbb{I}(\hat{y}^t \ne y^t)}_{\text{Algorithm's mistakes}} - \underbrace{\min_{k \in \{1, \dots, d\}} \sum_{t=1}^{T} \mathbb{I}(x_k^t \ne y^t)}_{\text{Best expert's mistakes}}
$$


## Sublinear Regret

Our ultimate goal is to design an algorithm that identifies and follows the best expert as quickly as possible. The faster our algorithm adapts, the sooner it begins making optimal daily decisions. 

Mathematically, we capture this learning behavior through **sublinear regret** (often called the *no-regret* property). Instead of looking at the total accumulated regret $R_T(\text{WA})$, we look at the **average per-round regret** $\frac{R_T(\text{WA})}{T}$.

If our total regret grows strictly slower than the number of rounds $T$—meaning $R_T(\text{WA}) = o(T)$—then the average per-round regret vanishes as $T$ grows large:

$$
\lim_{T \to \infty} \frac{R_T(\text{WA})}{T} = 0
$$

Intuitively, this guarantees that as the days go by, our algorithm's average mistake rate becomes indistinguishable from that of the single best expert in hindsight.

## The Weighted Majority Algorithm

How do we actually decide whether to predict `1` or `0` in each round? The **Weighted Majority** algorithm solves this by maintaining a trust weight \(w_k\) for every expert \(k \in \{1, \dots, d\}\). 

At the start of the game, we have no reason to trust one expert over another, so everyone begins with an equal weight of \(w_k = 1\). In each round t:

1. **Weighted Vote:** We sum the weights of all experts predicting `1` (W₁) and compare it against the sum of weights of all experts predicting `0` (W₀). We simply go with whichever side holds the heavier total weight.
2. **Multiplicative Penalty:** Once the true outcome \(y^t\) is revealed, every expert who made a mistake has their weight multiplied by (1 - ε), where ε ∈ (0, 1/2) is a fixed learning rate parameter. Experts who guessed correctly keep their weight unchanged.

By shrinking wrong experts' weights exponentially over time, bad advisors quickly lose influence while reliable experts dominate the vote.

```pseudocode
\begin{algorithm}
\caption{Weighted Majority}
\begin{algorithmic}
\REQUIRE $$d$$ experts, learning rate parameter $$\epsilon \in (0, 1/2)$$
\STATE Initialize $$w_k = 1$$ for every expert $$k \in \{1, \dots, d\}$$
\FOR{$$t = 1$$ \TO $$T$$}
    \STATE Observe expert predictions $$\mathbf{x}^t \in \{0, 1\}^d$$
    \STATE Let $$W_1 = \sum_{k : x_k^t = 1} w_k$$ and $$W_0 = \sum_{k : x_k^t = 0} w_k$$
    \STATE Predict $$\hat{y}^t = 1$$ if $$W_1 \ge W_0$$, otherwise predict $$\hat{y}^t = 0$$
    \STATE Observe the true outcome $$y^t \in \{0, 1\}$$
    \FORALL{experts $$k \in \{1, \dots, d\}$$}
        \IF{$$x_k^t \ne y^t$$}
            \STATE $$w_k \leftarrow (1 - \epsilon) \, w_k$$
        \ENDIF
    \ENDFOR
\ENDFOR
\end{algorithmic}
\end{algorithm}
```

## Proving Regret Guarantees Without Running the Algorithm

Before diving into the proof, what exactly is a **regret bound**? Simply put, it is a mathematical ceiling—an upper limit on how much regret our algorithm can ever accumulate over $T$ rounds, expressed cleanly in terms of the number of rounds $T$, the number of experts $d$, and our penalty parameter $\epsilon$.

Right now, the Weighted Majority algorithm makes strong intuitive sense—penalizing wrong experts should naturally push trustworthy ones to the top. However, in an adversarial world where the market can behave completely unpredictably, intuition alone is not enough. How do we know a clever sequence of outcomes won't trick our algorithm into making bad decisions forever?

This is where the **power of mathematics** shines. Without ever running the algorithm or testing it on countless stock market scenarios, we can use pure math to prove exactly how small our regret will be. By tracking how the total weight of all experts shrinks whenever our algorithm makes a mistake, we get an **ironclad worst-case guarantee** on our regret that holds across *every possible sequence of events*—even ones we haven't imagined yet.

Even better, proving this regret bound before ever executing the algorithm gives us two huge advantages:
1. **Proof of Learning:** It confirms whether our regret actually grows sublinearly (guaranteeing that our algorithm truly converges toward the best expert).
2. **Optimal Tuning:** It shows us the exact math behind choosing the best penalty parameter $\epsilon$ to minimize our regret right out of the gate.
