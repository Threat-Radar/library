---
schema: "library-doc/v1"
id: agentic-mcp-review-284
title: "Agentic/MCP five-source review and sign-off (#284)"
type: assessment
status: draft
version: "0.1.3"
updated: "2026-12-02"
needs_review: true
reviewed: false
---

# Agentic/MCP five-source review

Task: [tmodel#284](https://github.com/Threat-Radar/tmodel/issues/284), part of
[tmodel#78](https://github.com/Threat-Radar/tmodel/issues/78). Owner: @paria03,
reassigned on 2026-11-28 with @kriishnaa-18's agreement. This covers the five
summaries listed below, not the rest of the lane or its unread reference stubs.

## Existing review and the reassignment

@kriishnaa-18 independently checked these five sources on
[library#22](https://github.com/Threat-Radar/library/pull/22#issuecomment-6355715327).
The three requested corrections were
[confirmed in that thread](https://github.com/Threat-Radar/library/pull/22#issuecomment-6379238059):
the OWASP PDF URL, Rules File Backdoor authorship and Cursor score attribution.
The subsequently reported duplicate files were removed in `5650958`. All those
corrections are present in library `main` at `c99758b`.

That historical source check remains credited to @kriishnaa-18. Reassignment
neither creates a signature on their behalf nor transfers authorship of the
check. The new sample below is supporting evidence for @paria03's own acceptance;
it is not a new independent review by another teammate.

**Owner acceptance and R-018:** on 2026-11-28, @paria03 accepted the bounded
five-source checklist and asked to sign as its owner. Library#56 initially
placed that acceptance in `reviewed_by`, but
[the review](https://github.com/Threat-Radar/library/pull/56#pullrequestreview-6101082420)
correctly identified that the author cannot supply their own review-partner
signature. The five self-signatures are removed. The owner's acceptance remains
recorded only here, with the HTML-capture limitations below.

R-018 in tmodel's
[LANES.md](https://github.com/Threat-Radar/tmodel/blob/main/research/0014-ai-threat-model/LANES.md)
requires the review partner to sign. @kriishnaa-18's existing independent checks
remain credited above; a new signature must come from that reviewer. An owner
acceptance would need an explicit sponsor-approved policy change before it could
satisfy this field. No such exception is claimed or proposed by this PR.

## Independent partner sign-off

On 2026-12-02, @kriishnaa-18 confirmed the AgentDojo correction and explicitly
authorized their R-018 signature for these five summaries after verification
against Tables 3 and 5. Their original review is recorded in
[library#22](https://github.com/Threat-Radar/library/pull/22#issuecomment-6355715327).
The confirmation covered the source packet at
[`5fa22a9`](https://github.com/Threat-Radar/library/commit/5fa22a9ca7be937cc3339797fb37073586f73eca)
with the AgentDojo correction below. Each of the following summaries in
[library#56](https://github.com/Threat-Radar/library/pull/56) records
`reviewed_by: "kriishnaa-18"`:

- `debenedetti-2024-agentdojo`
- `mcp-spec-security-best-practices`
- `owasp-agentic-threats-mitigations-v1-1`
- `cursor-curxecute-mcpoison-2025`
- `pillar-2025-rules-file-backdoor`

The sign-off covers these summaries and their documented capture limitations.
The WAVE 1 bibliography and its cited stubs are outside its scope.

## Capture identity and limits

The two PDFs were fetched again on 2026-11-28 and match their recorded SHA-256:

| Record | Matching SHA-256 |
|---|---|
| `debenedetti-2024-agentdojo` | `349884fffbf43282591c5accffd57bb651632f38e412fe303114941bdd111b05` |
| `owasp-agentic-threats-mitigations-v1-1` | `65e3bd59f99c411b055c6caf2bac96ab361dff8c010e4bef532a593ce10345ff` |

The dated MCP page and the Pillar/Tenable pages are HTML. Their new capture
hashes differ from the recorded captures. The current text supports the sampled
claims below; this does not reauthenticate the earlier HTML bytes. Original
content URLs, retrieval dates and digests are retained, not silently replaced.

| Current HTML capture | SHA-256 on 2026-11-28 |
|---|---|
| Dated MCP security page | `438fd485d43c3b28d1ae9f70d616e4835d9ff0788d6166442d2aef4f649105e4` |
| Pillar Rules File Backdoor | `8f976ce2913f99d445012a5dc55485cf0160f47ecc760c9614e13f327130784d` |
| Tenable Cursor FAQ | `f57a3f24c79b9a917aab97f45be5dfaadf9a864e7bbe8e7f0c12a0a33ef55916` |

No third-party source document is committed. Capture bytes remain outside the
repository. Applicability and catalog crosswalks are project interpretations,
not claims that the publishers authored those mappings.

## AgentDojo

Record: `debenedetti-2024-agentdojo`.
[Primary paper, arXiv v3](https://arxiv.org/pdf/2406.13352v3).

- PDF page 1, abstract: 97 tasks and 629 security test cases.
- PDF page 2 / Figure 1: attacker-controlled tool data, user goals and separate
  utility/security evaluation; the environment is extensible.
- Table 3 reports 78.22% benign utility and 33.86% targeted attack success
  under the baseline attack for Claude 3.5 Sonnet. These figures exceed the
  introduction's headline figures of below 66% and below 25%, respectively.
- Table 5 reports 57.69% targeted attack success for GPT-4o without a defense
  and 7.95% with the prompt-injection detector.

Result: the summary cites the detailed v3 results for the 2024 benchmark and
retains the benchmark limitations. Its bibliography note points to the WAVE 1
audit.

## OWASP Agentic AI: Threats and Mitigations v1.1

Record: `owasp-agentic-threats-mitigations-v1-1`.
[Official resource page](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
and [PDF download endpoint](https://genai.owasp.org/download/45674/).

- PDF cover: version 1.1, December 2025; the file has 53 physical pages.
- Agentic AI Threat Model / taxonomy sections: T1 through T17, including
  inter-agent protocol abuse and supply-chain compromise.
- Mitigation Strategies / Example Threat Models: six playbooks; enterprise
  copilots and smart-home camera agents are among the example settings.

Result: sampled claims supported. The PDF obtained during this check matches
the recorded digest. The download endpoint is not a reliable anonymous script
URL: a later reviewer received an HTML "No Access" page and obtained the PDF
through the official resource page's download button. Access may depend on that
page/session flow. A plain fetch during this follow-up also returned the matching
PDF, so the behavior is access-context dependent. The resource page currently
links the endpoint with a `tmstv` query parameter. Follow that page's download
flow and verify PDF bytes and the recorded SHA-256; never treat HTML as a
replacement capture. Keep the version and
catalog/measurement limits. The summary records this access caveat.

## MCP Security Best Practices

Record: `mcp-spec-security-best-practices`.
[Dated primary page](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices).

- Confused Deputy Problem / Mitigation: per-client consent, redirect checking
  and state handling; Token Passthrough prohibits accepting another service's token.
- SSRF / Session Hijacking / Local MCP Server Compromise: the threats and
  mitigation families named in the summary are present.
- OAuth Authorization URL Validation / stdio Transport Security in Proxy
  Scenarios: URL and shell restrictions; the stdio escalation scenario applies
  to a proxy that can spawn processes, not all direct stdio use.

Result: sampled claims supported by the dated page's current text, with HTML
capture drift explicitly retained. This remains a summary, not an FX-1
requirements extraction or a new claim of conformance. The approximate MUST
count is not promoted to a reconciled extraction count.

## Rules File Backdoor

Record: `pillar-2025-rules-file-backdoor`.
[Primary disclosure](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents).

- The byline credits one author, confirming removal of the extra author entry.
- Executive summary / attack description: hidden Unicode in shared coding-agent
  rule files can steer generated code and carry through project copies.
- Disclosure responses / update: the post records the vendors' user-review
  position and the later GitHub hidden-Unicode warning.

Result: sampled claims supported by current publisher text. Preserve the
vendor-demonstration limit; no prevalence estimate or CVE is inferred.

## Cursor CurXecute and MCPoison

Record: `cursor-curxecute-mcpoison-2025`.
[FAQ](https://www.tenable.com/blog/faq-cve-2025-54135-cve-2025-54136-vulnerabilities-in-cursor-curxecute-mcpoison),
[CVE-2025-54135](https://cveawg.mitre.org/api/cve/CVE-2025-54135),
[CVE-2025-54136](https://cveawg.mitre.org/api/cve/CVE-2025-54136).

- The FAQ distinguishes prompt-injection/configuration rewriting from a changed
  MCP configuration retaining prior approval; it reports coordinated disclosure.
- CNA JSON `containers.cna.metrics`: CurXecute is 8.6 and MCPoison 7.2; the FAQ's
  own table gives 8.5 and 7.2. Attribute the two CurXecute scores explicitly.
- CNA JSON `containers.cna.affected`: affected versions are `< 1.3.9` and `< 1.3`.
  Correct the Implementations and Limits text that still pointed to Tenable's
  conflicting affected-version table. Align `usefulness.reason` with the same
  score attribution already present in the Overview.

Result: sampled claims supported with source discrepancies retained. The FAQ is
secondary to the researchers' disclosures; the CVE JSON is used for affected
versions and CNA scoring. No original HTML digest is overwritten.

## Validation and completion

Run all library CI steps: YAML reader tests, records/topics, requirements,
artifacts, export/reindex, bibliography count, extraction gate, no dangling
relations, no third-party documents, whitespace and DCO. Hosted checks must pass
on the PR's exact head.

At `5fa22a9`, local checks passed for 15 YAML-reader tests, 1,045 records and
bibliography entries (zero errors and 99 existing warnings), 53 requirements
files, 181 artifact files (zero errors and 38 existing warnings), export/reindex
and the extraction gate. The five original capture pins and bibliographic record
metadata are preserved.

The five summaries record the independent partner's signature. #284 remains open
pending fresh checks, review and merge of library#56. #78 and its #84 WAVE 2
gate remain open.
