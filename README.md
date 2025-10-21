# RL Sandbox

Exploration repository for reinforcement learning with AI agents using [ART (Agent Reinforcement Trainer)](https://art.openpipe.ai/).

## About ART

ART is an open-source framework for improving large language model (LLM) performance through reinforcement learning. It enables AI agents to improve performance and reliability through experience using techniques like GRPO (Group Relative Policy Optimization).

## Setup

### Create and Activate Virtual Environment

```bash
# Create virtual environment with uv
uv venv

# Activate virtual environment
source .venv/bin/activate  # On macOS/Linux
# or
.venv\Scripts\activate     # On Windows
```

### Install Dependencies

```bash
uv sync
```

## Project Structure

- `/art/` - Notebooks and experiments with ART framework

## Getting Started

1. Follow the setup instructions above
2. Explore the notebooks in the `/art/` folder
3. Check out the [ART documentation](https://art.openpipe.ai/getting-started/about) for more details

## Useful References

https://lilianweng.github.io/posts/2025-05-01-thinking/
https://github.com/open-thought/tiny-grpo/blob/main/train.py
https://github.com/ChenmienTan/RL2
https://yugeten.github.io/posts/2025/01/ppogrpo/
https://kalomaze.bearblog.dev/grpo-judge-experiments-findings-and-empirical-observations/
https://superb-makemake-3a4.notion.site/group-relative-policy-optimization-GRPO-18c41736f0fd806eb39dc35031758885
https://x.com/cognition/status/1919835720493236295
https://tokens-for-thoughts.notion.site/post-training-101
http://incompleteideas.net/book/RLbook2020.pdf