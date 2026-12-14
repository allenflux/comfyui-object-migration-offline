<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Object Migration · 按指定方向扩展画布并生成重绘遮罩"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/073-ttp-template.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

按指定方向扩展画布并生成对应遮罩，为主体迁移或扩图准备可编辑区域。文本工具还能按模板把三段描述组合成一条提示词。

## 使用示例

![输入待扩展图像 → 设定四周扩展范围 → 选择边缘填充方式 → 将扩展图和遮罩送入重绘](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.5**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-object-migration-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **TTP\_Expand\_And\_Mask**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [TTP\_Expand\_And\_Mask](#node-1) | `TTP_Expand_And_Mask` | 3 / 8 | `IMAGE` · `MASK` |
| [TTP\_text\_mix](#node-2) | `TTP_text_mix` | 4 / 0 | `STRING` |

<a name="node-1"></a>

### TTP\_Expand\_And\_Mask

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

<a name="node-2"></a>

### TTP\_text\_mix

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
