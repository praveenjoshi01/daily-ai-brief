# Title options

1. **Agent PRs get fixed twice as often. What the data says when you control for size** *(recommended)*
2. What the 13.7% headline doesn't tell you about agent pull requests
3. You (probably) misread the agent-PR defect stat

**Subtitle:** Across 84,589 merged PRs, agent changes needed a fix within 28 days at 13.7% against 7.0% for humans. Compare PRs of the same size in the same repo and the gap is 1.1 points, which the study can't tell apart from zero.

---

If you've let a coding agent open pull requests on a real repo, you know the feeling. The diff is green. CI passes. Two days later someone ships a "fix:" commit touching the same lines.

So the headline from a new study lands hard: **13.7% of merged agent PRs needed a fix or revert within 28 days, against 7.0% for human PRs.**

Then you read the size-matched table, and the story changes.

**Agents didn't double the defect rate. Big diffs did.**

[PRAVEEN: 1-2 sentences, optional. Have you seen an agent PR that was "too big to review" get merged anyway? What happened next?]

## Where to find it

- **Study:** "What happens after an agent pull request merges", Siddhant Khare, published December 17, 2026 ([post](https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges)).
- **Code and protocol:** [github.com/Siddhant-K-code/agent-pr-studies](https://github.com/Siddhant-K-code/agent-pr-studies) (MIT for code, CC BY 4.0 for write-ups; raw data private because it contains GitHub logins).
- **Disclosure:** the author builds agent-trace, a related open-source tool, and the README says so.
- I found it via TLDR AI and TLDR Dev (Dec 18).

## What this post covers

- **The problem:** why "agent vs human" defect rates mislead by default
- **How the study works:** the five-step pipeline from repo selection to bootstrap intervals
- **The diagram:** how 6.7 points shrink to 1.1
- **The bridge:** case-mix adjustment, the hospital version of this mistake
- **What the evidence says:** size, CI, review and tests, ranked
- **Limitations I'd name:** three, including one about the source itself
- **What to do Monday:** one rule you can ship

## The problem: raw defect rates compare different work

A raw rate answers "how often did agent PRs need fixing?" It doesn't answer "would this change have needed fixing if a human wrote it?"

Those are different questions because agents and humans aren't doing the same work. In Khare's sample, **29% of agent PRs changed more than 500 lines, against 15% of human PRs.** Only 22% of agent PRs were small (50 lines or fewer), against 43% for humans.

Big changes need more fixes, whoever writes them. And **58% of agent bad merges were large PRs.**

Takeaway: if you compare agent and human PRs without matching on size, you're mostly measuring PR size.

## How the study works

### Step 1. Pick repos where both groups exist

From 73,472 candidate repositories, Khare ended with 200 public repos above 1,000 stars, each with at least five agent PRs and five human PRs. Requiring both groups in every repo is what makes the within-repo comparison possible later.

### Step 2. Label who wrote what

An "agent PR" carries a visible marker: a Claude Code footer or session link, a Cursor agent link, a Codex task link, or the Copilot coding agent or Devin bot as author. A "human PR" has no marker, no AI co-author line, and comes from someone with no marked PRs in that repo.

Why it's interesting: hidden agent use gets counted as human. That pushes the gap toward zero, so the raw gap is, if anything, understated.

### Step 3. Replay history and track every added line

For 84,589 PRs merged between September 1 and October 26, 2026, the pipeline replayed the default branch forward to November 24 and tracked every non-blank line each PR added, skipping lock, vendored and generated files.

### Step 4. Define a "bad merge"

A bad merge is one reverted, or one whose added lines were changed by a later fix within 28 days. A change counts as a fix if it names the PR, or if it lands within 14 days, touches at least two of the PR's lines, and those lines make up at least half of what it changes.

Why it's interesting: the thresholds were set on a five-repo pilot and the protocol was frozen in a commit before full collection. Ten deviations are logged.

### Step 5. Compare like with like

Rates come with 95% intervals from resampling repositories 2,000 times. Then come the comparisons that matter: agent vs human inside the same repo, and inside the same repo and size band (up to 50, up to 500, over 500 changed lines).

## The diagram

![How the agent-vs-human gap shrinks as the comparison gets fairer](diagram_2026-12-19.png)

*Caption: My redrawn version of the study's headline tables. The original reports these numbers across separate sections. I put them on one ladder so you can see each control remove part of the gap. Data: Khare (2026).*

## The bridge: case-mix adjustment

Hospitals learned this the hard way. A cardiac unit that takes the sickest patients has the worst raw mortality. Adjust for how sick the patients were, and it can turn out to be the best unit in the building.

PR size is the case mix. Agents are taking the sicker patients: the 500-line refactors and feature ports. Adjust for that, and most of the gap goes away.

Takeaway: before you blame the agent, check what you asked it to do.

## What the evidence says

Here's how I rank the signals by what they mean for a team, using the study's numbers.

**1. Size is the biggest lever.** The gap falls from +6.7 points (pooled) to +3.5 (same repo) to **+1.1 (same repo and size, interval −0.2 to +2.4)**. In practice, a size budget does more for defect rates than which tool wrote the code.

**2. Passing CI helps, a little but reliably.** Among agent PRs, passing CI was associated with 2.3 fewer points of bad merges (−3.4 to −1.2). It's one of the few signals whose interval stays clear of zero. Still, 69% of agent bad merges had passing CI. So CI catches some breakage, not most of it.

**3. Human review showed no measurable effect on agent PRs.** Only 34% of agent PRs got a GitHub review, and the association was −0.9 points with an interval from −3.8 to +2.1. That doesn't prove review is useless. It suggests reviewing a 1,000-line diff doesn't catch what breaks in production.

**4. "Tests in the diff" goes the wrong way, and that's a warning.** Agent PRs with tests had 10.5 more points of bad merges. The likely reason: 80% of fixes touched test files, so the metric partly counts test churn as fixing. Treat it as a measurement artifact until shown otherwise.

**5. The real defect rate is lower than the headline.** Two AI raters audited flagged PRs and confirmed a real defect in only 42–50% of them. Khare's precision-weighted estimate: about 6% of agent PRs and 3.5% of human PRs introduced a defect fixed within 28 days.

**6. Agents clean up after themselves.** 79% of fixes to agent bad merges were themselves agent PRs. An earlier independent preprint found the same pattern: 69.6% of verified fixes to agent merges came from the same agent, though agent merges drew follow-up fixes at 1.62 times the odds of human ones ([Takerngsaksiri et al., arXiv:2609.26847](https://arxiv.org/abs/2609.26847)). Kraishan's five-agent study adds that revert rates vary by vendor, from 6.1% for Codex to 14.5% for Devin, against 11.5% for humans ([arXiv:2609.17598](https://arxiv.org/abs/2609.17598)). Neither abstract reports a size-matched comparison, which is why Khare's size-band table is the result worth repeating.

Takeaway: the gap is real in raw terms, mostly explained by size, and partly self-repaired by the same agents.

## Limitations I'd name

**1. No human ever checked the labels.** The audit used two models from the same vendor, and the planned human rater was dropped. Two related models agreeing at kappa 0.85 tells you they agree. It doesn't tell you they're right, and they may share blind spots.

**2. This is mostly a Claude Code study.** About 87% of agent PRs came from Claude Code. Copilot's coding agent and Devin show up in 16 and 10 repos, and their intervals include zero. Kraishan's vendor spread suggests "agents" is not one population.

**3. The headline and the finding point in different directions.** Newsletter summaries led with 13.7% vs 7%. The study's own same-size result is 1.1 points and not significant. The same-size columns were also added after the first results came in, and the author labels them exploratory. Fair disclosure, but it means the most useful number is also the least pre-registered.

## Closing

Agent PRs do get fixed more often. But almost all of that gap comes from agents shipping bigger changes into the same repos.

The insight that sticks: **the defect rate follows the diff size, not the author.** That's a harness problem, not a model problem. Your agent setup decides how big a change gets before anyone sees it.

One thing to ship this week: set a size budget of about 500 changed lines for agent PRs, make CI required, and have every fix commit name the PR it repairs, so you can measure your own rate.

## Now I want to hear from you

1. Have you set a size budget for agent PRs? If so, what number, and did it change your fix rate?
2. CI caught some breakage here but 69% of agent bad merges still passed it. What check catches what your CI misses?
3. Would you trust an audit labelled only by models, or is a human sample a hard requirement for you?

## References

1. Khare, S. (2026). *What happens after an agent pull request merges.* December 17, 2026. https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges
2. Khare, S. (2026). *agent-pr-studies* (protocol, scripts, aggregate results). GitHub. https://github.com/Siddhant-K-code/agent-pr-studies
3. Takerngsaksiri, W., Duong, N., & Barnett, S. (2026). *Who Finishes the Job? A Study of Follow-Up Fixes and Commit Authorship on AI Coding Agent Pull Requests.* arXiv:2609.26847. https://arxiv.org/abs/2609.26847
4. Kraishan, O. (2026). *Not All Agents Are Equal: Code Quality and Post-Merge Maintenance Across Five Autonomous Coding Agents in the Wild.* arXiv:2609.17598. https://arxiv.org/abs/2609.17598
5. TLDR AI and TLDR Dev newsletters, December 18, 2026 (discovery source).

---

**Further reading:** all my articles in one place: [link to hub article]

*If this was useful, follow me here on Medium for a daily, sourced take on what actually changed for people building with AI.*
