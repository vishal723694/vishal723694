<img src="assets/header.svg" alt="Vishal Katiyar, AI Benchmark Research Engineer" width="100%">

**An AI model can ace a coding question and still fail a job that takes dozens of dependent steps.** I research why, and build the benchmarks that show it.

[LinkedIn](https://www.linkedin.com/in/vishal-katiyar-349974238/) | [katiyarvishal090@gmail.com](mailto:katiyarvishal090@gmail.com) | Open to AI evaluation work

## Research: long-horizon reliability of AI agents

Short tests show what a model knows. Long tasks show whether it can plan, recover from its own mistakes and finish the job.

| Question | How I study it |
| --- | --- |
| **Where do agents break down?** | Run frontier models on multi-step tasks, then read each trajectory to classify the failure: planning, tool use, debugging or lost state |
| **Can the score be trusted?** | Grade the final outcome, attack the grader with shortcut solutions, and confirm that the reference solution passes and an empty attempt fails |
| **Is the task hard for the right reason?** | Separate real capability gaps from unclear instructions and grader errors, then fix the task and run it again |
| **Does the result hold?** | Repeat runs in pinned Docker environments and measure pass@k, not one lucky attempt |

<img src="assets/research-loop.svg" alt="Research loop: turn a real workflow into a task and environment, write the solution and verifier, run frontier models, then read their trajectories. Unclear tasks go back for a fix. Real capability gaps become findings." width="100%">

The standard I work to: a good benchmark task is realistic, solvable, and impossible to pass without doing the work.

## What I build

- **Long-horizon tasks** in coding, ML and Linux systems work, packaged in reproducible Docker environments
- **Outcome-based graders** in Python and pytest that accept any valid approach and reject shortcuts
- **Post-training data** for frontier models: SFT examples, RLHF preference comparisons, rubrics and expert solutions

## Projects

### [terminal-bench-eval](https://github.com/vishal723694/terminal-bench-eval)

**Can an agent repair a broken Linux system?** Eight debugging tasks, from a corrupted Git HEAD to a locked SQLite database. Each one breaks the environment on purpose, checks the repair deterministically and ships with a reference solution.

`Python` `Docker`

### [agentic-tool-use-eval](https://github.com/vishal723694/agentic-tool-use-eval)

**Does the agent call the right tool with the right arguments?** Validates every call against its schema, flags parameters the model invented, and tests planning across several tools.

`Python` `JSON Schema`

### [TruthLens](https://github.com/vishal723694/TruthLens-AI-Powered-Fake-News-Detection-System)

**Is this article real, and why does the model think so?** Classifies news with TF-IDF and BERT models, then highlights the words behind each prediction. Comes with an API, a web interface and tests.

`Python` `FastAPI` `Streamlit` `scikit-learn` `BERT`

## Experience

| Role | Where | When |
| --- | --- | --- |
| AI Benchmark Research Engineer | Stealth AI Startup | Dec 2026 to now |
| AI Trainer, Coding and LLM Evaluation | Neurai | Dec 2026 to now |
| AI Engineer, Agentic Terminal Benchmarks | Handshake AI Fellowship | Jul 2026 to now |
| Machine Learning Engineer, LLM Post-Training | AfterQuery | Dec 2024 to now |
| Senior AI Evaluator | micro1 | Jan 2024 to Nov 2024 |
| Subject Matter Expert, Computer Science | Chegg | May 2023 to Feb 2025 |

MCA student at Chandigarh University, 2025 to 2027.

## Tools

| Area | Tools |
| --- | --- |
| Evaluation | Python, pytest, Docker, Linux, Bash |
| AI and ML | PyTorch, Hugging Face, scikit-learn |
| Full-stack | TypeScript, React, Next.js, Node.js, Express, FastAPI, MongoDB, MySQL |

---

Working on agent evaluation, RL environments or benchmark design? [Email me](mailto:katiyarvishal090@gmail.com).
