# Timing

本条目介绍有关 DyNode 中 Timing 与 Timing Points 等概念。

## Timing Point

Timing Point 包括了一首曲目的 offset, BPM 与节拍等信息。

* offset: Timing Point 第一拍的偏置值，以毫秒为单位。通俗来讲，若某一 Timing Point 的 offset 为 100，则该 Timing 的第一拍将出现在歌曲开始播放后的 100ms 上。
* [BPM](https://zh.m.wikipedia.org/zh-hans/%E9%80%9F%E5%BA%A6_(%E9%9F%B3%E6%A8%82)#%E9%87%8F%E5%BA%A6%E9%9F%B3%E6%A8%82%E9%80%9F%E5%BA%A6): Beats Per Minute, 即每分钟节拍数，用于度量音乐的快慢。
* [节拍](https://zh.m.wikipedia.org/zh-hans/%E8%8A%82%E6%8B%8D) (meter): 指音乐拍子的出现模式。常见如 4/4 拍（四分音符为一拍，一小节四拍），3/4 拍（四分音符为一拍，一小节三拍，也即三拍子）等。此处的节拍为一整数 `x`，表示 `x/4` 拍。

一首曲目中可能包含多个不同的 BPM 与节拍数，使用 Timing Points 即可分割曲目中不同时间段的不同 BPM ，以更方便地制作变节拍或变 BPM 的曲目。

编辑器中的纵向网格（节拍线）将以设定的 Timing 为基准。

## 从 Osu File 中导入 Timing Points

DyNode 支持从 [osu file format v14](https://osu.ppy.sh/wiki/zh/Client/File_formats/Osu_%28file_format%29) (.osu) 格式的文件中直接导入 Timing Points 信息。

目前从 .osu 文件中导入的 Timing Points 存在一定时间的提前。对于大多数谱面来说对所有 Timing Points 和物件添加 64ms 的延迟会使 Timing 更加契合 DyNode 的谱面播放 ，因此我们建议在从 .osu 中导入 Timing Points 时添加此默认延迟。若添加延迟后 Timing 仍不理想，则可以进行手动的整体 Offset 调整。

## Dynamaker 的 Bar 与 Bar Per Minutes 去哪了？

Dynamaker 中引入 Bar 的概念便于在 Dynamaker 中以固定的节拍线格式或文本方式进行直接编辑，而实际上谱面的播放仍旧基于时间逻辑。DyNode 提供了更加灵活的节拍线与可变 BPM 设置，因此弃用了 Bar 相关的概念，将所有编辑与播放过程全部基于时间与 BPM (Beats Per Minute) 逻辑。

这也导致了目前 DyNode 无法与 Dynamaker 的谱面编辑兼容（ DyNode 中编辑的谱面音符在 Dynamaker 中很可能无法对齐到节拍线上）。若想同时使用 Dynamaker 与 DyNode ，目前可以现在 Dynamaker 中设置好 Bar Per Minutes 并放置至少一个音符后，再将 DyNode 的 Timing 进行校准（由此获取 Dynamaker 在 DyNode 中的 Offset）。此时 DyNode 中的 Offset 可以与 Dynamaker 保持一致，便于在两个编辑器中来回切换编辑。但注意，DyNode 中任何的 Timing 信息将无法同步到 Dynamaker 上。

_注：目前 DyNode 文件的导出会将 Bars Per Minute 的信息覆写，因此目前无法使用 DyNode 与 Dynamaker 同时进行编辑。_