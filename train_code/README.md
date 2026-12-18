# Training

Training has two stages, both on [AURA-5K](../Data/dataset/README.md). Every turn is one Lightroom action. The last turn is Terminate.

- [SFT](./sft/README.md) learns the expert trajectory.
- [GRPO](./grpo/README.md) starts from the SFT checkpoint. Each rollout calls the [tool server](../tool_server/README.md), and the reward is computed on the image Lightroom renders.

The code for both stages will be released in the directories below.
