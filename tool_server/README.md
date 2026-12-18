# Tool Server

This is the layer between the agent and Adobe Lightroom. Each turn the model emits one action. The server carries it out and returns the rendered image, which is the observation for the next turn.

- **Lightroom** applies the global or local sliders and renders the current image.
- **Mask tools** turn a high-level region into a Lightroom mask, then pass that mask to Lightroom with the local sliders.

The mask tool names are the ones in [`tool_schema.json`](../Data/dataset/tool_schema.json):

| Tool | What the model uses it for |
|---|---|
| `SemanticTarget` | A region defined by content, light, depth, and position |
| `AISegment` | A semantic region such as sky or subject |
| `RaypathTarget` | A directional light path between two anchors |
| `EndpointRegionTarget` | A soft band between two anchors, such as a horizon |
| `LinearMaskParam` | A linear falloff |
| `CompositeTarget` | A region built by combining several selections |

## Layout

```text
tool_server/
├── tool_workers/
│   ├── online_workers/    # controller, Lightroom worker, mask workers
│   ├── scripts/           # launch scripts
│   └── tool_manager/
└── utils/
```

The workers are not in this release yet. Launch commands will be added here with the code. Start this server before [inference](../test_code/README.md) or [GRPO](../train_code/grpo/README.md).
