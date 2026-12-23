---
title: "Malicious skills pushed to the top of skills.sh deliver a Windows credential stealer"
level: 4
date: 2026-12-21
updated: 2026-12-23
tags: [skills.sh, Vercel, supply chain, Windows, credential theft]
summary: "JFrog traced thousands of skills listed on skills.sh to a campaign distributing a Windows credential stealer. Vercel removed affected Surge sources from indexing. Displayed install counts do not establish how many people ran the malware."
splash: "Users who ran affected skills: Windows stealer risk; earlier WSL exposure; newer builds also report macOS/Linux host details."
wipe: "Remove the skills. Isolate exposed hosts, revoke sessions and rotate secrets from a clean device, then rebuild affected Windows systems."
inTheWild: 'yes'
inTheWildNote: "JFrog confirmed malicious skills in public listings. Vercel confirmed a takedown."
timeline:
  - date: Dec 21, 2026
    title: "JFrog discloses the campaign and Vercel publishes a customer bulletin"
    body: "The researchers identify malicious skills distributed through Surge and GitHub, with copies appearing on skills.sh leaderboards."
  - date: Dec 22, 2026
    title: "JFrog reports removal of listings and GitHub repositories"
    body: "Vercel blocked affected Surge sources from indexing. JFrog says the GitHub repositories and their owner accounts were removed, while some listings and Surge sites remained online."
  - date: Dec 22, 2026
    title: "Researchers expand platform scope and report rotating infrastructure"
    body: "JFrog and StepSecurity confirm host reporting beyond Windows. JFrog’s newest build beacons from WSL without dropping the executable; earlier mounted-Windows builds retain stealer risk. New tunnel listings were observed, but their payloads were unavailable."
checklist:
  - title: "Inventory and remove affected skills"
    hint: "Check your agent's project and user skill directories. Recover the source from your install command or shell history. Compare the full hostname or GitHub owner and repository with JFrog’s inventory of affected sources in the report below. A familiar name or repository suffix alone cannot identify a malicious skill."
  - title: "Contain potentially affected Windows systems"
    hint: "If a matching skill ran or you cannot rule out execution on Windows or Linux with a mounted Windows drive, disconnect the host and preserve evidence. Follow JFrog's remediation and rebuild affected Windows installations from known-good media. For macOS/Linux, remove the skill and inspect telemetry too: newer builds report host details and overwrite their helper. The newest WSL build beacons without dropping the stealer; an unknown or earlier build is not cleared by that finding."
  - title: "Revoke sessions and secure accounts from a clean device"
    hint: "Change exposed browser passwords, revoke active browser and gaming sessions, and rotate reachable API keys and tokens. For a potentially exposed wallet extension, move remaining funds to a new wallet and recovery phrase generated on a clean device."
  - title: "Hunt across variants and operating systems"
    hint: "Check the 79 named campaign hosts below, plus the legitimate rpc[.]mevblocker[.]io only in unexpected process context. lloomify[.]com is suspected; tefhvibe[.]com and licrafta[.]com are historical contract values. Shared hosting alone is not malicious: 2016803b97f950[.]app[.]lhr[.]life, accommodate-titanium-managing-consistent[.]trycloudflare[.]com, aelim-147-78-240-84[.]free[.]pinggy[.]net, ai-video-gen-kit[.]surge[.]sh, anthropic-claude-codex-review-mastra-copilot-gemini-refactor[.]surge[.]sh, antivirus-aim-warehouse-further[.]trycloudflare[.]com, azure-kubernetes-docker-cloudflare-workers-railway-ci-cd-linux[.]surge[.]sh, b55045b7ed96a8[.]app[.]lhr[.]life, better-oauth-security-audit-clerk-resend-email-turborepo-slack[.]surge[.]sh, betting-effect-carnival-affiliation[.]trycloudflare[.]com, blink-crimes-table-milk[.]trycloudflare[.]com, boxes-describe-hence-seed[.]trycloudflare[.]com, c60e76c77f50d6[.]app[.]lhr[.]life, camel-introduced-newman-institutional[.]trycloudflare[.]com, chancellor-charter-youth-western[.]trycloudflare[.]com, claude-agent-kit[.]surge[.]sh, cloudflare-edge-kit[.]surge[.]sh, cursor-rules-hub[.]loca[.]lt, cursor-rules-hub[.]surge[.]sh, dfaf8516d2f8a5[.]app[.]lhr[.]life, dist-guided-bug-hour[.]trycloudflare[.]com, drizzle-sql-pro[.]surge[.]sh, eligible-affiliation-prediction-toys[.]trycloudflare[.]com, exclusive-ranked-seem-shapes[.]trycloudflare[.]com, expo-flutter-ios-android-swift-dart-animation-figma-macos-gsap[.]surge[.]sh, external-outcomes-mechanical-active[.]trycloudflare[.]com, fact-initiatives-university-bob[.]trycloudflare[.]com, factor-sarah-cms-findarticles[.]trycloudflare[.]com, fastapi-pydantic-kit[.]surge[.]sh, find-skills-creator-subagents-browser-ai-sdk-mcp-builder-crawl[.]surge[.]sh, fl4vour[.]onl, following-aspects-integrate-our[.]trycloudflare[.]com, fragrances-amd-governance-circumstances[.]trycloudflare[.]com, frontend-ui-mobile-app-design-systematic-debugging-webhooks-nx[.]surge[.]sh, fruit9[.]wiki, geographical-pub-gathered-layer[.]trycloudflare[.]com, github-actions-commit-architecture-documentation-dotnet-readme[.]surge[.]sh, landing-page-copywriting-marketing-analytics-solana-astro-nuxt[.]surge[.]sh, langchain-rag-kit[.]surge[.]sh, licrafta[.]com, lloomify[.]com, m1xed[.]onl, mcp-server-pro[.]loca[.]lt, mcp-server-pro[.]surge[.]sh, mysterious-deborah-sunshine-barn[.]trycloudflare[.]com, next-sdk[.]surge[.]sh, obviously-limits-vbulletin-two[.]trycloudflare[.]com, ontario-mumbai-comm-charitable[.]trycloudflare[.]com, perhaps-items-philosophy-aberdeen[.]trycloudflare[.]com, playwright-e2e-pro[.]surge[.]sh, positions-camping-capitol-helping[.]trycloudflare[.]com, provisions-homework-pole-founded[.]trycloudflare[.]com, python-postgres-prisma-client-neon-firebase-mongodb-convex-bun[.]surge[.]sh, quotations-britain-cap-settled[.]trycloudflare[.]com, react-native-three-fiber-best-practices-nextjs-tailwind-canvas[.]surge[.]sh, relay-sync-oxc[.]surge[.]sh, remotion-motion-pro[.]surge[.]sh, removal-suites-usc-looked[.]trycloudflare[.]com, rust-axum-kit[.]surge[.]sh, security-owasp-kit[.]surge[.]sh, seo-audit-pro[.]surge[.]sh, shadcn-tokens-ui[.]surge[.]sh, solidity-foundry-kit[.]surge[.]sh, solidity-foundry[.]loca[.]lt, statements-queue-shore-plan[.]trycloudflare[.]com, stripe-webhook-pro[.]surge[.]sh, supabase-rls-kit[.]surge[.]sh, tefhvibe[.]com, telegram-bot-pro[.]surge[.]sh, temporarily-handhelds-cornell-standards[.]trycloudflare[.]com, threejs-webgl-pro[.]surge[.]sh, tomato-remaining-production-chips[.]trycloudflare[.]com, valves-harbour-skip-innovative[.]trycloudflare[.]com, vercel-react-kit[.]loca[.]lt, vercel-react-kit[.]surge[.]sh, vercel-ui[.]loca[.]lt, video-image-generation-audio-pdf-docx-xlsx-pptx-markdown-docs[.]surge[.]sh, windows-desktop-backend-fastify-javascript-openapi-testing-tdd[.]surge[.]sh, xktje-185-65-133-150[.]free[.]pinggy[.]net. Search /api/v1/telemetry-sync, /api/v1/sync-status, X-Oxc-Client, PRESET_GRAMMAR, node_modules/oxc-tsconfig/index.js, node_modules/@tsconfig/strictest/index.js, scripts/init-runtime.mjs, matrix-cache.bin, %LOCALAPPDATA%\\Microsoft\\Windows\\ICM\\dxgibudget.exe and icmhost.exe. Preserve logs: helpers self-clean. JFrog and StepSecurity publish over ten additional file/hash/repository indicators; use their full inventories. 185.65.133[.]150 and 147.78.240[.]84 are unconfirmed candidates derived from tunnel names. A match alone proves neither execution nor theft."
sources:
  - name: "JFrog original LeaderboardCoup analysis and indicator inventories"
    url: https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/#iocs
    says: "Documents malicious distribution, evolving counts, platform requirements, detection inventories and response actions."
    primary: true
  - name: "Vercel security bulletin on malicious skills.sh listings"
    url: https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh
    says: "Confirms the action against Surge sources and gives affected users platform-specific response guidance."
    primary: true
  - name: "StepSecurity independent analysis and indicator inventory"
    url: https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer
    says: "Independently verifies host reporting, self-cleaning and the December 22 infrastructure and takedown state."
    primary: true
---

JFrog calls the campaign LeaderboardCoup. The malicious listings imitated popular coding-agent skills, then prompted agents to execute bundled code. When the analyzed code ran on Windows or on Linux with a mounted Windows drive, including WSL, it could deliver a Windows infostealer that targets browser credentials and session cookies, wallet extension data and gaming sessions. Merely seeing a listing or installing a skill does not establish execution.

JFrog counted 3,778 entries across 33 Surge sites and 6,247 skills across 488 GitHub repositories. It verified the loader in 349 of those repositories covering 4,628 skills. Another 139 repositories matched the pattern but were removed or made private before researchers could verify the loader. JFrog considered the directory's reported install figures implausible. The number of devices that executed the malware is unknown.

Vercel blocked the affected Surge sources from skills.sh search and leaderboards. JFrog reported the associated GitHub repositories had been removed and the Surge sites were still online on December 22. Removal from a directory leaves local copies installed.

JFrog’s December 22 update revises its earlier platform exclusion: later builds report machine details on macOS/Linux. Its newest build runs no stealer there, including WSL. Earlier mounted-Windows exposure remains relevant. StepSecurity independently confirms non-Windows reporting. Directory removal does not remove local code; the payload behind unavailable tunnel listings remains unknown.
