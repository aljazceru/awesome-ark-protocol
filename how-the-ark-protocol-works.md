---
layout: default
title: "How the Ark Protocol Works"
description: "How the Ark protocol works: shared UTXOs, virtual UTXOs, rounds, and payments that do not wait for the next round."
permalink: /how-the-ark-protocol-works/
topic_page: true
---

# How the Ark Protocol Works

The Ark protocol moves bitcoin by changing who holds a share of a shared on-chain output, not by updating a two-party channel. This page follows the [protocol introduction](https://ark-protocol.org/) maintained by Steven Roose.

## Virtual UTXOs

The introduction says the Ark protocol is built around shared UTXOs, and that a share of one is a virtual UTXO, or VTXO. It says those shares are a tree of off-chain transactions, and that each user holds their branch and leaf. It says users coordinate VTXO creation and transfer via the Ark server, and that the server does not take custody: a user can claim the bitcoin on-chain without the server by broadcasting their VTXO transactions in order, until the bitcoin sits in an output only that user controls.

## Rounds

Those trees are created in rounds. The server runs them periodically. A user who already has a VTXO can ask to refresh: forfeit the old one and receive one in a new shared output. The introduction calls this a refresh or a batch. A round requires user interaction, and it ends in an on-chain transaction that has to confirm.

The forfeit is an off-chain transaction the user signs. It sends the input VTXO to the server. The server then creates and broadcasts a new shared on-chain UTXO that contains the output VTXOs from that round. Connector outputs in the shared transaction are inputs to the forfeit transactions. The introduction says that is what makes the refresh atomic: users do not forfeit their VTXOs without a guarantee that the new VTXOs will confirm.

## Payments between rounds

A round requires user interaction and ends in an on-chain transaction that has to confirm. The introduction says out-of-round payments, also called arkoor, let users pay each other instantly without waiting for a round, and that the server cosigns them.

The trust assumption stated there is narrow. It relies on the sender and the Ark server not colluding to double-spend. A receiver can accept that and keep the out-of-round VTXO until it expires, or join the next round and refresh it into an in-round VTXO.

Arkade, one implementation, describes a related exit in its own docs: the operator cosigns a spend only when the spend meets the output's conditions, and if the operator is unavailable the owner can still spend through the exit path every output keeps ([Arkade docs](https://docs.arkadeos.com/)). That is Arkade's wording for its outputs, not a second rule pasted over the protocol introduction.

The short definition is [Ark Protocol](/ark-protocol/). Implementations and wallets are on the [directory](/).
