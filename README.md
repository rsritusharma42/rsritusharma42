# Ritu Sharma

**LLM AI evaluator: I test how well AI models and agents reason, write code and finish long, multi-step tasks.**

I work on evaluation and training data for large language models. My projects cover agent
benchmarks that run in real terminal environments, research-level scientific coding,
long-horizon agent tasks, and data for continued pre-training.

What I care about most is whether a result can be trusted. That means a task that really tests
the skill it claims to test, a grade another reviewer would agree with, and a reference
answer that is actually correct.

---

### Projects I've worked on

**Terminal-Bench**: evaluating AI agents on real tasks carried out in a command-line
environment. Success is checked by tests run inside the task's container, not by how
convincing the agent's explanation sounds.

**SciCode**: research-level scientific coding problems. The question is not only whether
model-written code runs, but whether it is scientifically and numerically correct.

**Long-horizon tasks**: multi-step agent tasks that take many actions to complete. I judge the
whole trajectory: the plan, how the agent recovers from its own mistakes, and whether the
final result is really right.

**CPT (continued pre-training)**: data work for continued pre-training, where the quality,
accuracy and relevance of the text decide what the model learns.

---

### What I work on

**Agent evaluation**: judging tool use, planning and error recovery across long trajectories,
and checking that a task's tests verify the real outcome.

**Code evaluation**: reviewing model-written code for correctness, edge cases and
scientific accuracy, not just whether it runs.

**Grading & training data**: rubric-based grading, preference ranking (RLHF), writing ideal
responses (SFT), and finding errors in reference answers.

---

### Public work

Built to show my evaluation methods in the open. None of it comes from client work.

**[llm-reasoning-traps](https://github.com/rsritusharma42/llm-reasoning-traps)**
25 short problems that catch reasoning shortcuts. Each has a reference answer, the typical
wrong answer, a worked explanation and grading rules a machine can check.
`JSONL · Python`

**[mini-eval-harness](https://github.com/rsritusharma42/mini-eval-harness)**
A dependency-free Python tool that runs a problem set through a model (Claude, a local
Ollama model, or saved replies) and grades the replies with transparent rules.
`Python · unittest`

**[llm-eval-rubrics](https://github.com/rsritusharma42/llm-eval-rubrics)**
1–5 rubrics for factuality, instruction following, reasoning, and helpfulness & safety,
with scored examples and notes on calibrating reviewers.
`Evaluation design`

**[rlhf-sft-examples](https://github.com/rsritusharma42/rlhf-sft-examples)**
Worked preference-ranking judgements and ideal-response rewrites, with the method behind
each decision.
`RLHF · SFT`
