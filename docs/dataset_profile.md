# CareFlow Dataset Profile

## 1. Dataset

**Dataset:** Sepsis Cases – Event Log

## 2. Source

**DOI:** 10.4121/uuid:915d2bfb-7e84-49ad-a286-dc35f063a460

**Author:** Felix Mannhardt (2016)

**Repository:** 4TU.ResearchData

**Official source:** https://data.4tu.nl/articles/_/12707639/1

## 3. Purpose

Explore healthcare event-log quality and discover process patterns using Python and PM4Py.

The dataset is used for exploratory process discovery and preparation sensitivity analysis. It does not independently establish clinical performance or treatment effectiveness.

## 4. Initial Dataset Profile
| Metric | Result |
|---|---:|
| Source event records | 15,214 |
| Rows with invalid/missing Case IDs | 24 |
| Valid distinct cases | 1,049 |
| Valid events before deduplication | 15,190 |
| Unique activities | 16 |
| Missing activity names | 0 |
| Missing timestamps | 0 |
| Invalid timestamps detected | 0 |

## 5. Duplicate and Repeated-Event Findings

Two different comparison definitions were used:
| Validation check | Finding |
|---|---:|
| Exact duplicate full rows, including export index | 0 |
| Exact duplicate occurrences excluding export index | 1 |
| Repeated Case ID + Activity + Timestamp groups | 7 |
| Rows in those repeated groups | 14 |
| Extra repeated occurrences | 7 |

These checks are not interchangeable. Repeated process-field combinations do not necessarily represent exact duplicate full records or erroneous clinical events.

## 6. Preparation Scenarios

Two preparation scenarios were evaluated:

- **Scenario A — Retain repeated model rows:** 15,190 events.

- **Scenario B — Remove seven extra repeated model-field occurrences:** 15,183 events.

Both scenarios contain 1,049 cases and 16 activities.

Neither scenario has been declared the final team-approved dataset. Preparation rules remain subject to team review.

## 7. Timestamp Limitation

The source documentation states that timestamps were randomized.

Consequently:

- Timestamp-based event ordering is exploratory.

- Calendar dates must not be treated as authentic hospital dates.

- Calculated durations and intervals must not be presented as verified clinical waiting times or treatment durations.

- The discovered process model must not be interpreted as a clinically confirmed pathway.

## 8. Data Handling

- Preserve the original source dataset unchanged.

- Apply preparation rules only to working copies.

- Keep raw and prepared datasets out of GitHub.

- Record preparation decisions and validation counts.

- Reconcile SQL and Python populations before comparing their analytical results.

## 9. Current Status

**Completed:**

- Initial dataset profiling.

- Missing-value and timestamp checks.

- Duplicate and repeated-event comparisons.

- Initial actual-dataset process discovery.

- Two-scenario preparation sensitivity analysis.

**Pending:**

- Team approval of preparation rules.

- Row-level reconciliation between SQL and Python analysis populations.

- Final independent review of validation evidence.

- Confirmation of source redistribution terms.

**Overall status:** Initial profiling and exploratory analysis completed; final preparation approval and team validation pending.
