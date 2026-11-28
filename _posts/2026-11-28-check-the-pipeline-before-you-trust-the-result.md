---
layout: post
title: Check the pipeline before you trust the result
summary: Two papers rejected twice, and the bugs in my own code that I found afterward.
---
When a paper gets rejected, the easy story is that the reviewers missed the point. When both of my papers were rejected twice, the more useful story turned out to be in my own code.

## The result that should have worried me

Early in my deepfake detection work, I trained an Xception detector and checked its accuracy. On real images, it scored 98%. That looked great until I split the results by source. On fakes from each generator, accuracy was between 40% and 60%. For a yes-or-no decision, that is close to a coin flip.

The model had not learned to detect fakes. It had mostly learned to say "real." Because the data was imbalanced, saying "real" was usually right, and an overall number rewarded it.

That taught me to break every number down by group. It did not yet teach me to distrust my own pipeline.

## What I found after the rejections

After both papers had been rejected twice, I went back through the experiments. I found two problems.

First, the labels were flipped in two of the ablation variants. Those runs were not testing what I thought they were testing, so any conclusion drawn from them was about a different experiment.

Second, the train/test split leaked. Almost every video appeared on both sides. The test set was not new data, so a model could score well by recognizing videos it had already seen.

Neither bug was exotic. Both are the kind of thing you set up once at the start and then stop thinking about. That was the problem.

I rebuilt the split, reran the baselines, and revised claims that had been stronger than the results supported. It was a long process.

## Why these bugs are easy to miss

Both bugs made results look plausible, not broken. A flipped label in an ablation doesn't crash anything. It produces a number, and you read that number as evidence. A leaky split doesn't look wrong either. It makes everything look a little better, which is exactly what you were hoping for.

That's the trap. We debug results that look bad. We rarely debug results that look good.

## The rules I try to follow now

1. **Treat a suspicious result as a possible bug first.** If a result is surprisingly good, or doesn't fit with the others, check the pipeline before explaining it.
2. **Look past the aggregate number.** Report results per class and per source. Looking at each generator from the start would have exposed the Xception problem on day one.
3. **Split by the unit that matters.** For video data, ask what could end up on both sides of the split, and make sure the same video can't.
4. **Check the labels in every variant, not just the main run.** Ablations get less attention than the main experiment, so check them too.
5. **Say what was observed, not what it might mean.** "The model scored 98% on real images" is an observation. "The model detects deepfakes well" is a claim, and it was wrong.

## The larger lesson

I started doing research because a result I couldn't explain bothered me more than it pleased me. I wish I had turned that same feeling on my own pipeline sooner. An unexplained improvement and an unexplained failure deserve the same question: what is this number actually telling me?

Sometimes the answer is a new finding. Often, it's a bug. It's much better to find it yourself.
