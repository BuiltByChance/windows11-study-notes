# 账户、权限与安全

[← 系统设置与日常使用](04-settings.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[控制面板、任务管理器与驱动 →](06-tools.md)

一台家用电脑由两个人共用。甲能改系统设置，乙登录后看不到甲的桌面文件，打开某个目录还会提示“拒绝访问”。要解释这些现象，先分清登录身份、管理员权限和文件夹权限。

<a id="p16"></a>
## P16 · 一台电脑上的不同用户能做什么

**回看** [00:24](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=16&t=24) 本地与网络账户 · [05:41](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=16&t=341) 用户和公用文件夹 · [12:35](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=16&t=755) 登录方式 · [17:43](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=16&t=1063) 添加用户 · [19:56](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=16&t=1196) 更改账户类型 · [24:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=16&t=1440) 管理员提示 · [43:03](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=16&t=2583) 标准用户实测 · [46:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=16&t=2800) 文件夹拒绝访问 · [52:00](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=16&t=3120) 通知级别演示

### 先把四个问题拆开

| 问题 | 可以怎样回答 |
| --- | --- |
| 我用什么身份登录 Windows？ | 本地账户在这台电脑上管理。个人 Microsoft 账户可连接商店、OneDrive 和部分设置同步。工作或学校账户还可能受组织策略管理。只在一个应用里登录，不能据此认定 Windows 的登录身份已改变 |
| 我如何证明身份？ | 在“账户 → 登录选项”查看密码、Windows Hello PIN、人脸或指纹。PIN 绑定当前设备，区别于 Microsoft 账户密码。生物识别需要硬件支持。参阅[微软的 PIN 说明](https://support.microsoft.com/zh-cn/windows/security/change-or-reset-your-pin-in-windows) |
| 我能管理整台电脑吗？ | 标准用户适合日常操作，管理员能管理其他用户和系统设置。本地账户、Microsoft 账户都可能是标准用户或管理员 |
| 我能改这个文件吗？ | 还要看该文件或文件夹给用户及所属组授予的权限。能读取未必能修改，管理员也可能遇到限制 |

### 把家庭共用的例子做成判断题

- **给家人独立桌面。** 在“设置 → 账户 → 其他用户”添加账户。需要本地用户时可从“我没有此人的登录信息”进入，再选添加没有 Microsoft 账户的用户。日常优先用标准权限，为电脑保留可用的管理员账户。详见[微软账户管理说明](https://support.microsoft.com/zh-cn/windows/security/identity-signin/manage-user-accounts-in-windows)。
- **给家人留一张便条。** 个人配置通常在 `C:\Users\用户名` 下，`%USERPROFILE%` 指向当前用户的目录。共享给本机其他用户的非敏感便条可考虑放在 `%PUBLIC%` 的“公用文档”中。换到 D 盘不会自动获得隐私保护。
- **同一程序换了用户，弹窗变了。** 管理员通常确认是否允许更改，标准用户可能需要管理员凭据。先问“是我刚发起的吗、发布者可信吗、这项任务需要系统权限吗”。有一项说不清就取消。浏览器等日常软件不必始终以管理员身份运行。

> **保留用户账户控制（UAC）的默认提醒。** 视频对比了提示级别。“从不通知”会少一次发现异常操作的机会。“拒绝访问”也可能是目录权限问题，先核对对象和账户。不要接管系统目录、批量改权限或移走系统文件。[微软对 UAC 的说明](https://support.microsoft.com/zh-cn/windows/security/user-account-control-settings)

**只读练习**　在资源管理器地址栏分别输入 `%USERPROFILE%`、`%PUBLIC%`。在 NTFS 格式的磁盘上新建一个练习文件夹，右键选择“属性 → 安全”，查看当前用户或组的“读取”和“修改”两行，然后取消。能解释这两项权限的差别即可，不必创建第二个账户或设置拒绝项。

<a id="p17"></a>
## P17 · 安全中心如何读告警，隐私设置如何选范围

**回看** [09:18](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=17&t=558) 扫描选项 · [11:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=17&t=700) 保护历史 · [15:05](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=17&t=905) 文件夹保护 · [16:34](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=17&t=994) 排除项 · [19:40](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=17&t=1180) 防火墙 · [20:49](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=17&t=1249) 内存完整性 · [26:24](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=17&t=1584) 终端 · [34:24](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=17&t=2064) 搜索索引 · [40:21](https://www.bilibili.com/video/BV1vR4y1Q7iF/?p=17&t=2421) 应用权限

### 下载一个安装包，随后它消失了

1. **先暂停运行。** 搜索“Windows 安全中心”，在“保护历史记录”里对照时间、路径、检测名称和处理结果。确认是否有对应记录，别凭文件消失就判断误报。
2. **区分已隔离与待处理。** 已隔离的可疑文件先留在隔离区，待处理的项目按安全中心建议处置。核实下载来源，优先从发布者官网重新获取。有人要求关防护、加白名单才能安装时，停止安装。
3. **按范围选扫描。** 快速扫描检查常见风险位置，自定义扫描针对指定位置，全面扫描更耗时。若 Defender 正在提供防护，核对安全情报更新和实时保护状态。扫描未发现威胁也不能替代来源核验。

| 视频中容易混淆的设置 | 作用与选择 |
| --- | --- |
| 受控文件夹访问 | 限制不受信任的应用更改受保护目录，降低勒索软件破坏文件的风险。重要文件仍需独立备份 |
| 防病毒排除项、允许的威胁 | 前者缩小实时扫描范围，后者放行指定检测结果。**不要照视频将整盘、下载目录或程序目录加入排除项，也不要为运行未知文件关闭防护。** 参阅[病毒和威胁防护](https://support.microsoft.com/zh-cn/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app) |
| 防火墙和网络保护 | 检查当前网络及防火墙状态。单个应用无法联网时先定位原因，保留防火墙。[防火墙说明](https://support.microsoft.com/zh-cn/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app) |
| 设备安全性中的内存完整性 | 遇到驱动不兼容先找厂商更新，避免为了旧软件降低保护。[内存完整性说明](https://support.microsoft.com/zh-cn/windows/security/windows-security/device-security-in-the-windows-security-app) |

### 相同的“权限”二字，涉及不同范围

- **应用访问。** “隐私和安全性”中按需核对位置、相机、麦克风、可选诊断数据。部分桌面应用无法逐个控制，网页会议还要检查浏览器的网站权限。[桌面应用的隐私限制](https://support.microsoft.com/zh-cn/windows/privacy/windows-desktop-apps-and-privacy)
- **文件搜索。** 课上添加测试目录后，开始菜单搜到了里面的文本文件。经典模式可自选常用目录，增强模式覆盖更广，首次建立索引也更费资源。将目录排除在[搜索索引](https://support.microsoft.com/zh-cn/windows/experience/performance-optimization/search-indexing-in-windows)之外，文件仍能按原权限访问。
- **终端窗口。** Windows 终端可在不同标签页显示命令提示符或 PowerShell。换窗口外观不会授予管理员权限。普通使用无需因此开启开发者模式。

**只读练习**　找到安全中心的“保护历史记录”，再找到“隐私和安全性”中的“麦克风”。能指出哪一页调查文件拦截、哪一页调查会议软件录不到声音，即可结束。历史为空也无需制造告警。

## 闭卷自测

1. 家人用 Microsoft 账户登录，就能管理整台电脑吗？共用一台电脑的两个人怎样各自保留桌面？
2. 文件已能打开，保存到原位置却被拒。能否据此决定永久以管理员身份运行编辑器？
3. 新下载的工具被隔离，安装说明要求先排除整个下载目录。你会先做哪两件事？
4. 要避免家人改动一个目录、限制可疑应用修改文档、减少开始菜单搜索范围，分别应看哪一项？

<details><summary>展开参考答案</summary>

1. 还得看账户是否有管理员权限。为两人分别建立 Windows 用户，并分别登录。
2. 不能。先尝试在自己的文档目录另存副本，再核对目标位置的写入权限、只读状态、文件占用或安全中心记录。
3. 保持隔离并核实保护记录，再核对发布者及官方来源。不要排除整个下载目录。
4. 依次是文件夹安全权限、受控文件夹访问、搜索索引范围。三者作用不同，无法互相替代。

</details>

---

[← 系统设置与日常使用](04-settings.md)　·　[总目录](../README.md)　·　[分集索引](../lessons.md)　·　[综合实操](../practice.md)　·　[控制面板、任务管理器与驱动 →](06-tools.md)
