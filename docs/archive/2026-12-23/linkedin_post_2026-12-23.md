Claude Opus 5.6 at LOW effort scores 59 on Artificial Analysis's index for $1.42 a task. Opus 5.5 at MAX effort scored 55 for $12.22.

The model got better. The bigger change is where you set the dial.

Most teams set effort once, to the highest level they can afford, and never revisit it. With this release, that default may be costing you about 8x for a lower score, at least on the index that tracks it.

What's changed in the pipeline:

→ Thinking is always on; requests that turn it off now error. Low effort is the new floor, and it's a high floor (FrontierCode at medium: 56% vs 31% for Opus 5.5)
→ A safeguard classifier redirects a small share of requests (under 0.5% per category) to earlier models, so log which model actually answered
→ The top got cheaper too: Opus 5.6 at xhigh ties Fable 5.2 at max for about a tenth of the cost per task

Caveats: Anthropic and Artificial Analysis disagree by 10 points on Opus 5.5's Terminal-Bench score, and 5.6 regresses on a couple of evals. Measure on your own harness.

The move: start at Low, check the output, escalate only the failures.

Question for you: on your workload, is the gap between Low and Max closer to six points, or much larger?

Full breakdown with a redrawn pipeline diagram: [link to Medium article]
