# 100 Mbps 专线往返 80 毫秒，单流需要多少在途数据？

理论值为 100000000 × 0.08 ÷ 8，得到 1000000 字节。把窗口从 0.5 MiB 改到 1 MiB，观察哪个限制先成为瓶颈。

**[打开 带宽时延积 BDP 计算器](https://tools.joyingbox.com/bdp/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=bdp)**　估算 TCP 窗口与单流吞吐上限。

## 如何用自己的数据复核

填链路速率、往返延迟和有效窗口，比较在途字节数。

带宽乘以 RTT 得到带宽时延积。输入的是往返时间，单位为毫秒。

## TCP 窗口足够，为什么传输仍然慢？

磁盘、拥塞控制、丢包和应用限速都会降低吞吐量。

[查阅这项工具的参考资料](https://www.rfc-editor.org/rfc/rfc6349)

---

接下来可以试试　[下载时间计算器](tool-download.md)

[网络工程指南](TOOLS.md#network) · [全部工具](TOOLS.md) · [产品问答](README.md)
