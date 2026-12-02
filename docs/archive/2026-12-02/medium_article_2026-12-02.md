# Title options

1. **(Recommended) Copilot code review's reviewer panel: why GitHub stopped betting on one big model**
   *Subtitle: At $3 per pull request, a mixed-model panel caught 66.2% of critical bugs against 61.3% for one model family. Here's how the panel works and what it costs.*
2. **What GitHub's multi-agent code review tells you about building any LLM checker**
   *Subtitle: Lite, Balanced and Max, broken down by recall, precision, cost and latency.*
3. **You (probably) don't need a smarter AI reviewer. You need a panel.**
   *Subtitle: Inside the vote, the aggregator and the 4.9-point gain from mixing models.*

---

# Copilot code review's reviewer panel: why GitHub stopped betting on one big model

If you've put an AI reviewer on your pull requests, you've probably seen how it fails. It's confident about the wrong file, it misses the bug two lines down, and it leaves a nit nobody asked for. The usual fix is to upgrade to a bigger model and hope.

GitHub just published the data that argues against that fix. On its internal ReviewBench, with **$3 to spend per pull request, a panel mixing model families found 66.2% of critical bugs. The same budget spent within one model family found 61.3%.**

> The reviewer didn't get smarter. The panel did.

[PRAVEEN: 1–2 sentences — have you seen a single AI reviewer miss a bug that a second model, or a second run, caught?]

**Where to find it:** "More agents, fewer blind spots: Inside GitHub Copilot code review," GitHub blog, November 30, 2026, by Alejandro Carderera de Diego and Timothée Defoin. The Max tier was announced in GitHub's changelog on October 28, 2026.

## What this post covers

- **Why one reviewer plateaus:** the probability argument and where it stops holding
- **How the panel works:** reviewers, the vote, the aggregator, severity
- **The diagram:** my redrawn version, with the feedback loop added
- **The bridge:** why this is a random forest for code review
- **What the evidence says:** recall, precision and cost per tier
- **Limitations I'd name:** three caveats, one about the benchmark itself

## Why one reviewer plateaus

GitHub starts with simple arithmetic. If a reviewer catches a given bug with probability 0.6, one run finds it 60% of the time. Two independent runs find it 84% of the time (1 − 0.4²), and three find it about 94% (1 − 0.4³). The authors note the returns diminish after about three runs of the same model.

The formula assumes the runs are independent. Runs of one model tend to share blind spots and miss the same bugs together, so the real gain is smaller.

That's what the mixed-model result measures. Holding the budget at $3 per pull request, letting the panel draw on several model families raised critical recall from 61.3% to 66.2%. The post's text reports that as 4.9 points, and the chart caption says 4.70 (more on that below).

**Takeaway: adding runs helps only as far as their errors are independent. Mixing model families is how you buy that independence.**

## How the panel works

All three tiers use the same review prompt and the same tools. The tiers differ in three things: how many reviewers run, which models they use, and how the findings are merged.

### Step 1. The reviewers

- **Lite:** four GPT-5.6 Luna reviewers.
- **Balanced:** three GPT-6.1 Sol reviewers.
- **Max:** eight reviewers: four GPT-6.1 Sol, two Claude Opus 5.5 and two GPT-6 Astra.

Because the prompt and tools stay fixed, any gain in recall comes from the panel, not from prompt changes.

### Step 2a. The vote (Lite)

Lite deduplicates findings with one-shot LLM calls and drops anything flagged by too few reviewers. In GitHub's worked example, three reviewers check a Python cache change: all three flag a units bug, two flag stale data after a rename, and one claims a crash that a guard in another file already prevents. A threshold of 2 keeps both real bugs and drops the false positive. A threshold of 3 loses the rename bug. The authors note the best threshold varies by pull request. That's the weakness of voting.

### Step 2b. The aggregator (Balanced and Max)

Balanced and Max replace the vote with an agent: GPT-6 Astra for Balanced, GPT-6.1 Sol for Max. It reconciles the findings, resolves disagreements and re-checks each finding against the surrounding code, including files the pull request didn't touch. That's how it can drop the 404 false positive and still keep the rename bug that only two reviewers saw. It's slower and costs more than a vote, and GitHub says it produced better findings in its experiments.

### Step 3. Severity and outcomes

A separate agent labels each finding critical, moderate or low, and nits can be filtered out. Another agent later records whether each comment was addressed, ignored or marked wrong.

**Takeaway: the vote is cheap but its threshold is hard to set. The aggregator costs more and can check the code.**

## The diagram

![A pull request fans out to eight reviewers from three model families, feeding an aggregator agent, then a severity agent and outcome labeler, with a dashed feedback loop back to the reviewers](diagram_2026-12-02.png)

*Caption: My redrawn version of the Max-tier pipeline described in GitHub's post. GitHub's figures are charts of results, not an architecture diagram. My version adds the dashed loop, which shows how outcome labels can feed back into the choice of panel mix, vote threshold and severity rubric. The post describes the labeler but not this loop.*

## The bridge: it's a random forest

- Each reviewer is a weak learner.
- Mixing model families decorrelates their errors, the job that bootstrap sampling does in a forest.
- The vote is majority voting. The aggregator is closer to a stacked meta-learner that can check the evidence before deciding.

Ensembles beat one deep tree only when their errors differ. Same for reviewers.

## What the evidence says

GitHub ran Lite and Balanced on about 1.4 million pull requests between September 16 and October 7. Max ran on about 30,000 internal reviews at GitHub and Microsoft from October 2 to 7. Median results per review:

| Tier | Precision | Recall | F1 | Cost | Time |
|---|---|---|---|---|---|
| Lite | 69% | 57% | 62 | $0.19 | 3.8 min |
| Balanced | 75% | 61% | 67 | $1.18 | 3.9 min |
| Max | 73% | 67% | 69 | $7.90 | 12.4 min |

Here's what those numbers mean in practice, ranked by how much each one should change your decisions.

**1. Recall gets expensive.** Lite to Balanced adds 4 recall points for $0.99 more per review, about $0.25 per point. Balanced to Max adds 6 points for $6.72 more, about $1.12 per point, more than four times as much. Across 1,000 pull requests, that's $190 for Lite, $1,180 for Balanced and $7,900 for Max.

**2. Developers act on more of what Max reports.** Developers addressed 59.9% of critical findings from Lite, 70.0% from Balanced and 76.3% from Max. Max also surfaced 0.75 high-severity findings per review, against 0.41 for Balanced. If the bugs it catches are the ones that reach production, the $7.90 can be cheap.

**3. Latency is the hidden cost.** p90 is 7.8 minutes for Balanced and 20.0 for Max: too slow for a tight inner loop, fine for a merge gate on risky code.

**4. Precision levels off.** Max (73%) sits slightly below Balanced (75%) while reporting about twice as many findings.

**Takeaway: use Balanced by default, and route only risky changes to Max.** Secondary coverage of a November 17 update reports that GitHub now has an adaptive mode that does this kind of routing. I haven't verified that against GitHub's own changelog.

## Limitations I'd name

**1. Recall is graded by the other reviewers.** GitHub estimates recall by comparing a review against issues flagged by other agents or humans, not against a fixed answer key. That method tends to favor a bigger panel: the more agents a tier runs, the more of that reference set it is likely to cover. The Max gain may be partly real and partly how recall is measured.

**2. The source contradicts itself on its headline number.** The text reports a 4.9-point gain from mixing models, and the chart caption reports 4.70. That's small, but the figure comes from ReviewBench, an internal benchmark nobody outside GitHub can rerun.

**3. Max wasn't tested on the same traffic as the other tiers.** Lite and Balanced ran on about 1.4 million pull requests, including external ones. Max ran on 30,000 internal reviews over six days. GitHub's and Microsoft's internal pull requests may not be representative, so the comparison across tiers is weaker than the table makes it look.

## Closing

The reviewer didn't get smarter. The panel did. The gain doesn't come from more runs; it comes from reviewers that make different mistakes, plus a merge step that can check the code. GitHub had the strongest models available and still got its best result per dollar by orchestrating cheaper ones. The value is in the system around the model.

**If you run any LLM checker, whether for code review, evals or content moderation, measure how often its runs fail on the same items before you pay for a bigger model.**

## Now I want to hear from you

1. If you run an AI reviewer today, have you measured how often two runs miss the same bug, or do you assume they're independent?
2. Would you accept a 12-minute median review (20 minutes at p90) for 6 more points of recall, and only on which kinds of pull requests?
3. GitHub grades recall against other agents' findings. What answer key would you trust instead: escaped production bugs, seeded bugs, or something else?

## References

1. Carderera de Diego, A. & Defoin, T. "More agents, fewer blind spots: Inside GitHub Copilot code review." GitHub Blog, November 30, 2026. https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/
2. GitHub. "Copilot code review: merge with confidence with Max and approvals." GitHub Changelog, October 28, 2026. https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals
3. Ghoshal, A. "GitHub bets on multi-agent software development with Copilot overhaul." InfoWorld, October 30, 2026. https://www.infoworld.com/article/4242710/github-bets-on-multi-agent-software-development-with-copilot-overhaul.html
4. Imoto, K. "I pointed Copilot, CodeRabbit and Claude sub-agents at the same 30 PRs. They agreed on 22%." DEV Community, 2026. https://dev.to/kenimo49/i-pointed-copilot-coderabbit-and-claude-sub-agents-at-the-same-30-prs-they-agreed-on-22-3d1b

PS: Reference 4 is a single developer's informal test, but it points the same way. Across 244 distinct issues on 30 pull requests, only 22% were flagged by all three tools, and about 61% were flagged by just one. Different reviewers mostly catch different bugs.

---

**Further reading:** [link to hub article] — all my articles on AI engineering in one place.

*If this was useful, follow me here on Medium for a practitioner-level breakdown of one AI engineering story each day.*
