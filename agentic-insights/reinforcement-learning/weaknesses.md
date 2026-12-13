# Reinforcement Learning — Weaknesses

**Source:** Chess
**Tags:** reinforcement-learning, curriculum-learning, credit-assignment, self-play, chess-ai

May underestimate two things:

- **Reward sparsity inside simple endgames too.** Random play in KRvK almost never mates, so the curriculum also needs a distance-to-mate axis, not just a piece-count axis.
- **What search and value bootstrapping do.** TD and MCTS are the mechanism that actually carries knowledge from simpler positions to more complex ones.
