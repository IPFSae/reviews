# 录音只想留中间 15 秒，怎么剪得自然？

想保留第 12 到 27 秒，可以先从 11.8 到 27.2 秒试听，确认首尾呼吸和停顿，再逐渐收紧切点。下载后从头回放一次。

**[打开 音频裁剪转 WAV](https://tools.joyingbox.com/trim/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=trim)**　选取录音时间段，试听并下载片段。

## 如何用自己的数据复核

打开短音频，根据播放位置填写起止秒数，试听选段，导出 16 位 PCM WAV。

本地解码，最多保留前两个声道，使用浏览器音频上下文采样率。

## 为什么裁剪后 WAV 文件比原来更大？

WAV 保存未压缩的采样值。原文件若使用有损压缩，即使截短也可能更大。较长录音请先分段，避免超过浏览器内存。

---

接下来可以试试　[SRT 字幕时间轴调整](tool-srt.md)

[影音检测指南](TOOLS.md#av) · [全部工具](TOOLS.md) · [产品问答](README.md)
