---
language:
- zh
- en
pretty_name: AURA
task_categories:
- image-text-to-text
tags:
- lightroom
- photo-retouching
- multi-turn
size_categories:
- 1K<n<10K
---

# AURA

AURA 是一套 Lightroom 多轮修图数据。每条样本包含一张原图、一份对应的 Lightroom 预设，以及按专家步骤渲染出的全分辨率图像。对话按「先全局、后局部」进行，每轮只调用一次 Lightroom，最后一轮调用 Terminate。

当前仓库包含训练集。测试集随后补充。

## 目录

```text
annotations/zh/train.jsonl      # 5000 条中文标注
annotations/en/train.jsonl      # 4999 条英文标注
system_prompt_zh.txt
system_prompt_en.txt
tool_schema.json
media/train/000001/
├── original.jpg
├── preset.xmp                  # 或 preset.lrtemplate
├── step_00.jpg                 # 全局调整后的结果
├── step_01.jpg
└── step_02.jpg                 # 有几步就有几张
```

`media/train/` 与 `media/test/` 各自从 `000001` 编号，同一个编号在两个划分里不是同一张照片。

## 一条标注

`messages` 里只有 `user` 和 `assistant`。系统提示不写进每条样本：中文使用 `system_prompt_zh.txt`，英文使用 `system_prompt_en.txt`。

```json
{
  "id": "000001",
  "original_image": "media/train/000001/original.jpg",
  "preset": "media/train/000001/preset.xmp",
  "images": [
    "media/train/000001/original.jpg",
    "media/train/000001/step_00.jpg",
    "media/train/000001/step_01.jpg"
  ],
  "messages": [
    {"role": "user", "content": "<image>\n\nQuestion: ..."},
    {"role": "assistant", "content": "{\"thought\": \"...\", \"actions\": [...]}"}
  ]
}
```

- `images[0]` 是原图，`images[i]` 对应 `step_{i-1:02d}`。
- 用户文本中的 `img_k` 是 `images` 的 1-based 下标。第一轮使用原图 `img_1`，之后每一轮使用上一轮渲染结果。
- `assistant.content` 是一条 JSON 字符串，不是嵌套对象。字段由 `tool_schema.json` 约束：`thought` 加一个动作。动作只能是 `Lightroom` 或 `Terminate`。
- 全局调整写在 `global_adjust_params`。局部调整写 `mask_tool` 和 `local_adjust_params`。只保留与 Lightroom 默认值不同的滑杆。
- 中文和英文标注共用同一组图片。英文训练集没有 `003447`。

## 图像与预设

图像是原分辨率，大约 10–60 MP。需要缩小的话请自行处理。在这套数据上做监督微调时，模型输入的像素上限是 803600。

预设已经放在每条样本目录里。3122 条是 `.xmp`，2199 条是 `.lrtemplate`。

## 读取

```python
import json

rows = []
with open("annotations/zh/train.jsonl", encoding="utf-8") as f:
    for line in f:
        rows.append(json.loads(line))

row = rows[0]
print(row["id"], row["images"])
print(json.loads(row["messages"][1]["content"])["actions"][0]["name"])
```

路径相对于数据集根目录。下载时指定本地目录：

```bash
hf download VCLab-PolyU/AURA-5K --repo-type dataset --local-dir aura
```
