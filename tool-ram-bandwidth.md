# DDR5 5600 双通道，每秒能传多少数据？

总有效位宽假定为 128 位，每次传输 16 字节，乘以 5600 MT/s 约为 89.6 GB/s。记得把实测软件的单位也换成 GB/s。

**[打开 内存理论带宽计算](https://tools.joyingbox.com/ram-bandwidth/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=ram-bandwidth)**　按总数据位宽和 MT/s 换算 GB/s。

## 如何用自己的数据复核

选用实际激活的数据总位宽。不要把 ECC 校验位计入有效数据。

有效传输率乘总数据位宽再除以 8，换算成十进制 GB/s。

## DDR5 的两个子通道要再乘二吗？

按总计有效位宽填入就好，已合并的 64 位不应重复计算。

---

接下来可以试试　[DDR 内存时序延迟换算](tool-ram-latency.md) · [M.2 固态硬盘尺寸对照](tool-m2-fit.md) · [PCIe 通道带宽对比](tool-pcie.md)

[DIY 高级指南](TOOLS.md#pc-pro) · [全部工具](TOOLS.md) · [产品问答](README.md)
