# tibia-comfyui-workflows

Two ComfyUI workflows for generating Tibia-style graphics.

## Files
- `tibia-gfx.json`: Text-to-image workflow that generates a sprite, removes the background, and outputs a scaled result.
- `tibia-gfx-img2img.json`: Image-to-image variant that encodes an input image, applies the same style, then removes the background and scales the output.

## Requirements
- ComfyUI
- SDXL checkpoint: `sd_xl_base_1.0_0.9vae.safetensors`
- LoRA: `Tibia_v2_SDXL.safetensors` (Get it on Civitai)
- A RemBG/Background removal node (used as `Image Rembg (Remove Background)` in the graphs)
- My comfyui-outline node (see repo or ComfyUI custom node search)

## Usage
1. Open ComfyUI and load a workflow JSON (`Load` button or drag-and-drop).
2. Ensure the checkpoint and LoRA filenames match your local model files (or update the nodes).
3. For `tibia-gfx-img2img.json`, select an input image in the `LoadImage` node.
4. Run the workflow and collect outputs from the `SaveImage` node.
