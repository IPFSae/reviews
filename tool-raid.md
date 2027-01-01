# 三块 6 TB 硬盘组 RAID 5，有多少可用空间？

理想可用量为两块盘的容量，即 12 TB，约 10.91 TiB。格式化后还要扣除管理开销。阵列冗余无法替代独立备份。

**[打开 NAS 硬盘阵列容量计算](https://tools.joyingbox.com/raid/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=raid)**　对比 RAID 0、1、5、6、10 可用容量。

## 如何用自己的数据复核

输入硬盘数量和最小单盘容量，比较相同容量磁盘组成标准阵列的结果。

展示十进制 TB 和二进制 TiB，不计文件系统、快照和热备盘。

## 四块 8TB 做 RAID 5 有多大？

理论为 24 TB，约 21.83 TiB。实际可用更少。冗余不能代替备份，RAID 10 按成对镜像计算。

---

接下来可以试试　[视频存储空间计算器](tool-storage.md)

[数码计算指南](TOOLS.md#digital) · [全部工具](TOOLS.md) · [产品问答](README.md)
