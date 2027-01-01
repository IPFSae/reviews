# DDR4 3600 CL18 和 3200 CL16 的 CAS 时间差多少？

分别用 2000 乘 CL 再除以传输率，两组都是 10 纳秒。再比较各自的 tRCD 和 tRP，判断其他时序有没有差异。

**[打开 DDR 内存时序延迟换算](https://tools.joyingbox.com/ram-latency/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=ram-latency)**　把 CL、tRCD、tRP 从周期换成纳秒。

## 如何用自己的数据复核

输入两组内存的有效传输率 MT/s 和时序周期。

DDR 每时钟传输两次，每周期时长为 2000 除以 MT/s，单位为纳秒。

## CL 越小，实际延迟一定越低吗？

跨速率比较需要换成时间。例如 DDR4 3200 CL16 也是 10 ns。

---

接下来可以试试　[内存理论带宽计算](tool-ram-bandwidth.md) · [M.2 固态硬盘尺寸对照](tool-m2-fit.md) · [PCIe 通道带宽对比](tool-pcie.md)

[DIY 高级指南](TOOLS.md#pc-pro) · [全部工具](TOOLS.md) · [产品问答](README.md)
