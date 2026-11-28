# oboro releases

oboro is the Ycash developers' miner and prover for Yugen, the Ycash network upgrade that adds a
shielded pool whose transfers are gathered into bundles and proven by miners. One program on one
graphics card can:

- prove Yugen bundle nodes for fees, paid per verified proof;
- mine Equihash (192,7), Ycash's proof of work;
- or do both, proving first and mining in the card's idle time.

**What 0.5.1 does.** Paid proving for a bundling node runs through `oboro work`, which proves on the
NVIDIA card when the package's card libraries and a card are present, and on the processor otherwise.
The card modes (`auto`, `switch`, `prove`, `merge`, `mine`) and `oboro run`
are throughput runs on the specification's vectors and on fixed Equihash test work: they measure a
machine and its card, and they do not connect to a node or a pool.

This repository holds the releases only: the binaries are attached to each GitHub release, with a
`SHA256SUMS` file and its minisign signature. The source code is not published (see [LICENSE](LICENSE)).

## Downloads

| Package | For |
|---|---|
| `oboro-<version>-linux-x86_64-cuda.tar.gz` | Linux on x86_64 with an NVIDIA card (CUDA); the program and the card libraries |
| `oboro-<version>-macos-arm64.tar.gz` | macOS on Apple silicon; proving on the processor only (no card), for testing and small loads |
| `SHA256SUMS`, `SHA256SUMS.minisig` | the checksums of the packages and their signature |

See the release notes of each version ([0.5.1](release-notes/0.5.1.md)) for what it is compatible with,
and [docs/protocol-0.5.1.md](docs/protocol-0.5.1.md) for the protocol it speaks.

## Verify before you run

1. Check the signature of the checksum file with [minisign](https://jedisct1.github.io/minisign/) and
   the Ycash developers' release key:

   ```
   minisign -Vm SHA256SUMS -P RWQYr5PFpiPJAigk86vf89bPYrJCXj5tskgRAPRYFsEXyciZo8dveOGQ
   ```

   The command must print `Signature and comment signature verified`. Any other result means the file
   is not the one the Ycash developers signed: do not run the packages.

2. Check the packages against the verified checksums:

   ```
   sha256sum -c --ignore-missing SHA256SUMS        # Linux
   shasum -a 256 -c --ignore-missing SHA256SUMS    # macOS
   ```

   Every package you downloaded must print `OK`.

The macOS program is not signed or notarized by Apple; the minisign signature above is its trust
anchor. After verifying, clear the download quarantine once: `xattr -d com.apple.quarantine oboro`.

## Hardware

| Part | Recommended | Notes |
|---|---|---|
| Card | NVIDIA, 24 GB (RTX 3090 / 4090 class) | every mode; 16 GB cards switch or prove; 12 GB cards mine only. Compute capability 8.0 or newer (Ampere, Ada, Hopper) |
| Driver | NVIDIA driver for CUDA 12.4 or newer (550 series or later) | the CUDA runtime is inside the card libraries; the driver is not |
| Processor | x86_64 with AVX2 (Haswell or Zen 1 and newer); many cores, DDR5 | proving is partly host-bound and uses every core |
| Memory | 32 GB or more | three proofs in flight hold about 17 GB |
| Disk | 30 GB free | proving plans and keys (about 7 GB), built on first use |
| System | Linux with glibc 2.35 or newer (Ubuntu 22.04 and later) | |

The Linux package holds two builds of the program: `oboro` runs on any AVX2 processor, and
`oboro-avx512` is faster on processors with AVX-512, GFNI and VPCLMULQDQ (AMD Zen 4 and newer, Intel
Ice Lake and newer). Check with `grep -o -w -e avx512f -e gfni -e vpclmulqdq /proc/cpuinfo | sort -u`:
if all three are listed, use `oboro-avx512`. Both make the same proofs.

## Install

```
tar -xzf oboro-0.5.1-linux-x86_64-cuda.tar.gz
cd oboro-0.5.1-linux-x86_64-cuda
./oboro --version
```

The package directory holds `oboro`, `oboro-avx512`, the card libraries in `lib/`, the protocol
specification's statement vectors in `vectors/` (read beside the program, or from the directory
`OBORO_VECTORS` names), and an example `oboro.toml`.

## Prove for a Yugen bundling node

A Yugen bundling node (`yugen-bundler`) leases proving tasks over JSON-RPC (`getbundletemplate`) and
takes one proof a call back (`submitbundlework`); each verified proof is paid to the payout script
the miner registers. One oboro process proves one of the two proof systems; run both, with the same
payout and the same hand-off directory, and each passes the other the tasks of its system (the node
leases a node's System A task and its System B Top task to one payout together):

```
# System A tasks (a_job)
./oboro work --node USER:PASSWORD@HOST:PORT --payout SCRIPT_HEX --system a --tasks 0 --hand oboro-work/hand

# System B tasks (b_internal and b_top), in a second process
./oboro work --node USER:PASSWORD@HOST:PORT --payout SCRIPT_HEX --system b --tasks 0 --hand oboro-work/hand --b-plan oboro-work/b-plan
```

Each process opens its prover once and keeps it warm for every task (System B's plan, keys and card
contexts are built at start, before the first task), proves up to `--jobs-in-flight` tasks at once and
takes one more ahead (System A prepares it while the current proof runs).

| Option | Meaning |
|---|---|
| `--node` | the bundling node's JSON-RPC address, with its RPC user and password |
| `--payout` | the payout script, in hex, that the node pays verified proofs to |
| `--system a\|b` | the proof system this process proves |
| `--tasks N` | stop after N accepted proofs; 0 runs until stopped (default 1) |
| `--wait S` | with `--tasks N`, give up after S seconds without a task (default 120) |
| `--hand DIR` | the directory the A and the B process of one payout pass each other's tasks through |
| `--jobs-in-flight K` | proofs at once (default 2 for System B on the card, else 1) |
| `--threads N` | host threads (default: the cores this process may use, from its affinity and its container's CPU quota, not every processor the host shows) |
| `--b-plan DIR` | where System B's proving plan is kept; built on first use (several GB) |
| `--leaf-publics task\|task,vectors` | where a leaf's public input comes from: the task only, or the task and then the statement vectors (default) |
| `--lib-dir DIR` | the card libraries; default `lib_dir` of `oboro.toml`, else `lib/` beside the program |
| `--cpu` | prove on the processor even when a card is present |

**The card.** `oboro work` uses the card when it finds the card libraries and the NVIDIA driver reports a
card. Its first line says which: `work card=gpu devices=1 systems=a,b …`, or `work card=none reason=…`
(no libraries, no card, or `--cpu`), in which case the processor proves. A proof made on the card is
byte for byte the proof the processor makes; only the time differs. The Linux package's `lib/` holds the
libraries, so running the program from the unpacked directory needs no option. If a proof fails on the
card, it is logged and made again on the processor, and the process keeps running; after two card failures
in a row the process continues on the processor alone.

System B kept warm needs host memory: on a host with less than 48 GB the processor path keeps less of it
between tasks (`work b warm=` on the second line says which).

On exit, every lease not yet proven is handed back to the node, so another miner can take it.

## Modes and configuration

`oboro --help` lists the commands and the keys of `oboro.toml`, read from the working directory (or
`--config PATH`, or `OBORO_CONFIG`). Every key is optional:

```toml
mode = "auto"              # auto | switch | prove | merge | mine
jobs_in_flight = 3         # proofs at once on the card; 2 if memory runs short
threads = 0                # 0 = every core
lib_dir = "lib"            # the card libraries (liboboro_*.so); empty = no card
work_dir = "oboro-work"
mine_seconds = 0           # mine only: 0 = until stopped
```

| Mode | What it does | Card |
|---|---|---|
| `auto` (default) | mines and proves at once, proving first; mining fills the card's idle time | 24 GB |
| `switch` | mines or proves, one at a time; the solver pauses while a proof runs | 16 GB or more |
| `prove` | sub-bundle proofs only; the solver is never loaded | 16 GB or more |
| `merge` | merge proofs only; the solver is never loaded | 16 GB or more |
| `mine` | Equihash (192,7) only | 12 GB or more |

The program reads the card's memory when it starts and narrows the mode when it must. Where mining is
not wanted, use `prove` or `merge`: those modes never open the solver. In 0.5.1 these runs use the
specification's vectors and fixed Equihash test work (see "What 0.5.1 does" above); `mine` reads its
test work from `vectors/equihash/` in the working directory.

## Reporting problems

Open an issue in this repository with the version (`oboro --version`), the package, the card, the
driver version and the full error output.
