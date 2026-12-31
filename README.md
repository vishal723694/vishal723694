<img src="assets/header.svg" alt="Vishal Katiyar, AI Benchmark Research Engineer" width="100%">

I research how well frontier AI agents handle long-horizon technical work, and build the tasks, environments and graders that measure it.

[LinkedIn](https://www.linkedin.com/in/vishal-katiyar-349974238/) | [katiyarvishal090@gmail.com](mailto:katiyarvishal090@gmail.com) | Open to AI evaluation work

## Research

The questions I focus on:

- **Capability:** where do agents break down when a task needs many dependent steps?
- **Grading:** how can a verifier accept every valid solution and still reject shortcuts and reward hacking?
- **Difficulty:** what makes a task hard for a model while keeping it realistic?
- **Reliability:** do results hold up across repeated runs?

How I work through them:

```mermaid
flowchart LR
    A[Real workflow] --> B[Task and Docker environment]
    B --> C[Reference solution and verifier]
    C --> D[Run frontier models]
    D --> E[Read trajectories]
    E -->|Unclear task or grader error| B
    E -->|Real capability gap| F[Finding]
```

## What I build

- **Long-horizon tasks:** multi-step coding, ML and Linux terminal work for AI agents, in reproducible Docker environments
- **Automated graders:** Python and pytest verifiers that check the final outcome, not the approach
- **Post-training data:** SFT examples, RLHF preference comparisons, rubrics and reference solutions

## Projects

### [terminal-bench-eval](https://github.com/vishal723694/terminal-bench-eval)

A benchmark harness with 8 Linux and OS debugging tasks, from a corrupted Git HEAD to a locked SQLite database. Each task has a setup script that breaks the environment, a deterministic check and a reference solution.

**Python, Docker**

### [agentic-tool-use-eval](https://github.com/vishal723694/agentic-tool-use-eval)

Checks how reliably LLM agents call tools: whether arguments match the schema, whether the model invents parameters, and whether it can plan across several tools.

**Python**

### [TruthLens](https://github.com/vishal723694/TruthLens-AI-Powered-Fake-News-Detection-System)

Classifies news articles as real or fake and shows which words drove each prediction. Includes an API, a web interface and tests.

**Python, FastAPI, Streamlit, scikit-learn, BERT**

## Experience

| Role | Where | When |
| --- | --- | --- |
| AI Benchmark Research Engineer | Stealth AI Startup | Dec 2026 to now |
| AI Trainer, Coding and LLM Evaluation | Neurai | Dec 2026 to now |
| AI Engineer, Agentic Terminal Benchmarks | Handshake AI Fellowship | Jul 2026 to now |
| Machine Learning Engineer, LLM Post-Training | AfterQuery | Dec 2024 to now |
| Senior AI Evaluator | micro1 | Jan 2024 to Nov 2024 |
| Subject Matter Expert, Computer Science | Chegg | May 2023 to Feb 2025 |

Studying for an MCA at Chandigarh University, 2025 to 2027.

## Tech

| Area | Tools |
| --- | --- |
| AI and ML | Python, PyTorch, Hugging Face, scikit-learn |
| Evaluation | pytest, Docker, Linux, Bash |
| Full-stack | TypeScript, React, Next.js, Node.js, Express, FastAPI, MongoDB, MySQL |
