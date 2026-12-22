---
title: "Malicious skills pushed to the top of skills.sh deliver a Windows credential stealer"
level: 4
date: 2026-12-21
tags: [skills.sh, Vercel, supply chain, Windows, credential theft]
summary: "JFrog traced thousands of skills listed on skills.sh to a campaign distributing a Windows credential stealer. Vercel removed affected Surge sources from indexing. Displayed install counts do not establish how many people ran the malware."
splash: "Coding-agent users who ran an affected skill on Windows or Linux with a mounted Windows drive, including WSL."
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
checklist:
  - title: "Inventory and remove affected skills"
    hint: "Check your agent's project and user skill directories. Recover the source from your install command or shell history. Compare the full hostname or GitHub owner and repository with [JFrog’s source inventories](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/#iocs). A familiar name or repository suffix alone cannot identify a malicious skill."
  - title: "Contain potentially affected Windows systems"
    hint: "If a matching skill ran or you cannot rule out execution on Windows or Linux with a mounted Windows drive, disconnect the host and preserve evidence. Follow JFrog's remediation and rebuild affected Windows installations from known-good media. JFrog found the analyzed Windows payload did not run on macOS or Linux without a mounted Windows drive."
  - title: "Revoke sessions and secure accounts from a clean device"
    hint: "Change exposed browser passwords, revoke active browser and gaming sessions, and rotate reachable API keys and tokens. For a potentially exposed wallet extension, move remaining funds to a new wallet and recovery phrase generated on a clean device."
sources:
  - name: "JFrog original LeaderboardCoup analysis and indicator inventories"
    url: https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
    says: "Documents malicious distribution, evolving counts, platform requirements, detection inventories and response actions."
    primary: true
  - name: "Vercel security bulletin on malicious skills.sh listings"
    url: https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh
    says: "Confirms the action against Surge sources and gives affected users platform-specific response guidance."
    primary: true
---

JFrog calls the campaign LeaderboardCoup. The malicious listings imitated popular coding-agent skills, then prompted agents to execute bundled code. When the analyzed code ran on Windows or on Linux with a mounted Windows drive, including WSL, it could deliver a Windows infostealer that targets browser credentials and session cookies, wallet extension data and gaming sessions. Merely seeing a listing or installing a skill does not establish execution.

JFrog counted 3,778 entries across 33 Surge sites and 6,247 skills across 488 GitHub repositories. It verified the loader in 349 of those repositories covering 4,628 skills. Another 139 repositories matched the pattern but were removed or made private before researchers could verify the loader. JFrog considered the directory's reported install figures implausible. The number of devices that executed the malware is unknown.

Vercel blocked the affected Surge sources from skills.sh search and leaderboards. JFrog reported the associated GitHub repositories had been removed and the Surge sites were still online on December 22. Removal from a directory leaves local copies installed.
