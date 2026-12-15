# Object Migration

简体中文 · [English](README.en.md)

## 简介

按指定方向扩展画布并生成对应遮罩，为主体迁移或扩图准备可编辑区域。

**主要功能**

- 画布四边的扩展量可独立设置
- 可选择边缘填充方式及透明通道处理规则
- 同时输出扩展图像与对应的重绘遮罩

<details>
<summary>常用参数的可选值</summary>

- [TTP\_Expand\_And\_Mask](#node-1) · `fill_mode`  
  `duplicate` · `white`

</details>

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>扩展画布并生成重绘遮罩</summary>

为主体移动或扩图预留空间时，分别设置画布四边的扩展量，再选择边缘填充方式。将扩展后的图像和配套遮罩一起送入重绘流程。

相关节点　[TTP\_Expand\_And\_Mask](#node-1)

![扩展画布并生成重绘遮罩](docs-cn/art/workflow.svg)

![TTP_Expand_And_Mask 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>按模板连接三段文字</summary>

按模板中的占位符顺序插入三段文字，用竖线分隔相邻字段。

示例节点　[TTP\_text\_mix](#node-2)

![按模板连接三段文字](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

[按模板连接三段文字 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/073-ttp-template.json)

预览文本应包含 `sun|sky|sea`。

[用参考图迁移手办造型 · JSON](workflow/3D_Figures_transfer_workflow_v1.json) · [将参考服装款式迁移到人物图 · JSON](workflow/cloth_style_Migration_v2.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-object-migration-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `TTP_Expand_And_Mask`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>TTP_Expand_And_Mask</summary>

工作流标识 `TTP_Expand_And_Mask`　·　菜单 `TTP/Image`

![TTP_Expand_And_Mask · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `fill_mode` | `COMBO` | 下拉选项 |
| 必填 | `fill_alpha_decision` | `BOOLEAN` | 布尔值 |
| 可选 | `expand_left` | `BOOLEAN` | 布尔值 |
| 可选 | `expand_right` | `BOOLEAN` | 布尔值 |
| 可选 | `expand_top` | `BOOLEAN` | 布尔值 |
| 可选 | `expand_bottom` | `BOOLEAN` | 布尔值 |
| 可选 | `num_blocks_left` | `INT` | 0 ～ 3 |
| 可选 | `num_blocks_right` | `INT` | 0 ～ 3 |
| 可选 | `num_blocks_top` | `INT` | 0 ～ 3 |
| 可选 | `num_blocks_bottom` | `INT` | 0 ～ 3 |
| 输出 1 | `EXPANDED_IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

</details>

<a name="node-2"></a>

<details>
<summary>TTP_text_mix</summary>

工作流标识 `TTP_text_mix`　·　菜单 `TTP/text`

![TTP_text_mix · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text1` | `STRING` | 文本 |
| 必填 | `text2` | `STRING` | 文本 |
| 必填 | `text3` | `STRING` | 文本 |
| 必填 | `template` | `STRING` | 文本 |
| 输出 1 | `text1` | `STRING` | 文本 |
| 输出 2 | `text2` | `STRING` | 文本 |
| 输出 3 | `text3` | `STRING` | 文本 |
| 输出 4 | `final_text` | `STRING` | 文本 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-object-migration-offline

Offline-ready, memory-guarded repackaging of [Comfyui_Object_Migration](https://github.com/TTPlanetPig/Comfyui_Object_Migration) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
