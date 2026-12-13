# Reinforcement Learning — Strengths

**Source:** Chess
**Tags:** reinforcement-learning, curriculum-learning, credit-assignment, self-play, chess-ai

- **Spotted the temporal credit-assignment problem on their own.** In full-game self-play the reward is sparse and delayed over long games.
- **Proposed a curriculum to address it.** Start with endgames that have few pieces and add complexity step by step, so harder positions reduce to ones already learned. The idea is close to retrograde analysis and to TD/value bootstrapping.
- **Planned a sensible progression.** A supervised linear baseline first, then unsupervised self-play.
