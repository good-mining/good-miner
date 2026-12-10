# FAQ

## About the miner

**What is good-miner?** A miner written from scratch in Rust: one program for NVIDIA, AMD and Intel graphics
and CPUs, with its own dashboard and protection for your hardware.

**Why is it closed source?** good-miner's source is not public. What we give instead: checksums and a changelog
for every release, and public answers here.

**How much is the royalty?** Between 0.65 % and 1.5 %, depending on the algorithm. The
[README](../README.md#royalty) lists the royalty for each algorithm.

**What does it send?** It connects to the pool you chose, to public price and network-statistics sources for the
dashboard's earnings figures, and sends an anonymous check-in to schedule.good-miner.com: at the start of a run, about once an hour, and when it stops, a report of the
version, operating system, CPU and GPU models, coin, pool, hashrate and share counts under a random tag. Never your
wallet, worker name, password, hostname or files, and the server does not store your IP address. The
[README](../README.md#what-good-miner-reports) lists every field. `good-miner-cli config set telemetry off`
stops the check-in. It needs no account.
<!-- OWNER: the check-in wording is on your 12-30 review. -->

## Safety

**My antivirus flags it.** Antivirus products flag most miners because mining malware exists. Check the
checksum against the release page ([SECURITY.md](../SECURITY.md)); if it matches, it is our file.

**Will it damage my hardware?** Mining runs hardware hot and hard, with any miner. good-miner pauses a card
or the CPU that gets too hot, stops rather than keep sending bad work, and puts fans and clocks back when it
exits. It will try a memory overclock on NVIDIA cards unless you say `no oc`
([cards and cooling](gpus-and-cooling.md#overclock)). Your cooling and your power supply are still yours to
get right.

**Does it need administrator or root rights?** Not to mine on GPUs. It needs them for fan control, AMD power
tuning and the CPU tuning that doubles RandomX speed.

## Mining

**Which coin should I mine?** `util profit` ranks them for your hardware and power price, and `mine auto`
follows the ranking ([dashboard](dashboard.md#profit-and-mine-auto)).

**Is it faster than `<another miner>`?** On some coins and cards it matches the best miner we could test, and
on some it is behind. The README's table says which, with dates. We would rather you run the faster miner for
your card than believe a claim.

**Pool or solo?** A pool pays a little all the time. Solo (`solo`) pays a whole block when you find one and
nothing otherwise; with a small rig on a large coin that can mean months. Solo makes sense when your rig is
a visible fraction of the coin's network.

**Does it work on Intel graphics?** Yes, experimentally, through OpenCL: tested on Core Ultra integrated
graphics ([details](gpus-and-cooling.md#intel-graphics)). Add `igpu` to mine on an integrated GPU.

**My NVIDIA card is not used.** good-miner needs the GTX 10 series or newer; an older card is left out with one
line saying so. A card whose memory cannot hold a coin's dataset is left out for that coin the same way.

**Can I use it in my language?** The console and the dashboard speak 37 languages, chosen from your system's
language, with `config set language <code>`, or in the dashboard's Settings. The translations are machine drafts
no native speaker has checked yet; safety messages stay in English. Corrections are welcome as issues.

**Can I mine two coins at once?** Yes: different coins on different cards, or a CPU coin beside a GPU coin
([cards and cooling](gpus-and-cooling.md#two-coins-on-one-rig)).

**Can you add `<coin>`?** Open a coin request. We need the coin's node source, a working explorer, a pool,
and an algorithm we can verify against the coin's own software.

**I found a bug.** Thank you. [Troubleshooting](troubleshooting.md#reporting-a-problem) lists what to attach.
