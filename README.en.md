[![PearlZero Miner — NVIDIA GPU Miner for Pearl (PRL)](assets/pearlzero.png)](https://github.com/kaituojimo/PearlZero/releases/tag/v1.5.7)

[简体中文](README.md) · **English** · [Download v1.5.7](https://github.com/kaituojimo/PearlZero/releases/tag/v1.5.7) · [HiveOS](#hiveos-flight-sheets) · [Test results](BENCHMARKS.md) · [Report a run](https://github.com/kaituojimo/PearlZero/issues/new?template=field-report.yml)

> **On a Mac?** [Get PearlZero Metal v0.2.0](https://github.com/kaituojimo/PearlZero/releases/tag/mac-v0.2.0) · [Setup and test results](Mac.md#english). Run `--mine` for continuous foreground mining with automatic reconnects. The M6 Mac mini averaged **20.16 TH/s** over 60 seconds offline. Requires Apple Silicon and macOS 27.0+. The NVIDIA instructions and fee terms below apply only to the NVIDIA release.

# PearlZero Miner for Pearl (PRL)

Run PearlHash INT7 V3 on NVIDIA RTX 20, 30, 40 and 50 series GPUs. Choose F2Pool or Kryptex. The Windows launcher selects one GPU per session. Linux, WSL2 and HiveOS can run 1–16 compatible cards together, including mixed models.

**Developer fee capped at 0.5% of completed work per GPU.** Offline tests and benchmarks are free. All profiles require a separate connection to Kryptex over TLS for developer fee verification. Read the [fee and shutdown rules](#developer-fee-and-shutdown-rules) before starting. Use only authorized hardware. Mining consumes electricity and produces heat.

## Pick a download

| Platform | Download | First step |
| --- | --- | --- |
| Windows x64 | [Windows ZIP](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/PearlZero-1.5.7-Windows-x64.zip) | Extract and run `4-self-test.cmd` |
| Linux x86-64 or WSL2 | [TAR.GZ](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/PearlZero-1.5.7-Linux-HiveOS-WSL-x64.tar.gz) · [ZIP](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/PearlZero-1.5.7-Linux-HiveOS-WSL-x64.zip) | Extract and run `bash run.sh self` |
| HiveOS panel | [Flight sheets](#hiveos-flight-sheets) | Pick a pool and check the wallet field before applying |

Verify the archive against the [SHA-256 manifest](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/SHA256SUMS.txt). GitHub’s automatic source archives contain documentation and templates. Executables are in the release assets above. Extract updates into a fresh directory.

Install a compatible NVIDIA driver. SM75, SM86, SM89 and SM120 modules are built in. No CUDA Toolkit or separate kernel download is required. The driver-reported compute capability determines support. RTX 20-series cards run in compatibility mode.

## Choose a pool

| Pool | Account or wallet field | Transport |
| --- | --- | --- |
| F2Pool SSL 5520 | Enter the mining account or subaccount and worker separately. | `stratum+ssl://nlb-isbz5jppxzbejb4z77.cn-chengdu.nlb.aliyuncsslb.com:5520` |
| [F2Pool TCP 5500](https://f2pool.zendesk.com/hc/zh-cn/articles/59248379419417) | Mining account or subaccount only. Set the worker separately and configure payouts at F2Pool. | `stratum+tcp://pearl.f2pool.com:5500` |
| Kryptex | Your public PRL address or Kryptex ID | `stratum+ssl://prl.kryptex.network:8048` |

**F2Pool SSL 5520** pins the leaf certificate for the exact endpoint above. The address came from the F2Pool bot. Both nodes presented SHA-256 `55ee9ac584005c148210a463d9b1ad8dfbadcdf66b12c5e71fe6d6acf5d64eab` during testing. F2Pool has not independently confirmed this fingerprint. If the certificate changes, the client stops without falling back to TCP. Check for a verified update.

**F2Pool 5500 uses plaintext TCP.** Use a trusted network. Account names, worker names and submissions are visible on the network. Never enter a login password, private key, recovery phrase or the developer payout address. The launchers keep the selected user pool on reconnect.

## Windows

Use Windows PowerShell 5.1 and a writable folder. To verify the ZIP, run `Get-FileHash -Algorithm SHA256 .\PearlZero-1.5.7-Windows-x64.zip` in the download directory and compare the result with the manifest.

| Task | F2Pool SSL | F2Pool TCP | Kryptex |
| --- | --- | --- | --- |
| Test the pool | `8-test-f2pool-ssl.cmd` | `6-test-f2pool.cmd` | `2-test-pool.cmd` |
| Start continuous mining | `7-start-f2pool-ssl.cmd` | `5-start-f2pool.cmd` | `1-start-mining.cmd` |

1. Run `4-self-test.cmd`. Look for `PASS`. The optional `3-benchmark.cmd` runs offline for about 90 seconds. The default is GPU 0. To pick GPU 1, run `.\4-self-test.cmd 1`.
2. Run the matching pool test. Read the fee notice and type `0.5%` if you agree. Enter your account. F2Pool prompts separately for a worker name.
3. Testing stops after one accepted user share or ten minutes of mining. Look for `Share accepted` in the user session. `Pool authorized` confirms login only. Developer activity is marked `[dev fee]`.
4. Once the test exits, start the matching mining script. Press **Ctrl+C** to stop. Avoid running two sessions on the same card.

## Linux and WSL2

You need Bash, glibc, Python 3.7 or later, a compatible NVIDIA driver and readable temperature sensors. WSL2 needs working CUDA access. Start in the directory containing the downloaded archive.

```bash
sha256sum PearlZero-1.5.7-Linux-HiveOS-WSL-x64.tar.gz
# Compare the digest with the release manifest before extracting.
tar -xzf PearlZero-1.5.7-Linux-HiveOS-WSL-x64.tar.gz
cd PearlZero-1.5.7-Linux-HiveOS-WSL-x64
sha256sum -c SHA256SUMS.txt
chmod +x pearlzero run.sh
bash run.sh info
bash run.sh self
```

The Linux launcher uses Chinese prompts. Type `0.5%` if you agree to the fee, then enter the correct account or payout address for your pool. Leave the account blank to cancel. Replace `rig01` with your own worker name.

| Task | F2Pool SSL | F2Pool TCP | Kryptex |
| --- | --- | --- | --- |
| Test for up to 10 minutes | `bash run.sh test --pool f2pool-ssl --worker rig01` | `bash run.sh test --pool f2pool --worker rig01` | `bash run.sh test` |
| Continuous mining | `bash run.sh mine --pool f2pool-ssl --worker rig01` | `bash run.sh mine --pool f2pool --worker rig01` | `bash run.sh mine` |

Run one command at a time. A test ends before the first fee window. Kryptex is the default. The `--worker` option takes precedence over `PEARL_WORKER`. The default worker is `pearlzero`.

- `bash run.sh bench 0` benchmarks GPU 0 offline. `bash run.sh self 0` checks only that card.
- `bash run.sh stats` in another terminal shows GPU rates, shares and fee counters. `bash run.sh sample` samples telemetry for about a minute.
- The default thermal cutoff is 78°C. Set `PEARL_TEMP_LIMIT` to a value from 50 to 80. The monitor listens on `127.0.0.1:21550`. Use the same `PEARL_PORT` for mining and stats if you change it.

## HiveOS flight sheets

| Pool | Quick template with 0.5% fee consent prefilled | Manual consent |
| --- | --- | --- |
| F2Pool SSL 5520 | [Copy JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/v1.5.7/pearlzero-flight-f2pool-ssl-quick.json) | [Manual JSON](pearlzero-flight-f2pool-ssl.json) |
| F2Pool TCP 5500 | [Copy JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/v1.5.7/pearlzero-flight-f2pool-quick.json) | [Manual JSON](pearlzero-flight-f2pool.json) |
| Kryptex | [Copy JSON](https://raw.githubusercontent.com/kaituojimo/PearlZero/v1.5.7/pearlzero-flight-quick.json) | [Manual JSON](pearlzero-flight.json) |

1. Create a PRL wallet entry. **For F2Pool, put the mining account or subaccount in the address field.** HiveOS supplies the worker name. For Kryptex, use your public PRL address or pool ID.
2. Copy the full JSON. In **Flight Sheets → Import from Clipboard**, paste it and select the matching wallet. Importing alone does not start mining.
3. Review **Setup Miner Config**. Keep `%WAL%/%WORKER_NAME%` with the slash, algorithm `pearlhash`, password placeholder `x` and miner name `pearlzero`. Use **Custom** and **Configure in miner** for manual setup. Use the [dedicated installer](https://github.com/kaituojimo/PearlZero/releases/download/v1.5.7/pearlzero-1.5.7.tar.gz).
4. Quick templates already contain `--accept-dev-fee=0.5`. Manual templates require that you add it exactly once under **Extra config arguments** if you agree. Applying a quick template confirms your agreement. Start with one rig.
5. Check the user session for `Share accepted` and check the worker on the pool dashboard. The adapter consumes its start request once. After a failure, resolve the cause and reapply the sheet.

Optional arguments include `--port=21550`, `--temp-limit=78` and `--relay=relay.lan:18048`. Use 1–48 letters, digits, dots, underscores or hyphens for the worker. F2Pool account names accept 1–63 letters, digits, underscores or hyphens, starting with a letter or digit.

## Developer fee and shutdown rules

- The miner counts units of work called tickets. For every 199 completed user tickets on a GPU, at most one developer ticket can run on that GPU. Actual share counts and payouts vary.
- Before mining starts, the client allows up to 180 seconds to verify the developer pool certificate, account authorization and a valid V3 job. No mining or submission occurs during preflight. Failure stops startup.
- After about 33 minutes and 10 seconds of active user mining, the client rechecks the fee connection while user work continues. The window lasts at most 10 seconds. Each GPU stops fee work when its allowance runs out. Unused allowance expires. Zero shares and rejected shares do not extend the window.
- A developer connection, authorization or submission failure, a missing acknowledgement, loss of user connectivity during fee work or persistent lack of fresh user work stops mining. Ordinary user reconnects outside the window preserve progress in the same process. External watchdogs may restart the miner.
- View the [public fee address](DEV_FEE_ADDRESS.txt) or run `.\PearlZero.exe --fee-info` on Windows or `./pearlzero --fee-info` on Linux. The address is compiled into the executable. The fee worker is `pearlzero-dev` and uses `stratum+ssl://prl.kryptex.network:8048` independently of your pool login.
- An optional `PEARL_TLS_RELAY=host:port` forwards Kryptex connections with certificate verification. With F2Pool selected, only the developer session uses this relay. User traffic goes directly to the selected F2Pool endpoint.

## Verification and support

The Windows release passed an offline CPU/GPU consistency test on an RTX 4070 Laptop. F2Pool SSL and TCP authorization and V3 job delivery passed, as did the separate Kryptex fee preflight. Live share acceptance, sustained pool-side hashrate and the live HiveOS dashboard remain unverified for v1.5.7.

![Selected lines from the Windows offline self-test](assets/self-test.svg)

[Original log](docs/self-test-windows-1.5.7.txt) · [Historical results and method](BENCHMARKS.md) · [Report a run](https://github.com/kaituojimo/PearlZero/issues/new?template=field-report.yml)

If startup times out, check the clock, TLS trust store and connectivity to both required endpoints. For a missing GPU or unreadable temperature, check `nvidia-smi` and your driver. After a thermal shutdown, check cooling before starting again.

Keep the [third-party notices](NOTICES.txt) and [purego license](LICENSE-purego.txt) with the distribution. [Previous release](https://github.com/kaituojimo/PearlZero/releases/tag/v1.5.5).
