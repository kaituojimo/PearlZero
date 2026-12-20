# PearlZero 1.5.4 的 HiveOS 飞行表

使用 HiveOS 的 Custom 矿工运行 Pearl（PRL），连接 Kryptex 的 PearlHash TLS 矿池。适用于 Linux x86-64 和 1 至 16 张兼容的 NVIDIA 显卡。需要 Bash、Python 3.7 或更高版本、可用的 NVIDIA 驱动和显卡温度传感器。

**开发费为每卡总计算量的 0.5% 上限。** 导入模板不会自动同意收费。请先阅读下方规则，再手动填写确认参数。模板没有预填收款账户。请只选自己的公开 PRL 钱包，不要输入私钥、助记词、交易所登录密码。

[复制飞行表 JSON](https://github.com/kaituojimo/PearlZero/blob/main/pearlzero-flight.json) · [查看纯文本 JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/main/pearlzero-flight.json) · [下载专用包](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/pearlzero-1.5.4.tar.gz) · [下载 SHA-256](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/pearlzero-1.5.4.tar.gz.sha256)

## 1. 首次使用先准备显卡模块

**专用包不附带第三方 CUDA 核心。** 每台机器只需按实际架构各准备一套。如果你有获准使用的匹配文件，请将它们放到矿机的 `/opt/pearlzero/modules/` 目录。该目录独立于 HiveOS 更新时会清理的安装目录。来源、版本和文件校验值见 [NOTICES.txt](NOTICES.txt)。

| 常见型号 | 计算能力 | 需要的文件 |
| --- | --- | --- |
| RTX 20 系 | 7.5 | `srb_c0-sm75-398.cubin` 和 `plan-sm75-398.cubin` |
| RTX 30 系 | 8.6 | `sm86.cubin` |
| RTX 40 系 | 8.9 | `sm89.cubin` |
| RTX 50 系 | 12.0 | `sm120.cubin` |

例如一台矿机有两张 3060、两张 5060 Ti 和一张 5080。先把已有的两个模块传到矿机，在这两个文件所在目录执行以下命令。其他机型请按表替换文件名。

```bash
nvidia-smi
sudo install -d -m 0755 /opt/pearlzero/modules
sudo install -m 0644 sm86.cubin sm120.cubin /opt/pearlzero/modules/
```

矿工会根据显卡型号查找所需文件，校验大小和 SHA-256 后复制到可执行程序旁。缺失、版本不符、校验失败或显卡不受支持时停止，不会从其他网站下载模块。请使用普通文件。

## 2. 导入飞行表

1. 在 HiveOS 农场的 **Wallets** 里添加 `PRL` 钱包，填写自己的公开收款地址。
2. 打开 [飞行表模板](https://github.com/kaituojimo/PearlZero/blob/main/pearlzero-flight.json)，用复制按钮复制整个 JSON。也可以打开 [Raw](https://raw.githubusercontent.com/kaituojimo/PearlZero/main/pearlzero-flight.json) 后全选复制。
3. 在 **Flight Sheets** 里选 **Import from Clipboard**，导入后选择刚刚添加的 PRL 钱包。
4. 打开 **Setup Miner Config**，核对下面的字段。若同意 0.5% 开发费，在 **Extra config arguments** 填写 `--accept-dev-fee=0.5`。这里的 0.5 表示百分之零点五，不带百分号。留空时不会开挖。
5. 保存并应用到目标矿机。建议先试一台。不要让其他矿工同时使用这些显卡。

## 3. 手动填写

没有剪贴板导入入口时，可以手动创建飞行表。新建时将 Pool 选为 **Configure in miner**，Miner 选为 **Custom**。专用安装包以小写 `pearlzero-1.5.4.tar.gz` 结尾，普通 Linux 包和 ZIP 不能用于此处。

| 字段 | 填写内容 |
| --- | --- |
| Coin | `PRL` |
| Wallet | 自己的 PRL 钱包 |
| Pool | `Configure in miner` |
| Miner | `Custom` |
| Miner name | `pearlzero` |
| Installation URL | `https://github.com/kaituojimo/PearlZero/releases/download/v1.5.4/pearlzero-1.5.4.tar.gz` |
| Hash algorithm | `pearlhash` |
| Wallet and worker template | `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` |
| Pass | `x` |
| Extra config arguments | 同意开发费后填写 `--accept-dev-fee=0.5` |
| Flight Sheet Name | `PearlZero 1.5.4 PRL` |

矿工名使用 1 至 48 个英文字母、数字、点、下划线或短横线。这个版本的飞行表只接受上面的 Kryptex TLS 端点，不接受其他矿池、明文连接、脚本命令或额外钱包参数。

## 4. 查看运行结果

打开矿机控制台查看日志。用户会话出现 `Share accepted` 表示矿池已接收用户份额。`Pool authorized` 表示完成登录。带 `[dev fee]` 的日志属于独立开发费会话。

面板回传总算力、每卡算力、温度、风扇、PCI 总线号、运行时间及用户接收和拒绝数。开发费份额不计入用户份额。启动检查完成前，统计接口尚未开放。若已启用外部看门狗，请为启动验证和显卡初始化预留超过 180 秒的时间。

用下面的命令在矿机本地核对费率、开发费公开收款地址和运行统计。`stats` 只在矿工运行时有实时数据。

```bash
cd /hive/miners/custom/pearlzero
./pearlzero --fee-info
python3 -I -B -X utf8 ./launcher.py stats
```

### 可选参数

以下参数可用空格分隔，和确认参数填在同一行。

| 参数 | 作用 |
| --- | --- |
| `--temp-limit=78` | 温度停止值，默认 78°C，可选 50 到 80°C |
| `--port=21550` | 本机只读统计端口，默认 21550，可选 1024 到 65535 |
| `--relay=relay.lan:18048` | 已获授权的透明 TCP 中转端口。默认直连 |

例如要将温度停止值设为 75°C，可以填写 `--accept-dev-fee=0.5 --temp-limit=75`。修改端口后查看本地统计请使用 `PEARL_PORT=新端口 python3 -I -B -X utf8 ./launcher.py stats`，把“新端口”换成实际数字。

中转服务器须为每条连接独立透传到 `prl.kryptex.network:8048`，保留原始 TLS 数据流。用户和开发费会话分别验证矿池证书和账户，不能合并或修改收款地址。指定中转失败时不会回退到明文或绕开中转。

## 5. 收费和停机规则

- 每卡每完成 199 个用户 ticket，最多可分配 1 个开发费 ticket，合计 200 个。开发费按计算量计。找到的份额和实际收益比例会波动。
- 开始挖矿前最多用 180 秒验证 [开发费公开账户](DEV_FEE_ADDRESS.txt)、TLS 连接及有效 V3 任务。验证期间不挖矿。超时停止。
- 累计约 33 分 10 秒用户挖矿后重新验证开发费连接，再分配最多 10 秒的开发费计算。额度不足时提前结束。零份额或明确拒绝不加时、不补扣。
- 每轮授权或提交失败、等待回执超时、显卡持续没有近期用户工作或达到温度停止值时，整个矿工会停止。普通用户矿池重连保留进程内的计时和计算量。
- 每次由 HiveOS 生成的配置只能启动一次。矿工退出后，系统仅重试启动脚本不会重新开挖。解决故障后重新应用飞行表。HiveOS 重启矿工、重启机器或外部看门狗重新生成配置时，可能再次启动。适配器不修改系统看门狗。

## 6. 常见问题

| 现象 | 排查方法 |
| --- | --- |
| `No pending start` | 查看更早的错误。排除故障后重新应用飞行表，不要循环手动执行 `h-run.sh` |
| 提示未确认费率 | 核对 Extra config arguments 是否已填写同意参数。不同意时保持空白 |
| `Missing` 或 `SHA-256 mismatch` | 核对上表和 [NOTICES.txt](NOTICES.txt)，检查模块路径、版本及校验值 |
| 安装时报矿工名错误 | 确认名称为小写 `pearlzero`，URL 末尾无查询参数，未使用普通 Linux 包 |
| 统计为 0 或未显示 | 检查首次授权、温度、监控端口冲突及驱动，确认没有其他程序占用同一张卡 |
| 授权超时 | 检查网络、系统时间、TLS 证书及目标端口。中转必须支持多条独立的 TCP 连接 |

矿工停止且已安装专用包时，可在 `/hive/miners/custom/pearlzero` 中运行 `python3 -I -B -X utf8 ./flight.py check` 检查并导入显卡模块。此命令不连接矿池、不挖矿。

参考 [HiveOS 自定义矿工接口](https://github.com/minershive/hiveos-linux/tree/master/hive/miners/custom) 和 [Kryptex 的 PRL 飞行表导入指引](https://pool.kryptex.com/prl?os=HiveOS)。
