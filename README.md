# Misanthropic BSD 3-Clause

Based on BSD 3-Clause

**Custom draft version 0.2** · Same foundations. Different permissions.

**[Read the complete example](EXAMPLE.txt)** · [Original text](comparison/original.txt) · [Exact diff](comparison/changes.diff)

This source-available draft differs from the original BSD 3-Clause license. It keeps separate notice rules for source and binary distributions and a non-endorsement clause. It is not open source. Its exclusions conflict with the [Open Source Definition, §5](https://opensource.org/osd). It grants no rights in an existing project merely by appearing here.

**Who and what are excluded?** Anthropic, PBC, the entities it controls and all their current employees receive no permission, even for private work. For everyone else the limit concerns knowingly giving covered material to any Claude model or having it handle that material through any provider. This includes knowingly training or evaluating Claude on that material. A subscription alone changes nothing. See the [test and tool examples](#what-counts-in-practice) below.

## What changed and why

The comparison uses [the 3-Clause BSD License as reproduced by the Open Source Initiative](https://opensource.org/license/bsd-3-clause), from the copyright line through the disclaimer. The local identifier distinguishes this draft from the original. No affiliation or endorsement is implied.

- **Permission.** The original source and binary grant, with or without modification, now operates within Scope. Scope stands apart from the three conditions so one excluded operation does not cancel other permissions.
- **Conditions 1 and 2.** Both notice lists now carry the identification of covered material and the entire Scope. The places to put those notices stay the same.
- **Condition 3 and disclaimer.** Both stay word for word. Attribution gives no right to use a holder's or contributor's name to endorse or promote a derived product. There is no express patent grant or source publication duty.
- **Scope.** Paragraph (a) checks status at each act. Paragraphs (b) and (c) separate knowing model use from incidental loading. Paragraph (d) protects other permissions and independent work and limits onward grants. Paragraph (e) reserves mining rights narrowly and preserves independent rights.

## Applying Misanthropic BSD 3-Clause

1. Confirm authority to adapt the form and license the software. Fill in the year, holder, release, paths and exclusions. Use `LicenseRef-Misanthropic-BSD-3-Clause-Draft-0.2` with the matching text in licensing records. Never label the result `BSD-3-Clause`.
2. In source redistributions retain the copyright notice, material identification, full Scope, all three conditions and disclaimer. For a binary reproduce the same set in accompanying documentation or other supplied materials. Shipping the complete filled text in a device manual is one way to do that.
3. Credit the authors accurately. Before using a contributor's name in an ad promoting that device, get specific prior written permission. A credit in the manual supplies no such permission.

## What counts in practice

These are intended outcomes under this grant, assuming its other conditions are met. The person or entity relying on permission is responsible for operations they knowingly cause or authorize. A model cannot accept terms for them.

| Situation | Intended result |
| --- | --- |
| A current employee of Anthropic, PBC or a controlled subsidiary works at home. | No grant, even privately. On departure, eligibility can return prospectively. Control changes work the same way. A second employer remains separate. |
| A contractor acts as an excluded party's agent. | No grant for that assignment. Ordinary suppliers and customers remain eligible in their own right. |
| A subscriber uses Claude on an isolated part of the same app. | Allowed if the covered component stays out of that operation. No loss of rights across the project or employer. |
| A reviewer knowingly lets a Claude-backed IDE index a covered file, rewrite a function or read protected lines in a log. | Outside the grant, including via resellers, renamed endpoints and zero-retention services. Hidden routing alone does not establish knowledge. Reassess retries once informed. |
| Claude directs a benchmark of the component or calls it as a tool. | Outside when knowingly authorized, even if only an exit code returns. Clicking approval does not change who directed it. |
| An app test merely loads the unchanged dependency. | Allowed even if Claude starts the suite, provided it does not target the dependency or process its contents. Independently run tests and bare scores are also fine. Check logs and fixtures separately. |
| Someone passes on a compliant bundle or forks an older release. | No general recipient-screening duty. A recipient gets no broader rights through the bundle. Earlier grants continue on their own terms. |

## Before adopting

- Map ownership, employment agreements, contributions and third-party components by release and path. Obtain all necessary permissions. Keep other licenses and notices, and check copyleft compatibility. A maintainer role alone proves no authority. An unrestricted parallel grant can defeat the intended limit.
- Test the actual archive, binary, editor context, review bots and CI logs. Verify package metadata and automated detection manually. Check [GitHub's terms, section D](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and other hosts for separate rights, including viewing and forking. Public files can be copied.
- Ask local counsel which acts require permission. Passive reading, transient execution and remote calls can be especially difficult to reach or prove. Consider separately accepted terms where appropriate. Review [US copyright law, §§106, 107 and 117](https://www.copyright.gov/title17/92chap1.html) on exclusive rights, fair use and certain copies by owners of program copies, and the [EU Software Directive, Arts 4–6 and 8](https://eur-lex.europa.eu/eli/dir/2009/24/oj/eng) on lawful use, testing, backup and interoperability.
- Check whether a targeted mining reservation works locally and whether machine-readable notices are needed at each distribution point. A license file alone may be insufficient. Preserve applicable research exceptions. See [EU Directive 2019/790, Arts 3, 4 and 7](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32019L0790).
- Weigh the burden on volunteers and downstream teams. They may avoid the dependency entirely. Choose independently and seek competition advice before any coordinated action. This example offers no guarantee of enforceability.

**Reusing the form.** The software grant does not establish permission to adapt the underlying license document. OSI identifies itself as a republisher in the page footer. Confirm rights to copy, modify and distribute the text before relying on this example. To the extent we control the new wording, you may use, copy, modify and distribute that wording for any purpose. Give revisions a distinct name and identifier.
