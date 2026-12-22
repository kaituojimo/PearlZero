# PearlZero Metal · Mac v0.2.0 持续挖矿版

[下载 Apple Silicon 版 ZIP](https://github.com/kaituojimo/PearlZero/releases/download/mac-v0.2.0/PearlZero-Metal-0.2.0-macOS-arm64.zip) · [校验文件](https://github.com/kaituojimo/PearlZero/releases/download/mac-v0.2.0/PearlZero-Metal-0.2.0-macOS-arm64.zip.sha256) · [发布记录](https://github.com/kaituojimo/PearlZero/releases/tag/mac-v0.2.0) · [English](#english)

**已有配置的用户**　将新版解压到新目录，复制自己原有的 `pool.local.json` 到该目录，执行 `chmod 600 pool.local.json` 后运行 `./pearlzero-metal --mine`。程序从当前工作目录读取 `pool.local.json`。按 **Control+C** 停止。升级前请先停止同一台机器上的旧进程。

**首次使用**　先完成离线自检，再按下文配置矿池。持续挖矿必须显式传入 `--mine`，不加参数只显示帮助。程序在前台运行，不安装服务，也不设置开机启动。Mac 版未集成开发费会话。

| 用途 | 终端命令 | 何时结束 |
| --- | --- | --- |
| 持续挖矿 | `./pearlzero-metal --mine` | 手动停止或出现不可恢复错误 |
| 持续挖矿，降低进程调度优先级 | `./pearlzero-metal --eco --mine` | 同上，需保持终端运行 |
| 限时试挖 | `./pearlzero-metal --test-pool` | 首份确认或 10 分钟，以先到者为准 |
| 离线自检 | `./pearlzero-metal --self-test` | 检查结束 |
| 离线跑分 | `./pearlzero-metal --benchmark 60s` | 约 60 秒 |

## 适用设备

- Apple Silicon，arm64，程序最低系统版本为 macOS 27.0。请用 `sw_vers -productVersion` 和 `uname -m` 核对。
- 已实测 Mac mini M6，12 核 GPU、16 GB 统一内存、macOS 27.0。其他型号的 Metal 功能支持和性能需要实机确认。Intel Mac 不适用。
- 二进制使用本地 ad hoc 签名，未使用 Developer ID 签名，未经 Apple 公证。下载后 macOS 可能阻止启动。先核对来源与 SHA-256，并参阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)。请保留系统安全设置。

## 第一次运行

将 ZIP 和同名 `.zip.sha256` 文件保存在“下载”目录。在终端执行以下命令。若浏览器自动解压，请先保留 ZIP 原件用于校验。确认第一条校验显示 `OK` 后再解压到新目录。

```sh
cd ~/Downloads
shasum -a 256 -c PearlZero-Metal-0.2.0-macOS-arm64.zip.sha256
```

```sh
unzip PearlZero-Metal-0.2.0-macOS-arm64.zip
cd PearlZero-Metal-0.2.0-macOS-arm64
shasum -a 256 -c SHA256SUMS.txt
./pearlzero-metal --self-test
```

自检会检查固定向量、随机样本、分批边界和证明编码。看到各项 `PASS` 且程序正常退出后，即可跑分。无需安装 Go、Xcode 或 CUDA。

```sh
./pearlzero-metal --benchmark 60s
```

读取最后一行的 `total`，它包括任务准备、计算、传输和验证耗时。只看 `kernel` 会漏掉一部分开销。以下命令可以运行 10 分钟的后台优先级离线测试。

```sh
./pearlzero-metal --eco --benchmark 600s
```

`--eco` 仅调整本进程的调度优先级。GPU 仍可能接近满载。请在有权使用的设备上测试，留意发热和电量。

## 配置矿池

以下采用 [Kryptex PRL 的 TLS 入口](https://pool.kryptex.com/en/articles/how-to-mine-pearl-en)。在解压目录复制模板并编辑自己的配置。已有配置时保留原文件。

```sh
cp -n pool.example.json pool.local.json
chmod 600 pool.local.json
nano pool.local.json
```

将 `Wallet` 的占位文字换成自己的公开 PRL 收款地址，`Worker` 填一个便于识别的矿工名。保存退出。请使用本机普通文件，权限必须是 `0600`。切勿填写登录密码、私钥或助记词，也不要分享 `pool.local.json`。

先试挖，确认配置正确后再启动持续模式。以下两条命令分开运行。

```sh
./pearlzero-metal --test-pool
```

`Pool authorized` 表示登录成功，`Share accepted` 表示矿池确认接收了一份提交。试挖超时未收到回执时，请先检查是否有 V3 任务和本地算力。单次试挖未出份额不能用来判断长期表现。

```sh
./pearlzero-metal --mine
```

持续模式不会在 10 分钟或第一份确认时停止。程序约每 30 秒报告本次连接的本地速率，每次接收或拒绝时显示累计 `accepted`、`rejected`、`reconnects`。断线后等待 5 秒重连，丢弃旧任务，保留本次运行的累计回执数。矿池长时间无响应可能触发单次连接重建。

按 **Control+C** 正常退出。连接认证失败、TLS 证书校验失败、矿池重定向、硬件计算异常或温度与内存压力保护可能导致停机。遇到错误先核对系统时间、配置、网络与散热，避免反复重启。仅在获准使用的设备上运行。

本版未移植 NVIDIA 版的鱼池 SSL 5520 固定证书配置。请勿套用 Windows 或 Linux 的启动参数。

## v0.2.0 验证记录

Mac mini M6，12 核 GPU、16 GB 统一内存，macOS 27.0。

- 新版单 GPU `--eco` 离线复测用时 60.049 秒，完成 96,192,000 个 ticket，端到端 **20.16 TH/s**。计量方式为完成票数 × 12,582,912 MAC ÷ 实际秒数 ÷ 10¹²。
- 使用本机模拟矿池测试 `--mine --eco`，记录 3 份接收、1 份拒绝、1 次断线重连，按 Control+C 后正常退出。限时模式首份确认后退出。上述回执均由测试程序模拟。
- 本次未进行真实矿池长时间挖矿、收益或功耗验证。前一版的 [10 分钟离线测量](https://github.com/kaituojimo/PearlZero/blob/mac-preview-20261222/Mac.md) 仅供参考。

## English

**PearlZero Metal v0.2.0 adds continuous foreground mining.** Requires an Apple Silicon Mac running macOS 27.0 or later. Tested on an M6 Mac mini. The executable is ad hoc signed and has no Apple notarization. Verify the ZIP and its contents before use. See [Apple's guidance](https://support.apple.com/en-us/102445).

Run `./pearlzero-metal --self-test`. Copy `pool.example.json` to `pool.local.json`, set permissions with `chmod 600 pool.local.json`, then enter your public PRL address and worker name. Keep this file private. Never enter a login password, private key or seed phrase.

Run `./pearlzero-metal --mine` or `./pearlzero-metal --eco --mine` in that directory. Keep the terminal open. Press Control+C to stop. Routine disconnects trigger a retry after five seconds. Authorization errors, certificate failures and thermal pressure can stop the miner. The optional `--test-pool` mode still stops after one accepted share or ten minutes.

The M6 averaged 20.16 TH/s over a 60-second offline benchmark. Share handling and reconnects were tested with a local simulated pool. Live pool performance and payouts are unverified. No developer-fee session or F2Pool 5520 pin is included in this Mac build.
