# Compositor 官方上游仓库同步跟踪报告 (Upstream Tracking)

> **跟踪配置**：
> - 官方上游仓库：`https://github.com/robbietilton/Compositor`
> - Windows 维护基准：`Compositor for Windows`
> - 原始基准提交：`a19db9011282399785dc18efcfded904627bdcc2` (Mac v1.0.4)
> - 当前对齐目标：`75147a2` (Mac v1.4.8)
> - 最近一次审计与同步时间：`2026-12-14 16:43:37 UTC`

---

## 1. 上游同步状态概览

| 维度 | 当前记录状态 |
| :--- | :--- |
| **官方最新 HEAD** | `4ffa04028b776874ca5fbce546d8237c5c20fad0` |
| **基准与最新提交差异** | 共包含 793 次上游提交 |
| **Windows 移植对齐层级** | 核心可观察特性已对齐至 Mac v1.4.8 |
| **底层 C 算法同步状态** | `AdjustPixels.c`, `BrushPixels.c`, `ContentFill.c`, `HealPixels.c`, `LensPixels.c`, `LevelsPixels.c`, `NoisePixels.c`, `WandPixels.c` 均保持最新同步 |
| **下一次同步评估计划** | 持续通过 GitHub Actions 定时追踪官方新 Tag |

---

## 2. 上游主要演进特性移植状态矩阵

| 官方版本 | 核心提交摘要 | Windows 对应模块 | 状态 |
| :--- | :--- | :--- | :--- |
| **v1.1 ~ v1.2** | 图层组、剪贴蒙版、高级混合模式 | `src/layers/LayerOperations.cpp` | 已移植并通过测试 |
| **v1.3 ~ v1.4** | DirectWrite 文字排版、矢量形状、PSD 文本读取 | `src/text/`, `src/imaging/psd/` | 已移植并通过测试 |
| **v1.4.5** | Command Palette 全局命令面板检索 | `src/ui/CommandRegistry.cpp` | 已移植并通过测试 |
| **v1.4.6** | Canvas Only (F 键全黑沉浸模式) | `src/ui/NativeCanvas.cpp` | 已移植并通过测试 |
| **v1.4.7** | Rotate Canvas 90° CW / CCW, Don't Save 按钮样式 | `src/ui/DrawingActions.cpp` | 已移植并通过测试 |
| **v1.4.8** | Scanlines 滤镜升级、Navigator 迷你视口、Export As 透明预览 | `src/filters/`, `src/ui/` | 已移植并通过测试 |

---

## 3. 最近上游提交清单 (最新 20 条记录)

```text
4ffa040 Publish update feed for Compositor 1.9.3
f61d552 Compositor 1.9.3
d98a747 Hue/Saturation's panel has its own undo, as a filter's does: ⌘Z and ⇧⌘Z step its settings, a drag at a time, apart from the document's history; picking which colors to edit isn't a step. A preview still rendering when the settings go back to no change no longer covers the layer again, and a slider shows its own arrow rather than a cursor left behind by a label
d220042 A filter's panel has its own undo: ⌘Z and ⇧⌘Z step its settings back and on again, a drag or a typed value at a time, apart from the document's history (#357)
962d78f Placing Volumetric Light's light, RGB Split's center or Progressive Blur's line on the canvas shows a crosshair, rather than the tool's cursor or brush outline (#358)
f14d7b7 A Shift brush stroke ends on its line: letting go of the mouse off the line no longer paints a stray segment out to the pointer (#360)
675efd1 Up and Down step a filter's fields by 1, Shift by 10, as the other panels do, rather than by their last shown digit. Narrow ranges such as Gamma and Offset still step finer
76dca78 Up and Down step the value in every numeric panel field, Shift by ten: Hue/Saturation, Levels, Color Range, Camera Raw, Canvas Size, Image Size, Export As, Grid Settings and Expand/Contract now do as the tool and filter fields already did
ceca442 Publish update feed for Compositor 1.9.2
e95f433 Compositor 1.9.2
7a14da4 Letting go of a big Smudge or Liquify stroke is several times quicker: its result is copied into the layer over the area it reached, rather than the stroke replayed with a solid tip, and only that area is read back from the GPU. 16-bit layers keep their precision
93a96fa Liquify steps three times as often, so a big brush follows the pointer rather than moving the pixels in jumps
89c3a26 A layer effect's panel is one undo step: its changes show as they're made and OK records them together, so undo no longer steps a dragged stroke back a pixel at a time. Cancel records nothing
5e5e877 No flash on OK for a filter on a layer with effects: the effects made from its preview stay where they were drawn until those of the applied pixels are ready
5573817 Hue/Saturation, Levels and filters preview on a layer with effects: the effects are made from the preview, scaled with it, instead of covering it with the layer as it was until OK
bf3ff57 The close prompt names an opened image as its tab does: Save changes to Beach Day, not Untitled
5700dcf Publish update feed for Compositor 1.9.1
b4daa41 Compositor 1.9.1
6862bfa Read the pen pressure tests' pixels without AppKit (#333)
0a087ff Layer effects follow a slider while it is dragged. A preview already rendering finishes and is shown instead of being thrown away for the next change, and the next starts without waiting, so the canvas no longer sat still until the slider stopped
... 及其余 773 条提交记录
```
