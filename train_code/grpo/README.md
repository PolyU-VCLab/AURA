# GRPO

Stage 2 continues from the SFT checkpoint. For each photograph the model samples a group of trajectories. Every step calls the [tool server](../../tool_server/README.md), Lightroom renders the image, and that render is the next observation. The reward is computed on the rendered image rather than on the action text alone.

This directory will hold the rollout, reward, and launch scripts. They are not in this release yet. GRPO needs the [environment](../../envs/README.md), a running tool server, and a local Lightroom installation.
