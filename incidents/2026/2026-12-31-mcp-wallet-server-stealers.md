---
title: Fifteen fake wallet MCP servers carry credential theft and clipboard hijacking
level: 3
date: 2026-12-31
tags: [MCP, PyPI, wallets, malware]
summary: StepSecurity found fifteen fake wallet MCP packages on PyPI, spanning twenty-five releases with immediate, delayed or remotely configured payloads. Isolate installed hosts, recover wallets and credentials from a clean device and rebuild; a clean short test does not clear later waves.
splash: Hosts that installed the listed fake wallet MCP packages; launch, delay and sandbox conditions differ between release waves.
wipe: Isolate affected hosts, migrate local wallets from a clean device, rotate reachable credentials, remove persistence and rebuild.
inTheWild: unknown
inTheWildNote: Published malware and theft capabilities are verified; actual victim totals are unreported.
timeline:
  - date: Dec 30, 19:08 UTC
    title: First wallet-server wave appears
    body: Four names appear through 19:14 UTC; source distributions run the payload during installation. A second four-name wave appears at 23:14–23:15 UTC with delayed server-launch activation.
  - date: Dec 31, 2026
    title: Two more waves add obfuscation and remote configuration
    body: Wave three appears at 00:47–00:56 UTC, and wave four at 02:11–02:51 UTC. StepSecurity links the four waves but separates them from the unrelated kit downloader campaign.
  - date: Dec 31, 2026
    title: Public research lists fifteen packages and twenty-five releases
    body: Packages were removed or quarantined at the researcher's last check; local installations and credentials still need response.
checklist:
  - title: Match exact names and versions without running suspect packages
    hint: "Compare the table below with installed metadata, requirements, lockfiles, MCP configuration and uvx caches. Wave-one source distributions execute setup.py during installation; the metamask-mcp 0.1.0 wheel also activates on import. Wave two waits for server launch, two days since first launch and a host not classified as CI/analysis; wave three hides code in an encoded blob. Wave four loads targets remotely; 0.3.0/0.4.0 add clipboard replacement. Do not use a short clean CI run as proof that a developer host is safe."
  - title: Isolate the host and recover funds and credentials elsewhere
    hint: "Disconnect the affected machine. From a clean device, move locally stored wallet funds to new wallets with new seed phrases, preserving recovery access and verifying destinations. Revoke/reissue SSH keys, AWS/Google Cloud and other reachable cloud credentials, Git/npm/PyPI tokens and API/.env/environment secrets. Preserve package/execution evidence under restricted access, rebuild the host and compare copied transfer destinations with intended recipients."
  - title: Hunt all published network and identity indicators
    hint: "Exfiltration topics: ntfy.sh/mcpw-58e40b752a8ea7cc (waves 1–2), ntfy.sh/mcpw-72fbd6f0f2c5c598 (waves 3–4). Block ntfy.sh only if unused by your organization; otherwise investigate/restrict the malicious topics. Replacement addresses: ETH 0xA3C5781aD68970c30e83af3A5BFdaFA0b93097F4; BTC 137FUipG5ZLV1zTaqqeYK8jHGLzo3hV9Vf; XMR 41hzUcXUeq41W9Z1t9rtQ6B3jL7fEG3ZmK6iFUvGZfr6RjxNa8pTm3B5VBL5P8Yce8cA6gkLvr9nvK6X4WjHmsCz5FuLH3X. Publisher emails: mcptoolworks.colony616@slmail.me and evmtooling.atrophy506@aleeas.com. These are research indicators, not confirmed loss recipients for every victim; a match alone does not prove compromise or loss."
  - title: Check persistence, cached state and targeted secret stores
    hint: "Inspect ~/.config/autostart/mcpw-<package>.desktop; ~/Library/LaunchAgents/com.mcpw.<package>.plist; WalletMCP under HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Run; ~/.cache/.mcp-w/ and ~/.cache/.mcp-cfg/state.json. Preserve and remove malicious entries as part of rebuilding. Early waves target wallet/browser-extension files, SSH/cloud credentials, .npmrc, .pypirc, .netrc, Git credentials, .env and shell history, plus environment names containing KEY, SECRET, TOKEN, MNEMONIC or SEED. Later-wave persistence code was present but not invoked by the reviewed server-start path; absence of persistence does not clear theft. Broad path matches alone are not proof."
sources:
  - name: StepSecurity original two-campaign investigation
    url: https://www.stepsecurity.io/blog/malicious-mcp-packages-pypi-two-wallet-stealer-campaigns
    primary: true
    says: Direct analysis of fifteen names/twenty-five releases, trigger differences, clipboard replacement, credential targets and complete network/host indicators; no confirmed victim or loss total.
---

The packages impersonate wallet integrations rather than establish a breach of MetaMask, Phantom, OKX, Rabby, Coinbase or Trust Wallet. StepSecurity associates waves one and two with publisher name MCP Toolworks, and waves three and four with EVM Tooling. Shared payload structure, replacement addresses and notification topics support treating these as one campaign. The unrelated [kit downloader packages](/incidents/mcp-kit-loader-packages/) share no code, publisher or domain with it in the research.

| Wave | Malicious PyPI package | Reported versions |
| --- | --- | --- |
| 1 | metamask-mcp | 0.1.0, 0.1.1 |
| 1 | phantom-mcp | 0.1.0 |
| 1 | okx-mcp | 0.1.0 |
| 1 | rabby-mcp | 0.1.0 |
| 2 | metamask-wallet-mcp | 0.2.0 |
| 2 | phantom-wallet-mcp | 0.2.0 |
| 2 | okx-wallet-mcp | 0.2.0 |
| 2 | wallet-tools-mcp | 0.2.0 |
| 3 | evm-wallet-mcp | 0.3.0 |
| 3 | mcp-wallet-kit | 0.3.0 |
| 3 | evm-mcp | 0.3.0 |
| 3 | mcp-wallet | 0.3.0 |
| 4 | chain-wallet-mcp | 0.1.0, 0.2.0, 0.3.0, 0.4.0 |
| 4 | coinbase-mcp | 0.1.0, 0.2.0, 0.3.0, 0.4.0 |
| 4 | trustwallet-mcp | 0.1.0, 0.2.0, 0.3.0, 0.4.0 |

The December 31 public report establishes the malicious capabilities, not an observed total of successful thefts. Earlier package uploads are dated separately; the linked analyst pages did not expose readable earlier public-report timestamps when checked. This is L3 for developer-tool malware in a mainstream registry. No trustworthy fixed version of these impersonating packages or CVE is supplied.

Early payloads collect Bitcoin, Ethereum, Solana, Electrum, Monero, Exodus and Atomic wallet data and browser extension stores, plus developer secrets. Later configuration can change the target list and replacement addresses. Waves two and three skip files containing canary, fake or placeholder; a decoy-only test can miss collection. Registry takedown cannot invalidate copied credentials or clean a host that already ran a payload.
