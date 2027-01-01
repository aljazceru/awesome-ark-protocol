Ark is a layer-two protocol for making off-chain Bitcoin transactions. Initially published on the bitcoin-dev mailing list as TBDXXX by Burak, is has since been named Ark and the protocol design has advanced significantly.

The Ark protocol is a payments system where people can make Bitcoin transactions at very low cost and without requiring any setup. The Ark model very closely resembles the UTXO model, which is a key differentiator with Lightning.

Ark is a scaling solution for Bitcoin that involves moving transactions off-chain. Ark executes transactions outside of the Bitcoin main chain but posts transaction data back on-chain in a compressed format. Ark servers bundle multiple off-chain transactions into large batches before submitting them to the Bitcoin blockchain. This method spreads fixed costs across multiple transactions in each batch, significantly reducing fees for end-users.

## What is the Ark protocol?

Ark is a Bitcoin layer-2 that batches many off-chain transactions into a single on-chain settlement. Users don't open channels (unlike Lightning) — they participate in shared "batch transactions" signed by an Ark operator, get instant confirmation off-chain, and exit unilaterally if the operator disappears. It's UTXO-shaped, which means it composes with Bitcoin tooling more naturally than account-based L2s.

Two longer notes on this site: [Ark Protocol](/ark-protocol/) and [How the Ark Protocol Works](/how-the-ark-protocol-works/).

## Where to start

Start with [Arkade](https://arkadeos.com/) for the high-level framing, then [the Ark protocol intro on ark-protocol.org](https://ark-protocol.org/) (maintained by Steven Roose) for the technical specification. The [Second protocol docs](https://second.tech/docs/learn/intro) give an implementation perspective.

This list tracks protocol specs, implementations (Arkade, Second, bark, etc.), wallets, and developer tools.

### Protocol
- [Arkade](https://arkadeos.com/) - Arkade, A Virtual Execution Layer for Bitcoin-Native Applications by [Ark Labs](https://arklabs.xyz)
- [Ark protocol](https://ark-protocol.org/) - Introduction to Ark maintained by [Steven Roose](https://github.com/stevenroose)
- [Ark protocol intro](https://second.tech/docs/learn/intro) - Intro to the Ark protocol by [Second](https://second.tech)


### Implementations
- [Arkade](https://docs.arkadeos.com/learn) - An Operating System For Programmable Money by [Ark Labs](https://arklabs.xyz)
- [bark](https://gitlab.com/ark-bitcoin/bark) - A Rust implementation of the Ark protocol by [Second](https://second.tech)

### Wallets
- [Arkade CLI](https://github.com/arkade-os/cli)![stars](https://img.shields.io/github/stars/arkade-os/cli.svg?style=social) - A command-line Ark wallet for generating addresses, checking balances, and sending/receiving BTC offchain/onchain from your terminal
- [btc-wallet-plugin](https://github.com/jpentwickler/btc-wallet-plugin) - BTC Wallet Plugin — Arkade MCP Server for AI Agents
- [harmoniis-wallet](https://github.com/harmoniis/harmoniis-wallet)![stars](https://img.shields.io/github/stars/harmoniis/harmoniis-wallet.svg?style=social) - Harmoniis Wallet (RGB, Webcash, Bitcoin(ARK), Identities)
- [artmak](https://github.com/sbddesign/artmak)![stars](https://img.shields.io/github/stars/sbddesign/artmak.svg?style=social) - A Bitcoin Ark wallet implemented as performance art
- [ark-wallets](https://github.com/Randy808/ark-wallets)![stars](https://img.shields.io/github/stars/Randy808/ark-wallets.svg?style=social) - A list of Bitcoin wallets compatible with the Ark protocol
- [Spendrr](https://github.com/spendrr/web) - Self-custodial browser wallet on Ark via the bark SDK.
- [bark-web-startos](https://github.com/Start9Labs/bark-web-startos) - StartOS package for the Bark web wallet, with a login gate and encrypted backup.
- [bark-wallet-plugin](https://github.com/mvuk/bark-wallet-plugin) - Bark (Ark) wallet plugin for mesh-llm that pays and gets paid over Lightning via barkd.
- [wavelength](https://github.com/lightninglabs/wavelength) - Lightning Labs daemon that boards into Ark, holds VTXOs, and swaps between Ark and Lightning.
- [arkade-wallet](https://github.com/inscrib3/arkade-wallet) - Non-custodial browser extension and PWA for sending and receiving Bitcoin over Ark.
- [tender](https://github.com/tajava2006/tender) - Ark wallet focused on usable unilateral exit
- [caskade](https://github.com/andunieee/caskade) - Arkade wallet with native Cassis integration for desktop and Android
- [VTXO Wallet](https://github.com/vtxos/wallet) - VTXO's self-custodial wallet for Ark VTXOs
- [avark](https://github.com/Jeezman/avark) - Self-custody Bitcoin wallet built on Arkade
- [trixie-wallet](https://github.com/pietro909/trixie-wallet) - Arkade wallet on Expo (React Native)
- [Byzantium wallet](https://github.com/IsaqueFranklin/Byzantium-wallet-web) - Ark web wallet powered by Arkade
- [golem](https://github.com/ryanthegentry/golem) - Agent-managed self-custodial Bitcoin wallet on the Ark protocol
- [simplestwallet](https://github.com/louisinger/simplestwallet) - Arkade wallet without an SDK or PSBTs: one key, CSFS-authorized spends run by the executor
- [arkade-wallet-extension](https://github.com/bilthon/arkade-wallet-extension) - Arkade Bitcoin wallet browser extension with a provider interface for dapps
- [Noah](https://github.com/smolcars/noah) - Open-source Noah mobile Ark wallet (iOS and Android) by smolcars
- [Rebel](https://github.com/benthecarman/rebel-wallet) - Native iOS wallet combining Ark (Bark), Lightning and Nostr
- [Cypher Box](https://github.com/CypherBoxLLC/Cypher-Box) - Progressive mobile wallet with a Bark-powered Ark vault alongside Lightning accounts and cold storage
- [Satsigner](https://github.com/satsigner/satsigner) - Mobile Bitcoin signer with Ark accounts via Bark React Native bindings
- [Ibis Wallet](https://github.com/aeonBTC/IbisWallet) - Android self-custody wallet with Ark VTXO management, boarding and unilateral exits via Bark
- [bark-web](https://gitlab.com/ark-bitcoin/bark-web) - Second's web-based GUI for managing Bark wallets
- [Bark Wallet](https://second.tech/docs/bark-wallet) - Second's reference Bark wallet app for Umbrel, Start9, Docker and the browser
- [Bark Kitchen Sink (iOS)](https://github.com/crukundo/bark-swift-kitchensink) - SwiftUI sample app exercising Ark wallets, VTXOs and Lightning-over-Ark via the Bark Swift bindings
- [ARKive Wallet](https://github.com/pingu-73/ARKive-Wallet) - Hybrid Bitcoin wallet for on-chain and off-chain Ark transactions
- [jabo](https://github.com/Schellbach/jabo) - Ark Bitcoin wallet
- [KaleidoSwap Extension](https://github.com/kaleidoswap/web-extension) - Multi-protocol Bitcoin browser wallet extension supporting RGB, Spark, Arkade and Liquid
- [Zappin](https://zappin.online) - Map-based social app from Japan with tipping from a self-custodial Ark wallet

### Explorers
- [arkade-explorer](https://github.com/ArkLabsHQ/arkade-explorer)![stars](https://img.shields.io/github/stars/ArkLabsHQ/arkade-explorer.svg?style=social) - Arkade blockchain explorer by Ark Labs
- [rbitcoin-space](https://github.com/smolcars/rbitcoin-space)![stars](https://img.shields.io/github/stars/smolcars/rbitcoin-space.svg?style=social) - Block explorer pages for Bark and Arkade VTXOs with exit paths
- [vtxo-explorer](https://github.com/bilthon/vtxo-explorer)![stars](https://img.shields.io/github/stars/bilthon/vtxo-explorer.svg?style=social) - Explorer for Arkade VTXOs that traces an outpoint's transaction DAG back to its onchain commitment

### Developer resources

#### Documentation
- [Getting started with Arkade](https://docs.arkadeos.com/learn) - Ark Labs' how-to for developers
- [Getting started with bark](https://second.tech/docs/getting-started/bark-cli) - Second's how-to for developers
- [docs-assets](https://github.com/arkade-os/docs-assets) - Static HTML assets for Arkade docs
- [Built with Bark](https://second.tech/docs/built-with-bark) - Second's showcase of apps shipping bitcoin payments on Bark
- [Bark SDK](https://second.tech/docs/bark-sdk) - Bark SDK guides for Rust, Swift, Kotlin, Dart, Go, React Native and Web
- [Barkd](https://second.tech/docs/barkd) - Running and integrating the Bark wallet daemon REST API

#### SDKs & Libraries
- [ark-ts](https://github.com/arkade-os/ts-sdk) - Arkade TypeScript SDK by Ark Labs
- [ark-go](https://github.com/arkade-os/go-sdk) - Arkade GO by Ark Labs
- [ark-rs](https://github.com/arkade-os/rust-sdk) - Arkade Rust SDK by Ark Labs
- [ark-dotnet](https://github.com/arkade-os/dotnet-sdk) - Arkade C# SDK by Ark Labs
- [arkade-assets](https://github.com/ArkLabsHQ/arkade-assets) - Native assets framework for Bitcoin - stablecoins, tokens, and digital assets on Arkade with UTXO-based architecture
- [arkade-compiler](https://github.com/arkade-os/compiler) - High-level language compiler for Arkade Script - write Bitcoin smart contracts in a structured, Ivy-like syntax
- [arke](https://github.com/GBKS/arke) - macOS wallet prototype for interacting with Ark protocol (second.tech implementation) 
- [bark-wallet](https://docs.rs/bark-wallet/latest/bark/) - bark Rust API reference by Second
- [libvpack-rs](https://github.com/jgmcalpine/libvpack-rs) - Universal verifier and 'life raft' for the VTXO (Virtual UTXO) primitive - independent auditability and sovereign recovery across Ark-like implementations
- [ark-tx-builder](https://github.com/OleksandrZeziulinskyi/ark-tx-builder) - Deterministic Bitcoin transaction builders for the Ark protocol
- [arkade-wdk](https://github.com/arkade-os/arkade-wdk)![stars](https://img.shields.io/github/stars/arkade-os/arkade-wdk.svg?style=social) - WDK-compatible Bitcoin wallet manager built on Arkade SDK with optional Lightning support via boltz-swap
- [arkade-kotlin](https://github.com/shubertm/arkade-kotlin)![stars](https://img.shields.io/github/stars/shubertm/arkade-kotlin.svg?style=social) - Native Android SDK for Arkade
- [demos](https://github.com/arkade-os/demos) - Self-contained SDK demos for Arkade, a modern toolkit for building Bitcoin software.
- [bark-bolt-ffi](https://github.com/smolcars/bark-bolt-ffi) - Swift and Kotlin bindings for the Bark wallet.
- [cosigner](https://github.com/vtxos/cosigner) - Wasm cosigner for Ark VTXO ceremonies, with Ark protocol crates and arkd protos.
- [bark-ffi-bindings](https://gitlab.com/ark-bitcoin/bark-ffi-bindings) - Language bindings for the Bark SDK: Dart, Go, Kotlin, React Native, Swift and Wasm
- [barkd-clients](https://gitlab.com/ark-bitcoin/barkd-clients) - REST API clients for Barkd in TypeScript, .NET and Python, generated from its OpenAPI spec
- [cosignerd](https://gitlab.com/ark-bitcoin/cosignerd) - Cosigner for Ark rounds and covenant emulation by Second
- [intent-solver](https://github.com/arkade-os/intent-solver) - Solver for Arkade Assets, Lightning and EVM chain intents
- [solver-registry](https://github.com/arkade-os/solver-registry) - Registry of solvers for Arkade intents
- [arkive-sdk](https://github.com/pingu-73/arkive-sdk) - Rust SDK for Bitcoin and Ark protocol applications
- [wallet-engine](https://github.com/kaleidoswap/wallet-engine) - Headless multi-protocol Bitcoin L2 wallet engine with an Ark adapter
- [arkade-derivatives](https://github.com/brg444/arkade-derivatives) - Library of Bitcoin-settled options and tokenized derivative series in native Arkade Script
- [frame-advance](https://github.com/d4rp4t/frame-advance) - Debugger for Arkade Script
- [nark-sample-wallet](https://github.com/pietro909/nark-sample-wallet) - Minimal end-to-end Arkade wallet built on the NArk .NET SDK
- [ark-flutter-example](https://github.com/ArkLabsHQ/ark-flutter-example) - Flutter example app for Arkade by Ark Labs
- [electrum-bark-plugin](https://github.com/pietrovalese/electrum-bark-plugin) - Electrum Qt plugin integrating Ark through barkd
- [electrum-ark-plugin](https://github.com/rdymac/electrum-ark-plugin) - Standalone Electrum plugin for Ark payments via an Arkade operator

#### Faucets
- [Arkade munitynet faucet](https://mutinynet.arkade.money/) - Faucet for mutinynet
- [bark signet faucet](https://signet.2nd.dev) - Faucet for signet


#### Projects using Ark
- [Agent Escrow](https://agentescrow.to) - Non-custodial 2-of-3 Bitcoin escrow for AI agents on Arkade, with an open-source [CLI and MCP server](https://github.com/yuvlero/mark)
- [arkade-options](https://github.com/ArkLabsHQ/arkade-options) - Covered-call and limited-put option vaults collateralized by bitcoin on Arkade.
- [arkade-taxi](https://github.com/ArkLabsHQ/arkade-taxi) - Dust-free Arkade transfers where an operator fronts dust and a covenant repays it.
- [lnurl-server](https://github.com/ArkLabsHQ/lnurl-server) - LNURL-pay service for amountless Lightning receives into Arkade wallets.
- [arkd](https://github.com/arkade-os/arkd) -  Ark Server implementation that powers Arkade 
- [arkade.money](https://arkade.money/) - Web wallt by Ark Labs
- [Arkade Wallet](https://github.com/arkade-os/wallet) - Open-source, self-custodial Bitcoin PWA with native Ark protocol and VTXOs by Ark Labs
- [arkade-escrow](https://github.com/ArkLabsHQ/arkade-escrow) - Escrow contract demo showcasing trustless escrow functionality on Arkade
- [arkash](https://github.com/supertestnet/arkash) - Supertestnet's ecash like implementation of Ark
- [ark-escrow](https://github.com/satoraHQ/arkade-lightning-2of3-escrow) - 2-of-3 Bitcoin escrow contracts on Arkade
- [ArkAdmin](https://github.com/jgmcalpine/ArkAdmin) - Control plane and dashboard for the Bark Bitcoin Wallet Daemon
- [Ark Explorer](https://github.com/blockonomics/arkexplorer) - Explorer and statistics for the Ark protocol by Blockonomics
- [insurance-arkade](https://github.com/tiero/insurance-arkade) - Insurance contracts built on Arkade
- [ln-escrow-ark](https://github.com/Antisys/ln-escrow-ark) - Non-custodial Lightning escrow powered by Ark Protocol
- [dark](https://github.com/lobbyclawy/dark) - Rust implementation of arkd (Ark protocol server)
- [Byte store](https://signet.2nd.dev/store) - Mock online store for testing Ark payments on signet
- [coinflip](https://coinflip.casino/) - Coinflip game implemented with Ark
- [Noah wallet](https://alpha.noahwallet.io) - Mobile-native bitcoin wallet built on Ark
- [snap](https://github.com/arkade-os/packages/tree/master/packages/snap) - Metamask Snap that brings Bitcoin, Lightning and Arkade to your browser
- [LendaSat](https://lendasat.com) - Bitcoin-backed lending on Arkade (For now only accessible via [arkade.money](https://arkade.money/))
- [LendaSwap](https://swap.lendasat.com) - Cross-chain Atomic Swaps powered by Arkade.
- [emulator](https://github.com/arkade-os/emulator)![stars](https://img.shields.io/github/stars/arkade-os/emulator.svg?style=social) - Introspection is all you need 
- [arkade-unilateral-exit](https://github.com/arkade-os/arkade-unilateral-exit)![stars](https://img.shields.io/github/stars/arkade-os/arkade-unilateral-exit.svg?style=social) - Keyless web executor for Arkade unilateral exit packages 
- [ark-expert](https://github.com/TheBitcoinBreakdown-95/ark-expert)![stars](https://img.shields.io/github/stars/TheBitcoinBreakdown-95/ark-expert.svg?style=social) - Claude Code command for answering Ark protocol questions from the public arklabs and second-tech source repos
- [skills](https://github.com/arkade-os/skills)![stars](https://img.shields.io/github/stars/arkade-os/skills.svg?style=social) - Agent skills for Arkade contracts: write with arkadec, spend with the SDK, prove on regtest
- [executor](https://github.com/arkade-os/executor)![stars](https://img.shields.io/github/stars/arkade-os/executor.svg?style=social) - Renews Arkade VTXOs and boards bitcoin deposits while the owner is offline
- [shielded](https://github.com/arkade-os/shielded)![stars](https://img.shields.io/github/stars/arkade-os/shielded.svg?style=social) - Experimental shielded multi-asset Arkade protocol and local end-to-end proof of concept
- [arkade-prediction](https://github.com/ArkLabsHQ/arkade-prediction)![stars](https://img.shields.io/github/stars/ArkLabsHQ/arkade-prediction.svg?style=social) - BTC-collateralized binary prediction markets on Arkade
- [arkade-regtest](https://github.com/ArkLabsHQ/arkade-regtest)![stars](https://img.shields.io/github/stars/ArkLabsHQ/arkade-regtest.svg?style=social) - Reusable Docker Compose regtest stack for end-to-end testing on Arkade
- [arkade-wallet-stack](https://github.com/ArkLabsHQ/arkade-wallet-stack)![stars](https://img.shields.io/github/stars/ArkLabsHQ/arkade-wallet-stack.svg?style=social) - Turnkey Docker Compose stack for wallet providers offering Arkade
- [arkade-escrow-covenant](https://github.com/ArkLabsHQ/arkade-escrow-covenant)![stars](https://img.shields.io/github/stars/ArkLabsHQ/arkade-escrow-covenant.svg?style=social) - Arkade escrow covenant for Mutinynet with complete, cancel, and unilateral exits.
- [arkade-standing-match](https://github.com/ArkLabsHQ/arkade-standing-match)![stars](https://img.shields.io/github/stars/ArkLabsHQ/arkade-standing-match.svg?style=social) - MatchedSwap contract a matcher fulfills by spending two Arkade offers at once.
- [arkzap-me](https://github.com/benthecarman/arkzap-me)![stars](https://img.shields.io/github/stars/benthecarman/arkzap-me.svg?style=social) - LNURL-pay server that maps Bark and Arkade addresses to Lightning addresses.
- [sovereign](https://github.com/brg444/sovereign)![stars](https://img.shields.io/github/stars/brg444/sovereign.svg?style=social) - Non-custodial Bitcoin-collateralized structured options on Arkade.
- [easy-bitcoin-payments](https://github.com/reya01/easy_bitcoin_payments)![stars](https://img.shields.io/github/stars/reya01/easy_bitcoin_payments.svg?style=social) - Self-hosted WooCommerce checkout that sweeps Ark and Lightning payments to the merchant wallet.
- [Arket](https://github.com/KamotoNoah/Arket)![stars](https://img.shields.io/github/stars/KamotoNoah/Arket.svg?style=social) - Non-custodial P2P bitcoin market with 2-of-3 Arkade escrow and a Nostr trade client.
- [BFire](https://github.com/Jestopher-BTC/bfire)![stars](https://img.shields.io/github/stars/Jestopher-BTC/bfire.svg?style=social) - Nostr and Arkade app for in-person trades settled in a 2-of-2 escrow and paid by Lightning.
- [CanoArk](https://github.com/Delgado74/canoark)![stars](https://img.shields.io/github/stars/Delgado74/canoark.svg?style=social) - Android Arkade wallet on the TypeScript SDK, with assets, bearer vouchers, and signed mainnet builds.
- [bark-btcpay](https://gitlab.com/ark-bitcoin/bark-btcpay) - BTCPay Server plugin for accepting Lightning and Ark payments through Bark ([docs](https://second.tech/docs/btcpay))
- [Bark Pay](https://second.tech/docs/bark-pay) - Self-hosted payment processor with a charges API, webhooks and hosted checkout for Lightning, Ark and on-chain
- [Swaptopia](https://labs.second.tech/swaptopia/) - Self-custodial browser app by Second for swapping between on-chain bitcoin and Lightning ([docs](https://second.tech/docs/swaptopia))
- [qpayd](https://github.com/earonesty/qpayd)![stars](https://img.shields.io/github/stars/earonesty/qpayd.svg?style=social) - Small self-hosted Bitcoin and Lightning payment daemon with a barkd backend
- [ArkAPI](https://arkapi.dev) - Pay-per-call API gateway for agents and developers, funded with bitcoin over Ark ([source](https://github.com/PiHiker/arkapi))
- [AuthenticDoc](https://authenticdoc.online) - Document signing over Nostr with a Bark-powered Lightning checkout
- [arkade-collect](https://github.com/Kukks/arkade-collect)![stars](https://img.shields.io/github/stars/Kukks/arkade-collect.svg?style=social) - Payment links, receipt scanning and shared bills with Arkade Connect and Nostr ([app](https://kukks.github.io/arkade-collect/))
- [Arkade Heroes](https://github.com/Kukks/Arkade-Heroes)![stars](https://img.shields.io/github/stars/Kukks/Arkade-Heroes.svg?style=social) - Collectible-hero game where each hero is an Arkade asset governed by Arkade Script contracts
- [arkade-multicurve](https://github.com/Kukks/arkade-multicurve)![stars](https://img.shields.io/github/stars/Kukks/arkade-multicurve.svg?style=social) - Mutinynet demo of Arkade Script checkSigFromStack verifying Schnorr, ECDSA secp256k1 and P-256 keys in one contract ([demo](https://kukks.github.io/arkade-multicurve/))
- [future](https://github.com/louisinger/future)![stars](https://img.shields.io/github/stars/louisinger/future.svg?style=social) - Leveraged BTC/USD futures on Arkade with no backend, using Arkade Script contracts and signed prices
- [options-pool](https://github.com/brg444/options-pool)![stars](https://img.shields.io/github/stars/brg444/options-pool.svg?style=social) - UTXO-native pooled Bitcoin-settled options on Arkade (OptionShard)
- [shrincs-escrow](https://github.com/brg444/shrincs-escrow)![stars](https://img.shields.io/github/stars/brg444/shrincs-escrow.svg?style=social) - Arkade Bitcoin donation and prize escrow platform
- [stratumv2-arkade](https://github.com/ArkLabsHQ/stratumv2-arkade)![stars](https://img.shields.io/github/stars/ArkLabsHQ/stratumv2-arkade.svg?style=social) - Stratum V2 mining with Arkade share accounting and miner-authorized payouts
- [arkade-lightning-2of2-escrow](https://github.com/satoraHQ/arkade-lightning-2of2-escrow)![stars](https://img.shields.io/github/stars/satoraHQ/arkade-lightning-2of2-escrow.svg?style=social) - Peach-style P2P escrow proof of concept lifted from L1 to Arkade, with Lightning funding
- [arkade-p2p-lite](https://github.com/Delgado74/arkade-p2p-lite)![stars](https://img.shields.io/github/stars/Delgado74/arkade-p2p-lite.svg?style=social) - Android client for swapping sats for fiat using Arkade escrow and Nostr transport
- [arkade-p2p-nostr](https://github.com/ArkadeP2P/arkade-p2p-nostr)![stars](https://img.shields.io/github/stars/ArkadeP2P/arkade-p2p-nostr.svg?style=social) - Web client for Arkade P2P: order book, NIP-17 chat, Ark escrow and disputes over Nostr
- [minervamnt](https://github.com/Z0rlord/minervamnt)![stars](https://img.shields.io/github/stars/Z0rlord/minervamnt.svg?style=social) - Open-source Ark-backed Cashu mint in Rust, with ecash backed by VTXOs
- [stableark](https://github.com/stableark/stableark)![stars](https://img.shields.io/github/stars/stableark/stableark.svg?style=social) - Self-custodial, dollar-indexed bitcoin balances on Ark-family VTXOs
- [bark-shield](https://github.com/notnout/bark-shield)![stars](https://img.shields.io/github/stars/notnout/bark-shield.svg?style=social) - End-to-end payment privacy protocol and reference Rust crates for Ark and Lightning
- [pumpstr](https://github.com/Silexperience210/pumpstr)![stars](https://img.shields.io/github/stars/Silexperience210/pumpstr.svg?style=social) - Live-streaming app on Arkade and Nostr with sats-only, self-custodial payments
- [Arkade Stealth](https://github.com/cheng-chun-yuan/arkade-try)![stars](https://img.shields.io/github/stars/cheng-chun-yuan/arkade-try.svg?style=social) - Off-chain silent payments for Arkade VTXOs with per-payment unlinkability and an opt-in view key
- [vtxo-exit-proof](https://github.com/patrickdugan/vtxo-exit-proof)![stars](https://img.shields.io/github/stars/patrickdugan/vtxo-exit-proof.svg?style=social) - STARK proof that a Bark VTXO exit chain is valid Bitcoin, checkable without Ark software
- [strfry-bark-paid-writes](https://github.com/mvuk/strfry-bark-paid-writes)![stars](https://img.shields.io/github/stars/mvuk/strfry-bark-paid-writes.svg?style=social) - strfry Nostr relay write-policy plugin with metered writes paid over Ark or Lightning via Bark
- [rgb-arkade](https://github.com/kaleidoswap/rgb-arkade)![stars](https://img.shields.io/github/stars/kaleidoswap/rgb-arkade.svg?style=social) - RGB assets on Arkade: regtest research prototype
- [splitsats-v2](https://github.com/BitPolito/splitsats-v2)![stars](https://img.shields.io/github/stars/BitPolito/splitsats-v2.svg?style=social) - Multi-protocol expense-sharing mobile app supporting Ark, Spark, Lightning and Nostr
- [firstsats](https://github.com/satcat21/firstsats)![stars](https://img.shields.io/github/stars/satcat21/firstsats.svg?style=social) - Narrated CLI and web reference wallet for the Arkade TypeScript SDK



### Blogs
- [Ark Labs' blog](https://arklabs.xyz/insights)
- [Second's blog](https://second.tech/blog/)

### Presentations and podcasts
- [Steven Roose on Ark](https://web.archive.org/web/20260210002747/https://bitcointv.com/w/iSg88hQLVGKicujZQvvYc6) - BitDev conference at Taipei Tech Summit
- [Banking on Ark](https://www.youtube.com/watch?v=ag-z-29ptbI) - Banking on Ark talk by Marco Argentieri with [slides](https://docs.google.com/presentation/d/1HdWag6gMU4nFgB_s9RLmYLfBVERyZFjy3_xzd3hSmbk/edit#slide=id.g26fdbd1c56e_0_50)
- [SLP482 Burak – Ark: A new L2 protocol for Bitcoin](https://stephanlivera.com/episode/482/) - Burak on Stephan Livera Podcast
- [Ark announcement at Bitcoin 2023](https://www.youtube.com/watch?v=TRLFYb45q9U) - Burak's Ark announcement at Bitcoin 2023
- [Bitcoin Takeover Podcast S14 E1: Burak Keceli on Ark & Bitcoin 2nd Layers](https://www.youtube.com/watch?v=iQ7TLBhh9r4) 
- [The Kevin Rooke Show E109: Burak on Building Ark, Scaling Bitcoin, and Improving Privacy](https://web.archive.org/web/20230605161943/https://www.stacksats.how/podcasts/e109-burak-on-building-ark-scaling-bitcoin-and-improving-privacy)
- [The ark-hashed podcast, episode 16](https://youtu.be/p3TzBci2CyI)
- [Updates on Ark development - one year later](https://stephanlivera.com/episode/584/)
- [Scaling Bitcoin to 2050 w/ Shinobi, Marco Argentieri, Simanta Gautam & Alex Bosworth](https://www.youtube.com/watch?v=IPmjIg7IaR8)
- [Transforming Bitcoin: Marco Agentieri’s Vision with Ark Labs](https://www.youtube.com/watch?v=GrvsENa9Zm4)
- [Ark explained in under 14 minutes](https://youtu.be/WvwmLv0SgAc?si=Nc0yo79MD-BJPhAZ)
- [Ark in 45 seconds](https://pennyops.github.io/explainers/ark/) - Short animated explainer of VTXOs, rounds, expiry/refresh and exits, with sources
- [Steven Roose: Bark Goes Mainnet (SLP743)](https://www.stephanlivera.com/743) - Stephan Livera Podcast interview on Bark's mainnet launch

### Communites
- [Telegram community](https://t.me/ark_bitcoin) - Ark protocol Telegram community
- [Arkade community](https://t.me/arkade_os) - Arkade telegram community
- [Second community](https://community.second.tech) - Second's community forum
- [Second's bark chat](https://chat.second.tech) - Second's technical support chat, hosted on Zulip

### History

#### Ark v2 reading
- [Ark protocol intro](https://docs.arkadeos.com/learn) - Intro to the Ark protocol by [Ark Labs](https://arklabs.xyz)
- [Ark deep dive](https://web.archive.org/web/20240328181345/https://www.arkpill.me/deep-dive) - Original Ark deep dive by Burak
- [Introducting Ark v2](https://brqgoo.medium.com/introducing-ark-v2-2e7ab378e87b) - Updated Ark protocol proposal 
- [Arkade - technical Primer](https://docs.arkadeos.com/learn/primer) 
- [Covenant-less Ark](https://github.com/arkade-os/arkd/releases/tag/v0.2.0)
- [Unlocking Liquidity Before Shared Output Expiration](https://arklabs.xyz/insights/unlock-liquidity-before-shared-output-expiration)
- [First Ark transaction on mainnet](https://second.tech/blog/demoing-the-first-ark-transactions-on-bitcoin-mainnet)
- [Introducing Erk and hArk - new Ark variants](https://second.tech/blog/erk-update)
- [What's the opportunity cost of Ark liquidity](https://second.tech/blog/survey-of-bitcoin-yield)
- [Native Assets on Bitcoin: Introducing Arkade Assets](https://arklabs.xyz/insights/native-assets-on-bitcoin-introducing-arkade-assets) - Framework for bringing stablecoins and digital assets to Bitcoin via Arkade
- [Bark's unified mailbox](https://second.tech/blog/unified-mailbox) - New unified notification system for Bark wallets (Feb 2026)
- [Ark: Offchain Transaction Batching in Bitcoin (arXiv 2605.20952)](https://arxiv.org/abs/2605.20952) - Academic paper on Ark by Pim Keer, Marco Argentieri and co-authors
- [Ark: A UTXO-based Transaction Batching Protocol (PDF)](https://assets.arklabs.xyz/ark-protocol.pdf) - Ark Labs / TU Wien protocol paper
- [Press Start: Arkade Goes Live](https://arklabs.xyz/insights/press-start-arkade-goes-live) - Ark Labs announcement of the Arkade launch
- [Evolving the Ark protocol using CTV and CSFS (Delving Bitcoin)](https://delvingbitcoin.org/t/evolving-the-ark-protocol-using-ctv-and-csfs/1602) - Covenant-based Ark variants discussion
- [The Ark case for CTV (Delving Bitcoin)](https://delvingbitcoin.org/t/the-ark-case-for-ctv/1528) - Argument for CTV based on Ark use cases
- [Ark as a Channel Factory (Delving Bitcoin)](https://delvingbitcoin.org/t/ark-as-a-channel-factory-compressed-liquidity-management-for-improved-payment-feasibility/2179) - Using Ark for compressed Lightning liquidity management
- [Stateless VTXO Verification (Delving Bitcoin)](https://delvingbitcoin.org/t/stateless-vtxo-verification-decoupling-custody-from-implementation-specific-stacks/2267) - Decoupling VTXO custody from implementation-specific stacks
- [Improving the Security of lArk OOR Channels with Equivocation Bonds (Delving Bitcoin)](https://delvingbitcoin.org/t/improving-the-security-of-lark-oor-channels-with-equivocation-bonds/2816) - Equivocation bonds for out-of-round VTXO assignment in lArk

#### Ark v1 reading
- [ARK video from Bitcoin Miami 2023](https://web.archive.org/web/20250321200138/https://bitcointv.com/w/pVk3bPfKZ7YqDzsNZjz9tf)
- [ARK presentation from Bitcoin Miami 2023](https://docs.google.com/presentation/d/1xKIJt4CnUCFfxhIwDj_kW0Ecr0NcvN5bZ4SQexGJfmk/edit?usp=sharing)
- [[bitcoin-dev] Ark: An Alternative Privacy-preserving Second Layer Solution](https://lists.linuxfoundation.org/pipermail/bitcoin-dev/2023-May/021694.html)
- [Introducing Ark Blog Post](https://burakkeceli.medium.com/introducing-ark-6f87ae45e272)
- [Rijndael's write up on how Ark works](https://primal.net/thread/note1cuv7mg7z0w7jvwp9mlsu0zt6acnw54avaj5r5zgdkxlpjnqp3g0s5c0yht)
- [RubenSomsen's Simplest Ark Explanation](https://gist.github.com/RubenSomsen/a394beb1dea9e47e981216768e007454)
- [Ark Whiteboard Masterclass with Burak & Robin](https://youtu.be/EocWax43QgQ)
- [Bitcoin magazine: Introducing Ark](https://bitcoinmagazine.com/technical/how-ark-plans-to-scale-private-bitcoin-payments)
- [pippellia's Video Ark Explained - Bitcoin Layer 2 Protocol](https://rumble.com/v3nf9vd-ark-explained-bitcoin-layer-2-protocol.html)


### Related Resources
To explore other aspects of the Bitcoin and freedom tech ecosystem, check out these additional resource directories:
- [nostr.net](https://www.nostr.net) - A complete guide to Nostr - projects, implementations, developer tools and all other resources
- [liquidnetwork.wiki](https://liquidnetwork.wiki) - A curated list of Liquid Network resources, libraries, tools and applications
- [pubky.tech](https://pubky.tech) - Pubky, an open protocol for censorship resistant web applications
- [dlc.wiki](https://www.dlc.wiki) - Everything you need to know about Discreet Log Contracts
- [ungovernable.tech](https://ungovernable.tech) - A collection of resources on encryption, privacy tools, and decentralized technologies
- [lightning-network.tech](https://www.lightning-network.tech/)  - Essential tools, guides, and communities for Bitcoin Lightning Network node operators.
- [ark-protocol.com](https://ark-protocol.com) - A directory of Ark protocol resources, libraries, tools and applications


### Contributing

If you'd like to add something to this list, please submit a [Pull Request on GitHub](https://github.com/aljazceru/awesome-ark-protocol/).

This directory is maintained by [aljaz](https://disobey.dev/contact/). Your contributions help keep this information up-to-date and valuable.
