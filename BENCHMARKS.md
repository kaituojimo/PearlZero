[中文首页](README.md) · [English guide](README.en.md) · [CSV](docs/historical-results.csv) · [提交实测 / Report a run](https://github.com/kaituojimo/PearlZero/issues/new?template=field-report.yml)

# PearlZero 测试记录 / Test results

## 1.5.7 · 2026-12-22

| 检查 / Check | 结果 / Result | 验证范围 / Scope |
| --- | --- | --- |
| Windows x64 · RTX 4070 Laptop | **PASS** | 离线 CPU/GPU 一致性与证明校验 / Offline CPU and GPU match, proof checked |
| Linux x86-64 · RTX 5060 Ti | **PASS** | HiveOS 专用包离线自检，18 项适配器测试通过 / Packaged binary self-test and 18 offline adapter tests |
| F2Pool SSL · 5520 | **TLS 1.3 · V3** | 两个节点指纹一致，域名连接通过授权并收到任务 / Matching leaf on both nodes, login and job received via hostname |
| F2Pool TCP · 5500 | **V3** | 授权并收到任务 / Login and job received |
| Kryptex | **PASS** | 独立开发费连接预检 / Separate fee preflight |
| HiveOS | **Offline** | 六份模板、模拟混卡配置 / Six templates and simulated mixed GPUs |

[Windows 自检日志 / Windows self-test](docs/self-test-windows-1.5.7.txt) · [发布包校验清单 / Checksums](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/SHA256SUMS.txt)

本次实池检查只验证授权和任务接收，未提交份额。未测试真实 HiveOS 面板、长期有效算力或结算。

The pool checks stopped at job delivery. Share acceptance, the live HiveOS dashboard, sustained pool-side rates and payouts remain unverified.

## 1.5.6 · 2026-12-22

| 检查 / Check | 结果 / Result | 验证范围 / Scope |
| --- | --- | --- |
| Windows x64 · RTX 4070 Laptop | **PASS** | 离线 CPU/GPU 一致性 / Offline CPU and GPU results matched |
| F2Pool · PRL | **V3** | 直连授权并收到任务 / Authorized and received a V3 job over direct TCP |
| Kryptex | **PASS** | 独立开发费连接预检 / Separate developer session passed preflight |
| HiveOS | **Offline** | 模板解析和模拟混卡配置 / Flight sheets and simulated mixed GPUs |

[Windows 原始输出 / Windows test log](docs/self-test-windows-1.5.6.txt) · [发布包校验清单 / Checksums](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.6/SHA256SUMS.txt)

本次使用与公开安装包逐字节一致的 Windows 可执行文件运行 `.\PearlZero.exe --self-test --gpu 0`。连接测试没有提交份额。v1.5.6 的实卡算力、池端接收率和 HiveOS 面板数据仍待实测。

The Windows self-test used an executable identical to the one in the release ZIP. The connection checks submitted no shares. We have yet to verify v1.5.6 hashrates, pool acceptance or the live HiveOS dashboard.

## 历史短测 / Earlier builds

**下表均为旧版。** 每行是所列显卡的合计值。各次测试的显卡、频率和时间窗口不同。算力由本地矿工报告，功耗来自 GPU 传感器，未测整机插座功耗。能效为算力除以显卡功耗，单位为 TH/s/W。

**These measurements predate v1.5.6.** Each row gives totals for the listed GPUs. Hardware, clocks and sampling periods differed. Rates came from the miner and power from GPU sensors. Wall power and long-term pool hashrate were outside the measurements.

### Linux / HiveOS · 1.5.2 · 2026-12-19

| GPU 组合 / GPUs | 系统 / OS | 卡数 / Cards | TH/s | W | TH/s/W |
| --- | --- | ---: | ---: | ---: | ---: |
| RTX 5060 Ti 8 GB | Linux | 1 | 100.76 | 99.6 | 1.012 |
| RTX 5060 Ti 16 GB × 3 | Linux | 3 | 302.08 | 318.8 | 0.948 |
| RTX 2060 × 8 | HiveOS | 8 | 339.92 | 615.9 | 0.552 |
| RTX 3080 Ti, 4070 Ti SUPER, 3060 Ti, 5070 | HiveOS | 4 | 486.58 | 549.3 | 0.886 |
| RTX 2060 × 2, 2060 SUPER × 2, 2070 SUPER, 3060 Ti × 2 | HiveOS | 7 | 354.86 | 551.3 | 0.644 |

数据取自逐台升级验收时的短测。原记录没有为每台机器保留统一的持续时长。含 20 系显卡的两台使用了旧版外部 SM75 模块。1.5.6 改用内置兼容模块。

These are short acceptance runs with no common recorded duration. Both rigs with RTX 20-series cards used an older external SM75 module. The current release uses a built-in compatibility module.

### Windows · 1.5-F2Pool-4070M · 2026-12-21

| GPU | 时长 / Duration | TH/s | W | TH/s/W | 接收 / Accepted | 拒绝 / Rejected |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| RTX 4070 Laptop | 63.05 s | 36.227 | 24.94 | 1.452 | 1 | 0 |

此为单独的零开发费测试版，经中转接入鱼池。剔除启动时的首条读数后，20 个 GPU 功耗样本均值为 24.9425 W。能效按未舍入的均值计算。一次接收仅说明当次提交成功。

This separate zero-fee test build connected to F2Pool through a relay. The mean of 20 GPU power readings after excluding the startup reading was 24.9425 W. Efficiency uses that unrounded mean. One accepted share confirms only that submission.

## 如何复测 / Reproduce a run

1. 记录版本、显卡数量和显存、操作系统、驱动、频率和功耗限制。在同一台机器上对比时，保持这些条件一致。

   Record the build, GPU count and VRAM, OS, driver, clocks and power limit. Keep them fixed between runs.
2. 离线跑分和实池数据分开记录。建议连续测试 24 小时，同一时段记录本地和池端算力、接收数、拒绝数以及平均功耗。

   Separate offline benchmarks from live runs. For a pool comparison, aim for 24 hours and use matching windows for local rate, pool rate, accepted and rejected shares and average power.
3. [提交实测](https://github.com/kaituojimo/PearlZero/issues/new?template=field-report.yml)前，移除账户名、矿工名、钱包、IP 和凭据。

   [Report your results](https://github.com/kaituojimo/PearlZero/issues/new?template=field-report.yml) after removing account names, worker names, wallet addresses, IPs and credentials.
