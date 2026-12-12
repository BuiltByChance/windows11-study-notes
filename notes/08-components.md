# 压缩包、运行库、服务与注册表

[← 软件的下载、安装与卸载](07-software.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[磁盘分区与打字训练 →](09-practice.md)

<a id="p24"></a>
## P24 · 把一组文件打包，再完整取出来

**回看** [02:12](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=24&t=132) 选中五张图片打包 · [03:26](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=24&t=206) 全部解压缩 · [04:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=24&t=240) 同名文件夹 · [10:53](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=24&t=653) 解压到当前目录的区别 · [13:22](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=24&t=802) 7-Zip · [15:57](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=24&t=957) 右键菜单入口

课程用五张图片演示了压缩的两个目的。**打包**可以把一批文件和目录结构一起交给别人，**减小体积**则取决于内容。JPEG 图片和 MP4 视频本身已经过压缩，再放入 ZIP 可能只省很少空间。

1. 在练习文件夹中选中五份文件的副本。按住 `Ctrl` 可逐个选，`Ctrl + A` 会选中当前窗口中的全部项目。右键选压缩为 ZIP，命名为 `照片.zip`。
2. 在“查看 → 显示”中勾选“文件扩展名”。右键压缩包，选“全部解压缩”或“全部提取”，核对目标路径的最后一段。保留 `照片` 子目录，文件会集中在一个文件夹里。直接解压到桌面可能让文件散落，还会遇到同名冲突。
3. 在解压后的普通文件夹里核对名称和数量，打开其中两份。确认无误后再发送压缩包，保留原件。多文件程序也应先完整解压，避免只打开包内某一个文件而缺少配套资源。

**格式和工具要分开记。** ZIP、7z、RAR 是格式，7-Zip、Bandizip 是工具。重命名扩展名不会转换编码，想换格式要先解压、再选新格式打包。课上演示的早期系统功能有限，Windows 11 24H2 的资源管理器已能处理多种格式，遇到加密压缩包时需选择支持相应格式与加密方式的工具。[微软的压缩和解压说明](https://support.microsoft.com/zh-cn/windows/experience/storage-filemanagement/zip-and-unzip-files)

<a id="p25"></a>
## P25 · 为什么有这么多 Visual C++ 运行库

**回看** [00:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=25&t=20) 程序列表中的多个版本 · [02:01](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=25&t=121) 游戏也有依赖 · [03:48](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=25&t=228) 缺少模块的报错 · [06:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=25&t=360) 微软下载页面 · [07:13](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=25&t=433) .NET 运行环境

装过游戏或开发工具后，在“已安装的应用”里常会看到多条 Microsoft Visual C++ Redistributable。Visual Studio 供开发者编写和构建程序，可再发行程序包提供许多成品软件运行时仍会调用的库。即使不再编程，也可能还有游戏依赖它们。

**两条看似重复的记录，先比较两个字段。**

| 字段 | 为什么能同时存在 |
| --- | --- |
| 版本或年份 | 不同程序可能依赖不同代的库。较新的程序包未必覆盖旧版需求 |
| x86、x64、ARM64 | 要与应用目标架构匹配。64 位 Windows 上仍可能运行需要 x86 库的 32 位程序 |

**出现缺少 DLL 等报错时**，先记下应用名称、完整错误和缺失模块。优先使用应用自身的修复功能或平台的文件校验，再按厂商列出的依赖选择[微软 Visual C++ 可再发行程序包](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist)或[指定版本的 .NET 运行时](https://dotnet.microsoft.com/zh-cn/download/dotnet)。如果明确要求 .NET Desktop Runtime，要核对“桌面运行时”字样。不要从陌生站点单独下载 DLL，也不要批量安装来历不明的合集。

**练习**　在已安装的应用中搜 `Visual C++`，仅记录版本与架构。若没有结果，也无须预装。真正排障时以原应用能再次完成出错操作为准。

<a id="p26"></a>
## P26 · 读懂服务的状态和启动类型

**回看** [01:12](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=26&t=72) Windows Update · [01:32](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=26&t=92) Windows Search · [02:13](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=26&t=133) Windows Time · [04:04](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=26&t=244) 停止与启动类型 · [04:46](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=26&t=286) 打印服务

服务由 Windows 的服务控制管理器管理，能在没有可见窗口的情况下工作。Windows Update 参与检查和安装更新，Windows Search 负责搜索索引等功能，Windows Time 用于时间同步，Print Spooler 管理打印队列。知道一项服务的职责，才知道停用它可能影响什么。

| 看哪个字段 | 它回答的问题 | 常见误读 |
| --- | --- | --- |
| 服务状态 | 此刻是否正在运行 | 已停止可能只是当前没有任务 |
| 启动类型 | 系统按什么规则启动它 | “手动”服务也能由应用请求启动，或由特定事件触发 |
| 依存关系 | 它依赖哪些服务，哪些服务依赖它 | 停掉一项可能牵连其他功能 |

**停止**影响本次运行，之后仍可能再次启动。**禁用**会阻止后续启动，可能让相关功能失效。自动启动和延迟自动启动则影响系统安排启动的时机。[微软关于服务和触发启动的说明](https://learn.microsoft.com/zh-cn/windows/win32/services/about-services)

**只读练习**　按 `Win + R`，输入 `services.msc`。找 Windows Time 或 Windows Search，读出说明、状态和启动类型，再点“取消”退出。能解释为什么“手动”和“正在运行”可以同时出现即可，不需要切换任何选项。

<a id="p27"></a>
## P27 · 注册表记住了哪些配置

**回看** [01:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=27&t=60) 层次结构 · [03:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=27&t=200) 备份和 INI 配置文件 · [05:01](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=27&t=301) 项、子项和值 · [06:44](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=27&t=404) 外来的 REG 文件 · [09:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=27&t=580) 手动搬动安装目录 · [10:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=27&t=640) 免安装工具

注册表是 Windows 和部分应用保存配置的层次型数据库。把左侧树里的节点称作**项**，下一级叫**子项**。选中一项后，右侧可以看到值的名称、类型和数据。应用也可能把配置保存在 INI、XML 等独立文件中，几种方式可以并存。

**推演一次“搬家失败”。** 假设播放器原先安装在 `C:\Apps\Player`，快捷方式、文件关联或卸载信息记住了这个路径。你把文件夹剪切到 D 盘，原来的记录仍可能指向 C 盘。即使新目录中的主程序能打开，双击音乐文件或更新时也可能失败。优先使用应用提供的迁移功能，或备份资料后按正规流程重新安装。厂商明确说明为便携版的工具，才适合按说明整目录移动。

**看到“导入这个 .reg 就能提速”时先停下。** 导入可能批量更改配置。系统版本、适用范围或用途不清楚时，不导入、不批量清理。真有明确的排障需求，应核对可信说明，先记录原值并[备份相关注册表项](https://support.microsoft.com/zh-cn/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows)。单个分支的导出文件只能用于相应范围的恢复，不能代替整机备份。

**纸上练习**　把上例里“文件实际位置”和“快捷方式记录的目标”各写一行，圈出不同的盘符。无需打开注册表编辑器，就能说明文件存在却打不开的一个原因。

## 闭卷自测

1. 五张 JPEG 图打成 ZIP 后几乎没有变小，打包还有什么用？把后缀改成 `.7z` 能继续压缩吗？
2. 64 位系统上能否因为有 x64 运行库就删掉 x86 版？
3. 为什么某项服务显示“手动”，状态却是“正在运行”？
4. 移动软件后，直接运行成功，双击关联文件却打不开。应怀疑什么？
5. 看到声称能修复一切的 REG 文件，应该先查什么？

<details><summary>展开参考答案</summary>

1. 打包保留目录结构，方便一次传输。改名只改变文件名，转换格式要用工具重新打包。
2. 不能这样判断。32 位应用可能依赖 x86 包，应按实际依赖保留。
3. 启动类型描述启动规则，状态描述此刻。应用请求或系统事件都可能让按需启动的服务运行起来。
4. 文件关联、快捷方式等可能还引用旧路径。先用应用的修复或迁移功能，必要时备份数据后重新安装。
5. 查来源、适用系统版本、具体要改的项、预期效果和恢复办法。无法核实时不导入。

</details>

---

[← 软件的下载、安装与卸载](07-software.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[磁盘分区与打字训练 →](09-practice.md)
