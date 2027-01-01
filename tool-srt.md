# 字幕第 10 秒就出来，声音第 12 秒才到怎么办？

给字幕整体增加 2000 毫秒。再挑结尾的一句做同样测量。若结尾差了 4 秒，单次平移不能同时修复首尾。

**[打开 SRT 字幕时间轴调整](https://tools.joyingbox.com/srt/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=srt)**　批量提前或延后字幕，预览并下载。

## 如何用自己的数据复核

粘贴或打开 UTF-8 SRT 字幕，输入偏移毫秒数，正数延后、负数提前。

整体平移时间码，起始时间早于零时截至零，完全移至零前的条目删除。

## 字幕开头和结尾偏移不同怎么办？

比较第一段与接近结尾的一句台词，分别记下时间差。差值接近时才适合统一平移，如果越到后面误差越大，应核实视频版本或帧率。

---

接下来可以试试　[音频裁剪转 WAV](tool-trim.md)

[影音检测指南](TOOLS.md#av) · [全部工具](TOOLS.md) · [产品问答](README.md)
