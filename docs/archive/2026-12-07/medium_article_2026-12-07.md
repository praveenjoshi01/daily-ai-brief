# Title options

1. **(Recommended) NoteTaker: why your agent's memory harness is only as good as the model that writes the notes**
   *Subtitle: Same harness, same task model. Training only the notebook writer raised held-out success from 33.6% to 53.8%, while three hand-designed memory harnesses stayed under 37%.*
2. **What memory-harness papers don't tell you: the writer is the bottleneck**
   *Subtitle: A 9B model can use a good notebook and can't write one. NoteTaker trains that skill and passes GPT-5.6-Sol in the same role.*
3. **NoteTaker explained: the missing training signal between "the agent finished a task" and "the agent learned something"**
   *Subtitle: Credit each notebook rewrite only with the tasks that came after it, and a small model starts writing rules in place of diary entries.*

---

# NoteTaker: why your agent's memory harness is only as good as the model that writes the notes

If you've given an agent a notes file, you've probably opened it after a week and found a diary. "Removed five songs from the queue." "Split the taxi fare three ways." Every line is true, and none of it helps with the next task.

A paper posted on December 3 by researchers at the University of Washington and AI2 measures that problem and trains it away. They kept the agent, the task model and a one-prompt memory harness fixed, and trained only the model that rewrites the notebook. **Average held-out success went from 33.6% to 53.8%.**

> The harness didn't change. The writer did.

[PRAVEEN: 1–2 sentences — have you opened an agent's memory or notes file and found task logs where you wanted rules? What did you do about it?]

**Where to find it:** "Learning to Learn Experiential Knowledge," Tong Chen, Teng Xiao, Mohan Cao, Chuanyang Jin, Faeze Brahman, Akari Asai, Hannaneh Hajishirzi and Luke Zettlemoyer, arXiv 2612.06319v1, December 3, 2026. Training code is at github.com/chentong0/notetaker.

## What this post covers

- **The problem:** harness design moved scores by a few points and no further
- **How it works:** the loop, the cold start and the credit rule
- **The diagram:** my version, with both on one page
- **The bridge:** a runbook and the people who can write one
- **What the evidence says:** four results, ranked
- **Limitations I'd name:** three, one about the source

## The problem: the harness hit a ceiling

The setup is a stream of 40 related tasks. Before each task the agent reads a text notebook. After it, a "notebook model" rewrites the notebook from what just happened. The notebook is the only thing carried forward.

The authors ran three published memory harnesses (Agent Workflow Memory, ReasoningBank and ACE) with Qwen3.5-9B as both solver and writer, across AppWorld, ALFWorld and MiniGrid. With no memory, held-out success was 28.7%. The three harnesses reached 32.1% to 36.5%. On the held-out AppWorld splits, the API-heavy benchmark, every one of them stayed at or under 2.2%.

Then they kept their own minimal harness and swapped only the writer. With Fable-5.1 writing the notes, the same 9B solver reached 61.7%.

So the small model could follow a good notebook. It couldn't produce one.

**Takeaway: when notes don't help, check who is writing them before you redesign the schema.**

## How it works

### Part 1. The loop

The harness is one prompt. It tells the writer that it will be judged only on whether the notebook raises success on future tasks, and it gives the trajectory, the environment's feedback and the current notebook. The writer returns the whole notebook, capped at 16,384 bytes.

The harness has no schema, no categories and no retrieval. What to keep is left to the model, which is what makes it trainable.

### Part 2. The cold start

A stronger open model, Kimi-K2.6, rewrites notebooks on training streams, and the small writer is fine-tuned on those rewrites for two epochs.

This step looks optional and isn't. The paper reports that when reinforcement learning started from the base model, a large share of sampled groups had identical outcomes across rollouts and gave no gradient.

### Part 3. Short-stream RL with causal credit

Running RL over 40-task streams is too expensive, so each training group is nine tasks and eight rewrites. Sixteen rollouts share the same task order.

The credit rule is the core idea. A rewrite made after task 1 cannot have affected tasks 0 or 1, so those results are excluded. Each later result is compared with the other 15 rollouts at the same position, which removes task difficulty, and the differences are summed. Every token in the rewrite gets that one number. There is no learned value model.

**Takeaway: judge a note by what happened after it was written.**

## The diagram

![Two panels. The top panel shows the deployment loop: notebook, frozen task model, trajectory and feedback, trained notebook model, and back to the notebook. The bottom panel shows a nine-task training segment in which the second rewrite is credited only with the results of tasks 2 to 8.](diagram_2026-12-07.png)

*My version of the paper's Figures 1 and 2. I put the deployment loop and the credit rule on one page, and added two details the paper leaves to its text and appendix: the feedback input and the 16 KB cap.*

## The bridge

Think of a team runbook.

- The **task model** is the on-call engineer who follows it.
- The **notebook model** is whoever edits it after each incident.
- The **credit rule** is how you would grade that editor: by the incidents after the edit, never the ones before.

Most engineers can follow a good runbook. Fewer can write "every list endpoint is paginated" after seeing one truncated result. The paper's own example is that jump, from a note about a Spotify queue to a rule that later prevents the same mistake in Venmo.

## What the evidence says

Ranked by how much each result should change what you build.

**1. The writer moves the score more than the harness.** With the untrained writer, the minimal harness scored 33.6%. Fine-tuning took it to 42.1% and RL to 53.8%. That is above GPT-5.6-Sol in the same role (51.4%) and below Fable-5.1 (61.7%). A 9B writer you host can stand in for a frontier API call after every task.

**2. Learned notes beat hand-written ones.** A fixed hand-written AppWorld manual scored 11.6% on the normal test split with the 9B solver. NoteTaker, starting from an empty notebook, scored 36.7% on the same 50 streams.

**3. The credit rule matters.** On AppWorld at 9B, crediting later tasks only scored 24.6% against 20.8% for a whole-rollout average, across two seeds.

**4. The writer transfers.** Trained on a 9B solver's trajectories, it lifted a 27B solver from 42.9% to 56.6% over the fine-tuned-only writer. Manual inspection of 30 final notebooks found procedures in 27 after RL, up from 19.

The cost is about 70 hours on eight H200 GPUs per benchmark for RL, after 4 to 5 hours of fine-tuning.

**Takeaway: memory quality is a model capability you can train, and the training bill is known.**

## Limitations I'd name

**1. The 53.8% is an average of three specialists, and you can't download them.** The authors trained a separate writer per benchmark and model size. Cross-benchmark transfer was partial. The repository page lists training code and evaluation streams, and no checkpoints. Most ablations use one training seed.

**2. It leans on rich feedback.** On AppWorld the writer sees a requirement-level test report. With pass or fail only, the 9B result fell from 29.1% to 11.4%. Production agents rarely get that report.

**3. Most of the learning happens in the first eight tasks.** When the notebook was frozen after eight rewrites, AppWorld and MiniGrid scores stayed within a point of continued updating. Only ALFWorld gained. On AppWorld the 9B writer hit the size cap on 26% to 34% of rewrites.

## Closing

I usually argue that the system around the model is where the value is. This paper refines that. The harness here is one prompt, and the hand-designed alternatives lost to it once the writer was trained.

The system design decision that mattered was the split: freeze the solver, isolate the writer, and score the writer on what happens next.

If your agent keeps notes, run one experiment this week: keep everything fixed and swap in a stronger model for the note-writing step only.

## Now I want to hear from you

1. Who writes your agent's memory today: the same model that does the task, or a separate one?
2. What feedback does your writer see after a task? A pass/fail flag, or something as detailed as a test report?
3. Would you spend 70 hours on eight GPUs to train a writer for one domain, or pay a frontier model per rewrite?

## References

- Chen, T., Xiao, T., Cao, M., Jin, C., Brahman, F., Asai, A., Hajishirzi, H., Zettlemoyer, L. "Learning to Learn Experiential Knowledge." arXiv:2612.06319v1, 2026. https://arxiv.org/abs/2612.06319
- NoteTaker training code. GitHub, chentong0/notetaker, 2026. https://github.com/chentong0/notetaker

---

*Further reading: [link to hub article]. If this was useful, follow me for one AI engineering deep dive like this each day.*
