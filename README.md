![multisig-IXCoin IXCoin Core 0.9.3 tree](assets/ixcoin-wallet-desktop-self-custody-app-banner.png)

# multisig-IXCoin: IXCoin Core 0.9.3 Multisig Tree

The IXCoin Core 0.9.3 integration tree for multisig setups. The downloads below are the companion iXcoin Wallet desktop app for Ixcoin (IXC).

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


## What this repository does

multisig-IXCoin is an IXCoin Core integration tree on the 0.9.3 branch, prepared for multisig setups. It is written in C++ and released under the MIT license. The README in the repository credits the original IXCoin Core developers and the 2014 foundation note.

Multisig means a rule where more than one key must sign before coins can move. The tree keeps the node and wallet code of the 0.9.3 line so that a group can study and build multisig arrangements on the Ixcoin chain. The Ixcoin chain itself is the same chain you reach with the current desktop wallet; coins in a multisig address are ordinary IXC on that chain.

The repository is source code for developers, multisig operators and researchers. It is not the install source for the desktop wallet that most holders use. Download the companion iXcoin Wallet app from the release page for daily holding, sending and swapping. For the safety rules around keys and backups, read the [ixcoin wallet safety guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md).

## Who uses it

Developers use the tree to read the 0.9.3 wallet and RPC code and to work on multisig support for the IXcoin network. The branch keeps the older code base that predates later Bitcoin Core changes, so it is a useful reference when comparing how multisig rules behave across versions.

Multisig operators use the tree to plan a shared wallet where several people hold a key and agree before funds move. The tree holds the node, wallet and RPC code needed to build and test such a setup. The [ixcoin wallet backup guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md) covers the general rules for files and copies.

Researchers and long-time holders use the repository to study the early Ixcoin code base and the multisig tools that existed around it. The [ixcoin history guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-history-2011.md) places the 2011 launch and the 2014 foundation note in order.

The companion wallet is the official desktop app for Windows, macOS and Linux. It holds keys in the wallet.dat file on the user's computer and includes Import Private Key, backup, restore and swap features. The [ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md) covers those features.

## Setup

Building the tree from source needs a C++ toolchain, the build dependencies and the time to compile it. The repository follows the layout of the IXCoin Core line it comes from, with its own build notes in the tree.

1. Install a C++ compiler and the build tools for your system.
2. Clone the repository and check out the 0.9.3 branch.
3. Read the build notes in the repository for your operating system.
4. Build the node and wallet binaries.
5. Start the node and let it sync with the Ixcoin chain.

Build the tree on a test machine first and confirm that the node syncs before you plan a live multisig arrangement. Record the branch and commit you build, and keep the build notes with the key plan so the group can rebuild the same code later.

Multisig testing needs more than one key and more than one person or device to sign. Plan the keys and the backups before any coin arrives. For the files that hold keys in the official desktop app, read the [wallet.dat guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-dat-file.md).

For holding and sending IXC with the supported desktop app, get the current release from the [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest) and check its SHA-256 value before you open the file.

## Contents

The tree keeps the usual IXCoin Core layout. The src folder holds the node, wallet and RPC code, including the multisig additions. The doc folder holds the build and usage notes. The contrib folder holds helper scripts and deployment tools. The share folder holds the node configuration and seed data that ships with the code base.

The branch of this repository is the 0.9.3 line. The repository history holds 170 commits, and the README credits the original IXCoin Core developers and the 2014 foundation note. For the merged-mining tree, see the [ixcore repository](https://github.com/iXcoin-core/ixcore) and the [ixcoin merged mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md).

## Documentation and license

The source code in this repository is released under the [MIT license](https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE). The tree is maintained by the [iXcoin-core account](https://github.com/iXcoin-core).

Start with the [ixcoin wallet safety guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md) for the rules about keys, backups and downloads. The [ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md) explains the desktop app, and the [non-custodial guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-non-custodial.md) explains why your keys stay on your own computer.

For the chain basics, read [what is Ixcoin](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md). For the state of the chain, read the [ixcoin network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md). For the current wallet, use the [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest).

The official desktop wallet for Ixcoin (IXC) is available for Windows, macOS and Linux. Check the [ixcoin reputation explained](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-reputation-scam.md) page for the record around the 2011 launch, and the [ixcoin vs Bitcoin guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-vs-bitcoin.md) for how the chains differ.
