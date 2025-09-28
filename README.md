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