---
layout: default
title: "Ark Protocol"
description: "The Ark protocol is a Bitcoin layer-2 for off-chain payments without opening a channel. Users keep control of their bitcoin; a server coordinates."
permalink: /ark-protocol/
topic_page: true
---

# Ark Protocol

The Ark protocol is a layer-2 protocol for making off-chain Bitcoin transactions. The [protocol introduction](https://ark-protocol.org/), maintained by Steven Roose, says the goal is Bitcoin transactions at very low cost without the setup of opening and funding a channel, and that the model closely resembles Bitcoin's UTXO model.

## Not a channel network

The same introduction compares Ark with Lightning and says the designs have little in common. It describes Lightning as a payment-channel network of channels between pairs of users, and says a user must open at least one payment channel to receive, which requires an on-chain transaction, and needs inbound liquidity before they can receive. It describes Ark as a client-server protocol: users coordinate payments through a server and retain control of their own bitcoin. It says there is no channel to open and no liquidity for the user to manage.

## Two implementations

The introduction lists two implementations in development: [Second](https://second.tech/) and [Arkade](https://arkadeos.com/). Arkade's docs say every Arkade transaction is a Bitcoin transaction, that Arkade adds no extra chain and no native token, and that every output keeps an exit path if the operator is unavailable ([Arkade docs](https://docs.arkadeos.com/)). Those sentences describe Arkade. They are not a second definition of the protocol.

## Where the shares go

Payments are a change of share in a shared on-chain output. The introduction calls those shares virtual UTXOs, or VTXOs. How rounds, forfeits, and out-of-round payments fit together is [How the Ark Protocol Works](/how-the-ark-protocol-works/). Specs, wallets, and libraries stay on the [directory](/).
