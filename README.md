# PearlZero 1.5.5

**NVIDIA 显卡挖掘 Pearl（PRL），支持 Windows、Linux、HiveOS 和 WSL2。** 本版内置 RTX 20、30、40、50 系对应的 CUDA 计算模块，按每张卡的实际计算能力自动选择。**无需单独下载或复制 `.cubin` 文件，也无需安装 CUDA Toolkit。** 请先安装匹配显卡的 NVIDIA 驱动。

> **开发费（抽水）上限为每张卡总计算量的 0.5%。** 每完成 199 个用户计算单位，最多分配 1 个给开发者。离线自检和跑分不收费。实池测试和挖矿均需先同意费率，并通过独立的开发费矿池验证。仅在有权使用的设备上运行，挖矿会增加耗电和发热。

[下载 v1.5.5](https://github.com/kaituojimo/PearlZero/releases/tag/v1.5.5) · [HiveOS 快捷飞行表（已预填 0.5% 开发费）](pearlzero-flight-quick.json) · [飞行表教程](HiveOS.md) · [Windows](#windows) · [Linux、HiveOS 和 WSL2](#linuxhiveos-和-wsl2) · [开发费如何计算](#开发费如何计算)

## 选一个包

| 平台 | 下载 | 首次使用 |
| --- | --- | --- |
| Windows x64 | [Windows ZIP](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.5/PearlZero-1.5.5-Windows-x64.zip) | 解压，双击 `4-self-test.cmd` |
| HiveOS 飞行表 | [快捷版 JSON](pearlzero-flight-quick.json) · [手填版 JSON](pearlzero-flight.json) | 导入模板，选择自己的 PRL 钱包，同意费率后应用。HiveOS 会自动下载专用包 |
| Linux x86-64、WSL2、HiveOS 终端 | [Linux TAR.GZ](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.5/PearlZero-1.5.5-Linux-HiveOS-WSL-x64.tar.gz) 或 [ZIP](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.5/PearlZero-1.5.5-Linux-HiveOS-WSL-x64.zip) | 解压后运行 `bash run.sh self` |

[SHA-256 校验清单](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.5/SHA256SUMS.txt) 覆盖本版全部压缩包。下载页自动生成的 Source code 只含仓库文档及飞行表。可执行程序在上表的发布附件里。

## HiveOS 飞行表

**快捷版已预填 0.5% 开发费确认参数，默认直连 K 池（Kryptex）。** 仅导入不会启动挖矿。应用到矿机即表示你同意按每张卡总计算量的 0.5% 上限收取开发费。

1. 打开 [快捷版飞行表](pearlzero-flight-quick.json)，用复制按钮复制整个 JSON，或[打开纯文本](https://raw.githubusercontent.com/kaituojimo/PearlZero/main/pearlzero-flight-quick.json)全选复制。
2. 在 HiveOS 的 **Flight Sheets → Import from Clipboard** 粘贴，选择自己的 PRL 钱包。
3. 核对钱包和费率，同意后保存并应用到目标矿机。**无需再填参数。** 建议先试一台。

如需自行确认参数，可用 [手填版](pearlzero-flight.json)。两版都使用同一个 1.5.5 安装包。配置说明和故障排查见 [HiveOS 教程](HiveOS.md)。

## 显卡要求

| 常见系列 | 计算能力 | 内置模式 |
| --- | --- | --- |
| RTX 20 系 | 7.5 | SM75 兼容模式 |
| RTX 30 系 | 8.6 | SM86 |
| RTX 40 系 | 8.9 | SM89 |
| RTX 50 系 | 12.0 | SM120 |

以驱动报告的计算能力为准。Windows 启动器一次选择一张卡，Linux 和 HiveOS 可同时运行 1 至 16 张兼容卡。例如两张 3060、两张 5060 Ti 和一张 5080 可以直接共用一个包。每张卡启动时都做 CPU/GPU 一致性自检，未通过会停止。自检通过只代表计算结果匹配，实际算力和能效请在相同频率和功耗下测试，尤其是 20 系兼容模式。

**本版验证范围**　Windows 4070 Laptop 和 Linux 5060 Ti 已通过离线自检，HiveOS 适配器通过 17 项离线测试。20、30 系尚未进行本版实卡测试，实际 HiveOS 面板与实池提交也待验证。

## 第一次运行

1. 解压到可写、可执行的目录。先做离线自检。
2. 选择实池测试。读完费率提示后，输入 `0.5%` 确认，再输入**你自己的公开 PRL 收款地址或矿池 ID**。不要输入开发费地址、私钥、助记词或密码。
3. 启动器默认连接 Kryptex 的 `stratum+ssl://prl.kryptex.network:8048`。看到用户会话的 `Share accepted` 表示矿池已接收一份用户份额。`Pool authorized` 只表示已授权。带 `[dev fee]` 的记录单独统计。
4. 测试结束后再启动持续挖矿。按 **Ctrl+C** 停止当前进程。不要在同一张卡上同时运行测试和正式挖矿。

## Windows

需要 Windows PowerShell 5.1 和可用的 NVIDIA 驱动。

用 PowerShell 在下载目录运行以下命令，核对结果与发布页的校验清单。

```powershell
Get-FileHash -Algorithm SHA256 .\PearlZero-1.5.5-Windows-x64.zip
```

解压后双击对应脚本，或者在解压目录的 PowerShell 中执行。默认使用 GPU 0。要改用 GPU 1，在命令后加空格和编号，例如 `.\4-self-test.cmd 1`。

| 操作 | 命令 | 结束条件 |
| --- | --- | --- |
| 查看费率和公开收款地址 | `.\PearlZero.exe --fee-info` | 输出后退出，不联网 |
| 离线自检 | `.\4-self-test.cmd` | 检查输出中的 `PASS` |
| 离线跑分 | `.\3-benchmark.cmd` | 约 90 秒 |
| 实池测试 | `.\2-test-pool.cmd` | 收到首个用户接收回执，或挖矿满 10 分钟 |
| 持续挖矿 | `.\1-start-mining.cmd` | 手动停止或触发保护 |

## Linux、HiveOS 和 WSL2

本节适用于终端手动运行。需要 Bash、glibc 和 Python 3.7 或更新版本。HiveOS 面板用户请看 [飞行表教程](HiveOS.md)。WSL2 需要在 Linux 环境中能访问 CUDA 和 NVIDIA 温度传感器。

```bash
sha256sum PearlZero-1.5.5-Linux-HiveOS-WSL-x64.tar.gz
# 与发布页校验清单一致后再解压
tar -xzf PearlZero-1.5.5-Linux-HiveOS-WSL-x64.tar.gz
cd PearlZero-1.5.5-Linux-HiveOS-WSL-x64
sha256sum -c SHA256SUMS.txt
chmod +x pearlzero run.sh
bash run.sh info
./pearlzero --fee-info
```

依次进行自检和实池测试。测试最长挖矿 10 分钟，不会覆盖首次开发费计算窗口。

```bash
bash run.sh self
bash run.sh test
```

确认运行正常后，使用 `bash run.sh mine` 持续挖矿。需要自定义矿工名和温度停止值时，可改用下面的命令。

```bash
PEARL_WORKER=rig01 PEARL_TEMP_LIMIT=78 bash run.sh mine
```

| 操作 | 命令 |
| --- | --- |
| 单独自检 GPU 0 | `bash run.sh self 0` |
| 单独跑分 GPU 0 | `bash run.sh bench 0` |
| 查看算力、功耗、用户份额与每张卡的开发费占比 | 运行时另开终端执行 `bash run.sh stats` |
| 采样约一分钟显卡读数 | `bash run.sh sample` |

默认温度停止值为 78°C。Linux 启动器的 `PEARL_TEMP_LIMIT` 范围为 50 至 80°C。只读监控默认监听 `127.0.0.1:21550`。若设置 `PEARL_PORT`，请给 `mine` 和 `stats` 使用同一端口。运行日志保存在 `logs/`。本包不会安装后台服务或更改显卡频率、功耗上限及风扇设置。

## 开发费如何计算

**0.5% 限制的是计算量。** ticket 是程序记录的计算单位，share 是满足矿池难度条件、可提交给矿池的份额。两者不能直接等同。实际接收份额和到账比例会波动。

| 项目 | 规则 |
| --- | --- |
| 每卡上限 | 开发费 ticket 数 ÷（用户 ticket 数 + 开发费 ticket 数）≤ 0.5% |
| 计算示例 | 一张卡完成 199,000 个用户 ticket，最多可再做 1,000 个开发费 ticket，合计 200,000 个 |
| 收费周期 | 用户挖矿累计约 33 分 10 秒，再切换至最多 10 秒开发费计算 |
| 多卡与余额 | 各卡单独限额。剩余额度不足一个计算批次时提前结束，未用额度不结转 |
| 计数核验 | Windows 退出日志列出每卡用户和开发费 ticket 数。Linux 可用 `bash run.sh stats` 查看占比 |
| 开发费账户 | [公开 PRL 地址](DEV_FEE_ADDRESS.txt) · 矿工名 `pearlzero-dev` · `stratum+ssl://prl.kryptex.network:8048` |

开发费地址在编译时写入程序。修改同目录的文本文件不会改变收款地址。可用 `--fee-info` 核对实际值。开发费会话不会沿用用户矿池的密码、矿工名或自定义 TLS 名称。

### 连接检查和停机规则

- **启动前**，程序最多用 180 秒验证开发费矿池 TLS 证书、账户授权和有效 V3 任务。验证期间不挖矿、不提交份额。失败时退出，随包启动器不会自动重启。
- **每轮开始前**，程序通过独立连接重新验证开发费账户，限时 10 秒。此时用户任务继续运行。若显卡持续缺少近期用户工作，或无法获得有效的开发费任务，程序会停止。
- **窗口到期**，即使没找到份额，或份额被矿池明确拒绝，也会恢复用户计算，不延长窗口，不补扣。过期且未发送的份额会被丢弃。已提交但未收到回复的份额可以在用户计算恢复后再等最多 10 秒。
- **出现故障**，开发费会话连接或授权失败、提交失败或回执超时，以及开发费会话期间用户连接断开，都会停止本进程内的挖矿。外部看门狗有独立的重启策略。
- **普通用户矿池断线**，程序会尝试重连。同一进程保留累计计算量和计时，断线等待不计时。退出进程后计数清零。

## 局域网中转

没有直连外网权限时，可由网络管理员提供一条获准使用的 TCP 透传通道，将每个连接独立转发至 `prl.kryptex.network:8048`。保留原始 TLS 数据流，不解密、不修改地址、不合并会话。只有本地用户矿池登录成功，无法代替开发费会话的授权。

将 `relay.lan:18048` 换成实际透传端口。参数只接受主机名或 IP 加端口。Linux 示例使用当前命令的环境变量。

```bash
PEARL_TLS_RELAY=relay.lan:18048 bash run.sh mine
```

在 Windows PowerShell 中执行以下命令。

```powershell
$env:PEARL_TLS_RELAY = "relay.lan:18048"
.\1-start-mining.cmd
```

默认 Kryptex 用户会话和开发费会话分别经该端口建立 TLS 连接，仍验证矿池域名。其他自定义用户矿池沿用原配置。指定的中转无法使用时不会回退到直连或明文。取消设置 `PEARL_TLS_RELAY` 后可恢复默认直连。

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 找不到支持的显卡 | 用 `nvidia-smi` 核对驱动和计算能力。使用本版完整压缩包并解压到新目录，不要混用旧版脚本 |
| 启动检查超时 | 检查网络、系统时间、证书信任和矿池端口。使用中转时确认它支持独立 TCP 透传 |
| 10 分钟测试结束后停止 | 测试模式有限时。需要持续运行时选择 `1-start-mining.cmd` 或 `bash run.sh mine` |
| 本地显示算力但暂时没有接收 | 确认用户矿池已授权、收到新任务，核对自己的地址和矿工名。短时间内零份额可能正常 |
| 温度不可读或达到停止值 | 先检查 `nvidia-smi`、驱动、散热和显卡负载，恢复正常后再手动运行 |

## 组件说明

请保留 [第三方声明](NOTICES.txt) 和 [purego 许可](LICENSE-purego.txt)。本版本使用项目源码编译的内置模块，无需另配第三方 CUDA 核心文件。

上一版的使用要求不同，旧包请参考 [1.5.4 原版说明](https://github.com/kaituojimo/PearlZero/blob/a7e89c7f5502aad61893a2eb92d0beafc229291c/README.md)。
