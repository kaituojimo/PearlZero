# PearlZero Metal · Mac v0.3.0 · 鱼池 SSL 5520 与命令行配置

[下载 Apple Silicon 版 ZIP](https://github.com/kaituojimo/PearlZero/releases/download/mac-v0.3.0/PearlZero-Metal-0.3.0-macOS-arm64.zip) · [校验文件](https://github.com/kaituojimo/PearlZero/releases/download/mac-v0.3.0/PearlZero-Metal-0.3.0-macOS-arm64.zip.sha256) · [发布记录](https://github.com/kaituojimo/PearlZero/releases/tag/mac-v0.3.0) · [English](#english)

**鱼池快速启动**　自检通过后，在程序所在目录执行下面的命令。把 `YOUR_F2POOL_ACCOUNT` 换成你的鱼池挖矿账户名，`mac01` 换成自己的矿工名。按 **Control+C** 停止。

```sh
./pearlzero-metal --mine --pool f2pool-ssl --wallet YOUR_F2POOL_ACCOUNT --worker mac01
```

**已有配置的用户**　升级前先停止旧进程。将新版解压到新目录，复制自己原有的 `pool.local.json` 到该目录，执行 `chmod 600 pool.local.json` 后运行 `./pearlzero-metal --mine`。下表中的联网命令也可以附上完整的三项连接参数。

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
shasum -a 256 -c PearlZero-Metal-0.3.0-macOS-arm64.zip.sha256
```

```sh
unzip PearlZero-Metal-0.3.0-macOS-arm64.zip
cd PearlZero-Metal-0.3.0-macOS-arm64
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

## 用一条命令指定矿池与收款账户

在程序所在目录执行。把命令里的占位文字换成自己的信息。三项参数 `--pool`、`--wallet`、`--worker` 一起提供时，程序只使用这组参数，矿池口令默认为 `x`，不会读取或改写 `pool.local.json`。只提供其中一两项会报错。命令可能出现在终端历史记录和进程列表里。请勿输入登录密码、私钥或助记词。

### 鱼池 F2Pool 大陆 SSL 5520

`--wallet` 填**鱼池挖矿账户名或子账户名**，`--worker` 单独填矿工名。收款地址在鱼池后台绑定。参见[鱼池 PRL 教程](https://f2pool.zendesk.com/hc/zh-cn/articles/59248379419417)。

```sh
./pearlzero-metal --mine --pool f2pool-ssl --wallet YOUR_F2POOL_ACCOUNT --worker mac01
```

`f2pool-ssl` 等价于下面的完整地址。

```sh
./pearlzero-metal --mine --pool stratum+ssl://nlb-isbz5jppxzbejb4z77.cn-chengdu.nlb.aliyuncsslb.com:5520 --wallet YOUR_F2POOL_ACCOUNT --worker mac01
```

该地址由鱼池官方 Bot 提供。仅此入口使用随程序分发的固定证书，校验失败时停止连接。程序不会切换到明文连接。已在 M6 上完成 TLS 握手。以下 SHA-256 指纹来自连接实测，未获鱼池单独确认。

```text
55ee9ac584005c148210a463d9b1ad8dfbadcdf66b12c5e71fe6d6acf5d64eab
```

### K 池 Kryptex SSL 8048

`--wallet` 填自己的**公开 PRL 收款地址**。参见 [Kryptex PRL 教程](https://pool.kryptex.com/en/articles/how-to-mine-pearl-en)。

```sh
./pearlzero-metal --mine --pool stratum+ssl://prl.kryptex.network:8048 --wallet YOUR_PUBLIC_PRL_ADDRESS --worker mac01
```

两组命令都可以加 `--eco` 降低调度优先级。首次试挖可把 `--mine` 换成 `--test-pool`。看到 `F2Pool 5520 TLS verified` 说明证书校验通过，`Pool authorized` 表示登录成功，`Share accepted` 才表示矿池接收了一份提交。

## 沿用配置文件

省略上述三项参数时，程序从当前目录读取 `pool.local.json`。已有配置可直接运行 `./pearlzero-metal --mine`。初次使用可以选择其中一份示例。两种方式都保留现有文件。

```sh
# 鱼池
cp -n pool.f2pool.example.json pool.local.json
```

```sh
# K 池
cp -n pool.example.json pool.local.json
```

```sh
chmod 600 pool.local.json
nano pool.local.json
```

替换 `Wallet` 占位文字，按需修改 `Worker`。必须使用权限为 `0600` 的普通文件。请妥善保管此文件。要为矿池设置自定义矿工口令，可在配置文件中增加 `Password` 字段。

```sh
./pearlzero-metal --mine
```

持续模式不会在 10 分钟或第一份确认时停止。程序约每 30 秒报告本次连接的本地速率，每次接收或拒绝时显示累计 `accepted`、`rejected`、`reconnects`。断线后等待 5 秒重连，丢弃旧任务，保留本次运行的累计回执数。矿池长时间无响应可能触发单次连接重建。

按 **Control+C** 正常退出。连接认证失败、TLS 证书校验失败、矿池重定向、硬件计算异常或温度与内存压力保护可能导致停机。遇到错误先核对系统时间、配置、网络与散热，避免反复重启。仅在获准使用的设备上运行。

## v0.3.0 验证记录

Mac mini M6，12 核 GPU、16 GB 统一内存，macOS 27.0。

- 新版单 GPU `--eco` 离线复测用时 60.030 秒，完成 96,192,000 个 ticket，端到端 **20.16 TH/s**。计量方式为完成票数 × 12,582,912 MAC ÷ 实际秒数 ÷ 10¹²。
- 使用本机模拟矿池核对命令行和配置文件的登录参数。测试 `--mine --eco`，记录 3 份接收、1 份拒绝、1 次断线重连，按 Control+C 后正常退出。限时模式首份确认后退出。上述回执均由测试程序模拟。
- 本次未进行真实矿池长时间挖矿、收益或功耗验证。预览版的 [10 分钟离线测量](https://github.com/kaituojimo/PearlZero/blob/mac-preview-20261222/Mac.md) 仅供参考。

## English

**PearlZero Metal v0.3.0 supports F2Pool SSL 5520 and command-line pool settings.** Requires Apple Silicon and macOS 27.0 or later. Tested on an M6 Mac mini. The executable is ad hoc signed and has no Apple notarization. Verify the ZIP and run `./pearlzero-metal --self-test`. See [Apple's guidance](https://support.apple.com/en-us/102445).

Choose one command. Replace the placeholder with your F2Pool mining account or a public PRL payout address for Kryptex. Keep the worker name separate.

```sh
./pearlzero-metal --mine --pool f2pool-ssl --wallet YOUR_F2POOL_ACCOUNT --worker mac01
./pearlzero-metal --mine --pool stratum+ssl://prl.kryptex.network:8048 --wallet YOUR_PUBLIC_PRL_ADDRESS --worker mac01
```

The three flags must be used together. They bypass the local file and use the default worker password `x`. Command-line values can appear in shell history and process listings. Never enter a login password, private key or seed phrase.

To use a local file instead, copy `pool.f2pool.example.json` or `pool.example.json` to `pool.local.json` in the working directory. Set permissions with `chmod 600 pool.local.json`, edit the wallet and worker fields, then run `./pearlzero-metal --mine`. Keep the terminal open. Press Control+C to stop. Add `--eco` for lower scheduling priority. Replace `--mine` with `--test-pool` to stop after the first accepted share or ten minutes.

The F2Pool alias uses the exact pinned endpoint shown above. The certificate fingerprint was observed during testing. It has no independent confirmation from the pool. An unexpected certificate stops the connection. The M6 completed the 5520 TLS handshake and averaged 20.16 TH/s in a separate 60-second offline benchmark. Authorization, submissions and reconnects were tested with a simulated pool. No live mining or payout was verified. This Mac build has no developer-fee session.
