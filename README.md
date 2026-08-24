# LQ-Comfyui-AI

Custom ComfyUI nodes grouped under the `LQ` category.

## Installation

Clone or copy this repository into ComfyUI's custom nodes directory:

```text
ComfyUI/custom_nodes/LQ-Comfyui-AI
```

Restart ComfyUI after installation.

## Node List

```text
LQ -> 文本预处理
LQ -> 企业微信推送
```

## File Overview

### `__init__.py`

Main ComfyUI custom-node entry file.

It contains:

- `ThinkTagStripper`: text preprocessing node.
- `WeComImagePush`: WeCom image push node.
- `NODE_CLASS_MAPPINGS`: ComfyUI node class registration.
- `NODE_DISPLAY_NAME_MAPPINGS`: ComfyUI display names.

ComfyUI loads this file automatically when the folder is placed under `custom_nodes`.

### `README.md`

Project documentation.

It explains installation, available nodes, file responsibilities, node inputs/outputs, and usage notes.

## Node Details

### 文本预处理

Removes model reasoning blocks such as `<think>...</think>` from prompt text.

Use this when an upstream text generator produces prompts like:

```text
<think>
internal reasoning
</think>

Cat girl with short pink hair...
```

The node outputs:

```text
Cat girl with short pink hair...
```

Inputs:

- `input_text`: Multiline string input.
- `strip_mode`:
  - `leading_only`: remove only leading `<think>...</think>` blocks before the real prompt.
  - `all_blocks`: remove every complete `<think>...</think>` block in the text.
- `trim_output`: trim whitespace around the final result.

Output:

- `clean_text`: cleaned prompt text.

### 企业微信推送

Pushes a generated ComfyUI image to a WeCom robot webhook and passes the original image through.

Inputs:

- `image`: ComfyUI `IMAGE` input.
- `webhook_url`: WeCom robot webhook URL.
- `push_text`: optional text message sent before the image or file.
- `send_mode`: send the generated PNG as an inline `图片` message or a downloadable `文件` message.

Outputs:

- `image`: original image passthrough.
- `push_result`: push status text.

Notes:

- The webhook URL default is intentionally empty. Paste your own webhook in the node UI.
- `图片` sends the PNG directly as a Base64 + MD5 WeCom image message. WeCom limits this mode to 2 MiB.
- `文件` uploads the PNG and sends it as a downloadable WeCom file message.
- The node sends `push_text` first when it is not empty.
- The node is an output node and runs on every queued prompt, even when its outputs are not connected further.

## Dependencies

The image push node imports these packages when it runs:

```text
numpy
Pillow
requests
```

They are commonly available in many ComfyUI Python environments. If the image push node reports an import error, install the missing package into the Python environment used by ComfyUI.

## Security Notes

- Do not hard-code private webhook keys in the repository.
- Keep webhook URLs out of screenshots, shared workflows, and public commits.
- Treat WeCom webhook URLs as secrets.
