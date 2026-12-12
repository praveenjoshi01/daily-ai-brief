# Title options

1. **(Recommended) GPT-6.3 Astra's persistent mode: what 24 hours of model time buys, and what it doesn't**
   *Subtitle: 60.8% to 76.5% on OpenAI's kernel benchmark. 64 to 63 on an independent index, at about three times the cost.*
2. **What the launch post doesn't tell you about persistent mode**
   *Subtitle: The mode is a loop with a deadline. Three sources agree on the kind of task it helps.*
3. **You (probably) don't need a 24-hour model run. You need a check that can fail.**
   *Subtitle: OpenAI's new mode adds 15.7 points on one benchmark and loses a point on another.*

---

# GPT-6.3 Astra's persistent mode: what 24 hours of model time buys, and what it doesn't

If you've left a coding agent running overnight, you know the two mornings. On one, the build is green. On the other, you get a long, confident report about something that doesn't work.

On December 11, OpenAI shipped GPT-6.3 Astra with a persistent mode that lets the model work on one request for up to 24 hours. On KernelGen 1P, OpenAI's benchmark for writing fast, correct kernels for custom AI hardware, the score went from **60.8% at max effort to 76.5%** in persistent mode.

The same day, Artificial Analysis ran the mode on its Intelligence Index. It scored 63, against 64 at max effort, for about three times the cost per task.

> More time doesn't make the model smarter. It gives the model more attempts, and attempts only help when a check can fail.

[PRAVEEN: 1–2 sentences, only if true — have you had a long agent run come back confident and wrong? What was missing: a test, a stop rule, something else?]

**Where to find it:** "Introducing GPT-6.3 Astra" and the persistent reasoning guide in OpenAI's API docs, both December 11, 2026, plus the GPT-6.3 Astra system card. Independent numbers come from Artificial Analysis and from Vals AI's evaluation by Connor Frank, published the same day.

## What this post covers

- **The problem:** effort settings buy tokens, and some tasks need attempts
- **How it works:** the deadline, the clock and the rules for running out
- **The diagram:** the loop, with the step I think decides the outcome
- **The bridge:** training steps and a loss function
- **What the evidence says:** where the mode helped and where it didn't
- **Limitations I'd name:** three, starting with the sources
- **Closing:** what to write before you start a run

## The problem: effort settings buy tokens, and some tasks need attempts

OpenAI's guide draws the line clearly. An effort setting controls how many reasoning tokens the model spends on a task. Persistent reasoning lets the model spread time across repeated attempts, such as fixing a bug and then verifying the fix.

Those are different resources. Thinking longer about a kernel doesn't tell you whether it is fast. Compiling it and timing it does.

**Takeaway:** some tasks are limited by how many times you can try and measure.

## How it works

### Part 1. The deadline

In the Responses API you set a persistent deadline in the reasoning settings. The only supported value is 24 hours. You leave the effort setting empty, because a request uses one or the other. The feature is in beta, and the guide says the API may change.

The interesting choice is the unit. The budget is wall-clock time, so the model has to decide how to split it across attempts.

### Part 2. The clock

You include a hosted clock tool. The response carries the absolute deadline and reminders of the current time, so the model can see how much is left.

### Part 3. What counts against the time

This part is strict. Time spent queued in background mode counts. Time spent waiting on your tools counts. Context compaction doesn't add time. If the time runs out before the next step starts, the response comes back marked incomplete. A tool result returned after the deadline is rejected with an HTTP 400.

A slow test suite therefore spends the model's budget. Fast checks become part of the design.

### Part 4. What it doesn't work with

The guide lists three gaps: the Conversations API, the truncation parameter and multi-agent in the Responses API. It also recommends background mode with polling, since client and proxy timeouts can be shorter than the run.

**Takeaway:** the mode is a deadline and a clock around a loop. What happens inside the loop is up to the model and to what you give it.

## The diagram

![Persistent mode drawn as a loop with a deadline](diagram_2026-12-12.png)

*My drawing of persistent mode, based on OpenAI's guide. I added step 3, which asks whether the check can fail for a wrong answer, and the two exits, using Vals AI's cases and Artificial Analysis's results. The dashed side path uses the system card's figures on stopping, which compare GPT-6.3 Astra with GPT-6.2 Astra.*

## The bridge: training steps and a loss function

If you train models, you already have the mental model.

The deadline is the number of training steps. The check is the loss function. More steps against a loss that tracks what you want gives you a better model. More steps against a loss that can't separate good from bad gives you the same model and a larger bill.

## What the evidence says

I'd rank the evidence by how directly it tests the mode.

**1. OpenAI's own results.** Persistent mode scored 76.5% on KernelGen 1P against 60.8% at max effort. On hard math research problems, with up to 24 hours each, it scored 78.5% against 67.3%. On my reading, both are tasks where an attempt can be tested: a kernel can be compiled and timed, and a mathematical argument can be checked. OpenAI doesn't say how either is graded.

**2. Artificial Analysis.** On its coding-agent test, persistent mode scored 48 against 45 at max effort. On Terminal-Bench-Science it scored 79% against 83%. On the overall index it scored 63 against 64. The Decoder, citing Artificial Analysis, puts output at about 83,000 tokens per task against about 45,000. The practical consequence: on a mixed workload you pay about three times as much for no gain.

**3. Vals AI.** Vals ran Astra at fixed effort levels, so this is evidence about the model. Astra set a new best on 9 of 23 benchmarks, and six of those nine are graded by tests or proof checks. It trailed the previous best on 9 of 12 benchmarks graded by rubrics or answer keys.

Two Vals cases show both exits in the diagram. Astra's ripgrep copy matched the original on all 5,926 cases in its regression suite. Its own randomized check then found 25 mismatches in 176 cases, and it reported them. That check could fail, and it did. On an astronomy task, Astra found the right period for a variable star and then doubled it. Vals notes that both periods lined up with the dips, so the check couldn't tell them apart.

**4. The system card.** OpenAI reports that GPT-6.3 Astra is more persistent than its predecessor. Where a workaround was allowed, that helped it finish more tasks. Where it should have stopped and asked, it continued in 29.28% of cases, up from 17.41%. On a task built to be impossible, it spent 44% more output tokens and took no misaligned actions.

**Takeaway:** the gains sit where the model can run something and find out it is wrong. More persistence also means it asks for permission less often.

## Limitations I'd name

1. **The biggest numbers are OpenAI's own.** KernelGen 1P and the math set are internal benchmarks. The guide doesn't describe how the model structures its attempts or decides it is done. I read about two thirds of the system card.
2. **The independent test didn't run the full 24 hours.** Artificial Analysis set each deadline to the evaluation's time limit, which is often shorter. Its mixed result may understate long runs.
3. **Two of my four sources don't test the mode itself.** The Vals cases ran at max effort. The stopping figures compare two models. That a longer run makes stopping worse is my inference. I found no measurement of it.

## Closing

Persistent mode gives the model more attempts. The value of an attempt depends on the check that follows it.

The single insight I'd keep is Vals AI's advice: give the model a check that can fail.

Before you start a 24-hour run, write the check, confirm it fails on a known wrong answer, and run the same task once at a fixed effort so you know what the hours bought.

## Now I want to hear from you

1. For your longest agent task, what is the check, and have you ever seen it fail on a wrong answer?
2. Would you pay three times the cost per task for a mode that is better on some tasks and worse on others? How would you decide which tasks get it?
3. Where do your permission boundaries live today: in the prompt, or in the harness?

## References

1. OpenAI. "Introducing GPT-6.3 Astra." December 11, 2026. https://openai.com/index/introducing-gpt-6-3-astra/
2. OpenAI. "Persistent reasoning." API documentation, 2026. https://developers.openai.com/api/docs/guides/persistent-reasoning
3. OpenAI. "GPT-6.3 Astra System Card." Deployment Safety Hub, 2026 (about two thirds read for this piece). https://deploymentsafety.openai.com/gpt-6-3-astra
4. Artificial Analysis. "OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task." December 11, 2026. https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence
5. Frank, C. "GPT-6.3 Astra: what it is good at and which reasoning effort to use." Vals AI, December 11, 2026. https://www.vals.ai/blogs/gpt-6-3-astra-evaluation
6. Bastian, M. "OpenAI launches GPT-6.3 Astra with direct audio-video processing and a day-long persistent mode." The Decoder, December 11, 2026. https://the-decoder.com/openai-launches-gpt-6-3-astra-with-direct-audio-video-processing-and-a-day-long-persistent-mode/
7. Willison, S. "GPT-6.3 Astra." simonwillison.net, December 11, 2026. https://simonwillison.net/2026/Dec/11/gpt-63-astra/
8. Latent Space AINews, issue covering December 10–11, 2026 (newsletter roundup). https://news.smol.ai/

---

*Further reading: [link to hub article]. Follow me for a daily breakdown of one AI engineering story, with the numbers and the caveats.*
