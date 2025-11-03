# RL-explorations

This repository contains a few notebooks that build understanding from foundational concepts to RL algorithms used in LLM training. The progression follows the typical LLM training pipeline, from pretraining basics through reinforcement fine-tuning techniques.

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

## Notebooks

### 0. Fundamentals ([`notebooks/0_fundementals.ipynb`](notebooks/0_fundementals.ipynb))

Covers the core PyTorch and ML concepts needed for understanding LLM training:

- **LLM Training Stages**: Pretraining, mid-training, SFT, preference fine-tuning, and reinforcement fine-tuning
- **Neural Network Basics**: Linear layers, matrix multiplication, ReLU activation
- **LLM Outputs**: Logits, softmax, probability distributions, and token sampling
- **Loss Functions**: Negative log likelihood (NLL) and cross-entropy loss
- **Optimization**: Stochastic gradient descent (SGD) and Adam optimizer
- **Training Loop**: Forward pass, backward pass, and weight updates

Key concepts demonstrated with working PyTorch code and visualizations.

### 1. Policy Gradient / REINFORCE ([`notebooks/1_policy_gradient.ipynb`](notebooks/1_policy_gradient.ipynb))

Introduction to policy gradient methods using the REINFORCE algorithm:

- **Policy Gradients**: How to train models without per-step labels
- **REINFORCE Algorithm**: Using episode rewards to reinforce successful action sequences
- **Loss Function**: `-log_prob(action) * normalized_reward`
- **Practical Example**: Training an agent to balance CartPole
- **Loss Interpretation**: Why higher rewards lead to larger policy losses (and why that's correct)
- **Gradient Mechanics**: How reward scales gradient magnitude for stronger reinforcement

Includes complete implementation with CartPole environment and training visualizations.

### 2. GRPO ([`notebooks/2_grpo.ipynb`](notebooks/2_grpo.ipynb))

Deep dive into Group Relative Policy Optimization, a modern alternative to PPO:

- **Group-Based Learning**: Collecting multiple trajectories before policy updates
- **Relative Advantages**: Comparing performance within groups rather than absolute rewards
- **Stability Features**: Importance sampling with clipping to prevent large policy changes
- **Key Innovation**: `advantage = (reward - mean) / std` computed per-group
- **Efficiency**: Multiple policy updates per trajectory group (N updates on G trajectories)
- **Comparison**: REINFORCE, PPO, and GRPO trade-offs (bias vs variance)

Includes detailed step-by-step implementation with CartPole and comparison to REINFORCE.

**Further Reading**:
- Long-Horizon Agent Rollouts (arxiv:2509.06283) - autonomous research agents
- Cursor Tab RL - online policy gradients for code completion
- Kimi-Researcher - REINFORCE for multi-step research tasks

### 3. ART Framework ([`notebooks/3_art.ipynb`](notebooks/3_art.ipynb))

Practical application using OpenPipe's ART (Agent Reinforcement Trainer) framework:

- **ART Overview**: Open-source framework for RL fine-tuning of LLMs
- **Backend Architecture**: LocalBackend, ServerlessBackend, and SkyPilotBackend
- **Training Loop**: Alternating inference (rollouts) and training (GRPO updates)
- **Practical Example**: Training a model to play tic-tac-toe
- **Reward Design**: Win (+1.0), draw (+0.5), loss (0.0), invalid move (-1.0)
- **Rollouts**: Collecting game trajectories for training
- **Integration**: Works with Weights & Biases and Langfuse for monitoring

Includes complete working example training Qwen2.5-3B-Instruct to play tic-tac-toe.

## Key Takeaways

- **Supervised vs RL**: Labels vs rewards, immediate feedback vs sparse signals
- **Policy Gradients**: REINFORCE, PPO, and GRPO form a spectrum of bias-variance trade-offs
- **Practical RL**: Modern LLM training uses GRPO for efficiency (no separate value network)
- **Real-World Applications**: From code completion to research agents, policy gradients power many production LLM systems

## References

- [Sutton & Barto - Reinforcement Learning: An Introduction](http://incompleteideas.net/book/RLbook2020.pdf)
- [DeepSeek Math - GRPO Paper](https://arxiv.org/pdf/2402.03300)
- [Yuge Shi - PPO vs GRPO](https://yugeten.github.io/posts/2025/01/ppogrpo/)
- [Daniel Han - LLM Training Stages](https://youtu.be/OkEGJ5G3foU?si=pJrz4IDDj7FRzTXj&t=905)
- [ART Documentation](https://art.openpipe.ai/getting-started/about)
