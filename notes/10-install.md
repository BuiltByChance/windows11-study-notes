# 系统更新与安装介质

[← 磁盘分区与打字训练](09-practice.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[系统盘清理、备份与恢复 →](11-recovery.md)

<a id="p30"></a>
## P30 · 用 22H2 的界面变化练习找功能

**回看** [01:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=30&t=80) 版本号 · [02:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=30&t=120) 开始菜单分组 · [03:19](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=30&t=199) 文件路径 · [03:41](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=30&t=221) 窗口贴靠 · [05:30](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=30&t=330) 任务管理器

这节录屏展示的是 Windows 11 **22H2**。它已结束更新，适合用来练习对照版本。你电脑上某个按钮的位置、菜单名称，甚至功能是否出现，都可能不同。可查[微软的 Windows 11 版本表](https://learn.microsoft.com/zh-cn/windows/release-health/windows11-release-information)。

| 要完成的任务 | 试一遍 | 观察结果 |
| --- | --- | --- |
| 把常用应用放在一起 | 把“开始”中一个已固定的图标拖到另一个上面 | 若支持分组，会出现可命名的文件夹。程序安装位置保持不变 |
| 给别人说明某个文件在哪 | 在资源管理器选中文件，用“复制文件地址”或 `Ctrl + Shift + C`，粘贴到记事本 | 得到一段路径文本。对方电脑上未必有这个文件 |
| 边看课边记笔记 | 打开浏览器和记事本，按 `Win + Z`，或把窗口拖至屏幕顶端 | 两个窗口各占一块区域。若没有布局，查“系统 → 多任务处理 → 贴靠窗口” |
| 找到负载最高的程序 | `Ctrl + Shift + Esc` 打开任务管理器，找“进程” | 旧版页签可能换成侧栏，按 CPU 或内存排序的思路相同 |

**复盘**　能把“按钮怎么不见了”改写成“我在什么版本，要完成哪件事，试过哪个入口”，就能更快找到对应帮助。

<a id="p31"></a>
## P31 · 用版本号和 KB 编号查更新记录

**回看** [01:02](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=31&t=62) 搜索更新历史 · [02:02](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=31&t=122) 对照本机版本 · [02:43](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=31&t=163) 发现找错系统 · [03:56](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=31&t=236) 打印机案例

视频里先查到了 Windows 10 的页面。一个实用的检查顺序是**系统名称 → 功能版本 → 内部版本号 → 具体更新**。只记住“Windows 11 最新版”，很难让别人复现问题。

1. 按 `Win + R`，输入 `winver`。记下产品名称、版本和 OS 内部版本号。也可在“设置 → 系统 → 关于”（部分版本显示为“系统信息”）查看 Windows 规格。
2. 打开“设置 → Windows 更新 → 更新历史记录”，记下问题出现前后安装的更新编号（形如 `KB……`）和日期。这里回答“我的机器安装了什么”。
3. 在[微软版本信息表](https://learn.microsoft.com/zh-cn/windows/release-health/windows11-release-information)找到同一版本和构建，打开对应 KB 条目，分别读改进、已知问题和解决状态。这里回答“微软记录了什么变化”。

**练习**　假设更新后打印机不工作，在纸上填一行 `版本 ___ / 构建 ___ / KB ___ / 首次异常时间 ___ / 其他程序能否打印 ___`。即使日期吻合，仍要排查设备连接、队列和驱动。课堂中那台打印机当年的问题不能直接套用到今天。

<a id="p32"></a>
## P32 · 在微软下载页选对工具

**回看** [02:41](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=32&t=161) TPM 与设备要求 · [04:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=32&t=280) 健康检查结果 · [12:21](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=32&t=741) 三种入口 · [14:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=32&t=860) U 盘清空提醒 · [16:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=32&t=960) 选择介质 · [18:17](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=32&t=1097) 虚拟机用途

先核对[系统要求和电脑健康状况检查](https://www.microsoft.com/zh-cn/windows/get-windows-11)，包括支持的处理器、TPM 2.0、固件与安全启动能力、内存、存储等。最低要求中的 4 GB 内存、64 GB 存储，与日常可用余量是两回事。估算空间时还要加上软件、项目、更新和临时文件。片中按个人工作负载给出的容量建议可以自行调整。

| 我的目的 | 在[微软 Windows 11 下载页](https://www.microsoft.com/zh-cn/software-download/windows11)找什么 | 最后得到什么 |
| --- | --- | --- |
| 给正在使用的兼容 x64 电脑升级 | 先看 Windows 更新，再考虑安装助手 | 在本机执行升级的引导流程 |
| 给另一台 x64 电脑做启动盘 | 创建 Windows 11 安装媒体，选 USB 闪存驱动器 | 可启动的安装 U 盘。准备至少 8 GB 的空白 U 盘，制作会擦除该盘 |
| 在虚拟机里练习安装 | 下载磁盘映像，或在创建工具里选 ISO | 一个 `.iso` 文件，可挂载为虚拟光盘。Arm64 设备另看对应下载入口 |

**判断题**　把 ISO 当普通文件复制到空白 U 盘就能启动吗？通常不能。复制只保存了一个文件，创建启动介质还需要正确的引导结构。制作前对照盘符、容量和卷标，拔下无关移动硬盘，尤其要把存放唯一备份的盘收好。

<a id="p33"></a>
## P33 · 第三方工具、镜像和来源验证

**回看** [00:21](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=33&t=21) 代码托管页 · [02:08](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=33&t=128) 不同输出模式 · [04:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=33&t=240) 版本与语言 · [05:03](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=33&t=303) 历史镜像库 · [07:52](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=33&t=472) 镜像与启动盘

课里比较了能调用下载流程的脚本和保存历史镜像索引的网站。两者各有一层需要确认的来源。脚本有权执行操作，镜像则会成为整台电脑运行的基础。看到 GitHub 页面、星标数或“原版”字样，都还缺少对实际文件的验证。

- **先问用途。** 旧开发工具可能确实需要兼容环境。优先找发布方仍提供支持的版本，测试旧环境宜隔离。硬件检查未通过时，先查具体不符合的条件。
- **再核对文件。** 对照架构、语言、版本和下载来源。若微软为同一份 ISO 提供 SHA-256 值，可用 PowerShell 只读计算摘要。把示例中的文件名换成自己的真实路径。

```powershell
Get-FileHash -LiteralPath 'D:\ISO\示例.iso' -Algorithm SHA256
```

- **读懂结果。** 把 `Hash` 一栏完整对照[微软页面中“验证下载”的值](https://www.microsoft.com/zh-cn/software-download/windows11)。不符就停下，查明版本或重新从官方获取。文件和校验值都来自同一个陌生站点时，二者相符仍无法证实文件来自微软。镜像的摘要也无法验证另一个脚本的行为。

<a id="p34"></a>
## P34 · 看懂安装程序中的关键选择

**回看** [00:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=34&t=20) 产品密钥与版本 · [01:03](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=34&t=63) 安装类型 · [02:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=34&t=140) 自动创建分区 · [06:41](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=34&t=401) 联网提示 · [11:06](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=34&t=666) 新设备与 PIN · [12:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=34&t=720) 隐私选项

把视频当作一次虚拟机演练。真机安装前，先把重要资料备份到独立存储并试读，确认能取到设备加密恢复密钥，再断开外置备份盘。想清楚希望保留什么，核对自己从哪里启动了安装程序。

1. **确认版本与授权。** 原机已激活哪个版本，就优先匹配哪个版本。家庭版与专业版有区别。出现“我没有产品密钥”时，跳过输入也不会自动获得新许可。
2. **确认入口。** 从运行中的 Windows 打开安装介质的 `setup.exe`，可查看就地安装允许保留的项目。从 U 盘启动做全新安装有清空数据的风险。如果页面没有明确提供自己需要的保留选项，停下来。参见[微软安装介质指南](https://support.microsoft.com/zh-cn/windows/deployment/install-upgrade/reinstall-windows-with-the-installation-media)。
3. **确认磁盘。** 片中虚拟磁盘只有约 40 GB，还有空间警告。真机不能照搬。分区输入框可能以 MB 标示，系统也会创建启动、保留或恢复用的小分区。多盘机器要核对容量和分区布局，认不准就退出，不做删除或格式化。
4. **首次开机。** 录屏中断网尝试后又回到了网络步骤。个人使用的家庭版与专业版，按[微软的初始设置要求](https://www.microsoft.com/zh-cn/windows/get-windows-11)准备网络和 Microsoft 账户。读清从备份还原的内容，设好设备 PIN，按需要决定定位等权限。

**验收**　能进入桌面后，再核验系统激活、Windows 更新、网络与声音、关键应用及备份样本。Office 等应用单独核对授权，保留备份直到恢复验证完成。

## 闭卷自测

1. 更新后不能打印，你先记录哪些内容？为什么要读 KB 的已知问题？
2. 要给虚拟机装系统和给无法启动的实体机准备介质，各选哪个下载结果？
3. 一个镜像和同站提供的摘要相符，能证明镜像是微软发布的吗？
4. 本想保留应用，安装程序却只给出清空磁盘的选项，下一步做什么？

<details><summary>展开参考答案</summary>

1. 记 Windows 产品、功能版本、构建号、前后更新的 KB 和时间。查看问题的适用范围、状态及处置建议，再核实设备与驱动。
2. 虚拟机挂载匹配架构的 ISO。实体机通常用另一台正常电脑制作可启动 U 盘，使用空白盘。
3. 只能说明文件与那组摘要一致。应从独立可信的发布方取得同一版本的摘要进行比对。
4. 退出，检查备份、启动入口与版本。能进入系统时，核实就地修复是否提供保留文件和应用的选项。

</details>

---

[← 磁盘分区与打字训练](09-practice.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[系统盘清理、备份与恢复 →](11-recovery.md)
