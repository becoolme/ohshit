---
title: Malicious Firefox diagnostic add-ons target Banco do Brasil credentials and browser sessions
level: 3
date: '2026-12-14'
tags:
- Firefox
- Banco do Brasil
- malicious extensions
- session theft
ecosystems: []
summary: Socket reports 19 malicious Firefox add-ons posing as bank diagnostics. Later variants collect credentials and sessions across visited sites. Remove the listed add-ons, revoke sessions and replace exposed secrets from a clean device. Listing usage is not a victim count; confirmed losses and complete takedown remain unestablished.
splash: Firefox users who installed the listed diagnostic add-ons; later variants expose visited sites beyond corporate banking.
wipe: Preserve evidence, remove the add-ons, revoke sessions and replace exposed secrets from a clean device; contact the bank independently.
inTheWild: disputed
inTheWildNote: Published malware analyzed; victim totals and financial losses remain unconfirmed.
cves: []
fixed: []
timeline:
- date: Feb 11, 2026
  title: First reported listing appears
  body: Socket traces the analyzed releases from this day through December 7; the campaign predates its public report.
- date: Aug 17, 2026
  title: All-site collection appears in analyzed builds
  body: Socket identifies a Manifest V2 update adding broad form, cookie and browser-storage collection; capabilities differ across builds.
- date: Aug 28, 2026
  title: Mozilla blocks a separate sibling ID
  body: The reported soft block concerns diagnostico-usuario@websessiondiagnostic.com, not all 19 later-listed add-ons.
- date: Dec 14, 2026
  title: Socket discloses the campaign and recovery guidance
  body: The report says 19 listings remained live at publication. That snapshot is not a promise of current availability or proof of confirmed financial losses.
checklist:
- title: Isolate the browser and preserve its extension inventory
  hint: 'If active compromise is suspected, disconnect the affected device from the network. Stop banking and other sign-ins in the affected profile. Preserve available Firefox profile extensions.json, about:support IDs, installed versions, relevant proxy/DNS logs and transaction records for your response team without executing samples. Compare all 20 published IDs below, including the separately blocked sibling; installed display names can differ. Remove identified add-ons in about:addons after evidence capture. Do not re-enable a blocked copy or override banking-site restrictions. Defanged IDs follow; replace [.] with a literal dot when comparing inventories or applying exact-ID policy (do not visit the domains). IDs: `verificacao-chavej@chavejverificacao[.]com`, `chavej-verificacao-completa@chavejverificacao[.]com`, `diagnostico-usuario@chavejverificacao[.]com`, `diagnostico-usuarios@websessiondiagnostic[.]com`, `cliente-usuario@chavejverificacao[.]com`, `empresas@diagnosticoweb[.]com`, `cliente@chronvera[.]com`, `chronverasedan@unosedan[.]com`, `corsasedan@corsasedan[.]com`, `cliente@bb[.]com[.]br`, `auditoria@bb[.]com[.]br`, `portal@bb[.]com[.]br`, `gestor@bb[.]com[.]br`, `parte@bb[.]com[.]br`, `juridica@bb[.]com[.]br`, `aporte@bb[.]com[.]br`, `grupo@bb[.]com[.]br`, `seg@bb[.]com[.]br`, `portalcliente@bb[.]com[.]br`, `diagnostico-usuario@websessiondiagnostic[.]com`.'
- title: Revoke sessions and replace exposed secrets from a clean device
  hint: 'Change the Banco do Brasil chave J login and account passwords through known bank channels. Ask the bank to end sessions, review transfers and re-enroll the authorization device if a code was entered into an unexpected overlay. For the all-site variants, treat other visited services as exposed too: invalidate sessions/tokens and replace passwords or secrets entered while the add-on was installed. Removing the add-on or changing a password alone does not revoke copied sessions. Contact your known relationship manager; do not use the impersonator’s contact.'
- title: Block the extension IDs across managed banking devices
  hint: Use Firefox ExtensionSettings with installation_mode set to blocked for each exact ID, or an approved-extension allowlist. Mozilla documents that a per-ID block also removes an installed copy. Verify applied enterprise policy and the remaining inventory. The bb.com.br suffix in an add-on ID is an impersonation clue, not bank endorsement; do not block the bank’s legitimate website. No corrected version of these malicious add-ons is established.
- title: Hunt all published network indicators
  hint: 'The report exposes 170 IOC entries, including 89 version-specific SHA-256 hashes, 20 add-on IDs, 7 email addresses and 54 actor domains. With this large set, use its complete IOC tables for hashes and exact version mappings; do not fetch payloads. All 53 C2 domains use the api. host and /api/ path over HTTPS: `chavejdiagnosticoib[.]com`, `chavejdiagnosticos[.]com`, `chavejdiagnosticopj[.]com`, `chavejverificacao[.]com`, `autodiagnosticopj[.]com`, `diagnosticoacesso[.]com`, `diagnosticonet[.]com`, `diagnosticoportal[.]com`, `clienteeusuario[.]com`, `usuariodeacesso[.]com`, `portalsessiondiagnostic[.]com`, `sessionstateanalyzer[.]com`, `websessiondiagnostic[.]com`, `conexaoliberada[.]com`, `conexaousuario[.]com`, `cloud-layer-labs[.]com`, `core-dataflow[.]com`, `global-route-hub[.]com`, `aureonwatchwes[.]com`, `chronvera[.]com`, `maisondutempsa[.]com`, `corsasedan[.]com`, `temprasedan[.]com`, `unosedan[.]com`, `dubaipordosul[.]com`, `floripapordosul[.]com`, `mikonospordosul[.]com`, `balneariopapordosul[.]com`, `globalfactwire[.]com`, `primepriefing[.]com`, `metricnewsdaily[.]com`, `axisreports[.]com`, `vertexlnsights[.]com`, `lumvinox[.]com`, `nexocra[.]com`, `vareltrix[.]com`, `zensatia[.]com`, `kyantos[.]com`, `kryzloa[.]com`, `olyxias[.]com`, `viacntora[.]com`, `thrysveo[.]com`, `zelsora[.]com`, `rubytavern[.]com`, `turboember[.]com`, `biosincronia[.]com`, `terrafluxo[.]com`, `veridiaecso[.]com`, `ecoluamen[.]com`, `sustentiahub[.]com`, `biodinamixnet[.]com`, `orizonverde[.]com`, `partbela[.]com`. The additional actor domain `conexaoprotocolo[.]com` appears in code but was never used as C2 in the analyzed builds. Actor contact emails: `suporte@chavejverificacao[.]com`, `contato@chavejverificacao[.]com`, `suporte@websessiondiagnostic[.]com`, `suporte@chronvera[.]com`, `suporte@unosedan[.]com`, `suporte@corsasedan[.]com`, `contato@portalsessiondiagnostic[.]com`. A match alone is not proof of compromise, and no match is not clearance. Shared hosting or nameservers alone are not a malicious endpoint.'
- title: Correlate request patterns with the domain and extension evidence
  hint: 'Under /api/, published route names include `cookies.php`, `dispatch.php`, `e01.php`, `e06.php`, `e08.php`, `fast-poll-trigger.php`, `get-client-config.php`, `headers.php`, `html-responses.php`, `inputs.php`, `jar.php`, `login.php`, `nx01.php`, `nx02.php`, `nx03.php`, `nx04.php`, `nx05.php`, `nx06.php`, `nx07.php`, `nx08.php`, `nx09.php`, `nx10.php`, `nx11.php`, `nx12.php`, `nx13.php`, `nx14.php`, `nx15.php`, `nx16.php`, `nx17.php`, `nx18.php`, `nx19.php`, `nx20.php`, `nx21.php`, `nx22.php`, `nx23.php`, `nx24.php`, `nx25.php`, `remote-commands.php`, `request.php`, `validate-activation-code.php`; the report also describes the full e01.php–e08.php series. nx01.php–nx08.php are extension routes; nx09.php–nx25.php are panel routes inferred from bundled code, not observed victim traffic. Where existing TLS inspection permits, correlate HTTP headers X-Transport-Enc: v1 / X-Cache-Tag: v1 and X-Poll-Type: fast / standard, fields unit_ref, stroke_val, jar_pack, body_pack and pulse_on, and JSON envelopes with v=1, iv and ct. Separately inspect preserved extension code for `div-senha-conta`, `AUTOATENDIMENTO_MODAL_SUBMIT`, `/cfe-acesso/api/v2/token/`, `DRAW_SURFACE`, `UNINSTALL_EXTENSION`, `decodeAnchor`, `jarsByPeer`, `extinput_token`, `MaisonDuTemps-Transport-v1-7kN2pQx9mL4wR8` and `spmeTuDnosiaM`; those code strings are not all network headers. Public IP lookup services api.ipify.org and icanhazip.com and legitimate bank login paths are contextual, not actor C2. The shared Cloudflare nameservers are elisabeth.ns.cloudflare.com and simon.ns.cloudflare.com; these are correlation context, not dedicated malicious hosts. The shared landing-page SHA-256 is `3fb63f17bf5581f478b90588c2d01823a6b1e104dda4c5fa3c82340a587e68f3`; source filenames and all 89 sample hashes remain in the report. Do not contact suspected infrastructure to test it.'
- title: Verify support independently and follow removal and loss updates
  hint: Warn finance and treasury staff about unsolicited support calls, diagnostic extensions and activation codes. End suspicious contact and call the bank using an established number or manager. Do not share authorization codes. Follow Mozilla/Socket for listing removals and the bank for individual transaction handling; the report does not establish a confirmed victim total, monetary loss, reimbursement program or complete takedown. Portuguese artifacts are not proof of an attacker’s nationality or a named group.
sources:
- name: Socket original Firefox banking-add-on investigation
  url: https://socket.dev/blog/malicious-firefox-add-ons-banco-do-brasil
  says: December 14 code analysis of 19 live listings/89 builds, prior blocked sibling, 170 IOC entries, all-site session theft, conditional recovery and limits of usage/attribution evidence.
  primary: true
- name: Banco do Brasil corporate fraud-prevention guidance
  url: https://blog.bb.com.br/como-as-empresas-podem-se-prevenir-de-golpes/
  says: Describes impersonation leading to extension/remote-access installation; advises independent official contact, confidential codes and manager-assisted password blocking/replacement. General guidance, not confirmation of this campaign’s losses.
  primary: true
- name: Mozilla ExtensionSettings enterprise policy
  url: https://mozilla.github.io/policy-templates/#extensionsettings
  says: Documents exact-ID installation_mode blocked and removal of installed extensions; approved-extension policies and verification IDs.
  primary: true
- name: Mozilla AMO metadata for Gestor Juridica
  url: https://addons.mozilla.org/api/v5/addons/addon/3118615/
  says: Public metadata directly confirms gestor@bb.com.br version 1.0.5, published file hash, broad permissions and no-data declaration; metadata alone is not malware analysis.
  primary: true
- name: Mozilla AMO metadata for GF Diagnostico Usuarios
  url: https://addons.mozilla.org/api/v5/addons/addon/3053136/
  says: Public metadata directly confirms diagnostico-usuarios@websessiondiagnostic.com version 6.3.6 and published hash/permissions; live usage changes and is not a victim count.
  primary: true
---

Socket disclosed a malicious Firefox add-on campaign on December 14, centered on fake Banco do Brasil support diagnostics. Installation of an identified add-on is the prerequisite; this does not establish a breach of the bank or Mozilla itself. Confirmed malicious releases in a mainstream browser store, with session theft across other services, support L3 despite the narrow initial banking target.

The researcher traces **19 listings and 89 versions**, plus a separately blocked sibling. Early builds copy banking authentication requests; later builds capture form values, cookies including HttpOnly, and browser storage across visited sites. Remote overlays can solicit authorization codes. These capabilities come from code analysis; Socket did not observe a live bank session or the operator’s fraud workflow. An untested public-suffix cookie query must not be described as proven theft of every Brazilian-domain cookie.

Socket’s publication-time **53 average daily users** is an unverified research snapshot, not 53 confirmed victims: update checks can include test installations and miss short-lived copies. No confirmed loss amount, compensation or complete removal is established. Its attribution remains an inference from artifacts, without a named actor. The bank’s general fraud advice independently describes this lure, but does not corroborate campaign-specific victim counts. Recovery requires both removing the malicious extension and invalidating secrets/sessions already copied; a browser update alone cannot revoke them.
