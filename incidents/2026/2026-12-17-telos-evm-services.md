---
title: Telos suspends EVM services and begins staged restoration after security incident
level: 3
date: 2026-12-17
tags: [Telos, EVM, service disruption]
summary: Telos confirmed a security incident affecting EVM services. Block producers temporarily took some services and liquidity offline. Telos later restored read-only RPC access and reported that the remaining services depended on mainnet patch deployment.
splash: Users and operators of the affected Telos EVM services and liquidity integrations.
wipe: Follow official Telos restoration updates and verify transaction support before using affected integrations.
inTheWild: unknown
inTheWildNote: Telos confirmed an incident and containment, with the cause still unverified.
timeline:
  - date: Dec 17, 2026
    title: Telos confirms EVM security incident
    body: Block producers temporarily took certain EVM services and liquidity offline while Telos continued producing blocks.
  - date: Dec 18, 2026
    title: Telos reports partial restoration
    body: Read-only RPC access had returned. Telos reported a completed and tested patch and staged recovery. It said remaining services depended on deployment by block producers.
checklist:
  - title: Verify which EVM services are available
    hint: Check official Telos updates and the status of your app or integration. Successful reads through an RPC endpoint do not establish that transactions or liquidity operations are available.
  - title: Review pending operations before retrying
    hint: Check a transaction’s status through a trusted explorer before resubmitting. Use official project links for recovery updates and avoid unsolicited refund links or messages asking for seed phrases.
sources:
  - name: Telos initial security incident notice
    url: https://publish.twitter.com/oembed?url=https%3A%2F%2Fx.com%2FHelloTelos%2Fstatus%2F2133419296638304570&omit_script=true
    says: Public embed of the project’s confirmation and immediate measures.
    primary: true
  - name: Telos read-only RPC and deployment update
    url: https://publish.twitter.com/oembed?url=https%3A%2F%2Fx.com%2FHelloTelos%2Fstatus%2F2133802379501826096&omit_script=true
    says: Confirms read-only RPC availability and says remaining services depend on mainnet patch deployment.
    primary: true
  - name: Telos staged restoration update
    url: https://publish.twitter.com/oembed?url=https%3A%2F%2Fx.com%2FHelloTelos%2Fstatus%2F2133819139554693238&omit_script=true
    says: The project reports that the patch had been tested and restoration had started.
    primary: true
---

Telos confirmed a security incident affecting Telos EVM. Its block producers temporarily took certain EVM services and liquidity offline to contain the impact. Telos continued producing blocks. The December 18 updates say read-only RPC access had returned and a security patch had been completed and tested. Restoration was underway in stages, and liquidity recovery had begun on external networks. The remaining services depended on mainnet deployment by block producers.

The public project excerpts verified here do not establish the entry point, affected contracts, loss total or completed restoration. An available read-only endpoint is useful for checking state while transaction support is pending.
