# 软件授权与环境变量

[← 系统盘清理、备份与恢复](11-recovery.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)

<a id="p38"></a>
## P38 · 免费、买断、订阅和开源

**回看** [00:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=38&t=40) 收藏工具 · [01:44](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=38&t=104) 按主题分类 · [05:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=38&t=320) 付费方式 · [15:21](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=38&t=921) 隐性成本 · [18:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=38&t=1120) 开源协作 · [20:22](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=38&t=1222) 免费与开源的关系

课程先讲怎样积累工具清单，随后用买断、订阅和源码开放讨论软件选择。整理书签时，建议把**价格**与**许可**分两列，避免把不同的问题混在一起。

| 决定前要问 | 在哪里找证据 | 常见误判 |
| --- | --- | --- |
| 什么时候付费 | 官方价格页的买断、订阅、免费版限制和续费条款 | 买断某一版就能获得所有未来大版本 |
| 允许怎样使用 | 许可协议中的用途、用户数和设备范围 | 个人免费就可以给整个公司安装 |
| 能否修改、再分发 | 项目的 `LICENSE` 文件和对应版本的许可条款 | 仓库可见就可以任意复制发布 |
| 使用成本还有哪些 | 隐私说明、导出格式、维护记录、增值服务 | 只比较首月价格，忽略迁移和维护成本 |

按[开放源代码促进会的定义](https://opensource.org/osd)，开源许可涉及源码获取、修改和再分发等权利。软件可以免费提供但闭源，也可以开放源代码并对托管、打包或技术支持收费。具体义务要读所用版本的许可。不能只凭收费方式判断软件是否可靠。

**实操**　收藏一个压缩工具的官方发布页，把书签备注写成“用来做什么、哪里获取、适用系统、收费方式、许可入口、替代工具”。再假设要把它推荐给同事，指出哪一项证据能说明是否适合工作场景。找不到就标“待确认”，不要依据个人使用经验替对方做决定。

<a id="p39"></a>
## P39 · 一个路径，换个用户还能用吗

**回看** [02:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=39&t=140) 用户目录的差异 · [04:01](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=39&t=241) 环境变量窗口 · [05:02](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=39&t=302) 系统目录 · [06:25](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=39&t=385) 用户配置文件 · [07:20](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=39&t=440) 临时目录 · [08:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=39&t=520) Path 的作用

同一段操作说明发给两个人，如果把用户名写死，第二个人通常找不到目录。环境变量是一组**名称和值**。支持展开变量的程序可以取出当前环境中的值，再拼出路径。值也可以是其他文本。

| 在资源管理器地址栏输入 | 常见结果 | 用途 |
| --- | --- | --- |
| `%SystemDrive%\` | `C:\` | 当前系统所在驱动器的根目录 |
| `%SystemRoot%` | `C:\Windows` | Windows 安装目录。与上面一行差了一层 |
| `%SystemRoot%\System32` | `C:\Windows\System32` | 在变量后拼接子目录 |
| `%USERPROFILE%` | `C:\Users\用户名` | 当前用户的配置文件目录。文档、桌面等子目录可能已迁移 |
| `%TEMP%` | 当前进程使用的临时目录 | 查临时文件位置。打开目录后不用删除任何文件 |

**换到 PowerShell，写法随之改变。** 下面三行只查看信息。第一行显示当前用户目录，第二行把 Path 按分号拆成多行，第三行查看系统能找到的记事本程序路径。

```powershell
$env:USERPROFILE
$env:Path -split ';'
Get-Command notepad.exe -All | Select-Object Source
```

**为什么软件已安装，命令还可能找不到？** `Path` 是查找可执行文件时会用到的一组目录。软件可能没有把所在目录登记进去，或旧终端仍持有启动时的环境。先重新打开终端，再检查程序名、安装位置和查询结果。用户变量与系统变量作用范围不同，练习时只查看，切勿覆盖整条 Path。参见 [PowerShell 环境变量说明](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.core/about/about_environment_variables)。

**验收**　用资源管理器和 PowerShell 分别找到自己的用户目录，两次结果应一致。能解释为什么 `%SystemRoot%` 通常比 `%SystemDrive%` 多了一层，以及为什么不能把 `Path` 当成一个文件夹打开。

## 闭卷自测

1. 个人免费、源码能看，能否据此断言允许在公司批量安装或修改后再发布？
2. 举出开源项目依然可以收费的场景。选工具还要看哪两项成本？
3. 想让不同用户打开各自配置文件夹，在资源管理器与 PowerShell 中分别怎么写？
4. 刚装好一个命令行工具，旧终端查不到，如何在不修改配置的情况下排查？

<details><summary>展开参考答案</summary>

1. 不能。需要分别确认工作场景的使用许可、修改和再分发条款。
2. 例如提供收费托管和技术支持。还可检查数据能否导出、后续迁移与维护成本。
3. 地址栏用 `%USERPROFILE%`，PowerShell 用 `$env:USERPROFILE` 查看路径。
4. 重新打开终端，核对命令名与安装目录，查看 Path 各项，再用 `Get-Command` 查询。查不到某条命令不能单独证明软件没装。

</details>

---

[← 系统盘清理、备份与恢复](11-recovery.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)
