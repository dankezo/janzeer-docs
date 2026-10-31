# jz — Command-Line Client Guide

`jz` is the official command-line client of the Janzeer blockchain: one native binary (Linux, Windows; no Java needed) or a jar for any JVM 17+. It reads the chain, follows it live, keeps a local **encrypted** wallet, sends transactions and looks after a node. It is open source (Apache-2.0, https://github.com/janzeerOrg/janzeer-cli) and built on the official Kotlin SDK, so everything it signs is byte-for-byte what every other Janzeer SDK would sign.

**Non-custodial.** Wallet secrets live only in encrypted files on your computer (PBKDF2-HMAC-SHA256 with 250 000 rounds and AES-256-GCM, the same vault format as the SDKs). The node receives signed transactions and never a key.

## 1. Install and verify

Download the archive for your platform from the releases page (https://github.com/janzeerOrg/janzeer-cli/releases) or from https://downloads.janzeer.org/cli/. Every release has a `SHA256SUMS` file signed with the project's minisign key, the same key that signs node releases:

```
RWQBrkWzg4V5n5wUBa9GNPpa95Z7WFT2EY5QrabMv/DP+KG+gJsPIgdr
```

```bash
minisign -Vm SHA256SUMS -P RWQBrkWzg4V5n5wUBa9GNPpa95Z7WFT2EY5QrabMv/DP+KG+gJsPIgdr
sha256sum -c SHA256SUMS --ignore-missing
tar xzf jz-<version>-linux-x64.tar.gz
sudo install -m 755 jz-<version>-linux-x64/jz /usr/local/bin/jz
jz completion bash > ~/.local/share/bash-completion/completions/jz      # or: zsh, fish
```

| Platform | Archive |
|---|---|
| Linux x86-64 | `jz-<v>-linux-x64.tar.gz` (glibc 2.34+); Arch Linux: `janzeer-cli-bin-<v>-1-x86_64.pkg.tar.zst` |
| Linux arm64 (Raspberry Pi and other boards) | `jz-<v>-linux-arm64.tar.gz` |
| Windows x64 | `jz-<v>-windows-x64.zip` |
| macOS | the jar (no native build yet) |
| Any JVM 17+ | `jz-<v>.jar` — `java -jar jz-<v>.jar …` |

Node operators get it with the node: bundles after node 0.1.10 ship `jz` next to the `janzeer` binary.

## 2. First steps

```bash
jz info                       # mainnet through explorer.janzeer.org: version, tip, epoch, validators, peers, sync
jz block tip --txs            # the newest block and its transactions
jz address 0x… --txs          # balance, nonces, pending count, history
jz validators --active        # the current producer set
jz watch blocks               # live feed; Ctrl-C to stop
```

Add `--json` to any command for the node's raw JSON, one document on stdout; errors go to stderr as JSON too. `jz balance 0x…` and `jz nonce 0x…` print a single value.

## 3. Wallets

```bash
jz wallet new                 # 12-word phrase, shown ONCE; stored encrypted as ~/.config/janzeer/wallets/main.json
jz wallet new --name savings --words 24
jz wallet import --name old --mnemonic "…"      # or --private-key HEX, or --vault-file blob.json
jz wallet list                # names and addresses, no password needed
jz wallet show main --verify  # opens the vault and re-derives the address
jz wallet export main --blob  # the bare SDK vault blob, usable by the TypeScript/Dart/Python/Kotlin SDKs
jz wallet export main --reveal   # prints the phrase after you type "reveal"
```

The password is asked on the terminal without echo. Scripts use `--password-file FILE` or `JZ_PASSWORD_FILE` (first line of the file). There is no `--password` option, on purpose: command lines end up in shell history and process lists.

**Write the phrase down.** The wallet file holds only the encrypted secret; without the phrase and without the password nothing can recover the coins.

## 4. Sending

```bash
jz send 0xRECIPIENT 12.5 --memo "invoice 7" --wait
jz token create --symbol JZX --name "My token" --decimals 2 --mint 100000 --wait
jz token transfer <tokenId> 250 0xRECIPIENT --wait
jz validator register --key <nodeKey> --wait     # pays the 2,000 JNZ deposit, which is NEVER refunded
jz validator exit --key <nodeKey>
```

Every write follows one path: the wallet is opened → the node's network id is checked against your profile → the nonce comes from the node (or `--nonce`) → the fee comes from the node's estimate (a fixed fee cannot be changed; a minimum may be raised with `--fee`) → the SDK builds and signs → a summary is shown → you confirm (`--yes` skips it) → the transaction is posted → with `--wait`, jz waits until the block is committed and prints the block height. `--dry-run` stops after signing and prints the exact request body. A nonce the node did not expect is corrected once automatically unless you set `--nonce` yourself.

Token amounts are whole numbers of base units: with `--decimals 2`, `250` means 2.50.

## 5. Looking after a node

```bash
jz --node http://localhost:7019 node status      # version, sync, tip, peers, health, update availability
jz --profile local node sync                     # exit 4 while not SYNCHRONIZED
jz --profile local node update                   # exit 10 when a newer release exists (runs update.sh --check)
jz --profile local node update --run             # downloads, verifies the signature, swaps the binary, restarts the service
jz --profile local node logs -f
```

`node update` and `node logs` need the node's install directory: `--node-dir`, `JZ_NODE_DIR`, `node_dir` in the profile, or the bundle directory the `jz` binary itself sits in.

## 6. Profiles and configuration

`jz config init` writes `~/.config/janzeer/jz.toml` (`%APPDATA%\janzeer\jz.toml` on Windows):

```toml
default_profile = "mainnet"
default_wallet  = "main"

[profiles.mainnet]
node = "https://explorer.janzeer.org"
network_id = "janzeer"

[profiles.local]
node = "http://localhost:7019"
network_id = "janzeer"
node_dir = "/opt/janzeer"
```

Node selection, first wins: `--node URL` → `JZ_NODE` → `--profile NAME` → `JZ_PROFILE` → `default_profile` → mainnet. A node on another network than the profile declares is refused (exit 9). Global options may be written anywhere on the line.

## 7. Exit codes

| Code | Meaning |
|---|---|
| 0 | ok |
| 1 | unexpected error |
| 2 | usage error or cancelled confirmation |
| 3 | node unreachable |
| 4 | node busy or not ready (rate limit, not synchronized, health not UP) |
| 5 | transaction rejected by the node |
| 6 | not found |
| 7 | finality timeout — `jz tx <hash> --wait` keeps waiting |
| 8 | wallet problem (missing, wrong password, no terminal for the prompt) |
| 9 | network mismatch between node and profile |
| 10 | update available |
| 130 | interrupted |

## 8. Developer tools

```bash
jz key derive --mnemonic "…" [--reveal]          # address and keys for a phrase (Janzeer derivation, path m/0/0/0)
jz key sign --hash HEX --wallet main             # RFC-6979 low-S DER signature, Base64 — the node's format
jz key verify --hash HEX --signature B64 --public-key HEX
jz vectors check                                 # reproduces the public conformance vectors with the SDK inside jz
```

The SDK page of the Developer Guide describes the same operations as library calls.
