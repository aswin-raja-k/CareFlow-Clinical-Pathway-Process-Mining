# CareFlow — Trust-Aware Clinical Process Intelligence

**Infotact Solutions | Data Analytics Internship Project**

CareFlow is a healthcare process-mining prototype that explores patient pathways using event-log data. It combines data-quality validation, SQL analysis, Python-based process discovery, sensitivity analysis, and an interactive web dashboard.

The project focuses on understanding event-log quality and how different data-preparation decisions can affect discovered process patterns.

## 1. Project Objectives

- Examine and validate healthcare event-log data.

- Identify data-quality issues and repeated event records.

- Discover process models using PM4Py.

- Compare the impact of different duplicate-handling decisions.

- Present findings through an interactive dashboard.

- Document limitations and evidence behind analytical results.

## 2. Technology Stack

| Area | Tools |
|---|---|
| Data preparation | Microsoft Excel |
| Database and analysis | MySQL |
| Programming | Python |
| Process mining | PM4Py |
| Data manipulation | Pandas, NumPy |
| Visualisation | Matplotlib, Graphviz |
| Interactive dashboard | HTML, CSS, JavaScript |
| Version control | Git, GitHub |

## 3. Dataset Information

**Dataset:** Sepsis Cases – Event Log

**Source:** 4TU.ResearchData

**DOI:** 10.4121/uuid:915d2bfb-7e84-49ad-a286-dc35f063a460

Official source: https://data.4tu.nl/articles/_/12707639/1

### Initial dataset profile

| Metric | Result |
|---|---:|
| Source records | 15,214 |
| Invalid/missing Case IDs | 24 |
| Valid distinct cases | 1,049 |
| Valid events before deduplication | 15,190 |
| Unique activities | 16 |
| Missing activity names | 0 |
| Missing timestamps | 0 |

The dataset contains repeated combinations of Case ID, Activity and Timestamp. These are evaluated separately from exact duplicate full rows.

## 4. Project Workflow

1. **Data preparation:** Inspect the dataset and document data-quality issues using Excel.

2. **Data validation:** Examine missing identifiers, duplicate definitions and record counts.

3. **SQL analysis:** Load the dataset into MySQL and calculate analytical KPIs.

4. **Process discovery:** Use Python and PM4Py to discover an initial process tree.

5. **Sensitivity analysis:** Compare different duplicate-handling scenarios.

6. **Dashboard development:** Present process discovery, data quality and sensitivity results through a standalone web dashboard.

7. **Team validation:** Review findings, reconcile analysis populations and document outstanding issues.

## 5. Process Discovery

The process-discovery workflow uses the **Inductive Miner** algorithm from PM4Py.

The generated process tree contains sequential, parallel, exclusive-choice and loop structures.

The discovered model is exploratory. It has not been clinically validated and should not be interpreted as a confirmed hospital treatment pathway.

## 6. Process Sensitivity Analysis

Two preparation scenarios were compared to understand how repeated process-field combinations affect process-mining results.

| Metric | Scenario A: Retain | Scenario B: Remove |
|---|---:|---:|
| Events | 15,190 | 15,183 |
| Cases | 1,049 | 1,049 |
| Activities | 16 | 16 |
| Unique variants | 845 | 844 |
| Cases with repeated activities | 743 | 742 |
| Extra repeated occurrences | 5,610 | 5,603 |

### Key observations

Removing seven extra occurrences resulted in:

- Seven fewer events.

- One fewer unique pathway variant.

- One fewer case with repeated activities.

- Seven fewer extra repeated occurrences.

These results demonstrate that preparation decisions can influence process-mining metrics.

Neither scenario is declared the final team-approved dataset. Repeated activities are not automatically data errors.

## 7. Interactive Dashboard

The standalone dashboard is available in `careflow-web/`.

It contains five sections:

1. **Executive Overview** — project-level analytical summary.

2. **Process Intelligence** — discovered process tree and process information.

3. **Data Trust Engine** — dataset quality findings and validation information.

4. **Process Sensitivity Lab** — comparison of preparation scenarios, including CSV upload.

5. **Methodology & Notes** — preparation approach, limitations and interpretation notes.

The dashboard supports local use without a web server or external JavaScript libraries.

## 8. How to Run the Dashboard

No Python installation is required to view the dashboard.

1. Clone or download this repository.

2. Open the `careflow-web` folder.

3. Double-click `index.html`.

4. Navigate through the dashboard sections.

To test CSV upload, use:

`careflow-web/data/process_sensitivity_comparison.csv`

## 9. Python Environment

To reproduce the Python process-mining workflow:

```bash

python -m venv .venv

```

Activate the environment on Windows:

```powershell

.venv\Scripts\Activate.ps1

```

Install dependencies:

```bash

pip install -r requirements.txt

```

The Python environment includes PM4Py, Pandas, NumPy, Matplotlib and Graphviz-related dependencies.

Refer to the scripts and documentation for the individual analysis workflows.

## 10. Limitations and Data Interpretation

- The source documentation states that timestamps were randomized.

- Timestamp-based pathway ordering is exploratory and must not be treated as verified clinical chronology.

- SQL duration and interval calculations are not confirmed clinical waiting times or treatment durations.

- The discovered process tree is not a clinically validated pathway.

- Repeated process-field combinations do not automatically indicate erroneous records.

- SQL and Python analysis populations differ by seven events and still require row-level reconciliation.

- The reported Return ER count is not a verified readmission rate.

- Clinical causality and hospital performance conclusions cannot be established from this exploratory analysis.

## 11. Team Contributions

| Role | Responsibility |
|---|---|
| Poojitha | Excel-based dataset preparation |
| Prasuna | Excel-based data validation and quality review |
| Srivaishnavi | MySQL analysis and KPI validation |
| Team Lead | Python, PM4Py, process sensitivity analysis, dashboard development and project integration |

## 12. Current Project Status

**Implemented:**

- Initial dataset profiling and validation documentation.

- Python-based PM4Py process discovery.

- Process sensitivity comparison.

- Interactive HTML dashboard.

- CSV upload and scenario switching.

- Process-tree visualisation and zoom.

- GitHub branch-based team workflow.

**Pending final team review:**

- Approval of event-log preparation rules.

- Row-level SQL and Python reconciliation.

- SQL database schema and timestamp verification.

- Final review of team deliverables and analytical evidence.

- Approval for integration into the main branch.

The project remains an exploratory analytical prototype until the outstanding validation and team-review activities are completed.

---

**Project:** CareFlow — Trust-Aware Clinical Process Intelligence

**Organisation:** Infotact Solutions

**Repository:** CareFlow Clinical Pathway Process Mining
