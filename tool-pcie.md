# PCIe 5.0 x4 与 4.0 x8 带宽有什么差别？

都按 128b/130b 编码计，单向约 15.75 GB/s。若设备只支持四条通道，即使插入更长的插槽也不会自动翻倍。

**[打开 PCIe 通道带宽对比](https://tools.joyingbox.com/pcie/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=pcie)**　比较 Gen1 到 Gen5 的 x1 至 x16 带宽。

## 如何用自己的数据复核

分别选择两组链路代际与实际协商通道数，查看单向理论上限。

Gen1、Gen2 按 8b/10b，Gen3 至 Gen5 按 128b/130b，未扣除事务层等开销。

## 物理 x16 插槽一定跑满 16 条通道吗？

插槽长度和电气接线可能不同。查主板说明中的共享条件及实际协商宽度。

---

接下来可以试试　[M.2 固态硬盘尺寸对照](tool-m2-fit.md) · [SSD 容量与分区余量计算](tool-ssd-space.md) · [DDR 内存时序延迟换算](tool-ram-latency.md)

[DIY 高级指南](TOOLS.md#pc-pro) · [全部工具](TOOLS.md) · [产品问答](README.md)
