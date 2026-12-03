### Hi, I'm Priyan 👋

I build, train and evaluate coding agents: post-training open-weight LLMs with LoRA, SFT and GRPO, and measuring them on hidden-test bug-fix tasks in air-gapped sandboxes. Before this, ~20 years of production data and backend engineering (JP Morgan, UBS, Railsbank, giffgaff).

## Gemma 4 Developer Agent (Kaggle, Google DeepMind, 2026)

A solo entry in Google's [Gemma 4 Developer Agent competition](https://www.kaggle.com/competitions/gemma-4-developer-agent): an offline Gemma 4 31B agent that reads a real Python repository and fixes an issue, graded by hidden tests.

- **#893 of 7,238 teams** (top 13%, final private leaderboard) with a shell-only 31B agent
- **591 verified bug-fix tasks** built from real GitHub issues (SWE-rebench), each failing before and passing after the reference fix in a sandbox; found a grader bug that was silently failing 98 of them
- **GRPO on Gemma 4 31B** (LoRA, Dr. GRPO via TRL, hidden-test pass rewards): +3.2 points over the base model on 138 held-out tasks (p = 0.028)
- **Agent tuning one rule at a time** in paired runs: exact-match edits, literal reading of truncated output, a task card that survives context summarisation, a resubmit-loop fix

| Repo | What it holds | Start here if you want… |
|---|---|---|
| [gemma4-dev-agent-training](https://github.com/priyanlc/gemma4-dev-agent-training) | GRPO trainer and reward, the eight training stages, SFT tooling | how the adapter was trained |
| [gemma4-dev-agent-tasks](https://github.com/priyanlc/gemma4-dev-agent-tasks) | Turning GitHub issues into graded, sandboxed tasks; difficulty screens; rollout engine | the task dataset |
| [gemma4-dev-agent-prompt-tuning](https://github.com/priyanlc/gemma4-dev-agent-prompt-tuning) | Autoresearch loop that tunes the agent's prompt, tools and budgets with paired runs | agent design without training |
| [gemma4-dev-agent-infra](https://github.com/priyanlc/gemma4-dev-agent-infra) | RunPod GPU pods and CPU node: vLLM serving, trainer environments | reproducing the setup |
| [gemma4-dev-agent-sft-archive](https://github.com/priyanlc/gemma4-dev-agent-sft-archive) | The earlier rejection-sampled SFT rounds | the SFT history |

## Earlier work

- [autoresearch-sft-grpo](https://github.com/priyanlc/autoresearch-sft-grpo): Claude Code fine-tuning NVIDIA Nemotron unattended for days on GPU pods, under an operating contract, a read-only evaluator and a failure ledger (score 0.50 → 0.60). Write-up: *A Framework for Automating LLM Fine-Tuning with Autoresearch* (LinkedIn, May 2026)
- [nemotron-finetuning](https://github.com/priyanlc/nemotron-finetuning): NeMo AutoModel fine-tuning experiments on NVIDIA Nemotron
- [llm-finetuning-grpo](https://github.com/priyanlc/llm-finetuning-grpo): GRPO for information extraction on Qwen2.5-3B with five custom reward functions
- [newsgroup-classifier](https://github.com/priyanlc/newsgroup-classifier): LoRA fine-tuning of Mistral 7B for document classification, with matching CUDA and Apple MLX pipelines
- [docker-hadoop-spark-hive-workbench](https://github.com/priyanlc/docker-hadoop-spark-hive-workbench): a reproducible local Hadoop, Hive and Spark cluster in Docker Compose

## Contact

[LinkedIn](https://www.linkedin.com/in/priyan-chandrapala)
