# Natsuhiro Suzuki (鈴木 夏大)

I study search and reinforcement learning for game AI. I’m a fourth-year undergraduate in the Takenawa Laboratory at Tokyo University of Marine Science and Technology (TUMSAT) and will start my master’s there in April 2027.

I’m a reinforcement learning research intern at [GHELIA](https://ghelia.com/) and work on recommendations for Days AI at Meltly. I’m open to remote, part-time research roles in search and reinforcement learning.

[Homepage](https://suzukioff.com/) ([日本語](https://suzukioff.com/ja/), [中文](https://suzukioff.com/zh/)) / [LinkedIn](https://www.linkedin.com/in/natsuhiro-suzuki-1b6a90382/) / [Email](mailto:suzuki@suzukioff.com) / [Blog](https://suzukioff.com/blog/)

## Selected projects

### [agent-mcts](https://github.com/natsu0529/agent-mcts)

Give a local coding model several tries at a task. Each attempt runs in its own Git worktree. agent-mcts uses tests to pick a patch and can use Monte Carlo tree search to revise promising attempts.

On four small Python tasks, Qwen3.5-9B passed **29% of hidden tests on its first attempt and 43% after five attempts**. Tree search and best-of-five both scored 43% across 40 runs each.

Install with `uv tool install agent-mcts`. [Set up a local model](https://github.com/natsu0529/agent-mcts#local-models-in-five-minutes) · [PyPI](https://pypi.org/project/agent-mcts/) · [Benchmark](https://github.com/natsu0529/agent-mcts/blob/main/bench/README.md#eleventh-measurement-current-models-on-llamacpp) · [Demo (GIF)](https://suzukioff.com/blog/agent-mcts-beta-release/agent-mcts-ui-search.gif)

### [mlx-alpha-zero](https://github.com/natsu0529/MLX-alpha-zero)

I trained an AlphaZero-style chess engine in **eight hours on one M5 Mac**, including six hours of supervised learning and two hours of self-play. Searching candidate moves in parallel cut the time for 512 simulations from **563 ms to 177 ms**. The engine scored 0.734 over 128 games against Stockfish set to 2000 Elo.

[Download the engine and weights](https://github.com/natsu0529/MLX-alpha-zero/releases/latest) · [Measurements and a game](https://suzukioff.com/blog/mlx-alpha-zero-0-2-0-release/) · [Python reference implementation](https://github.com/natsu0529/mac-alpha-zero)

## Research

I study search algorithms for game AI, and how to improve the quality of their decisions, through both theory and experiments. I am interested in methods that combine search with learning.

In my experiments I reimplement the baselines in my own codebase and compare them under identical conditions. I evaluate win rates over a sufficient number of games and with significance tests. I also send features and fixes to [MiniZero](https://github.com/rlglab/minizero), the training framework I use in my research.

I will list papers on my [homepage](https://suzukioff.com/) once they are public.

## Open source

These are my main contributions to external projects. The rest are in [this list of merged pull requests](https://github.com/search?q=author%3Anatsu0529+is%3Apr+is%3Amerged+is%3Apublic+-user%3Anatsu0529&type=pullrequests).

- [Added fixed-depth minimax to Leela Chess Zero’s value-head search](https://github.com/LeelaChessZero/lc0/pull/2434) (LeelaChessZero/lc0 #2434). The search supports cancellation and adjusts its depth to stay within the node limit. I changed lc0 to [save training data](https://github.com/LeelaChessZero/lc0/pull/2505) from self-play games cut short at 450 plies. The outcome stays undecided so the rescorer can label positions using endgame tablebases or the engine’s final evaluation. I also [fixed a crash](https://github.com/LeelaChessZero/lc0/pull/2555) triggered by setting `CPuct` to NaN and [restored Linux CI](https://github.com/LeelaChessZero/lc0/pull/2516) with [runtime checks](https://github.com/LeelaChessZero/lc0/pull/2518).
- [Fixed a hang when stopping analysis in KataGo](https://github.com/lightvector/KataGo/pull/1319) (lightvector/KataGo #1319). With the reporting interval set to zero, stopping analysis before the first result could freeze the Go engine on macOS. I traced the hang to a loop that never released a mutex and added a minimum wait of 1 ms between retries.
- [Python bindings for MiniZero environments](https://github.com/rlglab/minizero/pull/13) (rlglab/minizero #13). Made the environments of MiniZero, an AlphaZero / MuZero training framework, usable directly from Python research code. Verified with TicTacToe, Go, and 2048.

## Experience

**Reinforcement Learning Research Intern, GHELIA Inc.** (Nov 2026 – present)

I work on reinforcement learning research at GHELIA, an AI research and development company.

**Software Engineer, ML and Infrastructure (contract), Meltly Inc.** (Jul 2025 – present)

I am on the small team behind Days AI, an AI illustration app, where I handle most of the machine learning and infrastructure for its recommender system. Most of these commits are in private repositories.

I connected candidate generation from the social graph to the ranking path that is actually served. I also built a model that predicts how likely a post is to be liked, for evaluating the recommender, so that we can estimate the effect of an algorithm change before it reaches production. On the infrastructure side, I implemented deploy orchestration for auto-scaling fleets, including artifact verification before promotion, smoke tests, and rollback, as well as fail-closed handling of outages in external services.

This work is covered in a [case study interview by Classmethod, Inc.](https://classmethod.jp/cases/meltly-craftlab/) (in Japanese), published in October 2026.
