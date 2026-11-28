# Ritu Sharma

**AI LLM auditor: I evaluate and benchmark AI models and agents, and design the rubrics and tasks that make those results trustworthy.**

📄 **[Resume (PDF)](Ritu_Sharma_resume.pdf)** · [LinkedIn](https://www.linkedin.com/in/ritu-sharma-14333998/)

I audit how well large language models and AI agents reason, write code and finish long,
multi-step tasks. My work spans AI evaluation and benchmarking, prompt engineering, rubric
design, agentic workflows and quality assurance, with a focus on software engineering
evaluation.

What I care about most is whether a result can be trusted. That means a task that really tests
the skill it claims to test, a grade another reviewer would agree with, and a reference
answer that is actually correct.

---

### Career

**AI LLM auditor (full-time)**: auditing model and agent outputs across evaluation and
benchmarking projects: designing rubrics and prompts, reviewing agentic workflows end to end,
and running quality assurance on evaluation data.

**AI teacher**: where I started, teaching AI models through hands-on feedback: writing
and correcting model responses, ranking outputs, and learning how models fail and why.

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

### Skills

| Area | What it covers |
|---|---|
| **AI evaluation** | Judging model and agent outputs for correctness, reasoning and instruction following |
| **AI benchmarking** | Building and reviewing benchmark tasks with reliable, hard-to-game checks |
| **Prompt engineering** | Writing prompts that probe specific skills and expose failure modes |
| **Rubric design** | Clear, scored grading criteria that different reviewers apply the same way |
| **Agentic workflows** | Evaluating multi-step tool use, planning and error recovery |
| **Quality assurance** | Reviewing other evaluators' work, catching wrong reference answers, calibration |
| **Software engineering evaluation** | Reviewing model-written code for correctness, edge cases and test coverage |

---

### Public work

Built to show my evaluation methods in the open. None of it comes from client work.

#### Agents & software engineering evaluation

**[agentic-terminal-task](https://github.com/rsritusharma42/agentic-terminal-task)**
A Terminal-Bench-style agent task: Docker sandbox, instruction, reference solution and hidden
tests aimed at five traps. Verified in Docker against correct, naive and tampering solutions.
`Docker · Bash · Python · pytest`

**[agent-trajectory-audits](https://github.com/rsritusharma42/agent-trajectory-audits)**
Step-by-step audits of agent runs: the first wrong step, claims checked against evidence,
and separate scores for success, process, honesty and efficiency.
`Agentic workflows · Long-horizon QA`

**[code-review-eval](https://github.com/rsritusharma42/code-review-eval)**
Six model-written functions (five subtle bugs and one correct, to catch false positives) with
hidden tests, an answer key, a review rubric and graded reviews.
`Python · SWE evaluation`

**[prompt-eval-library](https://github.com/rsritusharma42/prompt-eval-library)**
Prompt templates for LLM-as-judge grading, pairwise preference, instruction-following and
false-premise probes, and trajectory audits, with the reasoning and pitfalls for each.
`Prompt engineering · LLM-as-judge`

#### Benchmarks, rubrics & training data

**[llm-reasoning-traps](https://github.com/rsritusharma42/llm-reasoning-traps)**
25 short problems that catch reasoning shortcuts. Each has a reference answer, the typical
wrong answer, a worked explanation and grading rules a machine can check.
`Benchmarking · JSONL · Python`

**[mini-eval-harness](https://github.com/rsritusharma42/mini-eval-harness)**
A dependency-free Python tool that runs a problem set through a model (Claude, a local
Ollama model, or saved replies) and grades the replies with transparent rules.
`Python · Evaluation tooling`

**[llm-eval-rubrics](https://github.com/rsritusharma42/llm-eval-rubrics)**
1–5 rubrics for factuality, instruction following, reasoning, and helpfulness & safety,
with scored examples and notes on calibrating reviewers.
`Rubric design · QA`

**[rlhf-sft-examples](https://github.com/rsritusharma42/rlhf-sft-examples)**
Worked preference-ranking judgements and ideal-response rewrites, with the method behind
each decision.
`RLHF · SFT`
