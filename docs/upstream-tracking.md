# Compositor 官方上游仓库同步跟踪报告 (Upstream Tracking)

> **跟踪配置**：
> - 官方上游仓库：`https://github.com/robbietilton/Compositor`
> - Windows 维护基准：`Compositor for Windows`
> - 原始基准提交：`a19db9011282399785dc18efcfded904627bdcc2` (Mac v1.0.4)
> - 当前对齐目标：`75147a2` (Mac v1.4.8)
> - 最近一次审计与同步时间：`2026-12-07 10:51:42 UTC`

---

## 1. 上游同步状态概览

| 维度 | 当前记录状态 |
| :--- | :--- |
| **官方最新 HEAD** | `ceca44254e76649ddf212869d9a1497d2711e7b5` |
| **基准与最新提交差异** | 共包含 785 次上游提交 |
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
bae2e81 Fill as a layer effect: it fades the layer's own pixels and leaves its effects, so a layer can be just its stroke. A color overlay, inner glow and inner shadow keep their strength, as Photoshop's do. Photoshop files now open with their layer effects and Fill, and the import report lists what couldn't come across. Projects are format 24
95f5527 Publish update feed for Compositor 1.9
2302268 Compositor 1.9
2684023 Pencil: no dark blot where a stroke starts or ends. Its touch-down is laid only for a click, not under the line going on from it, and small wiggles in place lay nothing. A broad pencil keeps a firm edge rather than one that softens with its size
c045cf4 Pen: with a mouse, the end is drawn tapering to the pointer while the stroke goes on, so letting go changes nothing rather than the taper snapping on
70d61be Brush › Pen and Pencil beside the Airbrush, picked from a menu after Paint and Erase. The Pen lays crisp ink that tapers into its start and out at its end with a mouse, thins a little when quick, and follows a pen's pressure; the Pencil lays graphite on the paper's grain that builds up as it goes over itself. Each brush keeps its own size; Hardness and Anti-alias are the Airbrush's. brush_stroke takes the brush too
44caddc Row drag tests wait for the Layers panel to stop moving before working out where to press: on a slow CI machine it could still be settling, and an Option-drag then landed past the last row. That test's failure now says where each step's pointer was
26b7153 Keyboard Shortcuts: ⌥⌘H's row is Hide Others, as the menu says, and Hide Compositor gets its own row without a key; a key saved under the old name moves to Hide Others once. A search hides groups with no matches and the fixed-keys notes
... 及其余 765 条提交记录
```
