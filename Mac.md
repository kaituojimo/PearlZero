# PearlZero Metal · Mac 预览版

[下载 Apple Silicon 版 ZIP](https://github.com/kaituojimo/PearlZero/releases/download/mac-preview-20261222/PearlZero-Metal-macOS-arm64-20261222.zip) · [校验文件](https://github.com/kaituojimo/PearlZero/releases/download/mac-preview-20261222/PearlZero-Metal-macOS-arm64-20261222.zip.sha256) · [发布记录](https://github.com/kaituojimo/PearlZero/releases/tag/mac-preview-20261222) · [English](#english)

在 Mac 上用 Metal 运行 Pearl（PRL）V3 自检、离线跑分和限时矿池测试。程序在终端前台工作，按 **Control+C** 停止。离线模式无需矿池账户。这个独立预览版不含持续挖矿模式，也未集成 NVIDIA 版的开发费会话。

## 适用设备

- Apple Silicon，arm64，程序最低系统版本为 macOS 27.0。请用 `sw_vers -productVersion` 和 `uname -m` 核对。
- 已实测 Mac mini M6，12 核 GPU、16 GB 统一内存、macOS 27.0。其他型号的 Metal 功能支持和性能需要实机确认。Intel Mac 不适用。
- 二进制使用本地 ad hoc 签名，未使用 Developer ID 签名，未经 Apple 公证。下载后 macOS 可能阻止启动。先核对来源与 SHA-256，并参阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)。请保留系统安全设置。

## 第一次运行

将 ZIP 和同名 `.zip.sha256` 文件保存在“下载”目录。在终端执行以下命令。若浏览器自动解压，请先保留 ZIP 原件用于校验。确认第一条校验显示 `OK` 后再解压到新目录。

```sh
cd ~/Downloads
shasum -a 256 -c PearlZero-Metal-macOS-arm64-20261222.zip.sha256
```

```sh
unzip PearlZero-Metal-macOS-arm64-20261222.zip
cd PearlZero-Metal-macOS-arm64-20261222
shasum -a 256 -c SHA256SUMS.txt
./pearlzero-metal --self-test
```

自检会检查固定向量、随机样本、分批边界和证明编码。看到各项 `PASS` 且程序正常退出后，即可跑分。无需安装 Go、Xcode 或 CUDA。

```sh
./pearlzero-metal --benchmark 60s
```

读取最后一行的 `total`，它包括任务准备、计算、传输和验证耗时。只看 `kernel` 会漏掉一部分开销。以下命令可复测 10 分钟的后台优先级成绩。

```sh
./pearlzero-metal --eco --benchmark 600s
```

`--eco` 仅调整本进程的调度优先级。GPU 仍可能接近满载。请在有权使用的设备上测试，留意发热和电量。

## M6 实测

2026 年 12 月 22 日，Mac mini M6 单 GPU，`--eco`，离线任务。用本次完成的 958,502,400 个 ticket 和 600.032 秒计算端到端速率。

| 指标 | 结果 | 测量口径 |
| --- | ---: | --- |
| 端到端算力 | **20.100 TH/s** | 完成票数 × 12,582,912 MAC ÷ 实际秒数 ÷ 10¹² |
| GPU 平均功率 | 23.43 W | IOReport，按采样间隔加权 |
| 整机平均功率 | 37.36 W | SMC PSTR 传感器，含当时其他应用负载 |
| GPU 平均利用率 | 99.6% | IOReport，按采样间隔加权 |

功耗与利用率均剔除开头约 10 秒，每项保留 590 个样本。整机读数未用插座功率计复核。离线成绩不代表矿池有效算力或收益。短时间交替对照中，全速和后台模式的功耗差异很小，尚不能证明 `--eco` 可持续省电。

## 连接矿池做一次测试

当前只提供 `--test-pool`。**收到第一份有效接收回执或达到 10 分钟时自动结束，以先到者为准。** 当前打包版本完成了离线验证，未用本次发行包实测真实份额接收或结算。

以下采用 [Kryptex PRL 的 TLS 入口](https://pool.kryptex.com/en/articles/how-to-mine-pearl-en)。在解压目录复制模板并编辑自己的配置。已有配置时保留原文件。

```sh
cp -n pool.example.json pool.local.json
chmod 600 pool.local.json
nano pool.local.json
```

将 `Wallet` 的占位文字换成自己的公开 PRL 收款地址，`Worker` 填一个便于识别的矿工名。保存退出。请使用本机普通文件，权限必须是 `0600`。切勿填写登录密码、私钥或助记词，也不要分享 `pool.local.json`。

```sh
./pearlzero-metal --test-pool
```

`Pool authorized` 表示登录成功，`Confirmed acceptance` 表示收到接收回执。超时没有回执就不能确认提交成功。Mac 版没有移植 NVIDIA 版的鱼池 SSL 5520 固定证书配置，请勿套用 Windows 或 Linux 的启动命令。

## English

This Apple Silicon **command-line preview** runs Pearl V3 self-tests, offline benchmarks and a bounded pool test. It requires macOS 27.0 or later and compatible Metal hardware. Tested on a Mac mini with an M6, 12 GPU cores and 16 GB of unified memory. Other chips are unverified. The executable has an ad hoc signature and no Apple notarization. Review [Apple's guidance](https://support.apple.com/en-us/102445) and verify both checksums before running.

Start with `./pearlzero-metal --self-test`, then run `./pearlzero-metal --benchmark 60s`. The M6 reached **20.100 TH/s** locally over 600 seconds with `--eco`. Steady-state sensor readings averaged 23.43 W for the GPU and 37.36 W for the system. No wall meter was used. Background scheduling does not guarantee power savings.

For an optional pool test, copy `pool.example.json` to `pool.local.json`, set permissions to `0600`, then fill in your public PRL address and worker name. Never use private keys or seed phrases. Run `./pearlzero-metal --test-pool`. It stops at the first confirmed share or after ten minutes. This preview has no continuous mining mode, developer-fee session or pinned F2Pool 5520 profile. Live share acceptance and payouts have not been verified for this build.
