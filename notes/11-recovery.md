# 系统盘清理、备份与恢复

[← 系统更新与安装介质](10-install.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[软件授权与环境变量 →](12-concepts.md)

<a id="p35"></a>
## P35 · C 盘快满了，先找到增长最快的目录

**回看** [02:41](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=35&t=161) 安装目录 · [12:41](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=35&t=761) 电源按钮与合盖 · [17:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=35&t=1020) 可用空间 · [18:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=35&t=1120) 旧系统 · [25:02](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=35&t=1502) 系统保护 · [40:21](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=35&t=2421) 应用数据 · [43:22](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=35&t=2602) 虚拟内存 · [47:44](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=35&t=2864) 目录占用图

课尾那张矩形图最值得回看。大块表示占用多，点进 `Users` 后还能看到 `AppData`。图能告诉你去哪里查，是否可以删除则取决于文件用途。程序本体、聊天附件和设计软件暂存文件可以分别存放，换了安装路径后 C 盘仍会增长。

### 从一次测量开始

1. 在“此电脑”记下系统盘的**可用空间**。用“设置 → 系统 → 存储”找占用大的类别，再看[清理建议和临时文件](https://support.microsoft.com/zh-cn/windows/experience/storage-filemanagement/free-up-drive-space-in-windows)。单独核对下载目录、回收站和旧系统，别全选。
2. 若是聊天附件，先用应用自带的备份或迁移功能，抽查旧图片和文件是否能打开。若是游戏库、剪辑缓存或 Photoshop 暂存盘，用各自的管理入口调整。不要把装好的软件目录直接剪走。
3. 一次只改一项，确认应用和旧数据可用，重新记录可用空间。若从 13 GB 变为 21 GB，本次净释放约 8 GB。过几天再看哪一类在继续增长。

### 课中容易混淆的项目

| 看到的项目 | 先判断什么 |
| --- | --- |
| 关闭屏幕、睡眠、休眠 | 熄屏后电脑仍可能工作。睡眠以低耗电保持会话，休眠把状态保存到磁盘。检查接电、用电池和合盖时的选项，按[设备用途](https://support.microsoft.com/zh-cn/windows/experience/power-battery/shut-down-sleep-or-hibernate-your-pc)决定 |
| `Windows.old` | 先核对旧文件和回退需求。[删除以前版本的 Windows](https://support.microsoft.com/zh-cn/windows/deployment/install-upgrade/delete-your-previous-version-of-windows)会失去相应的版本回退途径 |
| 还原点、BitLocker | [还原点](https://support.microsoft.com/zh-cn/windows/experience/backup-recovery/system-protection)用于恢复系统状态，BitLocker 保护盘上数据。保留有用的保护措施，另做个人文件备份 |
| 分页文件、`WinSxS` | [分页文件](https://learn.microsoft.com/zh-cn/troubleshoot/windows-client/performance/how-to-determine-the-appropriate-page-file-size-for-64-bit-versions-of-windows)与内存及崩溃转储有关，一般保留系统管理。不要手删[组件存储](https://learn.microsoft.com/zh-cn/windows-hardware/manufacture/desktop/clean-up-the-winsxs-folder?view=windows-11)、`System32` 或整棵 `AppData` |

**纸上练习**　看到 35 GB 的聊天文件、20 GB 的 Windows 文件和 8 GB 的“下载”。先查哪一项？优先核对聊天应用中可迁移的大附件和“下载”中可重获的安装包。只有完成备份验证、弄清用途后才考虑清理。

<a id="p36"></a>
## P36 · 重置电脑前，核对四件事

**回看** [03:01](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=36&t=181) 课堂用语 · [05:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=36&t=340) 恢复入口 · [09:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=36&t=560) 保留个人文件 · [13:01](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=36&t=781) 备份清单 · [16:01](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=36&t=961) 复制与剪切 · [31:01](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=36&t=1861) 云下载 · [34:30](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=36&t=2070) 设置摘要 · [41:50](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=36&t=2510) 所有驱动器

课里用“还能进桌面”帮助区分重置和重做。实际判断还要看恢复环境是否可用，以及希望保留的内容。Windows 无法正常启动时也可能从 Windows 恢复环境（WinRE）进入重置选项。先查[微软恢复选项对照表](https://support.microsoft.com/zh-cn/windows/experience/backup-recovery/recovery-options-in-windows)。

### 先准备能恢复的备份

- [ ] 逐个核对桌面、文档、下载、项目、照片、聊天记录和本地游戏存档。查真实保存位置，包括同步目录及其他磁盘。
- [ ] **复制**到独立存储，保留原件。打开备份中的样本，试着恢复到另一个临时目录。完成后断开外置备份盘。同一硬盘上的 D 盘无法防止整盘损坏。
- [ ] 记下软件清单和重新获取许可的方式，确认能登录关联账户。加密设备须能从另一处取到[BitLocker 恢复密钥](https://support.microsoft.com/zh-cn/windows/security/encryption/find-your-bitlocker-recovery-key)。不要把密钥或验证码发给他人。
- [ ] 如果还想保留已装应用，先看是否提供[用 Windows 更新修复当前版本](https://support.microsoft.com/zh-cn/windows/deployment/install-upgrade/fix-issues-by-reinstalling-the-current-version-of-windows)等保留应用的办法。

### 最后确认页要读四遍

“设置 → 系统 → 恢复 → 重置此电脑”中的选项会随设备和上一步选择而变化。以下按[微软重置说明](https://support.microsoft.com/zh-cn/windows/experience/backup-recovery/reset-your-pc)和课程多盘示例整理。**复习时只读这张表，无需启动重置。**

| 要回答的问题 | 常见选项 | 对结果的影响 |
| --- | --- | --- |
| 哪些内容留下？ | 保留我的文件 / 删除所有内容 | 前者仍会移除应用和设置，后者还会删除所选范围内的个人文件 |
| 系统文件从哪里来？ | 云下载 / 本地重新安装 | 云下载需要网络，本地方式使用机内文件。选云下载不会替你备份，也不能据此确定会跨到哪个功能版本 |
| 处理哪些盘？ | 仅安装 Windows 的驱动器 / 所有驱动器 | 选错范围可能丢失数据盘文件。不要仅凭盘符猜测 |
| 怎样处理已删除的数据？ | 是否清理数据或清理驱动器 | 清理会增加恢复难度、延长时间。此项和上面的磁盘范围要分开核对 |

**易错场景**　“已关闭清理数据，所以 D 盘一定安全。”这句话漏读了驱动器范围。如果摘要写着所有驱动器，仍可能删除 D 盘的文件。任何一项与预期不符都应取消。若已开始重置，保持供电，避免因暂时黑屏而强制关机。

<a id="p37"></a>
## P37 · 无法进入桌面时，先判断能否修复

**回看** [00:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=37&t=20) 聊天记录 · [02:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=37&t=140) 无法启动 · [03:42](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=37&t=222) 硬件与系统 · [05:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=37&t=300) 安装 U 盘 · [06:48](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=37&t=408) 查机型 · [07:21](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=37&t=441) 启动菜单

“重做系统”是课堂里对用外部介质重新安装的称呼。遇到蓝屏，先记录屏幕上的停止代码、出问题的时间和最近做过的改动。按下面几种情况选择下一步。

| 观察到的现象 | 下一步 | 什么时候停 |
| --- | --- | --- |
| 无法通电，或固件识别不到原来的硬盘 | 检查供电和硬件检测结果，必要时联系厂商维修 | 磁盘疑似损坏、有重要数据未取出时，先保护数据，避免继续写入 |
| 可以进入 WinRE | 查看“疑难解答 → 高级选项”中的启动修复等适用选项 | 需要恢复密钥却无法取得，先找回密钥 |
| 已排查硬件、修复无效，备份也已验证 | 用正常电脑制作官方启动介质，按整机或主板型号查厂商手册中的一次性启动菜单 | 到安装界面仍分不清目标盘，退出核对 |

课堂示例列出的 `F2`、`F12`、`Del` 等键随机型而异。**进入固件设置**和**只选这次从哪块设备启动**可能使用不同按键。优先查一次性启动菜单中的 USB 项，避免照搬其他机型的设置或关闭安全启动。具体流程参见[使用安装介质重新安装 Windows](https://support.microsoft.com/zh-cn/windows/deployment/install-upgrade/reinstall-windows-with-the-installation-media)。

**验收**　用纸画出从备份到恢复的一条路线。最后一步要能找到旧文档、打开抽样附件并验证关键应用可用。聊天软件即使识别了旧目录，也要验证记录是否完整。

## 闭卷自测

1. 程序装在 D 盘，为什么 C 盘还在持续变小？你打算怎样证实原因？
2. 你想保留所有已装应用，“保留我的文件”是否满足要求？
3. “云下载”和“清理驱动器”分别在回答什么问题？哪个决定是否涉及 D 盘？
4. 机器进不了 Windows，固件中也看不到系统盘，最先做什么？
5. 一块移动硬盘里有唯一一份备份，能马上拿它制作启动介质吗？

<details><summary>展开参考答案</summary>

1. 用户资料、缓存和暂存文件可能仍写入系统盘。先按类别看占用，核对应用的数据位置，间隔几天复测。
2. 不能保证，重置会移除应用和设置。先查可保留应用的修复方式，备份后再决定。
3. 前者决定系统文件来源，后者决定数据清理程度。D 盘是否受影响取决于驱动器范围。
4. 先保护数据并排查硬件。安装程序也可能看不到故障磁盘，重装无法修复物理故障。
5. 不能。制作介质可能清空原内容。保留并断开备份盘，另备空白 U 盘。

</details>

---

[← 系统更新与安装介质](10-install.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[软件授权与环境变量 →](12-concepts.md)
