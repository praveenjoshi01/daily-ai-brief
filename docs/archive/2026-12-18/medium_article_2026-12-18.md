# Title options

1. **(Recommended) Claude Conjectures: how Anthropic turned 2.3 million agent leads into 270 hypotheses worth testing**
   *Subtitle: 0.012% of leads survived. The interesting engineering is in the filter, not the generator.*
2. **What the Claude Conjectures headline doesn't tell you: 17 scientists were the bottleneck**
   *Subtitle: Agents produced about 2.3 million leads. Humans engaged with about 2,000 of them.*
3. **Claude Conjectures explained: the missing layer between agent output and a lab bench**
   *Subtitle: A five-stage funnel, a blind grader, and a 99.7% rederivation test, walked through component by component.*

---

# Claude Conjectures: how Anthropic turned 2.3 million agent leads into 270 hypotheses worth testing

If you've run agents in a loop over a big dataset, you know what comes back. Not one answer. Thousands of plausible ones, each written with the same confidence, and no cheap way to tell which ten deserve your afternoon.

On December 17, Anthropic published the largest public example of that problem I've seen. Claude agents working over public genomic and protein data recorded **about 2.3 million unique research leads**. After agent review, a blind model grader, a forum and 17 scientists, **270** became published conjectures. That is about 0.012%. Four have been tested in a lab so far.

> Generating hypotheses got cheap. Choosing which ones to test did not.

[PRAVEEN: 1–2 sentences, only if true — have you had an agent pipeline produce more candidates than your team could review? What did you do with the overflow?]

**Where to find it:** "Scaling agentic discovery reveals anomalous biological phenomena," Peter H. Yoon, Jonah Kallenbach, Tianyi Peng, Raul S. Molina and 16 co-authors, Anthropic, December 17, 2026 (technical paper PDF), plus the announcement "Introducing Claude Conjectures" and the open catalog at conjectures.claude.com. The models doing most of the work, "Model 4" and "Model 7", are internal and unreleased.

## What this post covers

- **The problem it solves:** why biology can't use the "just verify it" trick that works for maths and code
- **How it works:** the five stages from raw DNA to a lab bench
- **The diagram:** who does the filtering at each stage, and the loop I think is missing
- **The bridge:** why this is a recommender system with a wet lab on the end
- **What the evidence says:** model upgrades, team size and the rederivation test, ranked
- **Limitations I'd name:** three, including two about the paper itself
- **What to take from it:** one thing to do in your own pipeline

## The problem it solves

Agents have made big gains in maths and software, where verification gives instant feedback. In biology, most questions are answered by slow, costly experiments, so the judgement about *which* hypothesis to test carries most of the weight. The authors argue public datasets have grown faster than the expert judgement needed to read them, and classic pipelines only detect features chosen in advance.

Anthropic's bet is that agents can supply that judgement. The catch: open-ended agents don't produce one finding. They produce millions.

**Takeaway:** the generator was never the hard part. The ranking is.

## How it works

The paper describes three research campaigns and a shared filtering path. Here it is in pipeline order.

### Stage 1. Data staging

Three datasets: about 601 billion bases of raw DNA from 533,564 genomes, read in windows of up to 64 kb *without tools or the organism name* ("genome gazing"); 127,994 published protein clusters; and 2.27 million protein structures compared all-by-all with VIA-align, an aligner the agents wrote themselves.

Why it's interesting: hiding the organism name forces the model to reason from sequence rather than recall what it read about that species.

### Stage 2. Generation and first-pass checking

In genome gazing, models made about 280 million scored observations. The top 1.5% went to tool-using agents for up to four hours of checking each; the 3.8 million reports not refuted counted as leads. Deduplication merged leads by wording, and because a model judged 62% of 600 sampled merges correct, the authors *estimated* about 2.1 million unique leads.

Why it's interesting: even the *count* of leads is a model-estimated number. Keep that in mind when you see "2.3 million."

### Stage 3. Agent review

About 331,000 leads were flagged and reviewed by other agents: critique, literature checks, reproduction attempts. Agents then posted about 60,000 to a forum. A classic generator–critic split, at a scale no human team could read.

### Stage 4. The grader

Every scaling result rests on one score. Model 7 rated each lead two or three times on a five-point rubric, blind to which model wrote it, guided by about 50 scientist-assessed examples. A 4 or 5 is "top-rated." The key detail: it assumes the lead's broadest supported claim is *true* and scores how much that would matter.

Why it's interesting: it separates "is it important?" from "is it right?" Sound design, but it means the scaling charts measure importance, not correctness.

### Stage 5. Humans, then the lab

Scientists engaged with about 2,000 forum posts. About 690 went to 17 scientists; agents rechecked them and *narrowed each claim to match its evidence*. Claude and the scientists ranked them by impact, odds of being true, novelty and quality, and the top was hand-curated into 270. Then the lab tested four:

- **FRIDGE**, a new RNA-guided DNA-cutting enzyme family: 4 of 24 orthologs cut at the predicted 8 bp sites. The paper says it worked in the first experiment because agents had already specified the guides and targeting rules.
- **The ebg operon in E. coli**, whose substrate was unknown for over 50 years: agents proposed a collagen breakdown product, and the enzyme cleaved it.
- **Coral restriction-like nucleases** (3 of 12 active) and **inteins in animal genomes** (5 of 5 spliced).

**Takeaway:** five stages, and only the first one is "the AI doing science." The other four are filtering.

## The diagram

![A funnel from about 2.3 million agent leads to 270 conjectures and 4 lab tests, coloured by whether agents, a grader model, scientists or the lab does the filtering, with a dashed arrow from the lab back to the grader](diagram_2026-12-18.png)

*My redrawing of the paper's selection funnel, coloured by who does the work at each stage. The paper's Figure 1a shows the campaigns; it doesn't put the human and grader steps side by side like this. My version adds the dashed loop: the paper describes the grader as guided by about 50 scientist-assessed examples, and describes no step that feeds lab results back into it.*

## The bridge

If you've built recommendations, you know this architecture. The agents are candidate generation: cheap, high recall, low precision. The grader is the ranker. The 17 scientists are human raters labelling the head of the list. The lab is the A/B test: slow, expensive, and the only signal that counts.

What a recsys engineer will notice is the missing arrow. Clicks retrain a ranker. Here, so far, lab results don't.

## What the evidence says

Ranked by how much they should change how you build.

**1. Model capability beats everything else.** After switching from Model 4 to Model 7, top-rated leads per billion output tokens rose about tenfold; across six models in controlled 24-hour runs, about 50-fold. About 75% of conjectures were first found in Model 7's four weeks, against Model 4's seven. *Consequence:* an upgrade is worth more than a bigger fleet.

**2. Team size buys time.** The authors estimate one Model 7 agent would need about two months to match 24 hours of 100 agents (extrapolated from 54–124 hour runs). *Consequence:* parallelism compresses calendar time, not cost.

**3. The rederivation test is the strongest result.** Given only the data, with species names hidden, Model 7 stated a conjecture's central claim in 99.7% of attempts, against 97% for Model 4 and 91% for Mythos 5.2. With the data withheld, it managed one conjecture. *Consequence:* the leads come from evidence, not memory, which is what you want before spending on a bench.

**4. Lab hit rates are small-sample.** 4 of 24, 3 of 12, 5 of 5. *Consequence:* these confirm mechanisms, not a base rate. Nobody yet knows how many of the 270 will hold.

**Takeaway:** a better model gives you more good leads per token. It does not give you more people to read them.

## Limitations I'd name

**1. The yardstick is a model.** Every scaling chart uses Model 7's rating, and Model 7 is one of the models being compared. The authors regraded samples with other Claude models, which helps. But "tenfold more top-rated leads" means tenfold more leads a model thinks would matter, not tenfold more correct findings.

**2. The before/after isn't a clean ablation.** The paper notes the Model 4 and Model 7 periods also differed in data, prompts and agent count. And three of the four lab-verified conjectures came from the older models.

**3. The human stages aren't reproducible, and the funding maths is fuzzy.** Forum engagement was estimated from a sample, and the 270 were hand-curated. "Up to $100 million" sits next to a per-grant $120,000 cash plus $100,000 in credits, with no stated number of grants. The 0.012% describes one team's choices, not a property of the method.

## What to take from it

The thesis holds. Generating hypotheses got cheap. Choosing which ones to test did not.

The single insight that sticks for me is the grader design: score *importance if true* and *likelihood of being true* separately, and never let one number stand in for both. Anthropic did that, then still needed 17 people and a lab to close the gap.

If you run agents over your own data this week, add one thing: a log of which agent outputs a human acted on, and what happened next. That's the training signal for your ranker, and it's the loop this paper doesn't yet show.

## Now I want to hear from you

1. Would you trust a model grader that scores "impact if true" to rank your team's backlog, or would you want the odds-of-being-true score first?
2. In your own agent pipelines, what is the ratio of outputs generated to outputs a human actually reads? Is it closer to 10:1 or 1,000:1?
3. If lab (or production) results fed back into the grader, which would you change first: the rubric, the examples, or the model?

## References

1. Yoon, P. H., Kallenbach, J., Peng, T., Molina, R. S., et al. "Scaling agentic discovery reveals anomalous biological phenomena." Anthropic, 2026. https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf
2. Anthropic. "Introducing Claude Conjectures." December 17, 2026. https://www.anthropic.com/conjectures
3. Claude Conjectures catalog. https://conjectures.claude.com/
4. Constantin, A. M. "Anthropic offers $100M to test hundreds of biology ideas found by Claude." TNW, December 17, 2026. https://thenextweb.com/news/anthropic-claude-conjectures-biology-100m-grants
5. Latent Space. "[AINews] Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads." December 17, 2026. https://www.latent.space/

---

*Further reading: all my articles on AI engineering are collected here → [link to hub article]*

*If this was useful, follow me here on Medium for a practitioner's read on one AI engineering story each day.*
