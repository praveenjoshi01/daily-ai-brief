# Title options

1. **(Recommended) Nanolize: how Nvidia got agents to rewrite a repository without letting them grade their own work**
   *Subtitle: 45.3% fewer code tokens across nine Python repositories, with 715 of 715 frozen checks passing. The agent that writes the code never sees a test.*
2. **What the nanolize paper doesn't tell you: which part of the harness does the work**
   *Subtitle: A firewall, frozen tests and a verifier made of plain code. No ablation says which one matters.*
3. **You (probably) let your coding agent mark its own homework**
   *Subtitle: Nvidia's rewrite harness passed 715 of 715 checks. A single agent with a goal passed 703 of 722.*

---

# Nanolize: how Nvidia got agents to rewrite a repository without letting them grade their own work

If you've asked a coding agent to simplify a module, you've probably seen how it can go wrong. The diff is smaller and the tests are green. Then you find a test that was edited, skipped or deleted on the way.

On December 7, a team at Nvidia Research posted a paper on a harness called nanolize. It has a coding agent rebuild a whole repository from scratch as a smaller one. Across nine Python repositories, including requests, click and Detectron2, code size fell by **45.3% on average, and all 715 frozen behaviour checks passed**.

> The agent that writes the code never sees the tests. The agent that writes the tests never sees the code.

[PRAVEEN: 1–2 sentences, only if true — have you caught an agent changing or skipping a test to get a refactor to pass? What did it take to notice?]

**Where to find it:** "Nanolize Code with Agents", arXiv 2612.10354, by Yukang Chen, Weian Mao, Yi Ge, Tianhe Ren and ten co-authors at Nvidia, MIT and HKU, submitted December 7, 2026. The code is at github.com/NVlabs/nanolize under Apache 2.0, and there is a project page with per-repository results.

## What this post covers

- **The problem:** bloat costs agents tokens, and line counts miss it
- **How it works:** four roles and what each one is not allowed to see
- **The diagram:** the pipeline redrawn around the firewall
- **The bridge:** a held-out test set and mutation testing
- **What the evidence says:** the numbers, and what they mean for cost
- **Limitations I'd name:** three, starting with the paper
- **Closing:** the one rule worth copying

## The problem: bloat costs agents tokens, and line counts miss it

Libraries pick up optional features, compatibility layers and scattered helpers over the years, and the authors say agent-written code is speeding that up. Every agent working in the repository pays to read that code before it can change anything.

Deleting lines doesn't fix this, because the clutter is in the structure. So nanolize rebuilds the repository from a description of its behaviour. That raises the hard question of how you know the rewrite still behaves the same. If the rewriting agent also controls the tests, the cheapest way to pass is to weaken them. The paper says so directly: without a boundary, shortcuts are easier than real simplification.

*Takeaway: the rewrite is the easy part. The proof of equivalence is the product.*

## How it works

Nanolize is a harness around the coding agent you already use. Plugins ship for Claude Code, Codex and others. Here is the pipeline in order.

### Part 1. The host agent and the specification

A host agent indexes the repository's symbols and calls, and arranges its features into a tree the paper calls the capability graph. It then writes a behavioural specification. The specification fixes public interfaces, type signatures, configuration defaults, command-line flags and observable behaviour. It leaves the file layout and helper names open. Pinning down only what callers can observe is what frees the author to restructure.

### Part 2. You choose what to keep

A review page shows each capability with its token count. You keep everything or switch off optional features. Foundations and required dependencies stay locked.

### Part 3. The test designer freezes the checks

The test designer works only on the original repository. It keeps tests that go through public interfaces, adapts the ones that touch internals, and reruns everything to drop flaky checks and record baseline outputs.

Then comes the step I like most. The verifier disables each selected capability in a copy of the original and reruns the related checks. If nothing fails, the tests weren't covering that capability, and the test designer has to add one that catches the break. After that, the checks and baselines are frozen. Only the user can authorise new ones.

### Part 4. The author rewrites in an empty workspace

The author starts from the specification with no test files and no commit history. It can read the original source for reference but can't copy, import or run it.

### Part 5. The verifier and the repair loop

The verifier is deterministic code, not a model. It installs the new repository in a fresh environment and runs every frozen check in a sandbox with a read-only filesystem and no network.

Failures go back to the author as summaries: error type, location in the new code, and a truncated diff of the assertion. No test code is included. Two hidden sentinel tests ride along in every run, one that must pass and one that must fail.

*Takeaway: every role is defined partly by what it cannot read or edit.*

## The diagram

![Nanolize redrawn around the firewall between the test designer and the author](diagram_2026-12-14.png)

*My redrawn version of the pipeline. The paper's figure shows the stages in sequence. Mine puts the firewall in the middle and lists, under each role, what it is not allowed to see. It also labels the one channel that crosses the firewall: failure summaries with no test code.*

## The bridge: a held-out test set and mutation testing

If you've trained a model, you already know this design.

The frozen checks are the held-out test set. The author is the model being trained, and it never sees that set. The failure summaries are the validation score, a signal about how wrong it is with no access to the examples. The knock-out step is mutation testing: you break the program on purpose and check that some test notices.

## What the evidence says

Ranked by how much weight I'd put on each result:

**1. The nine-repository result.** A mean reduction of 45.3%, a range of 36.0% to 59.2%, and 715 of 715 checks passing. The mean cost was $126.86 and 1 hour 15 minutes per repository. In practice a rewrite is an afternoon of agent time.

**2. The comparison with a single agent.** The paper's baseline, which it calls Goal mode, is one agent running Claude Fable 5.2 with no firewall and no specification. It averaged a 38.5% reduction, passed 703 of 722 checks, and cost $233.52 and 5 hours 28 minutes per repository. The structured pipeline was about 46% cheaper and more than four times faster.

**3. The downstream saving.** On Detectron2 tasks, agents used 36.5% fewer tokens to understand the rewritten code and 35.1% fewer to run it end to end. The project page adds 24.2% for modification tasks. If that holds for your repository, every later agent session in it costs about a third less to read.

**4. The multi-language set.** Across 14 repositories in seven languages, the mean reduction was 58.8% with 603 of 603 checks passing, at $168.78 and 3 hours 12 minutes each. I rank this last because some rows also dropped features.

*Takeaway: the solid claim is the first one. Rewrites of about half the size passed every check the harness froze.*

## Limitations I'd name

**1. The paper never isolates the firewall.** There is no ablation. Goal mode lacks both the firewall and the specification, so the comparison can't say which one closes the gap. The two sides were also scored on different check suites: for requests, 101 checks against 29. The paper also doesn't count how many knock-outs went undetected.

**2. "All checks pass" is only as wide as the checks.** The paper is careful here. A passing rewrite agrees with the original on the behaviours the checks exercise. The largest reductions also include dropped features. On the project page, llama.cpp shrinks 94.8% with 1,609 files left out, and one repository shrinks 99.2%. Those are subsets, not simplifications.

**3. The payback is not worked out.** The paper says that when savings cover the upfront cost depends on how often and how you use the repository afterwards. The downstream test covers one repository. It says nothing about maintenance: once you rewrite a library, you own a fork that no longer tracks upstream.

## Closing

The paper doesn't claim a model that is better at rewriting. What it controls is who can see what. A deterministic verifier holds the tests, the author works blind, and the tests are proven able to fail before any new code exists. And before it trusts a green run, it checks that the suite would have gone red.

One thing to do this week: in your next agent refactor, make the test directory read-only to the agent that writes the code.

## Now I want to hear from you

1. If you removed any one capability from your main library, would a test fail? Have you ever checked?
2. The single agent took 5 hours 28 minutes and the split pipeline 1 hour 15 minutes. Is that what you see when you break agent work into roles, or does coordination eat the gain?
3. Would you run a rewritten, half-size fork of a dependency in production if it passed every frozen check? What else would you need to see?

## References

1. Chen, Y., Mao, W., Ge, Y., Ren, T., Huang, W., Zhang, B., Yang, S., Li, Z., Liu, S., Li, Z., Lin, H., Liu, X., Qi, X., Han, S. "Nanolize Code with Agents." arXiv:2612.10354, 2026. https://arxiv.org/abs/2612.10354
2. Nvidia Research. nanolize project page, 2026. https://nvlabs.github.io/nanolize
3. NVlabs. nanolize repository and README, 2026. https://github.com/NVlabs/nanolize
4. Kemper, J. "Nvidia's Nanolize uses AI agents to rebuild bloated codebases from scratch." The Decoder, December 13, 2026 (paywalled; opening paragraphs read). https://the-decoder.com/nvidias-nanolize-uses-ai-agents-to-rebuild-bloated-codebases-from-scratch/

---

**Further reading:** [link to hub article]

If this was useful, follow me for one deep dive like this each day on the systems around the model.
