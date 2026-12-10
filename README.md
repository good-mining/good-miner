<p align="center"><img src="docs/images/logo.svg" width="128" alt="good-miner logo"></p>

<h1 align="center">good-miner</h1>

A cryptocurrency miner written from scratch in Rust. One binary mines on NVIDIA, AMD and Intel graphics and on
CPUs, on Windows and Linux, and brings its own web dashboard.

> **Preview.** It mines around the clock on our own rig, but it has seen few machines besides ours.
> Expect rough edges, and tell us about them: [open an issue](../../issues/new/choose).

- **Download:** the preview for Windows and Linux is at https://preview.good-miner.com, with its SHA-256 on that
  page. Releases will appear under [Releases](../../releases), with checksums (see [SECURITY.md](SECURITY.md)).
- **Website:** https://good-miner.com
- **Questions and bug reports:** [issues](../../issues)

## Why good-miner

- **One miner good for the whole rig.** NVIDIA, AMD, Intel and CPU in one program; different coins on different cards, a
  CPU coin beside a GPU coin, all on one dashboard.
- **It picks the coin for you.** `mine auto` ranks every coin by what *your* cards measured, the coin's live
  network figures and price, and your power cost, then mines the best one and switches when the ranking
  changes. Or tap a coin on the dashboard and the rig switches.
- **A dashboard in your pocket.** Built in, no account, no cloud: pair your phone with a 6-digit code.
- **It looks after the hardware.** Per-card temperature guards, a watcher that restarts a crashed miner and
  stops one that is sending bad work, fans and clocks put back on exit.
- **From GTX 10 to RTX 50.** Every NVIDIA card from the GTX 10 series to the RTX 50 series, with its kernels
  precompiled, and AMD's RX 9070 as a first-class card, on Windows and Linux.
- **Intel graphics too.** Experimental Intel SPIR-V support: Arc graphics, including the integrated GPU in
  Core Ultra processors ([what is tested](docs/gpus-and-cooling.md#intel-graphics)).
- **A royalty per algorithm.** From 0.65 % to 1.5 %, depending on the algorithm ([the table](#royalty)).

<p align="center">
  <img src="docs/images/dashboard-board.png" width="260" alt="Profit board on a phone: the coins this rig would earn most on, with the auto pick">
  <img src="docs/images/dashboard-rig.png" width="260" alt="Rig view on a phone: hashrate, shares, pool and estimated earnings per coin">
  <img src="docs/images/dashboard-market.png" width="260" alt="Market view on a phone: the market's top coins beside this rig's own figures">
</p>

<p align="center"><em>The built-in dashboard on a phone: the profit board with its auto pick, the rig, and the market.</em></p>

## What's new

Since the first version of this page (November 2026):

- **NEB (Neural Engine Byte)** on NVIDIA and AMD cards: `mine neb` on HeroMiners' pool, `mine neb solo` through its
  solo mode. It mines the jobs NEB has used since its block 30,420 fork, and says so if a pool sends anything else.
- **Ready-made NVIDIA kernels** for every generation from the GTX 10 series to the RTX 50 series: a card starts
  without waiting for the driver to compile, and the miner keeps compiled kernels off your disk. good-miner
  supports CUDA 12.9 and CUDA 13 drivers today; RTX 40 and RTX 50 cards (Ada and newer) will soon move to CUDA 13
  only.
- **RX 9070 on NEB** runs the card's tested core profile (core +0 MHz, power +10 %, voltage -75 mV), checked after
  it is set and put back to stock when mining stops or switches coin. `config set amd-core off` keeps it at stock.
- **`device amd-oc`** reads and sets an AMD card's core clock offset, power limit and voltage offset. It only
  undervolts, never touches the memory clock, and puts the card back when it ends.
- **KawPow and ProgPoW on tuned NVIDIA cards:** every DAG, dataset and table is written at stock memory clock, and
  the tuned offset comes back once it is built and checked.
- **It tells you why:** an NVIDIA card older than the GTX 10 series, or a card too small for a coin's dataset, is
  left out with one line saying so; a benchmark that gets no reading ends with its cause, such as
  `DATASET-TOO-BIG` or `POOL-UNREACHABLE`.
- **Fan-failure guard:** a loaded card at 70 C or more whose fan reads 0 for a minute is paused and reported, and
  mines again once its fan turns and it has cooled down.
- **RandomX** threads follow the CPU's cores and L3 cache: 6.46 kH/s instead of 3.41 kH/s on a 16-core, 32-thread
  Xeon E5-2682 v4 (Etica, `util benchmark`, median of three, 2026-12-03). Sapphire Rapids Xeons no longer crash.
- **37 languages** for the console and the dashboard, which has a Language picker in Settings. The miner follows
  your system's language; `config set language <code>` picks one. The translations are machine drafts that no
  native speaker has checked yet, and safety messages stay in English until a person translates them.
- **An anonymous check-in**, and `config set telemetry off` to stop it: see [What good-miner reports](#what-good-miner-reports).

## What it mines

Every coin below has had shares accepted by a real pool from this miner. GPU coins run on NVIDIA and AMD
cards unless the release notes say otherwise.

| coin | ticker | algorithm | mines on |
| --- | --- | --- | --- |
| Abelian | ABEL | AbelHash | GPU |
| Aeternity | AE | CuckooAe | GPU |
| Alephium | ALPH | Blake3Alephium | GPU |
| Beam | BEAM | BeamHashIII | GPU |
| Conflux eSpace | CFX | octopus | GPU |
| Cryptix | CPAY | CryptixHash | GPU |
| Decred | DCR | Blake3PoW | GPU |
| Etica | EGAZ | Etchash | GPU |
| Epic Cash | EPIC | EpicProgPow | GPU |
| Epic Cash | EPIC | Cuckoo | GPU |
| Ergo | ERG | Autolykos | GPU |
| Ethereum Classic | ETC | Etchash | GPU |
| Evrmore | EVR | EvrProgPow | GPU |
| Frencoin | FREN | KawPow | GPU |
| Grin | GRIN | Cuckatoo32 | GPU |
| Hoosat | HTN | HooHash | GPU |
| Kerrigan | KRGN | KawPow | GPU |
| Kerrigan | KRGN | Equihash192_7 | GPU |
| Parallax | LAX | XHash | GPU |
| Meowcoin | MEWC | MeowPow | GPU |
| MimbleWimbleCoin | MWC | Cuckatoo31 | GPU |
| Neural Engine Byte | NEB | NebHash | GPU |
| Neoxa | NEOX | KawPow | GPU |
| Nexa | NEX | Nexapow | GPU |
| Pearl | PRL | PearlHash | GPU |
| Qubitcoin | QTC | Qhash | GPU |
| Quantus Network | QTC | Quantus | GPU |
| Ravencoin | RVN | KawPow | GPU |
| SmartCore | SMC | Ethash | GPU |
| Telestai | TLS | ProgPowTelestai | GPU |
| Vertcoin | VTC | Verthash | GPU |
| Waglayla | WALA | WalaHash | GPU |
| Warthog | WART | Janushash | GPU |
| Bitcoin BLAKE2b | XBT | Blake2bXbt | GPU |
| Xelis | XEL | XelisHash | GPU |
| Neurai | XNA | KawPow | GPU |
| Tari | XTM | SHA-3X | GPU |
| Tari | XTM | Cuckaroo | GPU |
| Zano | ZANO | ProgPowZ | GPU |
| AdventureCoin | ADVC | YespowerADVC | CPU |
| Babacoin | BBC | GhostRider | CPU |
| DERO | DERO | AstroBWTv3 | CPU |
| Epic Cash | EPIC | RandomX | CPU |
| Etica | ETI | RandomX | CPU |
| Mytherra | MYT | RandomX | CPU |
| Quantum Resistant Ledger | QRL | RandomX | CPU |
| Ratatoskr | RATR | Yespower | CPU |
| Rincoin | RIN | RinHash | CPU |
| Rhino | RMC | YespowerR16 | CPU |
| Raptoreum | RTM | GhostRider | CPU |
| Salvium | SAL | RandomX-Salvium | CPU |
| Sugarchain | SUGAR | YespowerSugar | CPU |
| UraniumX | URX | YespowerURX | CPU |
| Dagger | XDAG | RandomX | CPU |
| Monero | XMR | RandomX | CPU |
| Zephyr | ZEPH | RandomX-Zephyr | CPU |

## What you need

| | |
| --- | --- |
| Operating system | Windows 10 or 11 (64-bit); a current 64-bit Linux |
| NVIDIA | a GTX 10-series card or newer, with a CUDA 12.9 or CUDA 13 driver; RTX 40 and RTX 50 cards will soon need CUDA 13 |
| AMD | a current Adrenalin (Windows) or ROCm / amdgpu OpenCL (Linux) driver |
| Intel | a current Intel graphics driver (Windows) or Intel's OpenCL runtime (Linux) |
| CPU | any x86-64 CPU: one download, which uses AVX2 and AVX-512 where the CPU has them |
<!-- OWNER: is 1.0 one download for every CPU (no separate v2 and v3)? -->

## Quick start

good-miner takes plain words, no dashes.

```text
good-miner-cli mine xmr wallet <your address>
good-miner-cli mine rvn url stratum.ravenminer.com:3838 wallet <your address> pass x
good-miner-cli ui mine qtc wallet <your address>        # with the terminal UI
good-miner-cli no gpu 0,1 mine rvn wallet <your address> # leave out GPUs 0 and 1
good-miner-cli mine neb solo wallet <your address>      # mine solo
good-miner-cli help                                      # everything else
```

Give your own wallet address on the command line, as above.

### Let it choose

```text
good-miner-cli util benchmark rvn        # measure your cards on a coin, once
good-miner-cli config set kwh 0.18       # your electricity price
good-miner-cli util profit               # the ranking for this rig
good-miner-cli mine auto                 # mine the best coin you have a wallet for, and keep it the best
```

## Documentation

| | |
| --- | --- |
| [Getting started](docs/getting-started.md) | from download to the first accepted share |
| [Coins](docs/coins.md) | every coin with a ready command line |
| [Your own coin list](docs/coin-lists.md) | import a CSV or JSON: your wallets, your pools, your coins, on every rig |
| [Hashrates](docs/hashrates.md) | what we measured, card by card, from an Intel integrated GPU to the H100 |
| [Cards, temperatures and overclock](docs/gpus-and-cooling.md) | choosing cards, two coins on one rig, fans, the memory tune |
| [CPU mining](docs/cpu-mining.md) | threads, huge pages, RandomX speed |
| [Dashboard, profit and the API](docs/dashboard.md) | phone pairing, `mine auto`, power price |
| [Commands](docs/commands.md) | every command and word |
| [HiveOS](docs/hiveos.md) | running it as a custom miner |
| [Troubleshooting](docs/troubleshooting.md) | exit codes and the usual problems |
| [FAQ](docs/faq.md) | royalty, closed source, what it sends, antivirus, pool or solo |

## Royalty

The royalty depends on the algorithm:

| algorithms | royalty |
| --- | --- |
| Ethash, Etchash, XHash, Ubqhash | 0.65 % |
| kHeavyHash, CryptixHash, PyrinHash, SpectreX, AstrixHash, BLAKE3 (Alephium) | 0.75 % |
| RandomX (every variant), GhostRider, AstroBWTv3, VerusHash, Yespower (every variant), CryptoNight (every variant), KawPow, MeowPow, ProgPoW (every variant: ProgPowZ, FiroPow, EvrProgPow, EpicProgPow, Sero, Telestai), FishHash, KarlsenHash, BLAKE3 (Decred) | 0.85 % |
| NexaPow, PearlHash, Quantus | 1.25 % |
| Cuckoo family (Cuckatoo31, Cuckatoo32, Cuckaroo, CuckooAe, Epic Cash's Cuckoo), Octopus | 1.5 % |
| Autolykos, Verthash, BeamHash, AbelHash, Equihash (every variant), HooHash, WalaHash, Janushash, Qhash, RinHash, XelisHash, SHA-3X, Blake2b (XBT), NebHash, and every other algorithm | 1 % |
<!-- Source: the miner's per-algorithm rates, read 2026-12-09. -->

## What good-miner reports

At the start of a run, then about once an hour, and when it stops, good-miner sends an anonymous report to
schedule.good-miner.com: a random tag made on this machine (not tied to you or your hardware), the version, the
operating system, CPU and GPU models, the CPU's cores, threads, L3 cache, instruction-set level, features and
clock, the coin, algorithm, pool host and port, hashrate, share counts, restarts and error counts. Never your
wallet, worker name, password, hostname or files. The server sees your IP address and does not store it; it
records the country your connection comes from, never your address.

`good-miner-cli config set telemetry off` stops it; nothing is sent after that. `config clear telemetry` turns it
back on.
<!-- OWNER: the check-in wording is on your 12-30 review. -->

## Performance

We publish only numbers we measured ourselves with the release binary, on the card named, beside the best
other miner we could run on the same card that day.

| card | coin | good-miner | best other miner we could run | measured |
| --- | --- | --- | --- | --- |
| RTX 5070 | Conflux (Octopus) | 76.9 MH/s | lolMiner 1.98a: 77.4 MH/s | 2026-10-07 |
| RX 9070 | Conflux (Octopus) | 76.7 MH/s | lolMiner 1.98a: 77.2 MH/s | 2026-10-08 |
| RX 9070 | Ravencoin (KawPow) | 39.1 MH/s | SRBMiner-Multi 3.7.6: 39.0 to 39.4 MH/s | 2026-10-27 |
| RX 9070 | Pearl (PearlHash) | 67.6 to 68.0 TH/s | SRBMiner-Multi 3.7.6: 67.6 to 69.4 TH/s, same power cap | 2026-10-20 |
| RTX 5060 Ti | Nexa (NexaPow) | 82.4 MH/s | Rigel 1.23.2: 105.2 MH/s | 2026-10-29 |

Measured on our own rig with the build of that date. They are re-measured for each release. More cards and
coins: [hashrates](docs/hashrates.md).

## Closed source

good-miner's source is not public. Every release comes with SHA-256 checksums and a changelog, and this
repository is where we answer for it.

## Licence

See [LICENSE.md](LICENSE.md).
