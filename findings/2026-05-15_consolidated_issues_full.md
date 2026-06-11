# AI Assistant — Full Consolidated Issue List

> Date: 2026-05-15
> Sources: Linear full pull (AI team + CON team), Notion, Grain, Slack, Datadog
> Total distinct issues: ~110
> Linear quality issues: ~98 (84 AI-team + 14 CON-team)
> Non-Linear: ~12 (Notion, Grain, Slack signals, Datadog gaps)

**Dominant reporter:** Jonah Peterson (SE) — raised ~40+ of 98 Linear issues.
**Key editorial decision:** False confirmation is separated from hallucinations.
Different root causes, different fixes.

---

## Category 1 — False Confirmation
*AI reports successful action when backend operation failed or returned ambiguous output.*
*Root cause confirmed (Dor + Niv, Apr 9): ambiguous API response → AI assumes success.*

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [AI-624](https://linear.app/linxsecurity/issue/AI-624) | Sony — discrepancies between AI-generated and manually-generated scheduled reports | Sony | Dor Renert | Done |
| [AI-619](https://linear.app/linxsecurity/issue/AI-619) | Sony — report title not matching scheduled report | Sony | dudi@ | Done |
| [AI-620](https://linear.app/linxsecurity/issue/AI-620) | Schedule report failed | — | dudi@ | Done |
| [AI-587](https://linear.app/linxsecurity/issue/AI-587) | Sony scheduled reports failed to run | Sony | Jonah Peterson | Done |
| [AI-521](https://linear.app/linxsecurity/issue/AI-521) | Sony AI issues Feb 26 — repeated request failures + job execution errors | Sony | Jonah Peterson | Triage |
| [AI-595](https://linear.app/linxsecurity/issue/AI-595) | QueryTransformationAgent declares success without producing validated query | — | dudi@ | Done |
| [CON-3141](https://linear.app/linxsecurity/issue/CON-3141) | Spreadsheet AI says it fixed the file; download identical to broken version | — | Jonah Peterson | Done |

**Severity:** Extreme. Sony pull-the-plug threat named this failure explicitly (May 7).

---

## Category 2 — Hallucinated Content (Random)
*AI invents facts, entities, or data not present in the system.*

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [AI-643](https://linear.app/linxsecurity/issue/AI-643) | AI making up field names | Peloton | Jonah Peterson | Triage |
| [AI-636](https://linear.app/linxsecurity/issue/AI-636) | AI hallucinates product capability (non-existent UI button) | — | Raphael Bottino | Triage |
| [AI-618](https://linear.app/linxsecurity/issue/AI-618) | AI said 100% of roles missing owners at Mitsubishi | Mitsubishi | Jonah Peterson | Done |
| [AI-557](https://linear.app/linxsecurity/issue/AI-557) | UAR decision data: said 1,282 denies; actual was 472 | — | Jonah Peterson | Done |
| [AI-551](https://linear.app/linxsecurity/issue/AI-551) | Fabricated Mike Melo email; wrong permissions for Anna Sugai | Sony | Jonah Peterson | Canceled |
| [AI-569](https://linear.app/linxsecurity/issue/AI-569) | Invented "last_updated" field; made authoritative statements | — | steven@ | Duplicated |
| [AI-480](https://linear.app/linxsecurity/issue/AI-480) | AI data inaccuracy | — | steven@ | Done |
| [AI-165](https://linear.app/linxsecurity/issue/AI-165) | Agent makes up capability (adding Okta admin with JIT) | — | Amir Ben Ami | Done |
| [AI-161](https://linear.app/linxsecurity/issue/AI-161) | 1,189 accounts flagged "not in Google" including ones that had Google counterparts | — | Mikkel Hansen | Done |
| [AI-117](https://linear.app/linxsecurity/issue/AI-117) | Bad answer for "list all Okta admin accounts" | — | Michael Hekmati | Done |
| [AI-429](https://linear.app/linxsecurity/issue/AI-429) | Reports wrong button name and location in UI | — | Raphael Bottino | Triage |
| Grain Apr 9 | AI confirmed report creation when backend failed — verbatim escalation | Sony / Mike Melo | Mike Melo | — |

---

## Category 3 — Domain-Model Drift
*Stable wrong concept of a Linx-specific term, applied confidently across months and tenants.*
*Confirmed drift concepts: "dormant NHI" threshold, `updated_at`, "permissions" semantics.*

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [AI-436](https://linear.app/linxsecurity/issue/AI-436) | Wrong NHI dormancy threshold | Sony | Jonah Peterson | — |
| [AI-450](https://linear.app/linxsecurity/issue/AI-450) | Three conflicting answers on dormant NHI threshold | Sony | Jonah Peterson | — |
| [AI-420](https://linear.app/linxsecurity/issue/AI-420) | Wrong dormancy threshold in NHI report; customer used the data | Sony | Jonah Peterson | — |
| [AI-572](https://linear.app/linxsecurity/issue/AI-572) | Assistant improved understanding of "Dormant" meaning (tech task confirms drift) | — | dudi@ | Done |
| [AI-550](https://linear.app/linxsecurity/issue/AI-550) | Claims 100% of 96,814+ humans have updated_at = null | — | Jonah Peterson | Triage |
| [AI-588](https://linear.app/linxsecurity/issue/AI-588) | Treats "roles & groups" as permissions instead of traversing them | — | Jonah Peterson | Backlog |
| [AI-207](https://linear.app/linxsecurity/issue/AI-207) | ArangoDB validator returned ACTIVE when asked for INACTIVE | — | Amir Ben Ami | Canceled |
| Slack (cross-tenant) | Sony Jan 22/24/27/28, Mar 25 — same dormancy failure | Sony | Session logs | — |
| Slack (cross-tenant) | Crunchyroll Jan 22, Mar 17 — same dormancy failure as Sony | Crunchyroll | Session logs | — |
| Grain May 7 | Mike: same updated_at error recurring months later | Sony | Mike Melo | — |

**Severity:** High. 6+ months, 2 confirmed tenants. Compounds on every data model change.

---

## Category 4 — Wrong Data / Query Logic
*Structurally wrong answers due to incorrect query logic, schema errors, or data model misapplication.*

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [AI-639](https://linear.app/linxsecurity/issue/AI-639) | Inaccurate + inconsistent results for EntraID role queries | Discount Tire | stephans@ | Triage |
| [AI-628](https://linear.app/linxsecurity/issue/AI-628) | Recommended filter "application_type" that doesn't exist in UI | Sony | Dor Renert | Triage |
| [AI-536](https://linear.app/linxsecurity/issue/AI-536) | Answered UAR incorrectly | Discount Tire | dudi@ | Done |
| [AI-419](https://linear.app/linxsecurity/issue/AI-419) | Insisted answer was correct; only changed when customer submitted evidence | Sony | Jonah Peterson | — |
| [AI-201](https://linear.app/linxsecurity/issue/AI-201) | Ignored orphan accounts in ServiceNow/Okta cross-system query | Sony | Matan Haimovitch | Done |
| [AI-364](https://linear.app/linxsecurity/issue/AI-364) | Can't find "Dennis Esguerra"; exists as "Dennis G. Esguerra" | — | Raphael Bottino | — |
| [AI-391](https://linear.app/linxsecurity/issue/AI-391) | Integrations data not properly built for ArangoDB agent | — | Dror Hadas | Done |
| [AI-513](https://linear.app/linxsecurity/issue/AI-513) | Agent miscopying chart data — injecting tool data needed instead | — | dudi@ | Done |
| [AI-553](https://linear.app/linxsecurity/issue/AI-553) | ArangoDB returning excluded schema fields | — | Shawn Shchory | Done |
| [AI-661](https://linear.app/linxsecurity/issue/AI-661) | Silently truncates results to 10 rows, displays as "sample" graph | — | dudi@ | Todo |
| [PRD-6502](https://linear.app/linxsecurity/issue/PRD-6502) | Missing "Application" column in AI response tables | McKinsey | Omer Efroni | — |
| [PRD-6503](https://linear.app/linxsecurity/issue/PRD-6503) | AI exposed internal object "pl_accounts" to customer | McKinsey | Omer Efroni | — |
| [AI-411](https://linear.app/linxsecurity/issue/AI-411) | Multiple timeouts on McKinsey investigation | McKinsey | Dror Hadas | Done |
| [AI-135](https://linear.app/linxsecurity/issue/AI-135) | AI assistant confused about dates | L4L | Mikkel Hansen | Done |
| [AI-200](https://linear.app/linxsecurity/issue/AI-200) | Same prompt produces different results | — | Mikkel Hansen | Canceled |
| [AI-190](https://linear.app/linxsecurity/issue/AI-190) | AI agent inconsistency reported by SPE | — | Niv Goldenberg | Done |
| [AI-504](https://linear.app/linxsecurity/issue/AI-504) | Same query produces inconsistent/different results (Sony) | Sony | Jonah Peterson | Done |

---

## Category 5 — Silent Capability Gaps
*AI cannot perform requested action; doesn't clearly decline; user gets wrong/incomplete result.*

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [AI-640](https://linear.app/linxsecurity/issue/AI-640) | Cannot detect or trigger on changes to user attributes over time | Discount Tire | stephans@ | Triage |
| [AI-485](https://linear.app/linxsecurity/issue/AI-485) | Hallucinated answers on temporal/history queries Linx doesn't store | — | Omer Efroni | Todo (Urgent) |
| [AI-522](https://linear.app/linxsecurity/issue/AI-522) | Told Sony to "open a support ticket" instead of answering | — | Jonah Peterson | Triage |
| [AI-524](https://linear.app/linxsecurity/issue/AI-524) | Agent capability awareness: negative declarations and tool limitations | — | Shawn Shchory | Done |
| [AI-150](https://linear.app/linxsecurity/issue/AI-150) | Agent suggests Export before capability was supported | — | Omer Efroni | Done |
| [AI-151](https://linear.app/linxsecurity/issue/AI-151) | Agent should identify entitlements as roles and groups | — | Omer Efroni | Done |
| [AI-185](https://linear.app/linxsecurity/issue/AI-185) | Agent should know about password policy | — | Matan Haimovitch | Done |
| [AI-301](https://linear.app/linxsecurity/issue/AI-301) | Seemingly unaware of Sage People integration | — | Jesse Wilhelmson | Done |
| [AI-87](https://linear.app/linxsecurity/issue/AI-87) | Cannot query applications accessed through Okta | — | Mike Carroll | Done |
| [AI-614](https://linear.app/linxsecurity/issue/AI-614) | Partner-agent access request wrongly rejected as "Entitlement not allowed" | — | Amir Ben Ami | Backlog |
| [AI-613](https://linear.app/linxsecurity/issue/AI-613) | Silently filters unsupported governance-action matches without tagging them | — | Dror Hadas | Backlog |
| [AI-602](https://linear.app/linxsecurity/issue/AI-602) | Fails to surface partial progress in multi-step execution | — | alexanderu@ | Under Planning |
| Slack Dec 20 | Discount Tire: "can you kick off a sync for me?" — ❌ | Discount Tire | Session log | — |
| Slack Jan 28 | PayNearMe: "can you link identities for me?" — ❌ | PayNearMe | Session log | — |
| OpenLoop (verbal) | UAR by entitlement: returned all 24 Okta roles, punted to UI | OpenLoop | Manpreet | — |

---

## Category 6 — Reliability / Hard Down
*Service unreachable, timeouts, hung sessions, RBAC failures.*

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [AI-502](https://linear.app/linxsecurity/issue/AI-502) | AI assistant hard down for Sony | Sony | Jonah Peterson | Done (Urgent) |
| [AI-512](https://linear.app/linxsecurity/issue/AI-512) | Sony AI hard down again at 8:30am ET | Sony | Jonah Peterson | — |
| [AI-533](https://linear.app/linxsecurity/issue/AI-533) | Admin user gets RBAC block | — | dudi@ | Done (Urgent) |
| [AI-527](https://linear.app/linxsecurity/issue/AI-527) | Said no permission; reversed when user self-reported as admin | — | steven@ | Done |
| [AI-414](https://linear.app/linxsecurity/issue/AI-414) | Achieve CISO: basic queries timeout; works for others in same tenant | Achieve | Jonah Peterson | — |
| [AI-592](https://linear.app/linxsecurity/issue/AI-592) | Losing sessions mid-conversation | — | Jonah Peterson | Triage |
| [AI-224](https://linear.app/linxsecurity/issue/AI-224) | AI agent not responsive | — | Sarit Reiner Frumkes | Done |
| [AI-277](https://linear.app/linxsecurity/issue/AI-277) | Agent deadlock when reaching max iterations | — | Amir Ben Ami | Canceled |
| [AI-472](https://linear.app/linxsecurity/issue/AI-472) | Scheduled reports created in wrong timezone | — | Shawn Shchory | — |
| [Notion RCA](https://www.notion.so/25c259f6555980d69095ca20680d54c2) | Outage: SystemName enum mismatch (MERGE_HIBOB); 100% error rate 27 min | Sony | Mike Melo | — |
| Datadog | All latency/error monitors shadow/muted; 8-min Sony hang alerted no one | Internal | Datadog Pass 1 | — |

---

## Category 7 — Data Readiness / Immature Tenant
*AI queries tenant data before pipeline has finished processing.*
*Root cause confirmed (AI-627 RCA): "enforce analyzing" flag removed prematurely.*

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [AI-627](https://linear.app/linxsecurity/issue/AI-627) | Hallucinating group counts + garbage exports during active ingestion | OpenLoop | Raphael Bottino | Done (Urgent) |
| [AI-635](https://linear.app/linxsecurity/issue/AI-635) | OpenLoop: "list Okta admins" fails | OpenLoop | dudi@ | Done (Urgent) |
| [AI-630](https://linear.app/linxsecurity/issue/AI-630) | OpenLoop: partially offboarded users detection wrong | OpenLoop | dudi@ | Done (Urgent) |
| [AI-632](https://linear.app/linxsecurity/issue/AI-632) | OpenLoop: export didn't work | OpenLoop | dudi@ | Canceled |
| RCA doc | "Enforce analyzing" flag removed before pipeline complete | OpenLoop | Shawn / Dor | — |

---

## Category 8 — Spreadsheet AI (Separate Surface)

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [CON-3268](https://linear.app/linxsecurity/issue/CON-3268) | Didn't follow instructions; lost access to the sheet | — | Jonah Peterson | Testing in Dev |
| [CON-3138](https://linear.app/linxsecurity/issue/CON-3138) | Broke mid-conversion | — | Jonah Peterson | Canceled |
| [CON-3064](https://linear.app/linxsecurity/issue/CON-3064) | Adding/dropping permissions in Peloton conversion (post-Sonnet upgrade) | Peloton | Jonah Peterson | Done (Urgent) |
| [CON-3018](https://linear.app/linxsecurity/issue/CON-3018) | Dropped all user mappings; every role orphaned | — | Jonah Peterson | Done |
| [CON-3013](https://linear.app/linxsecurity/issue/CON-3013) | Missed role permissions silently; 95% accurate, no indication of gap | — | Jonah Peterson | Done |
| [CON-3037](https://linear.app/linxsecurity/issue/CON-3037) | Didn't provide accuracy summary after conversion | — | Jonah Peterson | Done |
| [CON-2926](https://linear.app/linxsecurity/issue/CON-2926) | Asks questions it could answer by reading the sheet | — | Jonah Peterson | Done |
| [CON-2925](https://linear.app/linxsecurity/issue/CON-2925) | Didn't comma-separate user roles; assembled bad download link | — | Jonah Peterson | Canceled |
| [CON-2740](https://linear.app/linxsecurity/issue/CON-2740) | Can't find email column named "email"; hung on basic issues (Urgent) | — | Jonah Peterson | Done |
| [CON-2599](https://linear.app/linxsecurity/issue/CON-2599) | Requests file uploads; should not ask for them | — | Jonah Peterson | Done |
| [CON-2594](https://linear.app/linxsecurity/issue/CON-2594) | Trouble with difficult spreadsheet | NAF | Jonah Peterson | Done |
| [CON-2565](https://linear.app/linxsecurity/issue/CON-2565) | Only returned 10 lines of data | NAF | Jonah Peterson | Done |
| [CON-3109](https://linear.app/linxsecurity/issue/CON-3109) | Root cause fix: presigned URL TTL capped at 1h by Pod IAM role | — | Javi Dorfsman | Done |
| [CON-2618](https://linear.app/linxsecurity/issue/CON-2618) | Claims it can regenerate download link; it cannot | — | Jonah Peterson | — |
| [AI-488](https://linear.app/linxsecurity/issue/AI-488) | Spreadsheet connector didn't assemble a download link | — | Jonah Peterson | Canceled |
| [AI-486](https://linear.app/linxsecurity/issue/AI-486) | CSV export missing data | — | Mor Shabi | Triage |
| [AI-461](https://linear.app/linxsecurity/issue/AI-461) | Spreadsheet display difference in response view | — | Omer Blechman | Triage |

---

## Category 9 — Broken Artifact Handoff
*Output produced; handoff to user fails (dead link, expired URL, 404).*
*Root cause identified: TTL cap on presigned S3 URLs (CON-3109, fixed).*

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [AI-591](https://linear.app/linxsecurity/issue/AI-591) | AI provided a broken download link | — | Jonah Peterson | Done |
| [AI-623](https://linear.app/linxsecurity/issue/AI-623) | Broken/dead links in responses (Precor, Jonah Sandbox) | — | Jonah Peterson | Canceled |
| [CON-3097](https://linear.app/linxsecurity/issue/CON-3097) | Dead link in Precor tenant (duplicate of CON-3109) | Precor | Jonah Peterson | Duplicated |
| [CON-3083](https://linear.app/linxsecurity/issue/CON-3083) | Download links expire in 3-5 min instead of 12h | Mitsubishi | Jonah Peterson | Canceled |
| [AI-500](https://linear.app/linxsecurity/issue/AI-500) | Completion card export failed: 404 preview_id not found | — | Dror Hadas | Done |

---

## Category 10 — UX / Trust Signals

| ID | Title | Customer | Reporter | Status |
|---|---|---|---|---|
| [EXP-1050](https://linear.app/linxsecurity/issue/EXP-1050) | "Finished thinking" fires early; reasoning blocks clutter chat | — | Dana Avesar | — |
| [AI-622](https://linear.app/linxsecurity/issue/AI-622) | Poor user experience with the assistant | — | Jonah Peterson | Triage |
| [AI-470](https://linear.app/linxsecurity/issue/AI-470) | Typos and broken UI elements in CoPilot for a full week | — | Omer Efroni | — |
| [FEA-69](https://linear.app/linxsecurity/issue/FEA-69) | No auto-verification mode (canceled Mar 26; Sony's formal ask) | Sony | Sony | Canceled |
| Grain Apr 17 | Mike: "is a changelog/release notes available?" | Sony | Mike Melo | — |
| [Notion internal](https://www.notion.so/191259f655598008a5cefc873681f059) | No dedup, no verification step, no batching, wrong schemas sent | Internal | Linx AI team | — |

---

## Category 11 — Security

| ID | Title | Reporter | Status |
|---|---|---|---|
| [AI-341](https://linear.app/linxsecurity/issue/AI-341) | Prompt injection via chat_request streaming endpoint (pen test) | Yoad Fekete | Canceled |
| [AI-527](https://linear.app/linxsecurity/issue/AI-527) | RBAC bypassed via self-reported admin claim (also in Category 6) | steven@ | Done |
| [PRD-6503](https://linear.app/linxsecurity/issue/PRD-6503) | Internal object "pl_accounts" exposed to McKinsey (also in Category 4) | Omer Efroni | — |

---

## Summary

| Category | Issue count | Severity | Measurable today? |
|---|---|---|---|
| False confirmation | 7 | Extreme | No |
| Hallucinated content | 12 | High | Partial |
| Domain-model drift | 10 | High | No |
| Wrong data / query logic | 17 | High | Partial |
| Silent capability gaps | 15 | High | Partial (❌ only) |
| Reliability / hard down | 11 | High | Partial (monitors muted) |
| Data readiness / immature tenant | 5 | High | No |
| Spreadsheet AI | 17 | Medium | No |
| Broken artifact handoff | 5 | Medium | Partial (error rate) |
| UX / trust signals | 6 | Medium | No |
| Security | 3 | TBD | N/A |
| **Total** | **~108** | | |

---

## Reporter analysis

| Reporter | Issues raised | Role |
|---|---|---|
| Jonah Peterson | ~45 | SE |
| dudi@linxsecurity.io | ~10 | Internal (QA/PM) |
| Matan Haimovitch | ~6 | Internal |
| Raphael Bottino | ~5 | SE |
| Omer Efroni | ~5 | Product (has since left) |
| Dror Hadas | ~4 | Eng |
| Shawn Shchory | ~4 | Eng |
| steven@linxsecurity.io | ~3 | SE |
| Amir Ben Ami | ~3 | Eng |
| Mikkel Hansen | ~3 | Internal |
| Customers directly | ~5 | Sony, OpenLoop, Peloton |

**Single-reporter risk:** Jonah Peterson raises ~45% of all issues. If his bandwidth drops,
half of customer quality signal disappears from the roadmap.

---

*Issue prefix key: AI- = AI team; CON- = Connectors/Spreadsheet AI team; PRD/FEA/EXP = Product*
