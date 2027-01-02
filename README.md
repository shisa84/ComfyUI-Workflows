# ComfyUI Workflows

ComfyUI workflows for 8GB cards. The model links and the custom nodes to install are in the notes inside each workflow.

## MiniMax H3 (`MMH3`)

| Workflow | What it does |
|---|---|
| [MiniMax-H3_8GB_TV_v1.0.json](MMH3/MiniMax-H3_8GB_TV_v1.0.json) | MiniMax H3 in two passes: turbo, then upscale |
| [Singularity_v1.3_8GB_TV_v1.0.json](MMH3/Singularity_v1.3_8GB_TV_v1.0.json) | The same kind of workflow with Singularity v1.3 |
| [pi-H3_1.5_8GB_TV_v1.0.json](MMH3/pi-H3_1.5_8GB_TV_v1.0.json) | pi-H3 1.5: one pass at the final size, in 4 or 2 steps |

## Using 10Eros-Max

[10Eros-Max](https://huggingface.co/TenStrip/10Eros-Max) is made from MiniMax H3, so it runs in the MiniMax H3 and pi-H3 workflows. Read its page first: it is also made for adult content.

Download [10Eros_Max_raw_v1.0_ref2va_int8.safetensors](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_raw_v1.0_ref2va_int8.safetensors) (20.2 GB) and save it to `ComfyUI/models/diffusion_models/`.

### In `MiniMax-H3_8GB_TV_v1.0.json`

| What | Where | With MiniMax H3 | With 10Eros-Max |
|---|---|---|---|
| Model | `Base model` node | `minimax_h3_ref2va_pruned_int8_convrot` | `10Eros_Max_raw_v1.0_ref2va_int8` |
| Realism LoRA | `LoRA: H3 realism people` node | strength `0.7` | strength `0` |
| Sampler | `KSamplerSelect` node, inside the `2 STAGE SAMPLING + UPSCALE` block | `euler` | `lcm` |

Keep the turbo LoRA on: the raw version of 10Eros-Max has no turbo inside. The scheduler stays on `simple`, and the steps don't change.

With turbo off (20 steps), change only the model and the realism LoRA. The sampler stays on `res_multistep`.

### In `pi-H3_1.5_8GB_TV_v1.0.json`

Change only the model, in the `Load Diffusion Model` node. Keep `euler`, the pi-H3 adapter and the other settings. It works with 4 steps and with 2 steps.
