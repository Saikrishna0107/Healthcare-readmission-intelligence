# Hospital Readmission Intelligence

[![CI](https://github.com/Saikrishna0107/Healthcare-readmission-intelligence/actions/workflows/ci.yml/badge.svg)](https://github.com/Saikrishna0107/Healthcare-readmission-intelligence/actions/workflows/ci.yml)
[![Data refresh](https://github.com/Saikrishna0107/Healthcare-readmission-intelligence/actions/workflows/refresh.yml/badge.svg)](https://github.com/Saikrishna0107/Healthcare-readmission-intelligence/actions/workflows/refresh.yml)

Which US hospitals will Medicare penalize for readmissions, why, and can you trust the answer?
A tested data pipeline, a penalty-risk model, a Power BI dashboard and an AI assistant, all on
**real public CMS, CDC and Census data** for about 3,000 hospitals (no patient-level data).

**[Project site](https://saikrishna0107.github.io/Healthcare-readmission-intelligence/)** ·
[Case study](docs/case_study.md) · [Decision log](docs/decisions.md) · [Model card](docs/model_card.md) ·
[How it was built](#how-it-was-built-step-by-step)

## The problem

Medicare's **Hospital Readmissions Reduction Program (HRRP)** cuts up to **3% of a hospital's
Medicare base payments** when too many patients come back within 30 days of discharge for
heart attack, heart failure, pneumonia, COPD, hip/knee replacement or bypass surgery. In
FY2026, 78% of the hospitals in the program were penalized.

The project answers three questions a hospital or health plan analyst gets asked:

1. **Who is penalized, and by how much?** Every hospital's cut, recomputed from CMS's own inputs.
2. **Why?** Which drivers (patient experience, hospital profile, community health) go with
   higher penalties.
3. **Who is at risk next?** A model that ranks hospitals by expected penalty, tested on a year
   it never saw.

## Headline findings

- **The penalty formula is reproduced exactly.** All 21,263 hospital-years from FY2020 to FY2026
  match CMS's published payment reduction within 0.01 percentage points. FY2026: 2,304 of 2,945
  hospitals penalized (78%), 15 at the 3% cap.
- **Discharge planning goes with fewer readmissions, every year.** Hospitals in the lowest
  quarter of "care transition" survey scores average a heart-failure excess readmission ratio
  of 1.020-1.032; the top quarter 0.979-0.985, in each year from FY2020 to FY2026
  (association, not causation).
- **Poverty barely moves the penalty** (rank correlation -0.03), because CMS compares each
  hospital only with peers serving a similar share of low-income patients.
- **The risk model finds twice as many top-quarter penalties as chance.** LightGBM reaches an
  AUC of 0.745 on FY2026; half of the hospitals it flags really land in the top quarter. A
  random train/test split would have reported 0.776, because neighbouring years share patients.
- **The AI assistant is right 83% of the time on 42 test questions, and shows its work.** A
  local model writes a query plan; the numbers come from a governed semantic layer, never from
  the model. Wrong metric choice is its most common error, and it is reported, not hidden.
- **The dashboard checks itself.** Every Power BI DAX measure is compared with the semantic
  layer for every year: 0 mismatches in 136.

## See it

**Ask the data in plain English** (`hri app`, local model, nothing leaves the computer;
the wait is shortened in the recording, the real time is shown under the answer):

![The AI assistant answering a question](docs/images/agent_demo.gif)

Under each answer: the metric's definition, the plan the model wrote, and the SQL that ran
([full view](docs/images/agent_how_answered.png)).

**Power BI dashboard** (five pages, [how they were built](docs/powerbi_guide.md)):

| Penalties: who, how much, where | Conditions: which ones drive penalties |
|---|---|
| ![Penalty overview](docs/images/dashboard_penalties.png) | ![Conditions](docs/images/dashboard_conditions.png) |
| **Hospital detail** (drill-through): every result vs its peer median, and what moved the model | **Model risk**: predicted vs actual penalty, and the flagged hospitals |
| ![Hospital detail](docs/images/dashboard_hospital_detail.png) | ![Model risk](docs/images/dashboard_model_risk.png) |

The fifth page, [Checks](docs/images/dashboard_checks.png), compares every DAX measure with the semantic
layer for every year (0 mismatches).

## Architecture

```
CMS · CDC · Census ──► Python ingestion ──► raw Parquet ──► dbt + DuckDB: staging ► star schema
(11 public sources)    (checked, versioned)                 (211 data tests)
                                                                     │
          ┌──────────────────────────┬───────────────────────────────┼──────────────────────┐
          ▼                          ▼                               ▼                      ▼
  Penalty-risk model        Semantic layer (dbt MetricFlow)   Parquet export ──► Power BI dashboard
  ridge · EBM · LightGBM    17 metrics, one definition each                      (5 pages, DAX
  + SHAP drivers                     │                                            checked vs layer)
                                     ▼
                     AI assistant: local LLM (Ollama) writes a plan,
                     code checks it, MetricFlow writes the SQL
                     ► CLI (hri ask) and web page (Streamlit)

GitHub Actions: lint + tests on every push; a full rebuild from the sources twice a week
```

| Layer | Tools |
|---|---|
| Ingestion and warehouse | Python 3.12, DuckDB, dbt (211 tests), Parquet |
| Analysis | marimo notebooks, pandas |
| Model | scikit-learn, LightGBM, Explainable Boosting Machine, SHAP |
| AI assistant | Ollama (`granite4.1:3b`, local), dbt MetricFlow, Streamlit, a 42-question evaluation |
| Dashboard | Power BI Desktop (PBIP project in git, TMDL model, DAX) |
| Engineering | pytest (84 tests), ruff, GitHub Actions (CI and scheduled refresh) |

## How it was built, step by step

The project was built in public in ten steps; each important decision is committed separately
and explained in the [decision log](docs/decisions.md). The rest of this page follows that
order: the data, what it shows, the model, the assistant and the dashboard, then how to run it.

## Data (all public, no patient-level data)

| Source | Grain (one row =) | Role in the project |
|---|---|---|
| [CMS Hospital Readmissions Reduction Program](https://data.cms.gov/provider-data/dataset/9n3s-kdb3) | hospital × condition | **Target**: Excess Readmission Ratio (ERR) |
| [CMS HRRP Supplemental Data Files](https://www.cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps/archived-supplemental-data-files) (FY 2020–2026) | hospital × fiscal year | Peer group, peer-group median ERRs, penalty indicators, actual payment reduction |
| [CMS Patient Survey (HCAHPS) – Hospital](https://data.cms.gov/provider-data/dataset/dgck-syfz) | hospital × survey answer | Drivers: discharge information, communication scores |
| [CMS Hospital General Information](https://data.cms.gov/provider-data/dataset/xubh-q36u) | hospital | Hospital profile: type, ownership, county, star rating |
| [CDC PLACES – County Data](https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-County-Data-20/swc5-untb) | county × health measure | Community context: chronic disease, insurance, transportation |
| [Census ZCTA–county relationship files](https://www.census.gov/geographies/reference-files/time-series/geo/relationship-files.html) (2020, plus Connecticut 2022) | ZIP area × county | Links each hospital's ZIP code to the county code PLACES uses ([why](docs/decisions.md#d-022--link-hospitals-to-counties-by-zip-code-checked-against-the-county-name--accepted-step-5)) |
| [CMS hospital data archive](https://data.cms.gov/provider-data/archived-data/hospitals) (quarterly snapshots since 2019) | snapshot × the rows above | Past releases of HRRP, the patient survey and hospital profiles, to line up time periods ([why](docs/decisions.md#d-023--historical-releases-from-the-cms-archive-matched-by-period--accepted-step-6)) |

Not used: Medicare payment amounts, so penalties are shown as a percentage of base payments,
not in dollars.

## What the data shows

From the data exploration notebook
([read it with results](https://saikrishna0107.github.io/Healthcare-readmission-intelligence/notebooks/01_data_exploration.html)
· [source](notebooks/01_data_exploration.py)):

- **Small differences decide penalties.** Half of all hospital-condition scores fall between an
  Excess Readmission Ratio of 0.96 and 1.04.
- **Penalties are common.** 77% of HRRP hospitals are above 1.0 on at least one condition.
  CMS judges each hospital against the median of its peer group (hospitals with a similar
  share of low-income patients), not against 1.0.
- **Missing is not zero.** 36% of scores are missing, mostly because a hospital had too few
  cases. Treating them as zero would make small hospitals look perfect.
- **A data-leakage trap.** The current patient survey was collected *after* the readmission
  period it would explain, so archived survey releases are needed to line the periods up.
- **A first driver.** Hospitals with the best discharge-information scores average a
  heart-failure ratio of 0.98; those with the lowest average 1.02 (association, not causation).

![Discharge information vs heart-failure readmissions](images/04_discharge_info_vs_hf_err.png)

From the cleaned, tested data ([D-021](docs/decisions.md#d-021--data-tests-every-staging-rule-is-tested-known-gaps-warn--accepted-step-4)):

- **The penalty formula is reproduced exactly, every year.** Recomputing each hospital's payment
  reduction from CMS's published inputs matches all 21,263 hospital-years from FY 2020 to FY 2026
  within 0.01 percentage points. In FY 2026, 2,304 hospitals (78%) are penalized; 15 hit the 3% cap.
- **Penalties shrank after FY 2022 and stayed lower.** The average cut fell from 0.53% of
  Medicare base payments (FY 2022) to 0.32% (FY 2023), when CMS left pneumonia out because of
  COVID-19, and has stayed between 0.32% and 0.34% since; the share penalized went from 82% to
  75-79%. Why it stayed low is a question for the time-aligned data in step 6c
  ([D-023](docs/decisions.md#d-023--historical-releases-from-the-cms-archive-matched-by-period--accepted-step-6)).
- **Being above the median is not enough.** A condition counts toward the penalty only with at
  least 25 eligible discharges; 1,547 hospital-condition pairs are above their peer median but
  too small to be penalized.
- **Every HRRP hospital with a profile has a county.** Linking by ZIP code, checked against the
  county name, reaches all 3,035 HRRP hospitals that have a hospital profile (20 have none, so
  no ZIP code), up from 95.9% by name alone. Names
  alone also matched 18 hospitals to *two* counties (Baltimore, St. Louis and Fairfax are each
  both a county and an independent city), which would have duplicated them in any analysis
  ([D-022](docs/decisions.md#d-022--link-hospitals-to-counties-by-zip-code-checked-against-the-county-name--accepted-step-5)).
- **Community context matters, at first sight.** Hospitals in the quarter of counties where most
  adults lack reliable transportation average a heart-failure ERR of 1.021; in the quarter where
  fewest do, 0.986 (association, not causation; 1,880 hospitals with that measure).
- **A driver that holds year after year, without leakage.** With each year's survey taken from
  a window that ends before its readmission period does
  ([D-008](docs/decisions.md#d-008--align-time-periods-to-prevent-data-leakage--accepted-implemented-at-step-6)),
  hospitals in the lowest quarter of "care transition" scores (were the patient's needs
  considered when planning discharge) average a heart-failure ERR of 1.020 - 1.032, the top
  quarter 0.979 - 0.985, in every fiscal year from FY 2020 to FY 2026 (correlation about -0.25
  each year; association, not causation).
- **Community data has gaps.** Kentucky and Pennsylvania have no 2023 chronic disease estimates
  in the current PLACES release (190 HRRP hospitals), and social needs measures cover 2,299 of
  3,144 counties. They stay NULL, flagged, never filled in
  ([D-007](docs/decisions.md#d-007--star-schema-for-the-marts--accepted-step-5)).

From the modeling table, before any model is trained
([read it with results](https://saikrishna0107.github.io/Healthcare-readmission-intelligence/notebooks/02_modeling_data.html)
· [source](notebooks/02_modeling_data.py)):

- **The model predicts each hospital's penalty**, one row per hospital and fiscal year (21,263
  rows), and is judged on finding the top quarter of penalties in a year: 75-83% of hospitals are
  penalized every year, so "penalized or not" is a weak question
  ([D-002](docs/decisions.md#d-002--target-the-hospitals-hrrp-penalty-built-on-the-excess-readmission-ratio--accepted-revised-at-step-7)).
- **Neighbouring years share patients.** Each penalty uses three years of patients and the
  window slides by one year, so a hospital's ratio correlates at 0.86 with the next year's but
  0.56 three years later. A random split would test the model partly on what it learned. The
  model trains on FY 2020-2023 and is tested on FY 2026, whose period starts the day after
  FY 2023's ends; a dbt test enforces it
  ([D-024](docs/decisions.md#d-024--validation-by-time-without-shared-patients-and-a-leakage-review-for-every-feature--accepted-step-7)).
- **Every column has a role and every feature a leakage review**, in the dbt YAML. A dbt
  contract and a pytest make sure nothing enters the table unreviewed. The CMS star rating is
  kept out: it includes readmissions, so it would leak the answer.
- **Small hospitals are rarely penalized**, by construction: CMS shrinks their ratios toward
  1.0, so about half are penalized (82-91% of the rest) and under 8% reach the top quarter.
- **Poverty barely moves the penalty (rank correlation -0.03)**, because CMS compares each
  hospital only with peers serving a similar share of low-income patients. Patient-experience
  scores do (-0.14 to -0.20), and for-profit hospitals average the largest cuts (0.63% vs 0.50%).

![Correlation by years apart](images/06_overlap_by_lag.png)

## Model results (step 7)

Trained on FY 2020-2023, scored once on FY 2026 (2,945 hospitals), which shares no patients
with the training years. The model was chosen by cross-validation on the training years, before
looking at the test year. AUC = how well the model finds the hospitals in the top quarter of
penalties (0.5 = guessing); brackets are 95% bootstrap intervals
([read it with results](https://saikrishna0107.github.io/Healthcare-readmission-intelligence/notebooks/03_model_results.html)
· [source](notebooks/03_model_results.py)
· [model card](docs/model_card.md)
· [decision](docs/decisions.md#d-009--compare-three-models-validate-on-a-later-year--accepted-step-7)
· [all numbers](reports/model/metrics.json)).

| Model | AUC top quarter | Rank correlation |
|---|---|---|
| Everyone gets the training average | 0.500 | - |
| The hospital's own penalty 3 years earlier | 0.697 [0.67-0.72] | 0.40 |
| Ridge regression on drivers (survey, volume, ownership, county, patient mix) | 0.715 [0.69-0.74] | 0.46 |
| Explainable Boosting Machine (EBM) on drivers | 0.724 [0.70-0.74] | 0.42 |
| **LightGBM on drivers (chosen)** | **0.745** [0.73-0.76] | **0.50** |

- **LightGBM beats ridge by 0.030 AUC** (paired interval +0.014 to +0.046) and the hospital's own
  history by 0.048. Of the quarter of hospitals it flags, half really land in the top quarter of
  penalties (a random pick: a quarter); their average cut is 0.60% against 0.26% for the rest.
- **A leaky split flatters flexible models.** Trained on a random split, LightGBM would report
  0.776 and EBM 0.774 instead of 0.745 and 0.724; ridge barely moves. "Last year's penalty" would
  score 0.90, because its period shares two thirds of the patients with the year it scores.
- **Volume and county conditions drive the predictions**, then patient-experience scores, in
  both LightGBM (SHAP) and EBM, summed by feature family. Association, not cause.
- **Prior results help ridge (+0.045 AUC) but not LightGBM**: penalties were halved from FY 2023,
  and the trees learned the old scale. Cross-validation could not see it; the test year did
  ([model card](docs/model_card.md#limits-and-known-issues)).

![Model comparison](images/09_model_comparison.png)

## Asking the data: one definition per metric (step 8)

The same question can have several honest answers. "Average HRRP penalty in FY 2026" is
**0.344%** over all hospitals in the payment file, or **0.440%** over the penalized ones only.
Before an LLM answers questions, every metric is defined once in a **semantic layer**
([dbt MetricFlow](https://docs.getdbt.com/docs/build/about-metricflow)), and the agent may only
choose from it ([why](docs/decisions.md#d-025--semantic-layer-dbt-metricflow-read-only-with-reconciled-metrics--accepted-step-8)):

- **17 approved metrics** (penalties, readmission ratios, patient survey), each with a definition
  that says what is counted. MetricFlow writes the SQL, including the joins.
- **Read-only by construction**, structured filters only, at most 500 rows per answer.
- **Every metric reconciled** with hand-written SQL in a test; deliberately breaking a
  definition makes it fail.
- Left out on purpose: an "observed readmission rate", because CMS hides counts below 11 and the
  rate would silently drop small hospitals.

```
$ hri sl query share_penalized hospitals_in_payment_file --by hospital__ownership --where fiscal_year=FY2026 --order=-share_penalized
                        hospital__ownership  share_penalized  hospitals_in_payment_file
               Voluntary non-profit - Other         0.838428                        229
             Voluntary non-profit - Private         0.810754                       1432
...
share_penalized: Penalized hospitals / hospitals in the payment file, as a fraction (0.78 = 78%).
```

### Asking in plain English (step 8b)

`hri ask` sends the question to a **local** model ([Ollama](https://ollama.com), IBM
`granite4.1:3b`, 2.1 GB, runs on the CPU), so no data leaves the machine and no key is needed
([why](docs/decisions.md#d-010--llm-agent-through-a-semantic-layer-with-an-evaluation-set--accepted-step-8)).
The model writes a **query plan**, not SQL and not the answer:

1. **Plan.** The model returns JSON (metrics, breakdowns, filters, sort, limit, or a decline).
   The JSON schema lists the approved names, so Ollama can only produce those.
2. **Check and fix values in code.** For example `Maryland` becomes `MD` and `johns hopkins
   hospital` becomes `JOHNS HOPKINS HOSPITAL, THE`. Every change is printed as a note.
3. **One repair.** If the plan cannot run, the error goes back to the model once.
4. **Run** through the semantic layer, read-only.
5. **Answer written by code** from the result table. The numbers never pass through the model.

Rules in code, not in the prompt:

- no year means the latest one
- a range of years gets one row per year, never one total
- "A vs B" becomes a side-by-side comparison
- a hospital name shared across states is flagged

Questions about patients, causes ("why"), predictions or advice are declined.

```
$ hri ask "Which 5 states had the highest share of hospitals penalized?"
Share of hospitals penalized (fiscal year = FY2026):

state Share of hospitals penalized
   FL                        92.8%
   NH                        92.3%
   NJ                        91.8%
   HI                        90.9%
   NV                        90.0%
  Note: No year given: used FY2026, the latest.
```

On this laptop (i7-1165G7, no graphics card) a question takes **8-18 seconds** once the model is
loaded. The first question after a start takes about a minute, while the model loads and reads
the 1,800-token catalog.

### How often is it right? (step 8c)

The agent is scored on **42 questions** in [evals/questions.yaml](evals/questions.yaml), written
apart from the questions used to tune it:
- **34 have gold answers** from SQL written by hand on the tables, without MetricFlow. An
  answer counts as correct only if the metric, the breakdown, every row and every value match.
- **8 should be declined:** patients, causes, forecasts, advice, and data the project doesn't
  have.

Turning parts of the design off shows what each part adds. The model is the same in every run
(`granite4.1:3b`).

| Variant | Correct | Answerable | Declined correctly | Median time |
|---|---|---|---|---|
| **Full agent** | **83%** (35/42) | 29/34 | 6/8 | 13.6 s |
| Without the prompt examples | 67% (28/42) | 21/34 | 7/8 | 13.1 s |
| Without the code rules | 69% (29/42) | 23/34 | 6/8 | 13.7 s |
| Correct plans, no model (checks the gold answers) | 100% | 34/34 | 8/8 | - |

What the errors show:
- **Picking the metric is the weak spot.** 4 of the full agent's 7 errors are a wrong metric.
  For "share of hospitals penalized by ownership" it chose the hospitals at the 3% cap, and for
  "most penalized hospitals" it gave a share where a count was asked. Every single-number
  question was right (8/8).
- **The examples matter most for top-N questions.** Without them the model scored 0/5 on those.
- **The code rules matter most for comparisons and names.** Without them it scored 0/3 on
  "A vs B" questions and failed both hospital-name questions.
- **The repair round never helped.** It ran 7 times across the variants and saved no answer.
  5 times it turned a failure into a confident answer to a different question.
  - "Share penalized in FY2028?" first asked for FY2028, which doesn't exist. After the
    error, the model asked for FY2026 instead and answered a different question.
  - "Cook County" was changed into all of Illinois in the same way.
- **The reference run found a real bug before any model was scored.** A list of 51 states had
  been cut to 50, because the model's default limit applied to every answer. That limit now
  applies only to top-N questions.

These errors are reported, not fixed against this question set. Fixing them here would make the
score measure the tuning, not the agent; the fixes and a new question set are follow-ups in
[D-010](docs/decisions.md#d-010--llm-agent-through-a-semantic-layer-with-an-evaluation-set--accepted-step-8).
Every model reply is saved in [reports/agent](reports/agent/), and a test replays them to check the
published scores without the model.

## Power BI dashboard (step 9)

Five pages, built in Power BI Desktop from [a written guide](docs/powerbi_guide.md):

| Page | Question it answers |
|---|---|
| Penalty overview | How many hospitals are penalized, by how much, and where? FY2026: 78.2% of 2,945 hospitals, 0.44% average reduction, 15 at the 3% cap |
| Conditions | Which conditions drive penalties? Pneumonia and heart failure (1,322 and 1,292 penalty-counting results in FY2026), bypass surgery least (438) |
| Hospital detail | Drill-through from any hospital: its penalty by year, every condition result against the peer-group median, and what moved the model's prediction |
| Model risk | The FY2026 risk model: 737 hospitals flagged, 50.1% of them really in the top quarter (random: 25%) |
| Checks | Every DAX measure against MetricFlow, every year: 0 mismatches in 136 |

The dashboard reads a **Parquet copy of the star schema**: `hri export powerbi` writes
`data/powerbi/`. Power BI's built-in Parquet connector reads it, so no database driver is
needed ([why](docs/decisions.md#d-011--power-bi-dashboard-streamlit-for-the-agent--accepted-step-9)).

Besides the five marts, the export holds:
- `model_risk`: the FY2026 penalty-risk prediction for every hospital, with its rank and
  whether it is in the flagged top quarter
- `model_drivers`: why the model predicts that number, as each hospital's SHAP contribution
  per feature family (survey, volume, county, ...); a test checks that they add up to the
  prediction
- `metric_checks`: every semantic-layer metric per year, as MetricFlow computes it, so the
  report can show that its DAX measures give the same numbers

The Power BI project is in [`powerbi/`](powerbi/) (PBIP format: the model and the pages are text
files, so they can be reviewed in git). `hri powerbi init` generates its semantic model: the 8
tables, their relationships and one DAX measure per semantic-layer metric. Its **Checks** page
compares every measure with MetricFlow for every fiscal year: **0 mismatches in 136
metric-year pairs**.

Tests read the saved project files: one measure per metric, the drill-through bound to the
hospital ID, and trend visuals that ignore the year slicer.

To open it: run `hri export powerbi`, open `powerbi/HRI.pbip` in Power BI Desktop, and if your
copy is not in `D:\healthcare-readmission-intelligence`, set the `DataFolder` parameter
(Transform data > Edit parameters) to your `data\powerbi\` folder. Then click Refresh.
(`hri powerbi init` only creates the model in a new project; it would overwrite columns added
in Desktop, such as `condition_name`.)

### Asking questions in the browser (step 9d)

Power BI can't host a chat, so the agent also has a small web page: `hri app` opens it at
http://localhost:8501. It is the same agent as `hri ask` (local model, nothing leaves the
computer), with more to check each answer by:
- a table, and a chart when the answer has one breakdown (a line over years, bars otherwise)
- under each answer: the metric's definition, the plan the model wrote and the SQL that ran
- in the sidebar: the agent's score on the 42 test questions (83.3%) and example questions it
  answered correctly in that test, including one it must decline

Running the page against the real model found a bug in `hri ask` and in the test set's own
answer key: one hospital in the payment file (420117) has no CMS profile and so no state, and
"the 3 states with the lowest share penalized" ranked that blank first, at 0%. Rankings now
leave out rows without a value for the breakdown and say so in a note; the gold SQL was fixed
the same way. The published score is unchanged (the model and the key were wrong together).

Tests run the page headless with a scripted model (`tests/test_app.py`), so they need no Ollama.

## Roadmap

- [x] 1. Project skeleton, README and decision log
- [x] 2. Data exploration: what each dataset contains and its traps
- [x] 3. Ingestion from the CMS and CDC APIs
- [x] 4. Cleaning (dbt staging models), missing-value reasons and 80 data tests
- [x] 5. Hospital-to-county join with a match-rate test, first star-schema tables
- [x] 6. Archived data to align time periods (prevents data leakage)
- [x] 7. Validation design, baselines and a three-model comparison (ridge, LightGBM, EBM) explained with SHAP
- [x] 8. LLM question-answering agent through a semantic layer, with an evaluation set
- [x] 9. Power BI dashboard, and a web page for the agent
- [x] 10. CI and scheduled data refresh

## Running it yourself

Requires Python 3.12. From the project folder:

```bash
python -m venv .venv
.venv/Scripts/pip install -c constraints.txt -e ".[dev]"    # macOS/Linux: .venv/bin/pip
```

This installs the project's own package (`src/hri`) plus the development tools (pytest, ruff).

### Pipeline commands

```bash
.venv/Scripts/hri ingest                 # download new releases of every source (skips stored ones)
.venv/Scripts/hri ingest --only hrrp     # just one source
.venv/Scripts/hri status                 # what is stored, which release, how many rows
.venv/Scripts/hri dbt build              # clean the data into data/hri.duckdb and run its 211 checks
.venv/Scripts/hri model train            # train and score the penalty models (about 20 minutes)
.venv/Scripts/hri sl list                  # the approved metrics of the semantic layer
.venv/Scripts/hri sl query share_penalized --by hospital__state --where fiscal_year=FY2026 --order=-share_penalized --limit 10
.venv/Scripts/hri ask "How many hospitals were penalized each year?"   # needs Ollama + granite4.1:3b
.venv/Scripts/hri app                    # the agent as a web page, http://localhost:8501 (needs Ollama)
.venv/Scripts/hri export powerbi         # Parquet files for the Power BI dashboard (data/powerbi)
.venv/Scripts/hri eval                   # score the agent on 42 questions, 3 variants (about 30 minutes)
.venv/Scripts/hri eval --replay          # rescore the saved replies, no model needed
.venv/Scripts/python -m pytest           # run the tests (no internet needed)
```

`hri dbt` passes its arguments to [dbt](https://docs.getdbt.com/) and runs it from the
[dbt/](dbt/) folder, for example `hri dbt debug` (check the setup) or
`hri dbt docs generate` then `hri dbt docs serve` (browse every table and the lineage graph).
dbt reads the raw Parquet files in place through DuckDB
([why](docs/decisions.md#d-019--dbt-reads-the-raw-parquet-files-as-sources-all-releases-at-once--accepted-step-4)).

The cleaned tables live in `data/hri.duckdb`, in the schemas `staging`, `intermediate`, `marts`, `ml` and `semantic`
([conventions](docs/decisions.md#d-020--staging-conventions-strict-conversion-tables-one-naming-scheme--accepted-step-4)).
Query them from Python or any DuckDB client:

```python
import duckdb
con = duckdb.connect("data/hri.duckdb", read_only=True)
con.sql("select score_status, count(*) from staging.stg_cms__hrrp group by 1").show()
con.sql("select state, count(*), avg(diabetes_pct) from marts.dim_county group by 1").show()
con.sql("select fiscal_year, avg(payment_reduction_pct) from marts.fct_hospital_year group by 1 order by 1").show()
con.sql("select split, count(*), avg(is_top_quarter_penalty::int) from ml.ml_penalty_features group by 1").show()
```

The first `hri ingest` also downloads every archived CMS snapshot since 2019 (about 500 MB,
a few minutes); later runs only fetch snapshots published since.
Sources are listed in [config/sources.yaml](config/sources.yaml). Each release is stored untouched
as `data/raw/<source>/<release>.parquet`, with a download log in `data/raw/manifest.json`
([why](docs/decisions.md#d-018--raw-layer-untouched-text-one-parquet-file-per-release--accepted-step-3)).

Notebooks use [marimo](https://marimo.io) and are plain `.py` files:

```bash
.venv/Scripts/marimo edit notebooks/01_data_exploration.py     # open as an interactive notebook
.venv/Scripts/python notebooks/01_data_exploration.py          # or run it as a script
```

Notebook 01 runs `hri ingest` for the sources it needs, so the first run downloads the data
(about 110 MB) and later runs reuse it. Notebook 02 reads the warehouse, so run `hri ingest` and
`hri dbt build` first; notebook 03 also needs `hri model train`.
After changing a notebook, refresh its published page:

```bash
.venv/Scripts/marimo export html notebooks/01_data_exploration.py -o docs/notebooks/01_data_exploration.html
```

## Following the progress

- **Commit history**: one commit per step, each message says what was decided and why.
- **[docs/decisions.md](docs/decisions.md)**: every major decision with its reasoning and the
  alternatives that were considered.
