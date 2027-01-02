# krminer-keryx

KRminer for Keryx (KRX) on NVIDIA GPUs. Linux x86_64, HiveOS and Windows 10 or 11 x64. Free: no dev fee.

Keryx mining is Proof of Model: every GPU keeps an LLM in its memory, walks the model's weights for each nonce
and answers the inference requests of its pool. That needs an inference engine, CUDA libraries and model files
of several GB, so Keryx has this miner of its own; [KRminer](https://github.com/kr-miner/krminer) mines
Quantus, Pearl, Parano1d and Tenrai.

## Download

Every version is on the [releases page](https://github.com/kr-miner/krminer-keryx/releases), each archive
about 0.8 GB (the miner, its llama.cpp inference engine and NVIDIA cuBLAS):

| File | For |
|---|---|
| `krminer-keryx-<version>.tar.gz` | Linux x86_64 (glibc 2.28 or newer) and HiveOS |
| `krminer-keryx-<version>-win64.zip` | Windows 10 or 11 x64 |
| `SHA256SUMS` | The SHA-256 of both archives |

Requirements: an NVIDIA GPU with 8 GB of memory or more, NVIDIA driver 580 or newer, and disk space for the
model of each GPU (see [Models](#models)). Windows also needs the Microsoft Visual C++ Redistributable
(x64, 2015 or later).

## Quick start

**Linux**

1. Extract `krminer-keryx-<version>.tar.gz` and keep its files together: the miner loads `libkeryx-llama.so`
   and the CUDA libraries from its own folder. The executable includes the protected PoM kernel.
2. Set ADDRESS and WORKER (and the pool, for another than the one it names) in `start_keryx.sh` and run it,
   or run `./krminer-keryx -o stratum+ssl://POOL:PORT -u keryx:ADDRESS.WORKER`.

**HiveOS** (flight sheet, miner `Custom`)

| Field | Value |
|---|---|
| Installation URL | `https://github.com/kr-miner/krminer-keryx/releases/download/<version>/krminer-keryx-<version>.tar.gz` |
| Hash algorithm | `keryxhash` |
| Wallet and worker template | `keryx:ADDRESS.%WORKER_NAME%` |
| Pool URL | `stratum+ssl://POOL:PORT` (TLS), or `POOL:PORT` for a pool without TLS |
| Pass | `x` |
| Extra config arguments | [options](#options), for example `--tier light` or `--models-dir /path/with/room` |

**Windows**

1. Unzip `krminer-keryx-<version>-win64.zip` and keep its files together. The miner loads `keryx-llama.dll`,
   `cublas64_12.dll` and `cublasLt64_12.dll` from its own folder.
2. Set ADDRESS and WORKER (and the pool, for another than the one it names) in `start_keryx.bat` and run it,
   or run `krminer-keryx.exe -o stratum+ssl://POOL:PORT -u keryx:ADDRESS.WORKER`.

On the first start each GPU's model is downloaded into `models` next to the miner and verified; mining starts
once it is ready.

## Pools

The miner speaks stratum to a pool, over TLS (`-o stratum+ssl://POOL:PORT`) or plain TCP
(`-o stratum+tcp://POOL:PORT`). The start scripts name Cryo Pool, `stratum+ssl://krx.cryo-pool.com:5555`,
which takes this miner. A pool that admits miners by name may refuse the login; the miner then prints the
pool's reason and tries again.

A TLS pool's certificate is checked. One that does not pass (a self-signed certificate) gets a warning and is
used unchecked; `--no-strict-ssl` skips the check.

## Mining at your own node

With `-o grpc://HOST:PORT` the miner mines at a keryxd node with no pool, `-o grpc://127.0.0.1:22110` for a
node on the same machine. Every block pays the address of `-u`. Keep the node on the same machine or network:
the miner follows its chain block by block.

The chain asks every miner for an escrow key that the wallet of the payout address has authorised:

1. Start the miner once, `krminer-keryx -o grpc://127.0.0.1:22110 -u keryx:ADDRESS.WORKER`. It makes its
   escrow key, prints it and stops.
2. Sign for that key with the wallet of ADDRESS: "Authorise a miner" in the wallet, or
   `keryx-cli delegate-escrow <key> <address>`. The wallet gives a cert of 128 hex characters.
3. Start the miner again with `--escrow-cert <cert>`. The cert is kept; later starts need neither step.

The key, the cert and the miner's journals are in the folder `node` next to the miner (`--node-dir` names
another). Keep that folder: a fifth of each block's reward is held in escrow for about 22 hours, and the key
claims it, which the miner does by itself while it runs. The miner also answers the AI requests the chain
sends to its key. A request left unanswered costs part of that escrow: see
[Stopping without missing an AI request](#stopping-without-missing-an-ai-request).

## Stopping without missing an AI request

The chain sends AI requests to the escrow key that mined a block, for five minutes after that key's last block
of a model tier, and a request nobody answers costs the key part of its escrow. A miner that is simply
stopped can leave such a request unanswered. At a node of your own the key is the miner's. At a pool the key
is the pool's, and it matters when the rig is the pool's only one of its tier.

To stop without that, put an empty file named `drain` next to the miner while it runs:

| System | Command |
|---|---|
| Linux | `touch drain` in the miner's folder |
| HiveOS | `touch /hive/miners/custom/krminer-keryx/drain` |
| Windows | `type nul > drain` in a Command Prompt in the miner's folder (the name has no extension) |

Within a few seconds the miner stops mining, stays connected and keeps answering; its log says
`Drain file found`. Five and a half minutes later no request comes for it any more: the miner removes the
file and exits by itself (`Drain over`). It stays longer only while a request or its audit is under way,
until five minutes have passed without any. Removing the file before that resumes mining.

The file is gone when the miner exits, so the next start mines again. The miner exits with code 0, and
what started it decides whether it comes back:

| Started by | After a drain |
|---|---|
| HiveOS | Stays off: the package stops the miner as `miner stop` does. Start it from Hive to mine again. With other miners in the flight sheet it waits in its screen instead; restart the miners in Hive |
| A service that restarts on failure (systemd `Restart=on-failure`, Docker `on-failure`) | Stays off |
| Anything that restarts it whatever the exit code (systemd `Restart=always`, a loop in a script) | Starts and mines again: stop it there first if the rig is to stay off |

## Models

Each GPU mines the largest model its memory holds (`--tier auto`, the default): an 8 GB card mines
Kev-4B, a 24 GB card Cerno-27B. A tier name caps it: with `--tier default` a 24 GB card mines
Gemma-4-26B-A4B, and every GPU still takes the largest model up to the cap that fits it.

The models are those of the First Contact (H19) hard fork (mainnet DAA score 189,350,000, expected
2026-12-26 around 14:00 UTC):

| `--tier` | GPU memory | Model | Download |
|---|---:|---|---:|
| `very-light` | 8 GB | Kev-4B | 4.5 GB |
| `light` | 12 GB | GLiDE-9B | 9.5 GB |
| `default` | 16 GB | Gemma-4-26B-A4B (IQ3_M) | 12.4 GB |
| `high` | 24 GB | Cerno-27B | 16.5 GB |
| `very-high` | 32 GB | Inkling-2-Mini (Q6_K) | 23.8 GB |
| `ultra` | 48 GB | Qwen4-35B-A3B | 60.0 GB (the model 38.2 GB, its n-gram table 21.8 GB) |
| `very-ultra` | 80 GB | Ling-3.2-air | 70.8 GB |
| `max` | 96 GB | GLM-5.3-Flash | 96.9 GB |
| `very-max` | 141 GB | DeepSeek-V4.1-Flash-1214 | 248.7 GB (the model 138.1 GB, its n-gram tables 110.6 GB) |

The `ultra` and `very-max` models read their tables from system memory, not GPU memory: about 24 GB of
free RAM for `ultra` and about 120 GB for `very-max`.

Until the fork the chain mines the lineup before it. A miner started before the fork mines that one,
downloads both models where the fork brings its tier another one (`default`: Gemma-4-26B-A4B IQ4_XS,
13.9 GB; `high`: Inkling-2-Mini Q5_K, 19.1 GB; `very-high` and `ultra`: Qwen3.8-27B TURBO, 29.8 GB;
`very-max`: DeepSeek-V4.1-Flash, 249 GB) and changes over by itself at the fork. A miner started after it
downloads the model of the table only.

The names from `ultra` up changed with this lineup, which adds the 48 GB class: `ultra`, `very-ultra` and
`max` used to be the 80, 96 and 141 GB tiers.

## Options

```
krminer-keryx -o stratum+ssl://POOL:PORT -u keryx:ADDRESS.WORKER [options]
```

| Option | Meaning |
|---|---|
| `-o`, `--url` | Pool URL: `stratum+ssl://POOL:PORT` (TLS) or `stratum+tcp://POOL:PORT`; or `grpc://HOST:PORT`, a node of your own (see [Mining at your own node](#mining-at-your-own-node)) |
| `-u`, `--user` | `keryx:ADDRESS.WORKER` |
| `-p`, `--pass` | Pool password (default `x`) |
| `--no-strict-ssl` | Do not check the certificate of a `stratum+ssl://` pool (see [Pools](#pools)) |
| `--escrow-cert` | With `-o grpc://`: the cert the payout wallet signed for the miner's escrow key (128 hex characters); kept once given |
| `--node-dir` | With `-o grpc://`: where the escrow key, the cert and the journals are kept (default `node` next to the miner) |
| `-d`, `--gpu-list` | GPU IDs in PCI bus order as nvidia-smi shows them, e.g. `0,2` (default: all) |
| `--tier` | `auto` (default: the largest model each GPU holds) or the highest tier (see [Models](#models)) |
| `--models-dir` | Where models are stored (default `models` next to the miner) |
| `--gpu-power-limit`, `--gpu-core-clock`, `--gpu-memory-clock`, `--gpu-core-offset`, `--gpu-memory-offset` | GPU tuning as in KRminer (run as Administrator). The previous values come back when the miner exits; a helper it starts for itself, `krminer-keryx gpu-guard`, puts them back even when the miner is killed or crashes and logs that to `krminer-gpu-guard.log` in the temporary directory |
| `--gpu-target-temp`, `--gpu-target-mem-temp`, `--gpu-fan-min`, `--gpu-fan-max` | Hold a core and/or a memory temperature in C by driving the fan while the miner mines, e.g. `--gpu-target-temp 65 --gpu-target-mem-temp 80` (run as root; tested on Linux). With both, the fan follows whichever needs more, between the two fan speeds in percent (default: all the card allows). The memory temperature is the `MemTemp` column; a GPU that reports none holds the core target only. The driver controls the fan again when the miner exits, is killed or crashes. Leave these out where something else drives the fans, such as HiveOS Autofan |
| `--no-report` | Do not report this rig to the public rig list (see [The rig list](#the-rig-list)) |
| `--report-url` | Report to another rig list than the default |
| `-l`, `--log-file` | Also write the log to a file |
| `--no-color` | Log without colors |
| `-v`, `--verbose` | Debug log |

## The rig list

krminer-keryx is free: it takes no fee and has no time limit.

The rigs that run it show on a public rig list, https://keryx.krminer.com/ : every payout address with
its rigs, and under an address the device table of each rig. A pool that lists its rigs itself sends the list
what it measured, and the miner then reports nothing. At any other pool, and at a node of your own, the
miner reports itself to the list once a minute:

- the payout address and the worker name of the pool login (`-u`),
- the miner version,
- the device table as the console prints it: each GPU's name, PCI address, tier, hashrate, share counts,
  temperatures, fan, power and clocks, and how long the miner has run.

Nothing else leaves the miner, and the list keeps no network address. The log says so once when the reports
begin. Nothing checks a report, so the list shows these rigs apart from the ones a pool measured. A report
that does not arrive is dropped and mining goes on.

`--no-report` (or `MINER_KERYX_NO_REPORT=true`) turns the reports off.

## Support

Bug reports and questions: [GitHub Issues](https://github.com/kr-miner/krminer-keryx/issues).

## License

Copyright (c) 2026 the KRminer author. All rights reserved. See [LICENSE](LICENSE).

You may use krminer-keryx to mine on hardware you own or are authorized to use. Without written permission you
may not modify, reverse engineer, decompile or disassemble it, or redistribute, sublicense or sell it.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED. IN NO EVENT SHALL THE AUTHOR BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY ARISING FROM THE SOFTWARE OR ITS USE.

Third-party components keep their own licenses: krminer-keryx is based on
[Keryx-Labs/keryx-miner](https://github.com/Keryx-Labs/keryx-miner) (MIT or Apache License 2.0,
[third-party/keryx-miner.LICENSE](third-party/keryx-miner.LICENSE)) and its inference crates (ISC,
[third-party/keryx-inference.LICENSE](third-party/keryx-inference.LICENSE)). Its inference engine is
[llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT, [third-party/llama-cpp.LICENSE](third-party/llama-cpp.LICENSE))
with keryx-miner's patches. The release packages also carry NVIDIA cuBLAS under the NVIDIA CUDA Toolkit license and
the bundled cudarc loader under its MIT/Apache licenses.
