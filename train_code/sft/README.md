# SFT

Stage 1 trains the agent on the expert trajectories in AURA-5K. At each turn the input is the image produced by the previous edit, and the target is the expert thought plus one Lightroom action. The first action is a global grade. Later actions are local, with a mask tool and local sliders. The trajectory ends with Terminate.

This directory will hold the training script and its launch script. They are not in this release yet. The run depends on the [environment](../../envs/README.md) and reads the dataset described in [AURA-5K](../../Data/dataset/README.md).
