2.3 million agent-generated leads. 270 published hypotheses. 4 tested in a lab.

That's the funnel behind Anthropic's Claude Conjectures, released December 17 with a technical paper and an open catalog of biology conjectures.

The headline is "AI finds new biology." The engineering lesson is different: generating hypotheses got cheap. Choosing which ones to test did not.

How the filter works, per the paper:

• Agents read raw DNA without tools or organism names, then other agents critique, check the literature and try to reproduce each lead.
• A blind model grader scores each lead on a 5-point rubric for how much it would matter *if true*. Likelihood is scored separately later.
• About 2,000 of 60,000 forum posts got human engagement. 17 scientists reviewed about 690. That's the real throughput limit.

The strongest result isn't the count. Given only the data with species names hidden, the newest internal model restated a conjecture's central claim in 99.7% of attempts. With the data withheld, it managed one.

If you build agent pipelines, this is a recommender system: cheap candidates, a ranker, human raters, an expensive final test. The piece still missing is the loop from lab results back to the ranker.

Question for builders: what's the ratio of outputs your agents generate to outputs a human actually reads?

Full breakdown, with a redrawn diagram: [link to Medium article]

#AIEngineering #AIAgents #AppliedML #LLMOps
