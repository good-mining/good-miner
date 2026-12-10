# Hashrates

What good-miner measured, card by card. Every number here came from the miner's own benchmark
(`good-miner-cli util benchmark <coin>`) or from a pool run, on the card named, on the date given. Nothing is
estimated, copied from another site or scaled from a different card.

Stock clocks unless a power cap is stated. A tuned card will usually do better; a card in a hot case will do
worse. Your numbers are welcome: see the end of this page.

## NVIDIA

### RTX 4090 (stock, 2026-11-06)

| coin | algorithm | hashrate |
| --- | --- | --- |
| Pearl (PRL) | PearlHash | 262.5 TH/s |
| Kaspa (KAS) | kHeavyHash | 2.05 GH/s |
| Alephium (ALPH) | Blake3 | 4.99 GH/s |
| Nexa (NEX) | NexaPow | 196.3 MH/s |
| Ethereum Classic (ETC) | Etchash | 113.8 MH/s |
| Conflux (CFX) | Octopus | 113.1 MH/s |
| Ravencoin (RVN) | KawPow | 58.6 MH/s |

### RTX 5090

| coin | algorithm | hashrate | power | date |
| --- | --- | --- | --- | --- |
| Pearl (PRL) | PearlHash | about 338 TH/s | 500 W | 2026-11-10 |
| Pearl (PRL) | PearlHash | 261 TH/s | capped at 400 W | 2026-11-10 |

### H100 SXM

| coin | algorithm | hashrate | power | date |
| --- | --- | --- | --- | --- |
| Pearl (PRL) | PearlHash | 352 TH/s | 700 W | 2026-11-10 |
| Pearl (PRL) | PearlHash | 213 TH/s | capped at 500 W | 2026-11-10 |

### RTX 5070

| coin | algorithm | hashrate | power | date |
| --- | --- | --- | --- | --- |
| Conflux (CFX) | Octopus | 76.9 MH/s | 235 W | 2026-10-07 |

### RTX 5060 Ti

| coin | algorithm | hashrate | date |
| --- | --- | --- | --- |
| Nexa (NEX) | NexaPow | 82.4 MH/s | 2026-10-29 |
| Aeternity (AE) | Cuckoo 29 | 11.1 G/s | 2026-10-20 |

### RTX 3070

| coin | algorithm | hashrate | date |
| --- | --- | --- | --- |
| Aeternity (AE) | Cuckoo 29 | 9.0 G/s | 2026-10-20 |

## AMD

### RX 9070

| coin | algorithm | hashrate | power | date |
| --- | --- | --- | --- | --- |
| Conflux (CFX) | Octopus | 76.7 MH/s | 219 W | 2026-10-08 |
| Ravencoin (RVN) | KawPow | 39.1 MH/s | 203 W | 2026-10-27 |
| Pearl (PRL) | PearlHash | 67.6 to 68.0 TH/s | capped at 164 W | 2026-10-20 |

### Rented cards (vast.ai, 2026-11-14)

Pool runs on HeroMiners, release build 0.23.0, at whatever power limit each host allowed (not tuned by us). The
hashrate is the median of the miner's own reading per card across the boxes rented; `n` is how many cards. Ranges
are wide on the older cards because hosts cap power differently.

| card | n (Pearl) | Pearl (PRL), PearlHash | n (Quantus) | Quantus (QTC), Quantus |
| --- | --- | --- | --- | --- |
| RTX 5090 | 3 | 300 TH/s | 1 | 1.51 GH/s |
| RTX 5080 | 16 | 206 TH/s | 4 | 966 MH/s |
| RTX 5070 Ti | 13 | 164 TH/s | 3 | 824 MH/s |
| RTX 5070 | 8 | 113 TH/s | | |
| RTX 5060 Ti | 6 | 84.3 TH/s | 2 | 419 MH/s |
| RTX 5060 | 4 | 68.8 TH/s | 2 | 358 MH/s |
| RTX 4060 Ti | 8 | 74.1 TH/s | 6 | 373 MH/s |
| RTX 4060 | 3 | 52.6 TH/s | 2 | 257 MH/s |
| RTX 3080 Ti | 8 | 81.6 TH/s | 4 | 477 MH/s |
| RTX 3080 | 16 | 84.4 TH/s | 6 | 431 MH/s |
| RTX 3070 Ti | 6 | 81.3 TH/s | 2 | 402 MH/s |
| RTX 3070 | 16 | 60.9 TH/s | 10 | 323 MH/s |
| RTX 3060 Ti | 5 | 39.6 TH/s | 5 | 233 MH/s |
| RTX 3060 | 50 | 41.5 TH/s | 37 | 216 MH/s |
| RTX A4000 | 8 | 44.1 TH/s | 6 | 284 MH/s |
| A100 SXM4 40 GB | | | 1 | 336 MH/s (282 of 400 W) |

## Intel

### Arc integrated graphics, Core Ultra (Arrow Lake), Windows

| coin | algorithm | hashrate | date |
| --- | --- | --- | --- |
| Qubitcoin (QTC) | qhash | 147 MH/s | 2026-10-13 |

## CPU

| CPU | coin | algorithm | hashrate | date |
| --- | --- | --- | --- | --- |
| Ryzen 9 9950X | Monero (XMR) | RandomX | 18.2 kH/s | 2026-10-07 |
| Ryzen 9 5900X | Monero (XMR) | RandomX | 11.0 kH/s | 2026-11-06 |

## More to come

This table is short because we print only what we measured on that exact card. We are filling it in coin by
coin for the cards on our own rig (RTX 3070, RTX 5060 Ti, RTX 5070, RX 9070), Intel graphics, and cards we rent.

## Add your card

```text
good-miner-cli util benchmark <coin>
good-miner-cli stats hashrates
```

Open an issue with the output, your card, driver version and operating system, and whether the card is
overclocked. We add community numbers under the reporter's name, marked as community-measured.
