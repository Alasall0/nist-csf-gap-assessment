# NIST CSF 2.0 Gap Assessment

A gap assessment of a segmented on-premises environment against all 106 subcategories of the NIST Cybersecurity Framework 2.0, with a crosswalk to the AICPA Trust Services Criteria and a prioritized remediation roadmap.

The assessed environment is operated as a small business-to-business service provider of roughly 20 to 50 people that hosts its own infrastructure and is pursuing a SOC 2 Type II report. Every rating of Partially Implemented or above is backed by a citation to a specific artifact, most of them produced by the three projects listed at the bottom of this page.

## Status

In progress, target completion January 2027. This is Project 4 of a [six-project portfolio](https://alasall0.github.io). Scope, methodology, and the evidence index are complete. All six Functions are assessed. The SOC 2 crosswalk, POA&M, and gap assessment report are next.

| Deliverable | Status |
|---|---|
| Scope and methodology | Complete |
| Evidence index, 38 artifacts | Complete |
| Current Profile, 106 subcategories | Complete |
| CSF to SOC 2 TSC crosswalk | Not started |
| POA&M and remediation roadmap | Not started |
| Gap assessment report | Not started |
| GRC platform evaluation | Not started |

## Current results

| Function | Largely | Partially | Not Implemented | Not Applicable | Total |
|---|---|---|---|---|---|
| Govern | 0 | 8 | 23 | 0 | 31 |
| Identify | 0 | 15 | 6 | 0 | 21 |
| Protect | 1 | 8 | 10 | 3 | 22 |
| Detect | 1 | 5 | 4 | 1 | 11 |
| Respond | 0 | 1 | 12 | 0 | 13 |
| Recover | 0 | 2 | 6 | 0 | 8 |
| **Total** | **2** | **39** | **61** | **4** | **106** |

No subcategory is rated Fully Implemented. That rating requires evidence and a documented process that sustains the outcome, and nothing in the environment meets both conditions yet. Governance and Respond hold the largest gaps, which is expected in an environment built from the technical side up.

## Repository structure

| Path | Contents |
|---|---|
| `docs/` | Methodology. The gap assessment report and platform evaluation will be added here |
| `assessment/` | Current and Target Profile across all 106 subcategories, evidence index, and data dictionary |
| `crosswalk/` (planned) | Mapping from CSF subcategories to Trust Services Criteria |
| `poam/` (planned) | Prioritized remediation roadmap |

## Approach

Three decisions shape the assessment and are documented in full in [docs/scope-and-methodology.md](docs/scope-and-methodology.md).

Implementation status is rated per subcategory. CSF Implementation Tiers are assessed once for the Organizational Profile as a whole, in accordance with NIST SP 1302, and are not applied to individual subcategories.

Not Applicable requires a written justification naming the specific organizational function, asset class, or relationship that does not exist. Where applicability is arguable, the subcategory is rated Not Implemented and the argument is recorded.

Evidence means a committed artifact, a capturable configuration state, or a documented process. Intent, plans, and familiarity do not qualify. A rating that cannot be evidenced is lowered until it can be.

## Related work

The evidence cited throughout this assessment comes from three preceding projects:

- [Network segmentation and architecture baseline](https://github.com/Alasall0/network-security-baseline), with its policy layer in [grc-program](https://github.com/Alasall0/grc-program)
- [Detection engineering and SIEM coverage](https://github.com/Alasall0/splunk-siem-detections)
- [Vulnerability management program](https://github.com/Alasall0/vulnerability-management)

Evidence citations are pinned to specific commits, so each rating points to the artifact as it stood when it was assessed. Later corrections in those repositories do not change what was rated.

Internal addresses in this repository are replaced with documentation ranges (RFC 5737).

## Author

Anthony LaSalle. [Portfolio](https://alasall0.github.io) and [LinkedIn](https://www.linkedin.com/in/anthony-lasalle-1819891b7).
