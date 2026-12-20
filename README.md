# PearlZero 1.5.4

**PearlZero 是一款用 NVIDIA 显卡挖掘 Pearl（PRL）的前台矿工。** 它使用 Pearl INT7 V3 任务，支持离线自检、算力测试和向矿池提交份额。Windows 启动脚本一次运行一张卡，Linux、HiveOS 和 WSL2 启动器支持 1 至 16 张兼容显卡混用。

> **开发费（抽水）上限为每张卡总计算量的 0.5%。** 每完成 199 个用户计算单位，最多分配 1 个给开发者。离线自检、跑分不收费。实池测试和挖矿均需先同意费率，并通过独立的开发费矿池验证。
>
> **请在下载前核对显卡模块。** 发布包不含第三方 CUDA 核心文件。缺少与显卡匹配且获准使用的 `.cubin` 文件时，程序无法挖矿。只在有权使用的设备上运行，挖矿会耗电并产生热量。

[下载 v1.5.4](https://github.com/kaituojimo/PearlZero/releases/tag/v1.5.4) · [HiveOS 飞行表](HiveOS.md) · [显卡要求](#显卡要求) · [Windows](#windows) · [Linux、HiveOS 和 WSL2](#linuxhiveos-和-wsl2) · [开发费如何计算](#开发费如何计算) · [常见问题](#常见问题)

## HiveOS 飞行表

**[打开导入教程](HiveOS.md) · [复制 JSON 模板](pearlzero-flight.json) · [原始 JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/main/pearlzero-flight.json)**

1. 将有权使用的匹配 CUDA 模块放在矿机的 `/opt/pearlzero/modules/`，只需按架构各准备一套。
2. 在 HiveOS 的 **Flight Sheets → Import from Clipboard** 粘贴完整 JSON，选择自己的 PRL 钱包。模板没有预填收款地址。
3. 阅读费率说明后，若同意开发费，在 **Extra config arguments** 手动填写 `--accept-dev-fee=0.5`，保存并应用。留空不会挖矿。
4. 手动添加时，Custom 矿工名用 `pearlzero`，安装链接为 [pearlzero-1.5.4.tar.gz](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/pearlzero-1.5.4.tar.gz)。普通 Linux 包只适合在终端中运行。

适配器已通过 Linux 离线测试。尚未验证实际 HiveOS 面板导入和飞行表实池出份额，建议先在单台机器上验证。

## 下载

| 平台 | 发布文件 | 运行环境 |
| --- | --- | --- |
| Windows x64 | [Windows ZIP](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/PearlZero-1.5.4-Windows-x64.zip) | NVIDIA 驱动、Windows PowerShell 5.1 |
| HiveOS 飞行表 | [Custom 专用包](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/pearlzero-1.5.4.tar.gz) · [单独校验清单](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/pearlzero-1.5.4.tar.gz.sha256) | 自定义矿工，Python 3.7 或更高版本 |
| Linux、HiveOS、WSL2 终端版 | [Linux TAR.GZ](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/PearlZero-1.5.4-Linux-HiveOS-WSL-x64.tar.gz) 或 [ZIP](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/PearlZero-1.5.4-Linux-HiveOS-WSL-x64.zip) | NVIDIA 驱动、Bash、glibc、Python 3.7 或更高版本 |

请从 Release 的 **Assets** 选择上述压缩包。GitHub 自动生成的 `Source code` 压缩包不含矿工可执行文件。飞行表专用包使用上表的独立校验清单。原有三个压缩包请对照 [SHA256SUMS.txt](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/SHA256SUMS.txt) 校验压缩包。解压目录中的同名文件用于校验包内文件。

## 显卡要求

先运行 `nvidia-smi` 检查驱动、温度、功耗和 GPU 编号。以实际 CUDA 计算能力为准。飞行表模式按 [专用教程](HiveOS.md) 准备模块，启动时自动校验并导入。使用终端版时，把所需模块放在 `PearlZero.exe` 或 `pearlzero` **同一目录**。混卡时按架构各放一套，同型号多卡共用一套。

| 常见型号 | 计算能力 | 需自行提供的文件 |
| --- | --- | --- |
| RTX 20 系 | 7.5 | `srb_c0-sm75-398.cubin` 和 `plan-sm75-398.cubin` |
| RTX 30 系 | 8.6 | `sm86.cubin` |
| RTX 40 系 | 8.9 | `sm89.cubin` |
| RTX 50 系 | 12.0 | `sm120.cubin` |

例如，两张 RTX 3060、两张 RTX 5060 Ti 和一张 RTX 5080 的混卡机需要 `sm86.cubin` 和 `sm120.cubin`。模块版本、来源及 SHA-256 见 [NOTICES.txt](NOTICES.txt)。请勿通过改名代替正确的文件。

## 第一次运行

1. 解压到可写、可执行的目录。按上表准备模块，先做离线自检。
2. 选择实池测试。读完费率提示后，输入 `0.5%` 确认，再输入**你自己的公开 PRL 收款地址或矿池 ID**。不要输入开发费地址、私钥、助记词或密码。
3. 启动器默认连接 Kryptex 的 `stratum+ssl://prl.kryptex.network:8048`。看到用户会话的 `Share accepted` 表示矿池已接收一份用户份额。`Pool authorized` 只表示已授权。带 `[dev fee]` 的记录单独统计。
4. 测试结束后再启动持续挖矿。按 **Ctrl+C** 停止当前进程。不要在同一张卡上同时运行测试和正式挖矿。

## Windows

用 PowerShell 在下载目录运行以下命令，核对结果与发布页的校验清单。

```powershell
Get-FileHash -Algorithm SHA256 .\PearlZero-1.5.4-Windows-x64.zip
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

本节适用于终端手动运行。使用 HiveOS 控制面板时，请按 [飞行表教程](HiveOS.md) 操作。WSL2 需要在 Linux 环境中能访问 CUDA 和 NVIDIA 温度传感器。

```bash
sha256sum PearlZero-1.5.4-Linux-HiveOS-WSL-x64.tar.gz
# 与发布页校验清单一致后再解压
tar -xzf PearlZero-1.5.4-Linux-HiveOS-WSL-x64.tar.gz
cd PearlZero-1.5.4-Linux-HiveOS-WSL-x64
sha256sum -c SHA256SUMS.txt
chmod +x pearlzero run.sh
bash run.sh info
./pearlzero --fee-info
```

准备好匹配的显卡模块后，依次进行自检和实池测试。测试最长挖矿 10 分钟，不会覆盖首次开发费计算窗口。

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
| 找不到 `.cubin` 或校验失败 | 检查模块是否和主程序在同一目录，按 [NOTICES.txt](NOTICES.txt) 核对文件名、架构及校验值 |
| 启动检查超时 | 检查网络、系统时间、证书信任和矿池端口。使用中转时确认它支持独立 TCP 透传 |
| 10 分钟测试结束后停止 | 测试模式有限时。需要持续运行时选择 `1-start-mining.cmd` 或 `bash run.sh mine` |
| 本地显示算力但暂时没有接收 | 确认用户矿池已授权、收到新任务，核对自己的地址和矿工名。短时间内零份额可能正常 |
| 温度不可读或达到停止值 | 先检查 `nvidia-smi`、驱动、散热和显卡负载，恢复正常后再手动运行 |

## 组件说明

请保留 [第三方声明](NOTICES.txt) 和 [purego 许可](LICENSE-purego.txt)。本发布包不包含第三方 CUDA 核心文件的再分发许可。
