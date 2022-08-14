# Timing

本条目介绍有关 DyNode 中 Timing 与 Timing Points 等概念。

## Timing Point

Timing Point 包括了一首曲目的 offset, BPM 与节拍等信息。

* offset: Timing Point 第一拍的偏置值，以毫秒为单位。通俗来讲，若某一 Timing Point 的 offset 为 100，则该 Timing 的第一拍将出现在歌曲开始播放后的 100ms 上。
* [BPM](https://zh.wikipedia.org/zh-hans/%E9%80%9F%E5%BA%A6_(%E9%9F%B3%E6%A8%82)#%E9%87%8F%E5%BA%A6%E9%9F%B3%E6%A8%82%E9%80%9F%E5%BA%A6): Beats Per Minute, 即每分钟节拍数，用于度量音乐的快慢。
* [节拍](https://zh.wikipedia.org/zh-hans/%E8%8A%82%E6%8B%8D) (meter): 指音乐拍子的出现模式。常见如 4/4 拍（四分音符为一拍，一小节四拍），3/4 拍（四分音符为一拍，一小节三拍，也即三拍子）等。此处的节拍为一整数 `x`，表示 `x/4` 拍。

一首曲目中可能包含多个不同的 BPM 与节拍数，使用 Timing Points 即可分割曲目中不同时间段的不同 BPM ，以更方便地制作变节拍或变 BPM 的曲目。

编辑器中的纵向网格（节拍线）将以设定的 Timing 为基准。

## 我该如何编辑 Timing Point ？

### 添加 Timing Point

DyNode 中添加 Timing Point 的方式共有三种。

* 按 <kbd>Y</kbd> 来手动添加 Timing Point ，并依次输入 offset，BPM，节拍 三项信息便可直接添加一个 Timing Point。
* 按 <kbd>T</kbd> 来复制时间上最末尾的 Timing Point 到你选定的 Note 上。这可能会方便谱面重拍位置的调整以及从 Dynamaker 中导入谱面的校时。
* 按 <kbd>F10</kbd> 来从 .osu 中导入谱面所有的 Timing Point。这会覆盖掉之前的设置。

### 删除 Timing Point

在你想要删除 Timing Point 的时间点上放置一个 Note 并选中，按下 <kbd>Ctrl</kbd> + <kbd>Delete</kbd> 即可删除在该时间点上的一个 Note 。

### 手动修改

你可以直接编辑项目的 .dyn 文件。.dyn 文件以 JSON 形式直接存储 Timing Points 的信息，因此你可以直接对 .dyn 中包含的 Timing Points 信息进行编辑。

```json
{
      "beatLength": 324.324324324324,
      "meter": 4,
      "time": 419
}
```

上面是 Timing Point json 格式的一个样例，其中 `beatLength` 代表一拍的长度（以毫秒计），`meter` 代表节拍，`time` 代表 offset。

从 `beatLength` 到 `BPM` 的换算以上方为例有：`1 / 324.324324324324 * 1000 * 60 = 185`。

详见 [文件格式](https://github.com/NagaseIori/DyNode/wiki/%E6%96%87%E4%BB%B6%E6%A0%BC%E5%BC%8F-File-Formats#dyn) 页面。

编辑完成后，你需要手动重新打开该项目的文件。

## 从 Osu File 中导入 Timing Points

DyNode 支持从 [osu file format v14](https://osu.ppy.sh/wiki/zh/Client/File_formats/Osu_%28file_format%29) (.osu) 格式的文件中直接导入 Timing Points 信息。这意味着你可以使用 osu! 或 osu!lazer 提供的官方谱面编辑器进行校时。

目前从 .osu 文件中导入的 Timing Points 存在一定时间的提前。对于大多数谱面来说对所有 Timing Points 和物件添加 64ms 的延迟会使 Timing 更加契合 DyNode 的谱面播放 ，因此我们建议在从 .osu 中导入 Timing Points 时添加此默认延迟。若添加延迟后 Timing 仍不理想，则可以进行手动的整体 Offset 调整。

## Dynamaker 的 Bar 与 Bar Per Minute 去哪了？

Dynamaker 中引入 Bar 的概念便于在 Dynamaker 中以固定的节拍线格式或文本方式进行直接编辑，而实际上谱面的播放仍旧基于时间逻辑。DyNode 提供了更加灵活的节拍线与可变 BPM 设置，因此弃用了 Bar 相关的概念，将所有编辑与播放过程全部基于时间与 BPM (Beats Per Minute) 逻辑。

DyNode 同时也提供了向 Dynamaker 进行兼容的功能。若想同时使用 Dynamaker 与 DyNode ，目前可以现在 Dynamaker 中设置好 Bar Per Minute 并放置至少一个音符后，再将 DyNode 的 Timing 进行校准（由此对齐音符的节拍线以进行放置）。从 Dynamaker 中导入的谱面信息所包含的 Bar Per Minute 与 Offset 将会直接同步到 DyNode 上。此时 DyNode 中的全局 Bar Offset 可以与 Dynamaker 保持一致，便于在两个编辑器中来回切换编辑。但注意，DyNode 中任何的 Timing 信息将无法同步到 Dynamaker 上（例如，你无法直接像在 DyNode 上那样在 Dynamaker 上编辑变速谱面）。详见 [快速上手](https://github.com/NagaseIori/DyNode/wiki/%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B-Quickstart#%E5%B0%86%E4%BB%8E-dynamaker-%E4%B8%AD%E5%AF%BC%E5%85%A5%E7%9A%84%E8%B0%B1%E9%9D%A2%E8%BF%9B%E8%A1%8C%E6%A0%A1%E6%97%B6) 页面。

## 为什么同一段音乐，MP3 相对 WAV 格式存在很明显的延迟？

DyNode 已经力所能及地将音乐对谱面延迟降到了最低，但 MP3 仍旧会与 WAV 格式存在一定的延迟。为什么？

MP3 格式众所周知地不适合用于对音乐延迟、衔接要求较高的游戏开发场合中。其中的一个原因可能在于对音频文件进行编码的编码器会视情况而定对原音频段落添加一定的空白。

> "Why is a decoded MP3 longer than the original .wav file?
>
> Because LAME (and all other MDCT based encoders) add padding to the
beginning and end of each song.  For an explination of why,
see the questions below.
>
> LAME embeds the amount of padding in the ancillary data of the
first frame of the MP3 file. (LAME INFO tag). The LAME decoder 
will use this information to remove the leading padding of an MP3 file.  
>
> Modifications to the decoder so that it will also remove the
trailing padding have not yet been made. "
>
> (https://lame.sourceforge.io/tech-FAQ.txt)

> FMOD doesn’t chop the start off .mp3 decodes, a format which has inherent latency in it.
> ----brett, FMOD CEO

更多针对此问题的 FMOD 社区讨论详见：https://qa.fmod.com/t/fmod-add-air-on-tracks/12073

关于如何解决此问题，我们建议**仅使用同一个音频文件来制作、打包谱面以保证校时和谱面的一致性**。至于是使用 mp3 还是 wav 格式更好，两者只要中途不互相替换应当不会对谱面校时产生障碍（以及大多数 osu! 谱面使用的皆为 .mp3 来进行校时与制作谱面，因为 .mp3 更小）。若实在在意该问题，你也可以使用 .ogg/.flac 等不会产生此问题的音频文件来进行校时与制作（并不建议）。

_小实验：你可以将两段同样内容的音频文件拖入Au中来观察它们的延迟区别。_

笔者能力有限，不会对此问题进行进一步的深入展开（比如，MP3 到 WAV 和 WAV 到 MP3 的区别，使用的编码/解码工具的区别，引擎编码/解码过程的区别）。若你对此问题有更多的看法或需要指出错误，欢迎提出 Issues 或在 Discussions 处进行讨论。
