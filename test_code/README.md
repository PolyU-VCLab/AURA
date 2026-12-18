# Inference

Inference takes one photograph and no user instruction. Each turn the model reads the current image, emits one Lightroom action, and waits for the rendered result before the next turn. It stops by emitting Terminate.

Weights are part of this setup, not a separate guide. When they are public, this page will give the `hf download` command and the checkpoint directory the script expects.

Running inference needs the [environment](../envs/README.md) and a running [tool server](../tool_server/README.md), including Adobe Lightroom.

The evaluation scripts will live in this directory: the multi-turn retouch, and the image metrics used in the paper. Commands will be added here with the code.
