# CareFlow — Process Discovery and Sensitivity Analysis

**Date:** 5 November 2026
**Project:** CareFlow — Trust-Aware Clinical Process Intelligence

## 1. Objective

Develop an initial PM4Py process-discovery pipeline and evaluate how duplicate-handling decisions affect process-mining metrics.

## 2. Dataset Profile

| Metric | Result |
|---|---:|
| Source events | 15,214 |
| Events with invalid/missing Case IDs | 24 |
| Usable events before deduplication | 15,190 |
| Valid cases | 1,049 |
| Activities | 16 |

## 3. Process Discovery

- **Discovery algorithm:** Inductive Miner.
- **Prepared events in Scenario B:** 15,183.
- **Process discovery library:** PM4Py 2.7.23.9.
- **Generated output:** Process-tree visualisation.
- **Unique variants:** 844 in Scenario B and 845 in Scenario A.

The discovered process tree is an exploratory model, not a clinically validated pathway.

## 4. Process Sensitivity Lab

Two preparation scenarios were compared.

| Metric | Scenario A: Retain | Scenario B: Remove |
|---|---:|---:|
| Events | 15,190 | 15,183 |
| Cases | 1,049 | 1,049 |
| Activities | 16 | 16 |
| Unique variants | 845 | 844 |
| Cases with repeated activities | 743 | 742 |
| Extra repeated occurrences | 5,610 | 5,603 |

### Findings

Removing seven extra repeated Case ID + Activity + Timestamp occurrences resulted in:

- Seven fewer events.
- One fewer unique pathway variant.
- One fewer case with repeated activities.
- Seven fewer extra repeated occurrences.

Repeated activities are not automatically data errors. Scenario A retains these repeated model rows, while Scenario B removes seven extra occurrences for comparison.

Neither scenario is declared the final team-approved dataset.

## 5. Generated Artifacts

- `scripts/discover_sepsis_process.py`
- `scripts/process_sensitivity_lab.py`
- `outputs/run_20261105/sepsis_process_tree.png`
- `outputs/run_20261105/process_sensitivity_comparison.csv`
- `reports/run_20261105/sepsis_process_discovery_summary.txt`

The standalone interactive dashboard is available in `careflow-web/`.

It includes:

- Executive Overview.
- Process Intelligence.
- Data Trust Engine.
- Process Sensitivity Lab.
- Methodology & Notes.

The dashboard displays the process-tree visualisation and supports CSV upload and scenario switching.

## 6. Limitations

- The 844 and 845 variants are based on timestamp-ordered event sequences and should be interpreted cautiously because source timestamps were randomized.
- Source documentation states that timestamps were randomized.
- Timestamp-based pathway ordering is exploratory and must not be interpreted as verified clinical chronology.
- The discovered process tree is not a clinically validated pathway.
- Duplicate removal applies to the three PM4Py model fields, not necessarily complete original rows.
- Repeated activities may represent legitimate repeated events.
- The seven-event difference between scenarios is a preparation sensitivity result, not proof of data corruption.
- SQL and Python analysis populations still require row-level reconciliation.

## 7. Current Status and Next Steps

**Completed:**

1. Initial PM4Py process-discovery workflow.
2. Actual-dataset process discovery.
3. Two-scenario sensitivity analysis.
4. Process-tree visualisation.
5. Interactive HTML dashboard with CSV upload and scenario switching.

**Pending final team review:**

1. Obtain team agreement on event-log preparation rules.
2. Complete row-level SQL and Python reconciliation.
3. Review discovered process paths and variants.
4. Confirm analytical evidence and documentation.
5. Obtain approval before integration into the main branch.

**Overall status:** Process discovery, sensitivity analysis and dashboard prototype implemented; final preparation approval and team validation pending.
