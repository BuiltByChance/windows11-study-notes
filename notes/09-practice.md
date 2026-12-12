# 磁盘分区与打字训练

[← 压缩包、运行库、服务与注册表](08-components.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[系统更新与安装介质 →](10-install.md)

<a id="p28"></a>
## P28 · 从磁盘布局判断 C 盘能否扩展

**回看** [00:12](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=28&t=12) 打开磁盘管理 · [02:05](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=28&t=125) 压缩量的单位 · [03:06](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=28&t=186) 创建 E 盘 · [03:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=28&t=220) 删除卷的后果 · [04:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=28&t=240) 同一块磁盘 · [05:21](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=28&t=321) EFI 与恢复分区 · [07:55](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=28&t=475) 更改盘符 · [12:51](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=28&t=771) 移动分区示意

**本节只练读图。** 按 `Win + X` 打开“磁盘管理”，看下半区标着“磁盘 0”“磁盘 1”的行。每行代表系统识别的一块磁盘，行内各块表示分区或未分配空间。`C:`、`D:` 是盘符，可能位于同一块磁盘，也可能分属不同磁盘。把资料从 C 盘复制到同一块磁盘的 D 盘，无法防范整盘故障。

课上从 C 盘末尾划出约 14.6 GB 建立 E 盘，随后又恢复原布局。用纸笔重画下面的过程就能理解，无需动自己的分区。

```text
原始布局     [EFI][       C:       ][恢复]
压缩卷后     [EFI][   C:   ][未分配][恢复]
新建卷后     [EFI][   C:   ][  E:  ][恢复]
```

- **压缩卷**会缩小卷的范围，末尾腾出未分配空间。对话框用 MB 表示，想划出约 10 GB，可在纸上算 `10 × 1024 = 10240 MB`。分页文件等不可移动数据会限制[可压缩量](https://learn.microsoft.com/zh-cn/windows-server/storage/disk-management/shrink-a-basic-volume)。
- **扩展卷**要看位置。对于常见的 NTFS 基本卷，系统自带工具需要同一块磁盘上紧挨目标卷右侧的未分配空间。上图第二行满足位置条件，第三行即使 E 盘空着也不满足。[微软的扩展条件](https://learn.microsoft.com/zh-cn/windows-server/storage/disk-management/extend-a-basic-volume)
- **改卷标**只改显示名称。**改盘符**会改变路径，已有快捷方式和软件可能找不到原文件，重启也未必能修好。

> **操作边界**　删除卷会使卷内资料丢失。保留负责引导的 EFI 系统分区和存放恢复工具的恢复分区。实际调整前先把重要资料备份到独立介质并试读，启用加密的电脑还要确认能取到 [BitLocker 恢复密钥](https://support.microsoft.com/zh-cn/windows/security/encryption/back-up-your-bitlocker-recovery-key)。遇到无法压缩时，先查清原因，不要直接关闭加密或删除分区。

**读图验收**　画出自己电脑上 C 盘所在的一行，标出它右边紧邻的区域。如果隔着 D 盘或恢复分区，能说明为什么远处的未分配空间不能直接加给 C 盘，就达到了目标。

<a id="p29"></a>
## P29 · 用指法和错误记录提高打字效率

**回看** [01:56](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=29&t=116) 训练网站 · [07:28](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=29&t=448) 切换中英文练习 · [08:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=29&t=480) 中文跟打 · [09:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=29&t=580) 屏幕指法提示 · [12:21](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=29&t=741) 速度和错误统计 · [13:21](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=29&t=801) 频繁退格的代价

课上从字母训练切换到中文文章，再看英文跟打时的错键反馈。**先把手放回稳定的位置，再关注每分钟能正确输入多少内容。** 如果每打一小段都要退格，按键很快也可能写得很慢。

**把演示改成一次 10 分钟练习。** 可用带指法提示的工具，也可在记事本里完成。以下时长和例句供自练。

| 用时 | 动作 | 观察什么 |
| --- | --- | --- |
| 2 分钟 | 摸到 `F` 和 `J` 的定位凸点，左右手各放在 `ASDF`、`JKL;`，拇指负责空格 | 手离开后能否不低头重新定位。按个人活动范围调整分工 |
| 3 分钟 | 照打 `aq aq ws ws ed ed rf rf`，再练 `ju ju ki ki lo lo` | 每次伸到上一排后回到基准键，记下最常按错的一组 |
| 3 分钟 | 输入一小段中文，例如“先检查扩展名，再把五张图片打成一个压缩包。”再输入 `Save the file, then open it.` | 分开记录错键、拼音选词、漏标点和输入法切换问题 |
| 2 分钟 | 放慢速度重打错得最多的一行，再按平时速度打一遍 | 比较用时、错字和退格次数，找出下次要练的键 |

**复测**　隔天用同一段文字、同一种输入法、相同计时方式再练。记录“日期｜材料｜用时｜错字数｜退格次数”。当两次结果同样准确且退格次数减少，再逐步提速。英文单词数与中文字符数分开比较。

## 闭卷自测

1. 磁盘 0 的顺序是 `[C:][D:][未分配]`。D 盘还剩 100 GB，C 盘能用系统工具直接扩过去吗？
2. 如果磁盘 1 有大量未分配空间，能直接扩给磁盘 0 上的系统卷吗？同一磁盘上的两个分区能互相充当整盘故障备份吗？
3. 把卷标从“资料”改成“课件”和把 `D:` 改成 `H:`，哪项可能让原快捷方式失效？
4. 今天速度提高了，但退格次数翻倍。下一轮怎样练，才能判断是否真正进步？

<details><summary>展开参考答案</summary>

1. 不能。D 盘里的可用空间仍属于 D 卷，末尾的未分配空间也和 C 盘隔着 D 盘。
2. 都不能。常规系统卷要求同一磁盘上的相邻未分配空间。整盘故障还可能同时损坏两个分区里的副本。
3. 改盘符会改变文件路径。只改显示名称通常不影响按盘符记录的路径。
4. 保持同一材料和计时条件，慢练常错键后复测。比较正确输入量、剩余错误和退格次数，避免单看按键速度。

</details>

---

[← 压缩包、运行库、服务与注册表](08-components.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[系统更新与安装介质 →](10-install.md)
