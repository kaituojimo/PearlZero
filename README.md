[![PearlZero Miner — NVIDIA GPU Miner for Pearl (PRL)](assets/pearlzero.png)](https://github.com/kaituojimo/PearlZero/releases/tag/v1.5.7)

**简体中文** · [English](README.en.md) · [下载 v1.5.7](https://github.com/kaituojimo/PearlZero/releases/tag/v1.5.7) · [HiveOS 飞行表](HiveOS.md) · [实测记录](BENCHMARKS.md) · [反馈测试结果](https://github.com/kaituojimo/PearlZero/issues/new?template=field-report.yml)

> **Mac 用户**　[下载 PearlZero Metal v0.3.0](https://github.com/kaituojimo/PearlZero/releases/tag/mac-v0.3.0) · [安装与实测](Mac.md)　支持鱼池大陆 SSL 5520，使用 `--mine --pool f2pool-ssl --wallet YOUR_F2POOL_ACCOUNT --worker mac01`，请替换鱼池账户名。适用于 Apple Silicon、macOS 27.0+。M6 的 60 秒离线平均算力为 **20.16 TH/s**。下文的 NVIDIA 参数与开发费规则仅适用于 NVIDIA 版。

# PearlZero Miner — Pearl (PRL) NVIDIA GPU Miner

**珍珠币 PRL 挖矿软件 · 支持鱼池和 K 池 · 每卡开发费上限 0.5%**

PearlZero 1.5.7 使用 PearlHash INT7 V3，支持 NVIDIA RTX 20、30、40、50 系显卡，可选鱼池（F2Pool）或 K 池（Kryptex）。Windows 按编号选单卡，Linux、WSL2 和 HiveOS 支持 1 至 16 张兼容显卡混跑。CUDA 模块已内置，无需单独安装 CUDA Toolkit。

**第一次用鱼池？** 在钱包栏填鱼池挖矿账户名或子账户名，矿工名单独填。Windows 先双击 `4-self-test.cmd`，确认 `PASS` 后再用 `8-test-f2pool-ssl.cmd` 测试 SSL 或用 `6-test-f2pool.cmd` 测试 TCP。[查看 SHA-256](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/SHA256SUMS.txt) · [开发费规则](#开发费如何计算)

> **开发费上限为每张卡总计算量的 0.5%。** 每完成 199 个用户计算单位，最多分配 1 个给开发者。离线自检和跑分免费。选择鱼池挖矿时，开发费仍通过独立的 Kryptex TLS 会话处理。启动前需连通开发费矿池并通过验证。仅在有权使用的设备上运行，挖矿会增加耗电和发热。

## 选择矿池

| 用户矿池 | 用户名或钱包栏填写什么 | 连接方式 |
| --- | --- | --- |
| 鱼池 SSL 5520 | 挖矿账户名或子账户名，矿工名单独填写 | `stratum+ssl://nlb-isbz5jppxzbejb4z77.cn-chengdu.nlb.aliyuncsslb.com:5520` |
| [鱼池 TCP 5500](https://f2pool.zendesk.com/hc/zh-cn/articles/59248379419417) | 鱼池挖矿账户名或子账户名，矿工名单独填写。收款地址在鱼池后台设置 | `stratum+tcp://pearl.f2pool.com:5500`，明文 TCP |
| K 池 Kryptex | 自己的公开 PRL 地址或 K 池 ID | `stratum+ssl://prl.kryptex.network:8048`，TLS |

**鱼池 SSL 5520** 的地址由鱼池官方 Bot 提供。发布时实测两个节点的证书 SHA-256 均为 `55ee9ac584005c148210a463d9b1ad8dfbadcdf66b12c5e71fe6d6acf5d64eab`。此指纹来自连接实测，未获鱼池单独确认。该入口仅接受固定证书，校验失败会停止。若证书轮换，请核实新版后再连接。

使用鱼池 TCP 5500 时，挖矿账户名、矿工名和提交数据在网络中以明文传输。请使用可信网络，切勿输入登录密码、私钥或助记词。各入口之间不会自动切换。

## 下载和启动

| 平台 | 下载 | 鱼池 SSL 测试 → 持续运行 | 鱼池 TCP 测试 → 持续运行 | K 池测试 → 持续运行 |
| --- | --- | --- | --- | --- |
| Windows x64 | [ZIP](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/PearlZero-1.5.7-Windows-x64.zip) | `8-test-f2pool-ssl.cmd` → `7-start-f2pool-ssl.cmd` | `6-test-f2pool.cmd` → `5-start-f2pool.cmd` | `2-test-pool.cmd` → `1-start-mining.cmd` |
| Linux x86-64、WSL2 | [TAR.GZ](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/PearlZero-1.5.7-Linux-HiveOS-WSL-x64.tar.gz) · [ZIP](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/PearlZero-1.5.7-Linux-HiveOS-WSL-x64.zip) | `bash run.sh test --pool f2pool-ssl` → `bash run.sh mine --pool f2pool-ssl` | `bash run.sh test --pool f2pool` → `bash run.sh mine --pool f2pool` | `bash run.sh test` → `bash run.sh mine` |

GitHub 自动生成的 Source code 只包含仓库文档和模板。运行程序请下载上表中的安装包。升级时请完整解压到新目录，保留旧版以便回退。

## HiveOS 飞行表

| 矿池 | 快捷版，已预填 0.5% 开发费确认 | 手填版，需自行确认 |
| --- | --- | --- |
| 鱼池 SSL 5520 | [复制 SSL JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/v1.5.7/pearlzero-flight-f2pool-ssl-quick.json) | [SSL 手填版](pearlzero-flight-f2pool-ssl.json) |
| 鱼池 TCP 5500 | [复制鱼池 JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/v1.5.7/pearlzero-flight-f2pool-quick.json) | [鱼池手填版](pearlzero-flight-f2pool.json) |
| K 池 | [复制 K 池 JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/v1.5.7/pearlzero-flight-quick.json) | [K 池手填版](pearlzero-flight.json) |

在 **Flight Sheets → Import from Clipboard** 导入整份 JSON。鱼池用户在 PRL 钱包的地址栏填**挖矿账户名或子账户名**，矿工名由 HiveOS 自动传入。仅导入不会开挖。请先核对矿池和账户，阅读[收费和停机规则](HiveOS.md#5-收费和停机规则)，同意后再应用。建议先试一台矿机。

## 显卡要求

| 常见系列 | 计算能力 | 内置模式 |
| --- | --- | --- |
| RTX 20 系 | 7.5 | SM75 兼容模式 |
| RTX 30 系 | 8.6 | SM86 |
| RTX 40 系 | 8.9 | SM89 |
| RTX 50 系 | 12.0 | SM120 |

以驱动报告的计算能力为准。Windows 启动器一次选择一张卡，Linux 和 HiveOS 可同时运行 1 至 16 张兼容卡。例如两张 3060、两张 5060 Ti 和一张 5080 可以直接共用一个包。每张卡启动时都做 CPU/GPU 一致性自检，未通过会停止。自检通过只代表计算结果匹配，实际算力和能效请在相同频率和功耗下测试，尤其是 20 系兼容模式。

## v1.5.7 验证记录

Windows 版已在 **RTX 4070 Laptop** 上通过离线 CPU/GPU 一致性自检。鱼池 SSL 5520 与 TCP 5500 均已通过授权并收到 V3 任务，K 池独立开发费预检也已通过。Windows 和 Linux 启动参数、HiveOS 飞行表及模拟混卡配置已通过离线测试。尚未验证本版的实卡份额接收、HiveOS 实机面板、24 小时池端算力或结算。

![Windows 离线自检日志节选，RTX 4070 Laptop 通过 CPU/GPU 一致性检查](assets/self-test.svg)

[查看自检原始日志](docs/self-test-windows-1.5.7.txt) · [旧版显卡算力、功耗和能效对照](BENCHMARKS.md) · [提交你的实测数据](https://github.com/kaituojimo/PearlZero/issues/new?template=field-report.yml)

## 第一次运行

1. 核对下载包的 SHA-256 并解压到可写、可执行的目录。先做离线自检。
2. 根据上表选择对应的矿池测试。读完费率说明后，输入 `0.5%` 确认，再填写自己的收款信息。鱼池账户与矿工名分开填，示例为 `example01` 和 `rig01`。
3. `Pool authorized` 表示已登录。用户会话显示 `Share accepted` 才代表矿池接收了一份用户份额。带 `[dev fee]` 的记录单独统计。请在对应矿池后台核对矿工和有效算力。
4. 结束测试后再启动持续挖矿。按 **Ctrl+C** 停止终端进程。不要在同一张卡上同时运行测试和正式挖矿。

## Windows

需要 Windows PowerShell 5.1 和可用的 NVIDIA 驱动。

用 PowerShell 在下载目录运行以下命令，核对结果与发布页的校验清单。

```powershell
Get-FileHash -Algorithm SHA256 .\PearlZero-1.5.7-Windows-x64.zip
```

解压后双击对应脚本，或者在解压目录的 PowerShell 中执行。默认使用 GPU 0。要改用 GPU 1，在命令后加空格和编号，例如 `.\4-self-test.cmd 1`。

| 操作 | 命令 | 结束条件 |
| --- | --- | --- |
| 查看费率和公开收款地址 | `.\PearlZero.exe --fee-info` | 输出后退出，不联网 |
| 离线自检 | `.\4-self-test.cmd` | 检查输出中的 `PASS` |
| 离线跑分 | `.\3-benchmark.cmd` | 约 90 秒 |
| 鱼池 SSL 测试 | `.\8-test-f2pool-ssl.cmd` | 收到首个用户接收回执，或挖矿满 10 分钟 |
| 鱼池 SSL 持续挖矿 | `.\7-start-f2pool-ssl.cmd` | 手动停止或触发保护 |
| 鱼池 TCP 测试 | `.\6-test-f2pool.cmd` | 收到首个用户接收回执，或挖矿满 10 分钟 |
| 鱼池 TCP 持续挖矿 | `.\5-start-f2pool.cmd` | 手动停止或触发保护 |
| K 池测试 | `.\2-test-pool.cmd` | 收到首个用户接收回执，或挖矿满 10 分钟 |
| K 池持续挖矿 | `.\1-start-mining.cmd` | 手动停止或触发保护 |

**Windows 单卡命令**　以下命令会持续挖矿。确认同意 0.5% 开发费后，把 `example01` 和 `rig01` 换成自己的挖矿账户名和矿工名，在解压目录运行。仅需测试时，在末尾加 `--duration 10m --stop-after 1`。

```powershell
.\PearlZero.exe --mine --accept-dev-fee --pool stratum+ssl://nlb-isbz5jppxzbejb4z77.cn-chengdu.nlb.aliyuncsslb.com:5520 --wallet example01 --worker rig01 --gpu 0 --temp-limit 78
```

## Linux、HiveOS 和 WSL2

本节适用于终端手动运行。需要 Bash、glibc 和 Python 3.7 或更新版本。HiveOS 面板用户请看 [飞行表教程](HiveOS.md)。WSL2 需要在 Linux 环境中能访问 CUDA 和 NVIDIA 温度传感器。

```bash
sha256sum PearlZero-1.5.7-Linux-HiveOS-WSL-x64.tar.gz
# 与发布页校验清单一致后再解压
tar -xzf PearlZero-1.5.7-Linux-HiveOS-WSL-x64.tar.gz
cd PearlZero-1.5.7-Linux-HiveOS-WSL-x64
sha256sum -c SHA256SUMS.txt
chmod +x pearlzero run.sh
bash run.sh info
./pearlzero --fee-info
```

先运行 `bash run.sh self` 做离线自检。以下为鱼池 SSL 示例。如需明文 TCP，请把 `f2pool-ssl` 换成 `f2pool`。`rig01` 可替换为你自己的矿工名。测试最长挖矿 10 分钟，不会覆盖首次开发费计算窗口。测试完成并核对结果后，再单独运行第二条命令。

```bash
bash run.sh test --pool f2pool-ssl --worker rig01
bash run.sh mine --pool f2pool-ssl --worker rig01
```

省略 `--pool` 或使用 `--pool kryptex` 都选择 K 池。`--worker` 优先于 `PEARL_WORKER`，两者都未设置时默认 `pearlzero`。例如在 K 池设置矿工名和温度上限。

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

**每张卡的开发费上限为该卡总计算量的 0.5%。** ticket 是程序记录的计算单位，share 是满足矿池难度条件、可提交给矿池的份额。两者不能直接等同。实际接收份额和到账比例会波动。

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

默认 Kryptex 用户会话和开发费会话分别经该端口建立 TLS 连接，仍验证矿池域名。选择鱼池时，该设置仅作用于开发费会话，用户仍直连选定的鱼池 SSL 或 TCP 入口。指定的中转无法使用时不会回退到直连或明文。取消设置 `PEARL_TLS_RELAY` 后可恢复默认直连。

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 找不到支持的显卡 | 用 `nvidia-smi` 核对驱动和计算能力。使用本版完整压缩包并解压到新目录，不要混用旧版脚本 |
| 启动检查超时 | 检查网络、系统时间、证书信任和矿池端口。使用中转时确认它支持独立 TCP 透传 |
| 10 分钟测试结束后停止 | 测试模式有限时。请按上表选择对应矿池的持续运行命令 |
| 本地显示算力但暂时没有接收 | 确认用户矿池已授权、收到新任务，核对自己的地址和矿工名。短时间内零份额可能正常 |
| 温度不可读或达到停止值 | 先检查 `nvidia-smi`、驱动、散热和显卡负载，恢复正常后再手动运行 |

## 组件说明

请保留 [第三方声明](NOTICES.txt) 和 [purego 许可](LICENSE-purego.txt)。本版本使用项目源码编译的内置模块，无需另配第三方 CUDA 核心文件。

需要回退时，请使用 [v1.5.5 完整包](https://github.com/kaituojimo/PearlZero/releases/tag/v1.5.5) 和[对应版本说明](https://github.com/kaituojimo/PearlZero/blob/v1.5.5/README.md)。
