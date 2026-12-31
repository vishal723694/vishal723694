# Vishal Katiyar

**AI Benchmark Research Engineer** | Long-horizon agentic tasks, RL environments, LLM evaluation

I build the tasks, environments and graders that show whether AI models can do real engineering work.

[LinkedIn](https://www.linkedin.com/in/vishal-katiyar-349974238/) | [katiyarvishal090@gmail.com](mailto:katiyarvishal090@gmail.com)

## Research

I study how well frontier AI agents handle long-horizon technical work. The questions I focus on:

- **Capability:** where do agents break down when a task needs many dependent steps?
- **Grading:** how can a verifier accept every valid solution and still reject shortcuts and reward hacking?
- **Difficulty:** what makes a task hard for a model while keeping it realistic?
- **Reliability:** do results hold up across repeated runs?

To answer them, I run models on each task and read their trajectories to separate real capability gaps from unclear instructions or grader errors.

## What I build

- **Long-horizon tasks:** multi-step coding, ML and Linux terminal work for AI agents, in reproducible Docker environments
- **Automated grading:** Python and pytest verifiers that accept any valid solution and reject shortcuts
- **Post-training data:** SFT examples, RLHF preference comparisons, rubrics and reference solutions

## Projects

| Project | What it does | Built with |
| --- | --- | --- |
| [terminal-bench-eval](https://github.com/vishal723694/terminal-bench-eval) | Benchmark harness with 8 Linux and OS debugging tasks, covering Git, networking, SQLite, Docker and more. Each task has a setup script, a deterministic check and a reference solution. | Python, Docker |
| [agentic-tool-use-eval](https://github.com/vishal723694/agentic-tool-use-eval) | Checks how well LLM agents call tools: schema compliance, invented arguments and multi-tool planning. | Python |
| [TruthLens](https://github.com/vishal723694/TruthLens-AI-Powered-Fake-News-Detection-System) | Classifies news articles as real or fake and explains each prediction, with an API and a web interface. | Python, FastAPI, Streamlit, scikit-learn, BERT |

## Tech

- **AI and ML:** Python, PyTorch, Hugging Face, scikit-learn
- **Full-stack:** TypeScript, React, Next.js, Node.js, Express, FastAPI, MongoDB, MySQL
- **Infrastructure:** Docker, Linux, Bash, Git

## Now

- Researching and building long-horizon agentic benchmarks
- Studying for an MCA at Chandigarh University
- Open to AI evaluation work
