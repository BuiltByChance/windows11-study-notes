# 控制面板、任务管理器与驱动

[← 账户、权限与安全](05-accounts.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[软件的下载、安装与卸载 →](07-software.md)

先看症状发生在哪一层。找不到选项，换入口并核对名称。电脑卡顿，看资源使用趋势。外设异常，先查连接和设备状态，再判断是否与驱动有关。

<a id="p18"></a>
## P18 · 在控制面板和 Windows 工具里找对入口

**回看** [01:45](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=18&t=105) 打开控制面板 · [02:12](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=18&t=132) 切换查看方式 · [05:19](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=18&t=319) 合盖动作 · [07:07](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=18&t=427) Windows 工具 · [10:43](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=18&t=643) 驱动器优化 · [13:45](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=18&t=825) 磁盘清理 · [16:22](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=18&t=982) 计算机管理 · [22:08](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=18&t=1328) 卸载程序

开始菜单搜索“控制面板”，或按 `Win + R` 输入 `control` 并回车。右上角“类别”按任务分组，知道工具名称可切到“大图标”或“小图标”。某些入口直接转到“设置”，这是[系统工具](https://support.microsoft.com/zh-cn/windows/experience/system-configuration-tools-in-windows)逐步迁移的结果。

| 需要回答的问题 | 先到哪里看 |
| --- | --- |
| 笔记本合盖为何中断下载？ | 电源选项 → 选择关闭盖子的功能。对照用电池和接通电源两列，把合盖、按电源键和空闲超时分开看 |
| 某个时刻应用为何退出？ | Windows 工具 → 事件查看器，按故障时间对照应用程序日志。单条警告不足以确定原因 |
| 哪个任务在规定时间运行？ | 任务计划程序里看触发器、操作与上次运行时间。无需删除任务 |
| 怎样同时查设备、分区和服务？ | 右键开始 → 计算机管理，展开设备管理器、磁盘管理或服务。查看即可，保留分区和启动配置 |
| 删除图标后软件为什么还在？ | “程序和功能”列出许多传统桌面软件，也可到“设置 → 应用 → 已安装的应用”查找。多条 Visual C++ 运行库可能被不同软件依赖，不宜按年份批量删除 |

**区分清理和优化。** “存储 → 临时文件”用来腾出空间。删除以前的 Windows 安装会失去[回退到上一版本的机会](https://support.microsoft.com/zh-cn/windows/deployment/install-upgrade/delete-your-previous-version-of-windows)，先核对旧文件和回退需求。“优化驱动器”用于维护性能，Windows 会区分机械硬盘碎片整理和固态硬盘的 TRIM 等操作。**使用 SSD 也可保留系统默认优化计划**，详见[微软的驱动器优化说明](https://support.microsoft.com/zh-cn/windows/experience/storage-filemanagement/defragment-optimize-your-data-drives-in-windows)。

**动手验证**　分别从“计算机管理”和右键开始菜单打开“设备管理器”。两处都能找到同一项“显示适配器”，其中的设备名称应一致。

<a id="p19"></a>
## P19 · 区分电脑忙、应用卡住和桌面失灵

**回看** [00:42](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=19&t=42) 后台进程 · [01:25](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=19&t=85) 内存 · [02:26](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=19&t=146) 录屏时的 GPU · [02:58](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=19&t=178) 启动应用 · [04:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=19&t=240) 进程编号 · [04:29](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=19&t=269) 重启资源管理器

按 `Ctrl + Shift + Esc` 打开任务管理器。先看“性能”的整机趋势，再到“进程”点击对应列排序，找出同时占用较高的程序。

- **CPU、内存、磁盘、网络、GPU** 分别观察计算负载、运行时内存、读写活动、收发流量和图形相关负载。磁盘活动时间高不能说明盘快满了。课上录屏时 GPU 在工作，与当时的任务相符。
- **应用历史记录** 看一段时间内的累计用量。“详细信息”中的 PID 可区分同名进程。“启动应用”决定部分应用是否随登录启动，禁用后当前进程可能仍在。
- **只有一个应用卡住**，先等待并尝试正常关闭。强制结束可能丢失未保存的内容。不要按内存占用排名批量结束进程。
- **桌面图标和任务栏一起失灵，其他窗口仍能用**，先保存工作，确认文件复制、移动等操作已完成，再在“进程”中右键“Windows 资源管理器 → 重新启动”。任务栏可能短暂消失，返回后测试开始菜单。仍无效时保存其余工作，再考虑正常重启电脑。

**动手验证**　打开记事本并输入练习文字，在“进程”中找到它，保存后正常关闭。核对窗口和进程列表的变化。无需为练习强制结束进程。

<a id="p20"></a>
## P20 · 免驱设备为何也能查到驱动

**回看** [00:36](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=20&t=36) 新系统先更新 · [01:43](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=20&t=103) USB 鼠标 · [02:25](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=20&t=145) 设备管理器 · [05:55](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=20&t=355) 选显卡型号 · [08:37](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=20&t=517) 品牌机支持页 · [09:43](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=20&t=583) 组装机 · [11:43](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=20&t=703) Windows 更新

鼠标插上就能用，通常因为 Windows 已有合适的驱动，或已自动安装。驱动让系统与硬件通信。“免驱”通常指用户省去了手动安装步骤，厂商的按键配置软件还可能是单独的应用。

### 以重装后 Wi-Fi 不可用为例

1. **确认症状。** 先看飞行模式和无线开关，再右键开始 → 设备管理器 → 网络适配器。若未见无线网卡，再展开“其他设备”，查看是否有带警告标记的“网络控制器”或未知设备。打开属性，记下“常规”中的设备状态、错误代码和“驱动程序”中的版本。
2. **能临时联网时先看系统更新。** Windows 更新会自动安装推荐驱动。仍有问题时再查“高级选项 → 可选更新”中与故障设备匹配的驱动。无需全选。[推荐与可选驱动](https://support.microsoft.com/zh-cn/windows/hardware/drivers/automatically-get-recommended-and-updated-hardware-drivers)
3. **无法联网或没有合适驱动时查厂商。** 可借另一台可信设备下载后转移。品牌笔记本按整机型号查官方支持页，组装机核对主板或独立网卡型号。手动找显卡驱动时还要分清笔记本和台式机系列，核对 Windows 版本与架构。避开来历不明的一键更新包。
4. **一次改一项并复测。** 按提示重启，分别验证能否看到无线网络、能否连接、能否打开网页。如果故障恰好始于驱动更新，查看[回退驱动程序的条件](https://support.microsoft.com/zh-cn/windows/hardware/drivers/update-drivers-through-device-manager-in-windows)，勿直接卸载唯一可用的联网设备。

**只读练习**　用鼠标、键盘或显示适配器任选一种设备，记录“设备名、状态、驱动提供商、版本”。能够填完四项并说出应去哪里查对应驱动即可，无需安装更新。

## 闭卷自测

1. “磁盘 100%”时能否判定 C 盘快满了？还需到哪里看？
2. 任务栏不见，文档窗口仍正常。应该优先检查哪个进程，操作前要确认什么？
3. 同一软件在桌面、启动应用、已安装的应用里都出现。三个位置分别能改变什么？
4. 鼠标号称“免驱”，却能在属性里看到驱动版本，这矛盾吗？
5. 固态硬盘只有几十 GB 可用。关掉计划优化有助于释放大量空间吗？

<details><summary>展开参考答案</summary>

1. 不能。任务管理器看到的可能是读写繁忙程度，剩余容量到“此电脑”或“系统 → 存储”核对。
2. 检查 Windows 资源管理器。先保存工作并确认文件操作已经结束，再考虑重启该进程。
3. 删除桌面快捷方式只移除入口，禁用启动项影响以后的自动启动，卸载才会移除应用。
4. 不矛盾。系统已提供或自动安装驱动，使用者无需手工安装。
5. 不会。先查占用分类，核对大文件、应用、临时文件和回退需求，保留适合驱动器类型的系统维护计划。

</details>

---

[← 账户、权限与安全](05-accounts.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[软件的下载、安装与卸载 →](07-software.md)
