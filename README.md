47501Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3.
<div align="center">

# Filecast

**Send a file to every machine on your LAN at once.**
One sender, any number of receivers, no internet required.

<p>
    <a href="https://github.com/gistrec/filecast/actions/workflows/tests.yml">
        <img src="https://github.com/gistrec/filecast/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
    <a href="https://app.codacy.com/gh/gistrec/filecast/dashboard">
        <img src="https://img.shields.io/codacy/grade/4c8169bcab3a4df18baad4e5658ec8ce" alt="Code quality"></a>
    <a href="https://github.com/gistrec/filecast/releases">
        <img src="https://img.shields.io/github/v/release/gistrec/filecast" alt="Release"></a>
    <img src="https://img.shields.io/badge/platform-windows%20%7C%20linux%20%7C%20macos-brightgreen" alt="Platform">
    <a href="https://github.com/gistrec/filecast/blob/master/LICENSE">
        <img src="https://img.shields.io/github/license/gistrec/filecast?color=brightgreen" alt="License"></a>
</p>

<img src="docs/demo.gif" alt="One filecast sender delivering a file to two receivers simultaneously at ~100 MiB/s" width="1000">

<sub>One transfer, two receivers, at line rate. Recorded on a single machine over
the loopback interface — the NIC, send rate and MTU come from
<code>FILECAST_IFACE</code>/<code>FILECAST_RATE</code>/<code>FILECAST_MTU</code>
(see below) so the commands stay just <code>--multicast</code>; on a real LAN
receivers just run <code>filecast receive</code> —
<a href="docs/demo.tape">demo.tape</a>.</sub>

</div>

## Why filecast

- **One-to-many in a single transfer** — UDP broadcast or IP multicast; the
  network carries each byte once, so 40 machines take about the same time as
  one on a wired LAN
- **Fully offline** — no relay, no rendezvous server, no account; nothing
  leaves your network
- **Single small binary** for Windows, Linux, and macOS — receivers need zero
  setup: run `filecast receive`, done
- **Loss-tolerant** — receivers request dropped packets, and one
  retransmission repairs every receiver that missed the part
- **SHA-256 verified** — a corrupted file is rejected, not saved; an existing
  file is never overwritten unless you pass `--overwrite`
- **Resumable** — an interrupted receive picks up where it left off with
  `--resume`
- **Live progress** — speed, ETA, and a tunable target rate in Mbit/s
  (`--rate`)
- **No encryption yet** — filecast assumes a trusted LAN; see
  [Limitations](#limitations)

## Quick Start

**Sender** (host that has the file):

```sh
filecast send photo.jpg
```

**Receiver** (one or more hosts on the same LAN):

```sh
filecast receive
```

The file is saved under the name the sender announced (pass a path to override
it, e.g. `filecast receive my-photo.jpg`). The announced name is reduced to a
plain base name in the working directory; one that cannot be stored safely — a
path, a Windows device name, control bytes, invalid UTF-8 — falls back to
`file.out`.

Send to a specific host instead of broadcasting to the whole LAN:

```sh
filecast send photo.jpg --to 192.168.1.50
```

## Installation

**Homebrew** (macOS, Linux):

```sh
brew tap gistrec/filecast
brew install filecast
```

**winget** (Windows):

```powershell
winget install gistrec.filecast
```

**One-liner** (Linux, macOS):

```sh
curl -fsSL https://raw.githubusercontent.com/gistrec/filecast/master/install.sh | sh
```

The script picks the prebuilt binary for your platform from the latest
[GitHub Release](https://github.com/gistrec/filecast/releases), verifies its
SHA-256 against the release's `checksums.txt`, and installs it to
`/usr/local/bin`. On Git Bash for Windows (no sudo), point it at a directory
you own:

```sh
curl -fsSL https://raw.githubusercontent.com/gistrec/filecast/master/install.sh | BIN_DIR="$HOME/bin" sh
```

**Manual**: download a binary from the
[releases page](https://github.com/gistrec/filecast/releases) — Linux
x86_64/arm64, macOS (universal), Windows x86_64 — and run it directly. No
installation required.

If your platform isn't covered, see
[Building from Source](#building-from-source).

## Use Cases

- **Air-gapped and offline networks** — distribute files with no cloud, no
  server, and no per-machine configuration
- **Classrooms and training labs** — push exercise files to every student
  machine in one go
- **Fleet provisioning** — drop an installer or a patch onto a rack of
  machines simultaneously
- **LAN parties** — everyone gets the mod in the time of one transfer

One file per run, up to 4 GiB with the current wire format — transfers are
stored on disk as they arrive, not buffered wholly in RAM (see
[Limitations](#limitations)).

## How It Compares

As far as we know, filecast is the only file-transfer tool that combines
**all** of the following:

- sends one file to **many machines in a single transfer** (UDP
  broadcast/multicast),
- **cross-platform** prebuilt binaries — Windows, macOS, and Linux,
- works **fully offline** — no relay or rendezvous server,
- **zero receiver setup** — no daemon, no keys, no config file,
- **resumes** an interrupted receive,
- verifies every file **end-to-end with SHA-256**.

udpcast, UFTP, croc, LocalSend, and magic-wormhole each cover part of that
list — see the sourced feature table in [docs/COMPARISON.md](docs/COMPARISON.md),
including what they do better (encryption, internet transfer, mobile apps).

## Usage

```sh
filecast send <file> [options]       # broadcast a file to the LAN
filecast receive [file] [options]    # receive a file (default: name from sender)
```

## Parameters

| Parameter | Default | Range | Description |
| --------- | ------- | ----- | ----------- |
| `<file>` (positional) | — (send) / name from sender (receive) | — | File to send, or where to save it. `-f, --file` is an alias |
| `--to`        | broadcast  | IPv4 | Send to one host instead of LAN broadcast |
| `--multicast` | broadcast  | IPv4 multicast | Use an IP multicast group (224.0.0.0-239.255.255.255) instead of broadcast |
| `--iface`     | system-chosen | IPv4 | Multicast interface — the local NIC's IPv4 to send/receive the group on (`--multicast` only) |
| `-p, --port`  | `33333`    | 1..65535 | Destination port for outgoing packets |
| `--bind-port` | `33333`    | 1..65535 | Local port to bind on |
| `--mtu`       | `1500`     | 64..65489 | Max packet size in bytes (18-byte header keeps the datagram within the 65507-byte UDP limit) |
| `--ttl`       | `15`       | 1..86400 | Seconds of silence before giving up |
| `--rate`      | `100`      | > 0 | Target send rate in Mbit/s |
| `--overwrite` | off        | — | Overwrite an existing output file (and a stale `.part` in the way) |
| `--resume`    | off        | — | Resume an interrupted receive from its `.part` snapshot |
| `-v, --verbose` | off      | — | Log every packet instead of a progress bar |
| `--delay-ms`  | —          | ≥ 0 | Advanced: fixed inter-packet pause in ms; overrides `--rate` (`0` blasts at full speed, used by tests) |
| `-h, --help`  | —          | — | Print help |
| `--version`   | —          | — | Print version |

### Environment variables

`--iface`, `--rate` and `--mtu` each fall back to an environment variable when the
flag is omitted, so you can set a default once instead of repeating it on every
command. An explicit flag always wins.

| Variable | Stands in for | Notes |
| -------- | ------------- | ----- |
| `FILECAST_IFACE` | `--iface` | Applied only in `--multicast` mode; ignored for broadcast/unicast |
| `FILECAST_RATE`  | `--rate`  | Target send rate in Mbit/s |
| `FILECAST_MTU`   | `--mtu`   | Max packet size in bytes |

The demo above uses these to pin the loopback NIC and push line rate while the
shown commands stay just `--multicast`.

## Examples

**LAN broadcast** (one sender, many receivers):

```sh
# On the sender host
filecast send album.zip

# On every receiver host
filecast receive album.zip
```

**Targeted unicast** (when broadcast is blocked or you only have one receiver):

```sh
# On the sender host (sends data to 10.0.0.42)
filecast send album.zip --to 10.0.0.42

# On 10.0.0.42 (receiver broadcasts its RESENDs by default)
filecast receive album.zip
```

**IP multicast** (one-to-many without flooding every host on the VLAN — NICs of
non-members drop the traffic in hardware and IGMP-snooping switches forward it
only to subscribers). Sender and every receiver use the same group:

```sh
# On the sender host
filecast send album.zip --multicast 239.1.2.3

# On every receiver host (same group)
filecast receive album.zip --multicast 239.1.2.3
```

On a multi-homed host (several NICs), pin the group to a specific interface by
its local IPv4 so the kernel doesn't pick the wrong one:

```sh
filecast send album.zip --multicast 239.1.2.3 --iface 192.168.1.10
filecast receive album.zip --multicast 239.1.2.3 --iface 192.168.1.10
```

**Loopback test** (sender and receiver on the same host — useful for
development):

```sh
# Receiver listens on 33401, sends RESEND back to the sender's bind port (33402)
filecast receive out.bin \
         --to 127.0.0.1 --port 33402 --bind-port 33401 &

# Sender listens on 33402, sends data to the receiver's bind port (33401)
filecast send in.bin \
         --to 127.0.0.1 --port 33401 --bind-port 33402
```

## How It Works

The sender announces the file — size, SHA-256, name, and a random session id —
then broadcasts it in MTU-sized chunks. Once the sender signals `FINISH`, each
receiver requests the chunks it missed, and every retransmission repairs all
receivers that missed that part at once. The file is written out (atomically)
only after its SHA-256 matches the announcement.

The full wire format lives in [docs/PROTOCOL.md](docs/PROTOCOL.md).

## Resuming an Interrupted Transfer

Start the receive with `--resume`. If it is then interrupted with Ctrl+C, or
times out with parts still missing, the receiver keeps what it has in
`<name>.part` (plus a `<name>.part.idx` record of which parts arrived) instead of
discarding it, and a re-run picks up where it left off — the transfer is matched
by the file's SHA-256, so it works even if the sender is restarted (a new
session):

```sh
filecast receive album.zip --resume
```

`--resume` is what enables the snapshot, so it has to be set on the *first* run
too, not just the retry: a plain `filecast receive` deletes its partial file when
it is interrupted. The snapshot is removed once the file completes and its
checksum verifies, and nothing is kept when no part arrived at all.

If the index cannot be written, the received bytes are still kept in
`<name>.part` and the receiver says so. Without an index that file cannot be
resumed: delete it, or pass `--overwrite`, before retrying.

A `<name>.part` that does not belong to the announced transfer (a snapshot of a
different file, a leftover from another tool) is never touched: the receiver
warns, ignores that announcement and keeps waiting. Delete the file, or pass
`--overwrite` to let the receiver replace it.

## Limitations

- The v3 wire format stores the file size and part index in 4-byte fields. The
  receiver enforces a 4 GiB cap on the announced file size; the sender rejects
  files that do not fit the current wire-size field.
- The sender streams payload from the source path after announcing its SHA-256.
  Do not modify, truncate, replace, or delete the source file until the transfer
  has finished, including any resend phase; otherwise receivers will reject the
  result with a checksum mismatch or the sender will abort on a read error.
- Receivers need enough free disk space for the in-progress `.part` file beside
  the final output. With `--resume`, the `.part` file and its `.part.idx` bitmap
  are kept after Ctrl+C or a timeout so a later run can continue. A hard kill
  (SIGKILL) or power loss mid-transfer can still lose the latest unflushed
  progress. The `.part`/`.part.idx` files use stable, predictable names in the
  working directory. The receiver refuses to write through a symlink or a
  pre-planted hardlink at those names, and it never truncates or deletes a
  `.part`/`.part.idx` it did not create itself (so an unauthenticated
  announcement cannot destroy a real snapshot), but still run it from a
  directory only you can write to.
- No authentication. Any host on the same LAN can announce a transfer and any
  receiver bound to the chosen port will accept it. The SHA-256 check catches
  accidental corruption, not a deliberately crafted stream.
- No encryption yet. The payload travels as plaintext UDP; treat the LAN as
  trusted.
- Designed for wired LANs. Wi-Fi access points transmit broadcast/multicast
  frames at a low basic rate without link-layer ACKs, so expect heavy loss
  over wireless. The sender's rate limit is open-loop (no congestion
  feedback) — pick `--rate` with your network in mind.

## Building from Source

### Requirements

- CMake 3.15+
- A C++17 compiler:
  - GCC 7+ or Clang 5+ on Linux/macOS,
  - MinGW64 GCC via [MSYS2](https://www.msys2.org/) on Windows,
  - or MSVC 2019+ through the Visual Studio CMake generator.
- pthreads (Linux/macOS).

### Build

```sh
git clone https://github.com/gistrec/filecast.git
cd filecast
git submodule update --init --recursive
cmake -S . -B build
cmake --build build --config Release
```

The binary lands at `build/filecast` (or `build\Release\filecast.exe` with the
multi-config Visual Studio generator).

### Tests

```sh
ctest --test-dir build --output-on-failure
```

Runs the unit tests, the loopback end-to-end test, and a lossy variant that
drops packets through a Python UDP proxy to exercise the RESEND branch. Pass
`-E e2e` to skip the e2e cases on Windows, where Winsock semantics break
two-process loopback.

## License

[MIT](LICENSE).
