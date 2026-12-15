# Object Migration

[简体中文](README.md) · English

## About

Expand an image canvas on selected sides and generate a matching mask for outpainting or repositioning the subject.

**Features**

- Set canvas expansion independently on each side
- Choose edge fill and alpha handling
- Get the expanded image and its matching inpainting mask

<details>
<summary>Supported options for common parameters</summary>

- [TTP\_Expand\_And\_Mask](#node-1) · `fill_mode`  
  `duplicate` · `white`

</details>

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Expand the canvas and mask the new area</summary>

1. Load the source image.
2. Set margins for each side.
3. Choose how to fill edges.
4. Send the expanded image and mask to inpainting.

Nodes · [TTP\_Expand\_And\_Mask](#node-1)

![Expand the canvas and mask the new area (Chinese diagram)](docs-cn/art/workflow.svg)

![TTP_Expand_And_Mask wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Join three fields with a template</summary>

Insert the three text fields in placeholder order with a vertical bar between them.

Example node · [TTP\_text\_mix](#node-2)

![Join three fields with a template](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

[Join three fields with a template · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/073-ttp-template.json)

The preview should contain `sun|sky|sea`.

[Transfer a figurine design from a reference image · JSON](workflow/3D_Figures_transfer_workflow_v1.json) · [Transfer a clothing style to a portrait · JSON](workflow/cloth_style_Migration_v2.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-object-migration-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `TTP_Expand_And_Mask`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>TTP_Expand_And_Mask</summary>

Workflow ID `TTP_Expand_And_Mask` · Menu `TTP/Image`

![TTP_Expand_And_Mask · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `fill_mode` | `COMBO` | Dropdown |
| Required | `fill_alpha_decision` | `BOOLEAN` | Boolean |
| Optional | `expand_left` | `BOOLEAN` | Boolean |
| Optional | `expand_right` | `BOOLEAN` | Boolean |
| Optional | `expand_top` | `BOOLEAN` | Boolean |
| Optional | `expand_bottom` | `BOOLEAN` | Boolean |
| Optional | `num_blocks_left` | `INT` | 0 to 3 |
| Optional | `num_blocks_right` | `INT` | 0 to 3 |
| Optional | `num_blocks_top` | `INT` | 0 to 3 |
| Optional | `num_blocks_bottom` | `INT` | 0 to 3 |
| Output 1 | `EXPANDED_IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

</details>

<a name="node-2"></a>

<details>
<summary>TTP_text_mix</summary>

Workflow ID `TTP_text_mix` · Menu `TTP/text`

![TTP_text_mix · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text1` | `STRING` | Text |
| Required | `text2` | `STRING` | Text |
| Required | `text3` | `STRING` | Text |
| Required | `template` | `STRING` | Text |
| Output 1 | `text1` | `STRING` | Text |
| Output 2 | `text2` | `STRING` | Text |
| Output 3 | `text3` | `STRING` | Text |
| Output 4 | `final_text` | `STRING` | Text |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
