[返回首页](README.md) · [English setup guide](README.en.md#hiveos-flight-sheets) · [测试记录](BENCHMARKS.md)

# PearlZero 1.5.7 的 HiveOS 飞行表

使用 HiveOS 的 Custom 矿工挖 Pearl（PRL）。选择鱼池或 K 池的模板，先核对钱包栏的内容。六份模板都使用同一个 [1.5.7 专用包](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/pearlzero-1.5.7.tar.gz)，可对照 [SHA-256 清单](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/SHA256SUMS.txt) 校验。

| 矿池 | PRL 钱包地址栏 | 快捷版，已预填 0.5% 开发费确认 | 手填版 |
| --- | --- | --- | --- |
| 鱼池 SSL 5520 | 挖矿账户名或子账户名 | [复制 SSL JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/v1.5.7/pearlzero-flight-f2pool-ssl-quick.json) | [SSL 手填版](pearlzero-flight-f2pool-ssl.json) |
| 鱼池 TCP 5500 | 挖矿账户名或子账户名 | [复制鱼池 JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/v1.5.7/pearlzero-flight-f2pool-quick.json) | [鱼池手填版](pearlzero-flight-f2pool.json) |
| K 池 Kryptex | 公开 PRL 钱包地址或矿池 ID | [复制 K 池 JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/v1.5.7/pearlzero-flight-quick.json) | [K 池手填版](pearlzero-flight.json) |

**开发费上限为每张卡总计算量的 0.5%。** 仅导入不会启动挖矿。应用快捷版即表示同意[收费和停机规则](#5-收费和停机规则)。选择鱼池时仍需连通独立的 K 池开发费服务。请勿在任何字段里填写登录密码、私钥或助记词。

## 1. 准备工作

适用于 Linux x86-64 和 1 至 16 张兼容的 NVIDIA 显卡。需要 Bash、Python 3.7 或更新版本、可用的驱动和可读取的温度传感器。包内已集成 SM75、SM86、SM89 与 SM120 计算模块。20 系使用兼容模式。请先用 `nvidia-smi` 检查显卡和温度。

升级时先备份旧飞行表和矿工目录内的自有文件。请使用新版模板，旧版 HiveOS 适配器无法识别鱼池 SSL 5520 地址。建议先试一台，不要让多个矿工同时占用同一张显卡。

## 2. 导入飞行表

1. 在 **Wallets** 里新建一个 PRL 钱包。使用鱼池时，地址栏只填自己的挖矿账户名或子账户名，例如 `example01`。矿工名取自 HiveOS 的机器名，例如 `rig01`，不要拼到账号后面。收款地址按[鱼池官方教程](https://f2pool.zendesk.com/hc/zh-cn/articles/59248379419417)在鱼池后台绑定。
2. 复制上表中对应矿池的完整 JSON，在 **Flight Sheets → Import from Clipboard** 中粘贴并导入。选中上一步的 PRL 钱包。
3. 核对矿池、账户和费率。快捷版的 **Extra config arguments** 已填 `--accept-dev-fee=0.5`。手填版需在同意费率后自行填写该参数，留空或重复填写都无法启动。
4. 保存并应用到目标矿机。鱼池 SSL 5520 使用固定证书。若选择鱼池明文 TCP 5500，挖矿账户名、矿工名和提交数据在网络中可见。请使用可信网络。K 池使用 TLS，各入口不会自动互切。

## 3. 手动填写

没有剪贴板导入入口时，可以手动创建飞行表。新建时将 Pool 选为 **Configure in miner**，Miner 选为 **Custom**。专用安装包以小写 `pearlzero-1.5.7.tar.gz` 结尾，普通 Linux 包和 ZIP 不能用于此处。

| 字段 | 填写内容 |
| --- | --- |
| Coin | `PRL` |
| Wallet | 鱼池填挖矿账户名或子账户名，K 池填公开 PRL 地址或 ID |
| Pool | `Configure in miner` |
| Miner | `Custom` |
| Miner name | `pearlzero` |
| Installation URL | `https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/pearlzero-1.5.7.tar.gz` |
| Hash algorithm | `pearlhash` |
| Wallet and worker template | `%WAL%/%WORKER_NAME%` |
| Pool URL | 鱼池 SSL `stratum+ssl://nlb-isbz5jppxzbejb4z77.cn-chengdu.nlb.aliyuncsslb.com:5520`、鱼池 TCP `stratum+tcp://pearl.f2pool.com:5500` 或 K 池 `stratum+ssl://prl.kryptex.network:8048`，只填一条 |
| Pass | `x` |
| Extra config arguments | 同意开发费后填写 `--accept-dev-fee=0.5` |
| Flight Sheet Name | `PearlZero 1.5.7 PRL` |

矿工名使用 1 至 48 个英文字母、数字、点、下划线或短横线。鱼池账户栏支持 1 至 63 个英文字母、数字、下划线或短横线，首字符为字母或数字。保留 `%WAL%/%WORKER_NAME%` 中的斜杠。适配器只接受上表列出的三个入口。

鱼池 SSL 5520 仅信任固定证书。发布时实测 SHA-256 为 `55ee9ac584005c148210a463d9b1ad8dfbadcdf66b12c5e71fe6d6acf5d64eab`。证书变化时连接会停止，请核实更新，程序不会自动切换至 TCP。

## 4. 查看运行结果

本版已通过鱼池 SSL 与 TCP 授权和 V3 任务接收检查。实际 HiveOS 面板和实卡提交仍待验证。打开矿机控制台查看日志。用户会话出现 `Share accepted` 表示矿池已接收用户份额。`Pool authorized` 表示完成登录。带 `[dev fee]` 的日志属于独立开发费会话。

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

`--relay` 仅对 K 池连接生效。选择鱼池时，用户直连鱼池，只有开发费连接使用中转。中转服务器须为每条连接独立透传到 `prl.kryptex.network:8048`，保留原始 TLS 数据流。所有 K 池会话独立验证证书和账户，不能合并或修改收款地址。指定中转失败时不会回退到明文或绕开中转。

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
| 提示未确认费率 | 核对 Extra config arguments 中是否有且仅有一次 `--accept-dev-fee=0.5`。不同意时请勿应用飞行表 |
| 校验失败 | 检查专用包的 SHA-256，重新下载对应版本，不要混用旧版文件 |
| 安装时报矿工名错误 | 确认名称为小写 `pearlzero`，URL 末尾无查询参数，未使用普通 Linux 包 |
| 统计为 0 或未显示 | 检查首次授权、温度、监控端口冲突及驱动，确认没有其他程序占用同一张卡 |
| 授权超时 | 检查网络、系统时间、TLS 证书及目标端口。中转必须支持多条独立的 TCP 连接 |

矿工停止且已安装专用包时，可在 `/hive/miners/custom/pearlzero` 中运行 `python3 -I -B -X utf8 ./flight.py check` 核验程序版本、文件校验值并列出显卡。此命令不连接矿池、不挖矿。

参考 [HiveOS 自定义矿工接口](https://github.com/minershive/hiveos-linux/tree/master/hive/miners/custom) 和 [Kryptex 的 PRL 飞行表导入指引](https://pool.kryptex.com/prl?os=HiveOS)。
