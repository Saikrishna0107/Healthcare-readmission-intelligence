# Decision log

Every major decision in this project, with the reasoning behind it and the alternatives that
were considered. **Accepted** decisions are in effect. **Proposed** decisions are the current
plan and will be confirmed (or changed, with a note explaining why) when the project reaches
that step.

---

## D-001 · Real public data only · Accepted

**Context.** Healthcare analytics roles work with claims, quality and patient-experience data.
A portfolio project needs data that is realistic but shareable.

**Decision.** Use real public data from CMS (Provider Data Catalog) and the CDC (PLACES).

**Why.**
- It is the same data CMS uses to decide real Medicare payments, so the findings mean something.
- It is aggregated at hospital or county level: no protected health information (PHI), so
  there are no HIPAA concerns and the data can be shared freely.
- It is refreshed on a schedule, which makes an automated pipeline genuinely useful.

**Alternatives considered.**
- *Synthea (synthetic patients)*: realistic structure, but not real, so findings can't be trusted.
- *MIMIC-IV (real ICU records)*: real patient-level data, but it needs credentialed access and
  can't be published. It may be added later as an optional extension.
- *Kaggle readmission datasets*: old, static and heavily reused in other portfolios.

---

## D-002 · Target: the hospital's HRRP penalty, built on the Excess Readmission Ratio · Accepted (revised at step 7)

**Context.** We need one clear outcome to predict and explain.

**Decision (step 1).** The target is the **Excess Readmission Ratio (ERR)** from HRRP, at the
grain of hospital × condition. Revised at step 7: the model predicts the penalty that CMS
computes from the ERRs, per hospital and fiscal year (see the end of this entry). ERR = predicted ÷ expected readmission rate; above 1.0 means worse than
expected.

**Why.**
- ERR is what drives the actual payment penalty, so it ties directly to money (the penalty
  compares ERR with a peer-group median, see D-014).
- CMS already adjusts it for how sick each hospital's patients are, so hospitals can be compared
  fairly.
- HRRP only applies to acute care hospitals (critical access hospitals are exempt), so the
  scope is naturally limited to about 3,000 hospitals.

**Resolved at step 7: the model predicts the hospital's penalty.** The question left open here
was whether to predict ERR as a number or "ERR above 1.0" as yes/no. Exploring the time-aligned
data (notebook 02) changed the question:
- *ERR above 1.0 (or above the peer median) is a poor yes/no target:* it is true for about half
  of hospitals by construction, whatever their quality.
- *ERR per condition is noisy and barely predictable from hospital-level drivers:* a linear
  model explained 2-4% of its variance. The drivers (survey, ownership, county, patient mix) are
  measured per hospital, not per condition.
- *The penalty is where the money is and what a manager asks about.* It combines all
  conditions, weighted by patients and payments, into one number per hospital and year.

So the step 7 model works at the grain **hospital × fiscal year** and predicts
`payment_reduction_pct` (0-3%). It is judged on ranking: AUC for "top quarter of penalties in
that year" and rank correlation, both within one year (D-024). "Penalized or not" is reported
too, but 75-83% of hospitals are penalized every year, so it is a weak question.
ERR stays the target of the descriptive work (marts, dashboard) and of the prior-results
feature. Alternatives: predicting ERR per condition (rejected for the noise above); predicting
"penalized" yes/no (rejected: a model saying "yes" to everyone is right 4 times in 5).

---

## D-003 · Missing values are reasons, not zeros · Accepted

**Context.** About 36% of HRRP rows have no ERR. CMS explains each gap with a footnote code
(1 = too few cases, 5 = results not available, 7 = no cases met the criteria). Many hospitals
also show "Not Available" for their star rating.

**Decision.** Keep missing values as missing (NULL), store the footnote reason next to them,
and never fill them with zero.

**Why.** A zero ERR would mean "no readmissions at all", which is the best possible score. Filling
gaps with zeros would make small hospitals look excellent and would badly distort the model.

---

## D-004 · Separate repository · Accepted

**Decision.** This project has its own repository instead of living inside an earlier project's
repository.

**Why.** Each portfolio project should stand on its own: its own README, its own history and a
name that says what it is. A reviewer should not have to dig through unrelated work.

---

## D-005 · DuckDB as the warehouse · Accepted (step 4)

**Decision.** Store and query the data in DuckDB, a single-file analytical database.

**Why.**
- The data is a few GB at most. DuckDB handles that on a laptop, fast, at no cost.
- Anyone can clone the repo and rebuild everything with one command. No server, no cloud account.
- It reads Parquet files directly.

**Alternatives considered.**
- *Postgres*: built for transactional apps; more setup and no advantage for analytics here.
- *Snowflake / Databricks*: what many employers use, but free tiers expire and a reviewer
  couldn't run the project. Because the transformations are written in dbt, moving to either
  later is mostly a configuration change.

**Implemented.** The database is one file, `data/hri.duckdb` (gitignored, rebuilt by dbt).
Raw Parquet files are not copied into it; DuckDB reads them in place.

---

## D-006 · dbt for transformations · Accepted (step 4)

**Decision.** Write all cleaning and modeling as dbt models (SQL files) on top of DuckDB.

**Why.** dbt is the industry standard for analytics engineering. It adds automated data tests,
documentation and a lineage graph showing how every table was built, which is what makes a
pipeline production-ready rather than a pile of scripts.

**Alternatives considered.** Plain SQL scripts or pandas: faster to start, but no tests, no
lineage and harder to maintain.

**Implemented.** dbt-core with the `dbt-duckdb` adapter, in the `dbt/` folder. See D-019 for how
it is wired to the raw layer.

---

## D-007 · Star schema for the marts · Accepted (step 5)

**Decision.** Model the cleaned data as facts (readmissions, survey scores, community health)
and dimensions (hospital, condition, county). Step 5 builds the first two dimensions in the
`marts` schema: `dim_county` and `dim_hospital`. Step 6c adds `dim_fiscal_year` and the facts
`fct_readmissions` (hospital × condition × fiscal year) and `fct_hospital_year` (hospital ×
fiscal year), once the time periods are lined up (D-008).

**Why.** Power BI performs best on a star schema, the LLM agent writes more accurate SQL against
clean, well-named tables, and hospital BI job descriptions ask for dimensional modeling.

**Choices made while building them.**
- *County measures as columns, not rows.* PLACES arrives long (one row per county × measure).
  `dim_county` pivots 17 chosen measures into named columns (`diabetes_pct`,
  `lack_transportation_pct`, ...). A column name is self-explaining for a dashboard user and for
  the LLM agent; the long form stays available in staging for anything else. A test checks the
  pivot loses and invents no values.
- *Age-adjusted, not crude, percentages.* Age-adjusted values compare counties fairly; crude
  values would make counties with older residents look sicker. HRRP's ERR is already
  risk-adjusted for patient age, so the community context should be too.
- *Missing stays missing.* Kentucky and Pennsylvania have no 2023 survey data in this PLACES
  release (190 HRRP hospitals), and the social needs measures exist for 2,299 of 3,144 counties.
  These are NULL with `has_chronic_measures` / `has_social_measures` flags, never filled in.
- *Every hospital any source mentions is in `dim_hospital`.* The key set is the union of the
  hospital profile, HRRP and the penalty file. 20 HRRP hospitals have no profile row; building
  the dimension from the profile alone would make their readmissions vanish from every join.
  A test checks every source's hospitals reach the dimension.

**Alternative considered.** One wide table: simpler, but repeats data and makes each metric
harder to define in one place.

---

## D-008 · Align time periods to prevent data leakage · Accepted (implemented at step 6)

**Context.** The current HRRP file covers discharges from **July 2021 to June 2024**, but the
current HCAHPS survey covers **October 2024 to September 2025**, after those readmissions
happened.

**Decision.** Use CMS's archived releases so each hospital's drivers come from the same period
as (or before) the readmissions they are used to explain.

**Why.** Using information from after the outcome is **data leakage**: the model would look good
in testing and fail in real use. Several archived years also make time-based validation
possible (see D-009).

**How it is implemented (step 6c).** `dim_fiscal_year` holds three clocks per year: the fiscal
year of the penalty, the readmission period it is based on (starts July 1 five calendar years
earlier), and the survey window used to explain it: **the latest window that ends on or before
the readmission period ends.** The facts take survey scores only from that window.

| Fiscal year | Readmission period | Survey window | Note |
|---|---|---|---|
| FY 2019 | Jul 2014 - Jun 2017 | none | archive starts with Apr 2017 - Mar 2018 |
| FY 2020 | Jul 2015 - Jun 2018 | Jul 2017 - Jun 2018 | |
| FY 2021 | Jul 2016 - Jun 2019 | Jul 2018 - Jun 2019 | |
| FY 2022 | Jul 2017 - Dec 1, 2019 | Jul 2018 - Jun 2019 | period cut short for COVID-19; same window as FY 2021 |
| FY 2023 | Jul 2018 - Jun 2021 | Jul 2020 - Mar 2021 | 9-month window (COVID-19) |
| FY 2024 | Jul 2019 - Jun 2022 | Jul 2021 - Jun 2022 | |
| FY 2025 | Jul 2020 - Jun 2023 | Jul 2022 - Jun 2023 | |
| FY 2026 | Jul 2021 - Jun 2024 | Jul 2023 - Jun 2024 | |

*Evidence the mapping is right:* the public ratio and the ratio in that year's penalty file
agree for all 85,780 hospital-condition-years both publish (one differs by 0.0001, rounding).
Shifted by one year, the same test fails on 87,426 rows.

*Choices.*
- *Window ends by the period end, not "overlaps the period".* Stricter, and the same rule works
  for every year. Cost: FY 2022 uses a window ending 5 months before its period ends.
- *FY 2022 ends 2019-12-01, as published.* CMS ended the period 30 days early so no 2020
  follow-up claims count; it is not a typo, so it is not corrected.
- *Hospital profile at the time:* type, ownership and emergency services come from the first
  archive snapshot after the period (2019-03-04 for FY 2019 - FY 2021, before the archive
  starts). These are structural and rarely change; the star rating is never used, because it
  contains the readmission measures.

*Tests:* the window rule on the dimension, the same rule on the fact table, the ratio match,
the penalty recomputed from the facts for all hospital-years, survey coverage of at least 99%
per year (99.8% - 100% today).

*Known limit:* community health (CDC PLACES) is one current release, mostly 2022-2023 survey
data. For early fiscal years it describes counties after the readmissions happened. County
health changes slowly, but step 7 should check whether results hold when trained on later
years only.

---

## D-009 · Compare three models, validate on a later year · Accepted (step 7)

**Decision.** Train and compare:
1. **Linear / logistic regression**: the baseline. If a complex model can't beat it, keep the simple one.
2. **Gradient boosting (LightGBM or XGBoost)**: usually the most accurate on tabular data.
3. **Explainable Boosting Machine (EBM)**: close to boosting accuracy, with built-in
   per-feature explanations.

Train on earlier years and test on the most recent year. If the scores are close, choose the
simpler or more explainable model; if boosting clearly wins, explain it with SHAP.

**Why.** Healthcare leaders act on risk scores they can understand. Comparing models shows
judgment; using one popular algorithm only shows familiarity with a tool.

**Alternative considered.** Neural networks: overkill for about 3,000 hospitals, prone to
overfitting and hard to explain.

**Progress (step 7b): baselines and the linear model.** Code in `src/hri/model/`, run with
`hri model train`; results in `reports/model/metrics.json`. The evaluation follows D-024: train
FY 2020-2023, tune with 5-fold cross-validation grouped by hospital, score FY 2026 once, 95%
bootstrap intervals over hospitals. The linear model is **ridge regression** (least squares
that shrinks coefficients), not plain least squares: the ten survey scores are strongly
correlated with each other, and unshrunk they get large weights of opposite sign. Missing values
are filled with the training median plus a "was missing" flag; ownership is one-hot encoded.

| Model (FY 2026 test) | AUC top quarter | Spearman |
|---|---|---|
| Training average for everyone | 0.500 | - |
| Own penalty 3 years earlier (no shared patients) | 0.697 [0.67-0.72] | 0.404 |
| Ridge on the drivers | **0.715** [0.69-0.74] | **0.463** |
| Ridge on the drivers + results 3 years earlier | **0.761** [0.74-0.78] | 0.535 |
| *Reference: own penalty 1 year earlier (shares 2/3 of patients)* | *0.898* | *0.766* |

What it says:
- **The drivers carry real signal**, well above guessing, and in the range expected before
  training (D-024).
- **Against the hospital's own history from 3 years earlier, the drivers win on ranking all
  hospitals** (Spearman +0.059, paired interval +0.020 to +0.094) **but not clearly on finding the
  top quarter** (AUC +0.018, interval -0.007 to +0.043). Together they do best: adding the
  prior results to the drivers, on the same training years, adds +0.045 AUC (+0.028 to +0.059).
  So the drivers and the history each know something the other doesn't.
- **"Last year's penalty" scores 0.898 only because of the overlap.** It is a legitimate
  forecast when used before the next file is published, but it answers "who was penalized
  before", not "why"; it is the number a naive evaluation would celebrate.
- **The split trap barely moves this linear model** (random split 0.701, overlapping years in
  training 0.718, honest 0.715). A linear model on drivers cannot memorize hospitals. The trap
  shows in outcome-based scores (0.898 vs 0.697) and is expected to matter more for the boosted
  trees of 7c, which can memorize; the honest split stays the rule.
- **Level error is mostly the year shift:** the model predicts an average 0.46% for FY 2026
  where the actual average is 0.34%, because three of the four training years come before the
  FY 2023 drop. Ranking is unaffected.
- **Linear coefficients are not the explanation.** Correlated county measures get large
  opposite-signed weights (housing insecurity +0.15, food insecurity -0.15), which ridge only
  partly tames. Explanations come from SHAP and EBM in 7c, grouped by feature family.

**Resolution (step 7c): LightGBM, chosen by cross-validation.** Same evaluation as above for
two more families, all tuned by grouped cross-validation on the training years:
- **LightGBM**: 12 settings (leaves 7/15/31, minimum rows per leaf 50/200, 300/600 trees) with
  a slow learning rate and 80% row and column sampling. Missing values and the ownership category
  are handled natively; a category first seen at scoring time becomes missing.
- **EBM**: 10 pair interactions and 8 outer bags. The library default (up to 225 pairs, more
  bagging) was so slow that the scratch run was stopped before it finished; 10 pairs fits in
  about 90 seconds on 4 cores and keeps the model readable as charts. Not tuned further.

The selection rule, fixed in code before the run: **best CV AUC for the top quarter, and a
simpler family (ridge < EBM < LightGBM) wins if within 0.01.**

| Model | CV AUC | FY 2026 AUC top quarter | Spearman |
|---|---|---|---|
| Ridge | 0.683 | 0.715 [0.69-0.74] | 0.463 |
| EBM | 0.674 | 0.724 [0.70-0.74] | 0.423 |
| **LightGBM** | **0.723** | **0.745** [0.73-0.76] | **0.502** |

- **LightGBM wins by 0.04 in CV, so the tie rule does not apply, and the test year agrees:**
  +0.030 AUC over ridge (paired interval +0.014 to +0.046) and +0.048 over the hospital's own
  penalty 3 years earlier (+0.025 to +0.070). Of the quarter of hospitals it flags, 50% really
  are in the top quarter (25% by chance).
- **EBM did not beat ridge** (AUC +0.009, interval includes zero; Spearman -0.040). It stays in
  the project as a second, readable explanation, not as the model.
- **The split trap matters for flexible models.** AUC with a random split / with overlapping
  years in training / honest: ridge 0.701 / 0.718 / 0.715, LightGBM 0.776 / 0.757 / 0.745, EBM
  0.774 / 0.763 / 0.724. The more a model can memorize hospitals, the more a leaky split
  flatters it.
- **Prior results help ridge but not LightGBM.** Adding them to LightGBM changes AUC by -0.007
  (-0.021 to +0.006), although CV said 0.771. In training the prior penalty only exists for
  FY 2023 rows and comes from FY 2020, before penalties were halved; for FY 2026 it comes from
  FY 2023, after. The trees learned cut points on the old scale; ridge's single slope survives
  the shift. Grouped CV mixes years, so it could not see this. The main model stays drivers-only,
  as decided; turning the prior penalty into a within-year rank is a candidate fix for later,
  not tried now so that the test year is not used to choose it.
- **Explanations** (SHAP for LightGBM, the EBM's own term scores; per hospital, summed within
  each family): both put volume and county conditions first, then survey scores. Single county
  measures are not interpretable alone: housing and food insecurity correlate at 0.97 and the
  EBM gives them opposite-signed curves.
- **Disclosure:** the scratch runs that timed EBM settings also printed FY 2026 scores. The
  committed code tunes and chooses from CV only, and EBM was not chosen, so the selected model is
  unaffected. Details and limits are in the [model card](model_card.md).

---

## D-010 · LLM agent through a semantic layer, with an evaluation set · Accepted (step 8)

**Decision.** Build an agent that answers plain-English questions by writing SQL, but only
against a semantic layer of approved metric definitions, with read-only access and row limits.
Measure it on a fixed set of questions with known correct answers.

**Why.** Healthcare employers are moving LLM analytics into production and need them to be
trustworthy. The semantic layer stops the model from inventing its own metric definitions, and
the evaluation set turns "it seems to work" into a measured accuracy.

**Alternative considered.** Letting the LLM query raw tables freely: quick to demo, but
unreliable and not something a healthcare organization would deploy.

**Refined at step 8 (with the project owner).**
- **Semantic layer: dbt MetricFlow** (the engine of the dbt Semantic Layer), built in 8a
  ([D-025](#d-025--semantic-layer-dbt-metricflow-read-only-with-reconciled-metrics--accepted-step-8)).
- **The LLM does not write SQL at all.** It fills in a structured query plan (metrics,
  breakdowns, filters) that is checked against the catalog; MetricFlow writes the SQL.
- **Model: a local model through Ollama**, not a hosted API. No key, no cost, nothing leaves the
  machine. The Claude API was considered first (stronger at structured output) and free hosted
  tiers (GitHub Models, Gemini, Groq) as alternatives; the owner chose local-only. The laptop has
  no separate graphics card, so answers are slow and small models are less reliable; the plan
  therefore asks the model for a JSON-schema-constrained plan in one call, rather than a
  multi-step tool conversation, and the evaluation compares a small and a mid-size model.

**Built in 8b.** Code in `src/hri/agent/`; command `hri ask`.
- **Model: `granite4.1:3b`** (IBM, Apache 2.0, Q4 quantized, 2.1 GB). It is small enough for 16 GB
  of RAM with no graphics card, and its JSON output followed the schema in every trial. The
  owner approved this download only, so a larger model is not installed yet.
- **What the model decides:** which metrics, breakdowns and filters to use, and whether to
  decline.
- **What code decides:**
  - the values (state names become codes; hospital names are matched exactly, then without
    case, then by a unique part of the name, then by close spelling)
  - the default year
  - the answer text and number formats
- Each correction the code makes is printed with the answer, so a reader can see what was
  assumed.
- **Rules moved from the prompt into code** after the 3B model broke them on development
  questions:
  - a range of years is shown per year
  - two `=` filters on one dimension become a comparison
- **One repair round.** The validation error goes back to the model, which gets one second
  attempt. After that the agent gives up and says why.
- **Tests use a scripted fake model** (`tests/test_agent.py`), so they are fast and repeatable.
  The fake model checks the code around the model, not the model. The model is measured by the
  evaluation set in 8c.
- **Development questions vs evaluation questions.** The prompt examples and the code rules were
  tuned on eight development questions. The 8c evaluation set is written separately, so its
  score is not inflated by that tuning.

**Evaluated in 8c.** Code in `src/hri/agent/evaluate.py`, questions in `evals/questions.yaml`,
results in `reports/agent/`.
- **The comparison.** The owner chose to compare variants of the one installed model rather than
  download a second model. The variants switch off the prompt examples, or the code rules.
  - This measures what the design adds, which matters more for this project than model size.
  - Comparing models stays possible: `hri eval --model <name>`.
- **Gold answers come from hand SQL on the marts.** The reference variant (the correct plans,
  no model) must score 100%. That checks the gold SQL, the scorer and the MetricFlow
  definitions against each other.
  - It found one real bug: the model's default limit of 50 cut a 51-row list.
  - Now a limit applies only to sorted (top-N) answers.
- **Scoring is strict.** The metric, the breakdown, the rows and the values must all match.
  - For "which ownership type has the highest" it returned every ownership type, ranked. That
    counts as wrong, because the question asked for one.
- **Results with granite4.1:3b:**

  | Variant | Correct | Answerable | Declined correctly |
  |---|---|---|---|
  | Full | 83% | 29/34 | 6/8 |
  | No examples | 67% | 21/34 | 7/8 |
  | No rules | 69% | 23/34 | 6/8 |

  - Median time 13-14 s; 90% of questions within 18 s.
  - One no-examples question took 11 minutes, so set a time limit before production use.
- **Accepted** as the design: examples and code rules each add 14-17 points.
- **Not fixed against this set, to keep the score honest.** Follow-ups, to be checked on new
  questions:
  1. **The repair round is net harmful with a 3B model.** It ran 7 times and saved no answer.
     5 times it turned a failure into a confident answer to a different question. The model "fixed" FY2028 to FY2026, and Cook County to all of Illinois. A
     year after the latest one should be a decline in code, and a repair must keep the
     question's filters.
  2. **Wrong metric is the main error** (4 of 7). Candidates:
     - shorter metric descriptions that lead with the counted thing
     - a share/count check in code ("share", "percent" → a share_ metric)
     - a larger model
- **Recorded replies.** Every model reply is saved. `hri eval --replay` and a test recompute
  every verdict from them without the model, so the published numbers are checked in CI.

---

## D-011 · Power BI dashboard, Streamlit for the agent · Accepted (step 9)

**Why.** Power BI appears in more healthcare job descriptions than Tableau, especially at health
plans. Power BI can't host a chat interface, so the agent gets a small Streamlit app.

**Refined at step 9 (with the project owner).**
- **Data: a Parquet export of the star schema** (`hri export powerbi` writes `data/powerbi/`).
  - Power BI reads Parquet with a built-in connector.
  - Alternatives:
    - *DuckDB ODBC driver:* live data, but every viewer must install a system driver and set
      up a data source name.
    - *CSV:* loses the types (dates, booleans) and is larger.
  - Cost: the export is a copy, so after a rebuild run the export, then refresh the report.
  - Types are checked in a test. DuckDB writes a 128-bit integer sum as a DOUBLE in Parquet,
    so the export casts it to a 64-bit integer to keep counts whole.
- **Format: PBIP** (Power BI project), not a `.pbix` file.
  - The model and the pages are saved as text (TMDL and JSON), so changes can be reviewed in
    git like code.
- **Measures are named like the MetricFlow metrics and defined the same way.**
  - The export includes MetricFlow's value of every metric by year (`metric_checks`).
  - A Checks page compares the two.
- **The owner builds the report pages from a written guide.** The data, the semantic model and
  the measures are generated. Building the visuals by hand is the Power BI practice the role
  asks for, and hand-written report JSON can't be checked here without Power BI.
- **The model's explanations ship with the data.** `model_drivers` holds each hospital's SHAP
  contribution per feature family. A test checks that the contributions add up to the
  prediction (SHAP's additivity).
- **The Streamlit app for the agent is step 9d.**

**Semantic model (step 9b).**
- **The model is generated, not clicked together.** `hri powerbi init` writes the TMDL files
  (8 tables, 10 relationships, 26 measures) into the project that Power BI Desktop created.
  - Each measure carries the MetricFlow metric it mirrors (`annotation MetricFlowMetric`). A test
    checks that every offered metric has exactly one measure, and that the Checks measure
    covers each one.
  - Alternative: build the model in Desktop by hand. Rejected because 17 metric definitions
    typed twice drift apart, and nothing would catch it.
- **One `DataFolder` parameter holds the path to the Parquet files.** Moving the project means
  changing one value, not 8 queries.
- **Auto date/time is off.** Fiscal year is the time axis; the hidden calendar tables Power BI
  would add per date column only enlarge the model.
- **Verified in Power BI Desktop.** All 136 metric-year pairs (17 metrics × 8 years) match
  MetricFlow: the Checks page shows 0 mismatches. A blank and 0 count as equal, because years
  without data are blank in one engine and missing in the other.

**Report pages (step 9c).** Penalty overview, Conditions, Hospital detail, Model risk, Checks.
- **Built by the owner in Desktop** from [docs/powerbi_guide.md](powerbi_guide.md), reviewed
  from screenshots and the saved page files. Every number on the pages was checked against
  the data.
- **One year slicer, synced across the two summary pages.** Trend visuals (the penalty line,
  the condition × year matrix) are set to ignore it with *Edit interactions*; a test reads the
  saved interactions, because a trend filtered to one year silently shows one dot.
- **Hospital detail is a drill-through page on `facility_id`, not the name.** Several hospitals
  share a name (found in step 8). *Keep all filters* is off so the page shows every year.
- **Condition names are a DAX calculated column** (`condition_name`) added in Desktop. Now that
  the model holds hand-made changes, `hri powerbi init` is for new projects only.
- **The Model risk page reports ranking quality, not error size.** The model's predicted levels
  are compressed (Milford Regional: predicted 0.86%, actual 2.97%), yet the hospital ranks in
  the 94th percentile and is flagged correctly. Precision of the flag (50.1% vs 25% random) is
  the honest headline.

**The agent's web page (step 9d).** `hri app` runs `src/hri/app.py` with Streamlit.
- **Streamlit, not a web framework with a separate front end** (FastAPI + React, Flask). One
  Python file, no JavaScript, and a chat interface built in. Alternative: Gradio, similar, but
  Streamlit is more common in analyst job descriptions. Cost: Streamlit reruns the script on
  every click, so the semantic layer is cached (`st.cache_resource`).
- **A regular dependency, not an optional extra**: one install command for everything, like marimo.
- **Local only.** No hosting: a hosted page would need a hosted model (an API key and sending
  the questions out) or a server with Ollama, both against D-010. Streamlit's usage statistics
  and its Deploy button are switched off by `hri app`.
- **The page shows how far to trust it**: the measured accuracy, the metric definition, the
  plan and the SQL under every answer. Example questions come from the test set, only ones
  the model answered correctly, and say so.
- **Rankings drop rows without a breakdown value.** Found by using the page: a hospital without
  a profile (no state) ranked as the "state" with the lowest share penalized. The test set's
  gold SQL had the same gap and was fixed; the published score did not change.

---

## D-012 · Python command-line runner instead of a Makefile · Accepted (step 3)

**Why.** `make` isn't available on Windows by default. A small Python CLI (`python -m hri ...`)
runs the same way on Windows, macOS and in CI.

---

## D-013 · GitHub Actions for CI and scheduled refresh · Accepted (step 10)

**Why.** One free tool runs the tests on every push and refreshes the data on a schedule.
Airflow would be too heavy for a one-person project.

**Two workflows (step 10).**
- **`ci.yml`, every push and pull request: the code.** Lint, the tests, and a dbt parse. A fresh
  checkout has no data, so tests that need the warehouse, the model or Ollama skip themselves
  and say why (`pytest -rs`). Fast and the same result every time.
- **`refresh.yml`, twice a week and on demand: the data.** Downloads from CMS and CDC, builds the
  warehouse with its 211 checks, runs the tests with data and exports for Power BI.
  - **Rebuild and verify, don't publish.** Nothing is committed back. Alternatives:
    - *Check for new releases only:* cheaper, but misses the real risk, a source changing
      its columns or format, which only a rebuild shows.
    - *Commit the rebuilt data or retrain automatically:* data stays out of git (D-005), and a
      new release should be looked at before the model learns from it.
  - **What is new is reported.** The raw files stay in the Actions cache between runs; that cache
    is the memory of which releases were already seen. New ones go on the run page and open an
    issue, which GitHub e-mails to the owner. GitHub drops a cache after 7 days without use,
    hence two runs a week; after a drop, nothing is reported as new rather than everything.
- **Ollama and Power BI stay local.** Neither runs on GitHub's Linux runners without a large
  download (the model) or Windows (Power BI Desktop); their tests read saved files or use a
  scripted model instead.

---

## D-014 · Penalties are judged against the peer-group median, not 1.0 · Accepted (step 2)

**Context.** Found while exploring the data (step 2). An early version of the analysis treated
ERR above 1.0 as "penalised". Since fiscal year 2019 (21st Century Cures Act), CMS places
hospitals in five peer groups by their share of patients eligible for both Medicare and
Medicaid, and compares each hospital's ERR with the **median ERR of its peer group**:
penalty for a condition = neutrality modifier × DRG payment ratio × (ERR − peer-group median ERR),
capped at 3% of Medicare base payments.

**Decision.** Ingest CMS's HRRP supplemental data (peer group and payment details) alongside the
HRRP file, and define "penalised" and "dollars at risk" with the official formula. *(Done in step 3:
the FY 2026 supplemental file also contains each hospital's penalty indicators and actual payment
reduction; about 78% of the 2,945 hospitals in it receive a reduction.)*

**Why.** Using 1.0 as the line would misclassify hospitals near the threshold, which is exactly
where most hospitals are, and would ignore the adjustment CMS makes for hospitals that serve
lower-income patients.

**Also learned.** Because ERR is relative to an average hospital, about half of scored hospitals
are above 1.0 for every condition. "Share above 1.0" therefore cannot rank conditions; conditions
are compared by money at stake instead.

---

## D-015 · Notebooks are committed with their outputs · Superseded by D-016

**Decision.** Exploration notebooks are run from start to finish on the project's own Python
environment and committed with their outputs (tables and charts). Key charts are also saved to
`images/` for the README.

**Why.** GitHub displays notebook outputs, so a reviewer can read the analysis and results
without installing anything. Running from start to finish before each commit proves the notebook
works in order, not only in a lucky sequence of manually run cells.

**Alternative considered.** Stripping outputs keeps diffs small, but then nobody can see the
results on GitHub, which defeats the purpose of a portfolio notebook.

---

## D-016 · marimo instead of Jupyter for notebooks · Accepted (after step 2)

**Context.** Step 2 was first written as a Jupyter notebook. Two problems showed up: `.ipynb`
files are JSON with embedded outputs, so each commit's diff is unreadable, and Jupyter cells can
run in any order, so a notebook can appear to work only because of the order cells happened to
be run in.

**Decision.** Write notebooks in [marimo](https://marimo.io). Each notebook is a plain `.py`
file. A static HTML export (code, tables and charts) is published from `docs/notebooks/` with
GitHub Pages so results can be read without installing anything.

**Why.**
- **Reactive:** when a cell changes, every cell that depends on it re-runs, so the outputs always
  match the code. marimo also requires each variable to be defined in exactly one cell, which
  rules out hidden state.
- **Readable history:** a `.py` file diffs like normal code, so every commit shows exactly what
  changed. This matters for a project built in public.
- **One file, three uses:** the same notebook opens as an editable notebook (`marimo edit`), runs
  as a script (`python notebook.py`) and can be served as an interactive app (`marimo run`).

**Trade-off.** GitHub shows only the code of a `.py` notebook, not its outputs. The HTML export
on GitHub Pages fixes this, at the cost of one export command per notebook. Key charts stay in
`images/` for the README.

**Alternatives considered.**
- *Jupyter*: the most widely used, and GitHub renders outputs, but the diff and hidden-state
  problems above remain.
- *Quarto*: excellent for polished reports, less suited to exploration.
- *Plain `.py` scripts with `# %%` cells*: diff-friendly, but not reactive and no app mode.
- *Hex / Deepnote*: polished hosted notebooks, but the work would live outside this repository.

---

## D-017 · Installable package with `pyproject.toml` and a `src/` layout · Accepted (step 3)

**Decision.** The pipeline code lives in an installable package, `src/hri/`, described by
`pyproject.toml` and installed with `pip install -e ".[dev]"`. `pyproject.toml` replaces
`requirements.txt`.

**Why.**
- **One copy of every function.** The pipeline, notebooks and tests all `import hri`, so logic
  such as "download the current CMS file" is written once instead of being copied into notebooks.
- **One source of truth for setup.** Dependencies, development tools (pytest, ruff), lint rules
  and the `hri` command are all declared in one standard file.
- **The `src/` layout** means tests run against the installed package, not against whatever
  happens to be in the current folder, which catches packaging mistakes early.

**Alternative considered.** Loose scripts plus `requirements.txt`: quicker to start, but code
gets duplicated between scripts and notebooks, and there is no single command to run the pipeline.

---

## D-018 · Raw layer: untouched text, one Parquet file per release · Accepted (step 3)

**Decision.** `hri ingest` stores every source exactly as published:

- **Sources are configuration.** `config/sources.yaml` lists each source with its downloader,
  required columns and minimum row count. Adding a source is a config change, not new code.
- **Every value stays text**, and markers such as `N/A`, `Not Available` or `.` are kept
  literally. Converting to numbers and deciding what counts as missing happens in the staging
  models (step 4), where it is visible and tested.
- **One Parquet file per release** (`data/raw/<source>/<release>.parquet`), old releases kept, plus a
  manifest recording download time, URL, SHA-256 fingerprint and row count. Each row also carries
  lineage columns (`_source`, `_release`, `_ingested_at`).
- **Skip unchanged releases.** Before downloading, ingestion asks the publisher for the current
  version (CMS "modified" date, CDC "rows updated" date, or the fiscal year for yearly zip files).
  A rerun with nothing new takes under two seconds.
- **Fail loudly, fail alone.** Missing required columns or too few rows stop that source with a
  clear error; retries handle brief outages; files are written under a temporary name and renamed
  only when complete; one failing source does not stop the others.

**Why.**
- If a cleaning rule turns out to be wrong, it can be fixed and rebuilt from the raw layer without
  downloading again, and nothing about the original data was lost.
- Keeping releases makes results reproducible and supplies the history needed to align time
  periods (D-008).
- Parquet is compressed and columnar: the 101 MB HCAHPS CSV is 848 KB as Parquet, and DuckDB
  reads it directly.
- Silent schema changes are the most common way public-data pipelines break; stopping on them
  turns a subtle wrong answer into an obvious error.

**Known raw-data quirks for the staging step** (found on the first real run):
`N/A`, `Not Available` and `Too Few to Report` in numeric columns; `.` for "no eligible
discharges" and percentages stored as text (`0.12%`) in the supplemental file; and a footer row
reading `End of worksheet` as the supplemental file's last line.

**Alternatives considered.**
- *Clean while downloading*: fewer steps, but mistakes in cleaning would be baked into the only
  copy of the data.
- *Overwrite with the latest file*: simpler storage, but history is lost and results cannot be
  reproduced.
- *CSV instead of Parquet*: readable in any editor, but large, slow and without column types.

---

## D-019 · dbt reads the raw Parquet files as sources, all releases at once · Accepted (step 4)

**Decision.**
- **Raw files are dbt sources.** `dbt/models/staging/_sources.yml` declares the six raw tables.
  Each one points DuckDB at `data/raw/<source>/*.parquet`, so `{{ source('raw', 'hrrp') }}` in a
  model becomes a direct read of the Parquet files. Nothing is loaded or copied first.
- **Every release, not only the latest.** The glob reads all stored releases together
  (`union_by_name`, so an added or reordered column in a new release does not break the read).
  Staging models filter to the release they need using the `_release` lineage column.
- **Layers and materialization.** `staging` models were planned as *views* (cheap, always
  reflect the raw files) and `marts` as *tables* (queried often by the model, the agent and
  Power BI). Each layer gets its own DuckDB schema. Staging was changed to tables in step 4b;
  see D-020.
- **One way to run it.** `hri dbt <command>` runs dbt from inside `dbt/`, so the relative paths
  in `profiles.yml` and the `raw_dir` variable resolve the same way from any folder. Running plain
  `dbt` inside `dbt/` works too. `profiles.yml` is committed because a local DuckDB file has no
  secrets.
- **A test keeps the two sides in sync**: every source in `config/sources.yaml` must be declared in
  dbt, and the reverse.

**Why.**
- Reading Parquet in place means no extra load step and no second copy of the data to keep fresh.
- Keeping all releases visible is what step 6 needs to line up time periods (D-008), without
  changing the sources later.
- Declaring sources (instead of hard-coding file paths in each model) puts them in dbt's lineage
  graph and documentation, and gives one place to change if the storage location moves (for
  example to S3, which DuckDB reads the same way).

**Alternatives considered.**
- *Load raw files into DuckDB tables with Python first*: a familiar "EL" step, but a duplicate
  copy of the data and one more thing to keep in sync.
- *Point sources only at the latest file*: simpler SQL, but step 6 would have to rewire every
  source to reach the older releases.
- *A `.dbt/profiles.yml` in the home folder* (dbt's default): standard for cloud warehouses with
  passwords, but a reviewer cloning the repo would have to create it by hand.

---

## D-020 · Staging conventions: strict conversion, tables, one naming scheme · Accepted (step 4)

**Decision.**
- **Layers.** `staging` (one model per raw source: rename, convert types, recode, drop
  non-data rows; no joins), `intermediate` (reshaping and joining, e.g. pivoting the survey to one
  row per hospital), `marts` (the star schema, from step 5). Names say the layer and the source:
  `stg_cms__hrrp`, `int_hcahps__hospital_scores`.
- **Staging tables pick the latest release** through the `latest_release()` macro.
- **Missing markers become NULL; everything else must convert.** The `to_number()` macro maps the
  known markers (`''`, `N/A`, `Not Available`, `Not Applicable`, `Too Few to Report`, `.`) to NULL,
  removes `,` and `%`, and then uses a strict `CAST`. An unknown marker stops the build.
- **The reason for a missing value is kept as data**: `score_status` in HRRP
  (`scored` / `too_few_cases` / `not_available` / `no_cases`), `readmissions_suppressed`,
  `is_suppressed` in PLACES, and the footnote codes.
- **One set of condition codes everywhere**: AMI, HF, PN, COPD, HIP_KNEE, CABG. The supplemental
  file's `pneumonia` and `THA/TKA` are recoded to match.
- **Staging models are tables, not views.**
- **Percentages stay in percent units** (`0.12%` becomes 0.12) and column names end in `_pct`.

**Why.**
- *Strict casts:* `TRY_CAST` would have turned the unexpected `Not Applicable` in HCAHPS into
  NULL without a word. The strict cast stopped the first build and named the value, which is how
  it was found and documented. Public data changes without notice; this is the cheapest defense.
- *Tables:* a view only stores the query, so its conversions run when someone reads it, not when
  dbt builds it. A bad value would pass `dbt build` and fail later in Power BI. A view also keeps
  the relative path to `data/raw`, so it breaks when queried from another folder. The data is
  about 580,000 rows and builds in about a second, so storing it costs nothing noticeable.
- *Reasons as data:* D-003. Small hospitals are missing for a reason, and the model and
  dashboard need to be able to tell "no data" from "good result".

**Reconciliation at build time** (step 4b): 18,330 HRRP rows (3,055 hospitals x 6 conditions),
11,720 scored and 6,610 missing, none with an unknown reason; ERR equals predicted / expected
within rounding; 2,304 of 2,945 hospitals penalized, 15 at the 3% cap; the payment reduction
percentage equals (1 - payment adjustment factor) x 100.

**Found while building.** For 3,123 hospital x condition pairs the public HRRP file shows N/A but
the supplemental file has the ratio (hospitals under the 25-case publishing threshold). Where both
have a value they are identical. This can widen the training data in step 7, with care: ratios
based on a handful of cases are noisy.

**Alternatives considered.**
- *`TRY_CAST` everywhere*: never fails, which is exactly the problem.
- *Views for staging* (dbt's usual default): fine on a cloud warehouse where tables are loaded
  first; here it moves failures to query time and ties results to the working folder.
- *Clean in pandas before dbt*: puts the rules in Python where analysts cannot review them as SQL,
  and loses dbt's lineage and tests.

---

## D-021 · Data tests: every staging rule is tested, known gaps warn · Accepted (step 4)

**Decision.** `hri dbt build` builds each model and then runs its tests; a failing test stops the
models that depend on it. 80 checks run in about 5 seconds:

- **Structure**: primary keys are unique and not null, including combined keys
  (hospital x condition, county x measure x value type).
- **Allowed values**: condition codes, `score_status` (a new CMS footnote code makes it
  `unknown`, which fails), peer groups 1-5, star ratings 1-5.
- **Ranges**: ERR 0.3-3, rates and survey scores 0-100, penalty 0-3%, dual proportion 0-1.
  Ranges catch unit changes (a percentage published as 0.12 one year and 12 the next).
- **Relationships**: every survey hospital has a profile; every peer comparison has a payment row.
- **Business rules**:
  - ERR = predicted / expected readmission rate.
  - Penalty reduction = (1 - payment adjustment factor) x 100.
  - CMS flags a condition exactly when ERR is above the peer median *and* the hospital had at
    least 25 eligible discharges (ties at 4 decimals allowed).
  - **The published penalty of all 2,945 hospitals is recomputed from its inputs**
    (neutrality modifier x sum of DRG ratio x (ERR - peer median), capped at 3%) and matches
    within 0.01 percentage points (largest difference 0.0063, from rounding).
  - Every raw row reaches staging except the rows removed on purpose.
  - Each measure table covers exactly one performance period (guards D-008).
- **Known gaps are warnings, not errors**, each explained where it is declared: 20 hospitals with
  HRRP results but no profile in the newer hospital file, and 8 penalized hospitals missing from
  the latest public HRRP release.
- **Failing rows are stored** in the `dbt_test__audit` schema, so a failure can be inspected
  with a query.
- Three generic tests (`unique_combination_of_columns`, `accepted_range`, `expression_is_true`)
  are written in the project (`dbt/tests/generic/`) instead of installing the `dbt_utils` package.

**Why.**
- Public data changes without notice. A test that fails is cheaper than a dashboard that is
  quietly wrong.
- Recomputing the penalty proves the project understands the program's formula exactly. The
  dollar-impact estimates in later steps depend on that formula.
- `warn` keeps real but understood gaps visible on every run without blocking it; an `error` for
  them would train everyone to ignore failures.
- Writing the three generic tests takes about 30 lines and shows how a test works: a SELECT that
  returns the rows breaking the rule. It also avoids a package download before the first build.

**Verified by breaking it.** Removing the footnote-7 mapping from `stg_cms__hrrp` made
205 rows `unknown`; the `score_status` test failed, the build reported an error, and the stored
failure row showed `('unknown', 205)`.

**Alternatives considered.**
- *`dbt_utils` / `dbt_expectations` packages*: more ready-made tests. Worth adding when the
  project needs more than these three; for now they add a dependency for little gain.
- *Great Expectations or Soda*: separate data-quality tools with their own config and reports;
  more than a dbt project of this size needs, and the checks would live outside the models they test.
- *Only row counts and not-null checks*: easy, but would miss every business-rule error above.

---

## D-022 · Link hospitals to counties by ZIP code, checked against the county name · Accepted (step 5)

**Problem.** CDC PLACES is keyed by 5-digit county FIPS code; the CMS hospital file has only a
county *name*. Matching names (step 2) reached 95.9% but cannot be trusted case by case:
"Baltimore" is both a county (24005) and an independent city (24510); Connecticut's 8 counties
were replaced in 2022 by 9 planning regions, which PLACES uses and CMS does not; spellings differ
(ST. LOUIS / Saint Louis). Nothing in a name match says when it picked the wrong county.

**Decision.**
- **Sources** (new ingestion kind `static_file`: a fixed file at a fixed URL, release set in the
  config, like `cms_zip` without the zip):
  - `census_zcta_county`: Census 2020 ZIP Code Tabulation Area (ZCTA) to county relationship
    file, with the land area of every overlap.
  - `census_ct_zcta_cousub`: Census 2022 Connecticut ZCTA to town file. Town codes start with
    the planning-region code, so it maps Connecticut ZIPs to the regions PLACES uses.
- **A ladder of methods** (built in step 5b), best first, with the method recorded per hospital:
  ZIP in one county → ZIP in several counties, pick the one whose name matches CMS → largest land
  share → name only (ZIP is not a ZCTA; in Connecticut, the hospital's city is matched to its
  town) → territory without PLACES data → unmatched.
- **Disagreements are flagged, not hidden**: where the ZIP's county and the CMS name differ, the
  row says so.

**What the data showed before building** (3,035 HRRP hospitals in US states): the ZIP lies in one
county for 2,139 (70%), spans several counties for 804 (26%), and is not a ZCTA for 92 (3%, e.g.
PO-box or single-organization ZIPs). Nationally 30% of ZCTAs cross a county line, so the ZIP
alone is not enough. 7 of 36 Connecticut hospitals have ZIPs outside the Connecticut file, which
is why the Connecticut fallback uses the town.

**Why.**
- Two independent signals (ZIP and name) that agree are far more trustworthy than either one,
  and where they disagree we know exactly which rows to review.
- Census files are public and need no account, so anyone can rebuild the project.
- Recording the method lets the model and dashboard treat medium-confidence links differently.

**Alternatives considered.**
- *HUD USPS ZIP-county crosswalk*: covers real ZIP codes including PO boxes and is updated
  quarterly, but needs a registered API token; a reviewer could not rebuild without signing up.
- *Name matching only*: simple, 95.9%, but silently wrong in the cases above.
- *Geocoding each address*: most precise, but depends on an external service for ~5,400
  addresses, which is more than the remaining few percent of hard cases justify.

**Known limits.** ZCTAs approximate ZIP codes and the 2020 file has land area but no population,
so "largest land share" can pick a large rural county over a smaller city where most people
live. That is why the name check comes before the land-share rule.

**Result (step 5b).** Models `stg_census__zcta_county`, `stg_census__ct_zcta_town`,
`int_census__zcta_county` (crosswalk on the PLACES map) and `int_hospitals__county` (the ladder),
plus the `clean_county_name()` macro.

- All 3,035 HRRP hospitals in US states are linked (100%): 2,139 by a single-county ZIP,
  798 by ZIP + agreeing name, 85 by name only, 6 by largest land share, 6 by Connecticut town,
  1 by single-county state (DC). Every linked code exists in PLACES.
- Against step 2's name matching: same county for 2,892; step 2 found no county for 124 and
  **two counties for 18** (Baltimore, St. Louis, Fairfax: county vs independent city), which a
  join would have turned into duplicate rows; it disagreed for 1.
- Names are compared using Census names, which keep the type ("Baltimore city" vs "Baltimore
  County"). CDC PLACES calls both "Baltimore", which is why step 2 could not tell them apart.
- 4 hospitals (1 in HRRP) have a CMS county name pointing elsewhere than their ZIP; two are in
  ZIPs entirely inside St. Louis city while CMS writes the county. They are a warning, for review.
- Some CMS county names cannot be resolved at all ("JEFFRSON DAVIS", "E. BATON ROUGE",
  "SCOTT BLUFF", "THE DISTRICT"); the ZIP links them anyway. No fuzzy matching was added: the
  ZIP already covers these, and fuzzy rules would create new silent errors.
- Tests: match rate at least 99.5% of HRRP hospitals (today 100%), golden records for five
  hand-checked hospitals (Baltimore city, St. Louis city, two Virginia independent cities,
  Yale-New Haven through the Connecticut fallback), crosswalk uniqueness and land shares.
  Removing the Connecticut rung on purpose failed the golden-record test while the match-rate
  test still passed (99.8%): a rate catches large breaks, golden records catch specific ones.

---

## D-023 · Historical releases from the CMS archive, matched by period · Accepted (step 6)

**Problem.** One release of each CMS file covers one period, and the periods do not line up:
in every snapshot, the survey (HCAHPS) window is newer than the readmission (HRRP) window it
would explain (D-008). Lining them up, and validating a model on a later year (D-009), needs
several years of both.

**What exists** (checked before building, all public, no account):
- **CMS archive snapshots.** A zip of every hospital dataset about once a quarter since March
  2019 (34 snapshots, about 15 MB each), listed by the API
  `provider-data/api/1/archive/aggregate/theme/hospitals/relative`. Each holds one HRRP fiscal
  year and one 12-month survey window.
- **HRRP supplemental files FY2020-FY2026** (peer groups, peer medians, penalties), one zip per
  fiscal year on CMS's "archived supplemental data files" page.

**Decision.**
- **Ingest every snapshot**, not only the ones currently needed. New ingestion kind
  `cms_archive`; sources `hrrp_archive`, `hcahps_archive`, `hospital_info_archive`, one release
  per snapshot date. They are kept apart from the live sources (`hrrp`, `hcahps`,
  `hospital_info`), which stay unchanged.
- **Choose periods in SQL, not in the config.** Which survey window goes with which readmission
  window is a rule in a dbt model (step 6c), where it is visible and tested, instead of a
  hand-picked list of snapshot dates.
- **`hrrp_supplemental` holds one release per fiscal year**, each with its own read options and
  a title the file's first line must contain.
- **Required columns may have several accepted names**, and the check ignores capitalization
  and spacing. Raw keeps every release's own names; staging maps them (step 6b).

**Traps found in the files, and how each is handled.**
- *The wrong year behind the right link.* CMS's FY 2023 page links `...zip-0`, a byte-identical
  copy of the FY 2024 file. The real FY 2023 file is at the same address without `-0`. Each
  release now declares its title ("FY 2023 IPPS Final Rule") and ingestion rejects a file whose
  first line does not contain it.
- *File names change.* HRRP is `HOSPITAL_QUARTERLY_QUALITYMEASURE_RRP_HOSPITAL.csv` in 2019-20,
  `9n3s-kdb3.csv` in late 2020, `FY_2025_Hospital_Readmissions_Reduction_Program_Hospital.csv`
  from 2021. Each archive source lists every name; more than one match is an error.
- *Column names change.* `Provider ID` → `Facility ID` (late 2019), `Measure Start Date` →
  `Start Date`, `County Name` → `County/Parish` (2023), `Dual Proportion` → `Dual proportion`.
- *Layouts change.* Supplemental files are tab- or comma-separated, start with 1 or 3 title
  lines, and FY 2025 starts with a byte-order mark.
- *Mac leftovers.* The August 2026 snapshot contains `__MACOSX/` copies of each file; ignored.
- *Snapshots without our datasets.* July 2020 has none of them and September 2026 only holds
  the files that changed. They are recorded as "absent" in the manifest so later runs do not
  download them again.

**Why.**
- Every snapshot costs about 500 MB once; afterwards only new snapshots are downloaded. In
  return the period rule can change (for example "survey from the year before") without new
  downloads, and anyone can see which periods existed.
- Keeping archive sources separate from live ones means the current pipeline, its tests and
  its numbers do not move while history is added.

**Alternatives considered.**
- *Only the 7 snapshots the period rule needs today* (about 105 MB): faster, but the rule
  would be hidden in a list of dates in the config.
- *Store archives as extra releases of the live sources:* one source per dataset is simpler,
  but archive labels (snapshot dates) and live labels (publisher's modified date) would mix,
  and "latest" could silently switch to an archive copy.
- *Read only the needed files from each zip with HTTP range requests:* saves little, because
  the survey file is most of each zip.

**Cost.** The first run downloads about 500 MB and keeps the snapshots in a temporary folder
until the run ends, so one snapshot serves all three archive sources.
Stored as Parquet, the result is small: 66 MB for all raw data.

**Result (first run, October 2026).** Each archive source saw 34 snapshots (March 2019 to
September 2026): 32 stored and 2 recorded as not containing the dataset (2020-07-04 holds none
of ours; 2026-09-30 holds only complications data). Rows stored: 608,004 readmission rows,
13,625,130 survey rows and 170,588 hospital-profile rows. The newest snapshot matches the live
datasets row for row (18,330 / 325,720 / 5,419), a check that archive and live data agree.
The supplemental files gave 7 fiscal years (FY 2020 3,131 hospitals ... FY 2026 2,946). A second
run downloads nothing.

**Staging (step 6b).** Every archive snapshot holds exactly one performance period (tested),
and CMS shows each period in 3 to 5 snapshots. Staging keeps, per period, the **latest snapshot
whole** (`latest_snapshot_per_period` macro), and records when the period was first published.
- *Readmissions:* the copies of a period are identical once footnotes are compared by code
  (early 2019 spells them out), and a test keeps it that way, so the choice loses nothing.
  8 periods, 2014-2017 to 2021-2024. The FY 2022 period is published as ending 2019-12-01;
  kept as published, to be handled where periods are matched (6c).
- *Surveys:* copies differ in up to 88 of about 53,000 values (CMS corrections), so the latest
  copy is CMS's final word. 26 windows; 12 months each except 6 and 9 months around 2020.
  Only summary scores (linear means, star ratings) are kept: 2.6 million rows instead of 13.6.
- *Hospital profiles:* no period, so every snapshot is kept (the profile as of that date).
- *Supplemental files:* the existing models now cover FY 2020 - FY 2026 (`is_latest_fiscal_year`
  marks the current one). FY 2020-2021 publish no reduction percentage; it is computed from the
  adjustment factor, which equals the published value exactly in every later year. FY 2023 has
  no pneumonia columns because CMS suppressed that measure for COVID-19, so it gets no
  pneumonia rows rather than rows that look like "no cases". The penalty formula test now
  recomputes all 21,263 hospital-years (largest difference 0.0081 percentage points).

*Alternatives for repeated periods:* keep every snapshot (608,004 readmission rows for 152,166
distinct facts, and every later join would need to deduplicate); keep the first snapshot
(what was known earliest, but misses CMS's survey corrections). Keeping the latest is simple
and, for readmissions, provably the same data.

---

## D-024 · Validation by time without shared patients, and a leakage review for every feature · Accepted (step 7)

**Context.** The model (D-002) predicts each hospital's penalty from drivers measured over the
same period. Two things can make such a model look better than it is: **leakage** (a feature
that contains the answer) and a **test set that shares data with training**. HRRP has an unusual
version of the second: each fiscal year's penalty uses three years of patients, and the windows
slide by one year, so consecutive fiscal years share two thirds of their patients. A hospital's
ratio correlates at about 0.85 with the next year's and about 0.55 three years later (notebook 02).

**Decision: the split.** One column, `split`, in `ml.ml_penalty_features`:
- `test` = the latest fiscal year (now FY 2026, period July 2021 - June 2024). Scored once.
- `train` = years whose period ends before the test period starts (FY 2020 - FY 2023).
- `overlap_unused` = years that share patients with the test year (FY 2024, FY 2025). Used only to
  show the naive result next to the honest one.

The split is computed in dbt from the periods, not typed in, so next year's file moves it
forward by itself; the test `assert_ml_split_has_no_shared_patients` fails if a training period
ever overlaps the test period. Inside the training years, hyperparameters are tuned with
**cross-validation grouped by hospital**, so one hospital's years are never on both sides of a fold.

**Decision: the leakage review.** Every column of the table has a role in `_ml.yml`
(key, split, target, target_view, feature, variant_feature), and every feature a written note
answering: *is it computed from the readmission outcomes of the target period?* A dbt
**contract** makes the build fail if the table's columns differ from the YAML, and a pytest
checks that every column has a role and every feature a review. The training code (7b) reads the
feature list from the YAML, so a column cannot become an input without passing this review.
- *In:* patient volume and conditions with 25+ cases (counts, flagged as mechanical: CMS
  shrinks small hospitals' ratios toward 1.0), dual proportion and peer group, the survey scores
  of the aligned window (D-008), ownership and emergency services, county health measures.
- *Out, named in the YAML:* the adjustment factor and formula steps (the target in other forms),
  the condition ratios, readmission counts and rates (the outcome itself), the **overall star
  rating** (it includes a readmission measure group, so it would leak the outcome), star bands of
  survey scores (copies), and hospital type (constant).
- *Variant only:* the hospital's results from **three fiscal years earlier**, whose period ends
  the day before the target period starts (tested by `assert_ml_prior_period_ends_before_target`).
  They are outcomes, so they are kept out of the main model: it should explain *why* a hospital
  is penalized, and "it was penalized before" is not a reason. A second model adds them, to
  measure how much the drivers miss. They exist from FY 2022 (ratios) and FY 2023 (penalty), so
  that variant trains on fewer years.

**Metrics.** The level of penalties roughly halved from FY 2023, mostly for reasons no driver
explains (the pandemic period, pneumonia left out). Training years are mostly before that change
and the test year after, so the main metrics are **ranking within one year**: AUC for the top
quarter of penalties (defined per year) and Spearman rank correlation. Error in percentage
points is reported, but not used to choose models. Expectation written before training: AUC
about 0.65-0.75; above about 0.85 without the variant features would be investigated as leakage.

**Known limits.**
- County measures come from one PLACES release (2022-2023 survey data) used for every year: for
  FY 2020-2022 they are measured after the period. They are not outcomes of any hospital, so
  this is a timing mismatch, not leakage of the answer.
- Hospital profile attributes come from the first snapshot after each period (D-008); ownership
  rarely changes.
- One test year (about 2,950 hospitals) gives one estimate; 7b reports a bootstrap interval for it.

**Alternatives considered.**
- *Random split of hospital-years:* the same hospital in neighbouring years would sit on both
  sides, with shared patients. Rejected; reported only as the naive comparison.
- *Split by hospital (some hospitals for test, all years):* removes the hospital overlap but tests
  on the same years as training, so it cannot show whether the model survives a change over time,
  like the FY 2023 drop. Used inside training as grouped cross-validation, not as the final test.
- *Rolling-origin evaluation (several test years, each trained only on years before it without
  shared patients):* gives more than one estimate, but FY 2024 could train on FY 2020-2021 only
  and FY 2025 on FY 2020-2022. Kept as a possible stability check in 7b, not as the main result,
  which uses the most training data and the most recent year.

---

## D-025 · Semantic layer: dbt MetricFlow, read-only, with reconciled metrics · Accepted (step 8)

**Context.** The same question has several honest answers in this data. "Average HRRP penalty
in FY 2026" is 0.344% over all 2,945 hospitals in the payment file, or 0.440% over the
penalized ones. "Average readmission ratio" is 1.0018 as a plain average, or 0.9996 weighted by
discharges, but CMS hides discharge counts below 11, so that weight is missing for 30% of scored
results. An LLM writing its own SQL would pick a reading at random, and nobody would know which.

**Decision.** Define every metric once, in YAML next to the dbt models
(`dbt/models/semantic/`), and let MetricFlow write the SQL:
- **5 semantic models:** fiscal years, hospitals, counties (dimensions), hospital-years and
  readmission results (facts), linked by the entities `hospital`, `fiscal_year` and `county`.
  MetricFlow works out joins such as hospital-year -> hospital -> county by itself.
- **17 metrics offered**, each with a description that states what is counted and over which
  hospitals (penalty counts, share and averages, the 3% cap, Excess Readmission Ratio averages
  and counts, eligible discharges, 4 patient-survey averages). Two building-block sums are
  marked `meta.agent: hidden`.
- **Left out on purpose:** an observed readmission rate (counts are suppressed below 11, so it
  would silently drop small hospitals) and a discharge-weighted ratio (no weight is published
  for every result in every year).
- **Read-only by construction:** a second dbt target, `semantic`, opens an empty in-memory
  database with the warehouse attached READ_ONLY under the same name. `hri.semantic` forces that
  target and refuses to start unless DuckDB reports the warehouse as read-only.
- **Structured filters only:** (dimension, operator, value), operators `= != > >= < <=`; values
  are quoted in code, so a value such as `MD' or 1=1 --` stays one string. At most 500 rows.
- **Never stale:** MetricFlow reads `dbt/target/semantic_manifest.json`; `hri.semantic` re-parses
  the project when a model or YAML file is newer than that file.
- **Reconciled:** a test compares every offered metric with SQL written by hand on the marts,
  including the joins to hospitals and counties; another fails if a new metric has no such check.

**Why MetricFlow.** It is the engine of the dbt Semantic Layer, so the definitions sit in the
same project, review and tests as the models, and the skill transfers to teams using dbt. It
was already a dependency of dbt-core 1.12; `dbt-metricflow 0.15` adds its command line and dbt
connection and was checked compatible before installing.

**Fiscal year, not dates.** MetricFlow ties every measure to a date column, so the facts gained
`fiscal_year_start`. Users and the agent ask by the label (`fiscal_year = 'FY2026'`), because
"2025" by date would mean FY 2026 (it starts 2025-10-01), an easy mistake.

**Windows notes.** The `mf` command line needs UTF-8 output (`PYTHONUTF8=1`) or it fails while
printing its progress symbols; `hri sl` calls MetricFlow from Python and avoids this.

**Alternatives considered.**
- *Own YAML catalog and SQL builder:* simple and transparent, but a home-made copy of what dbt
  provides, without its validation against the warehouse.
- *LLM writes SQL against approved views, checked by a SQL parser:* flexible, but metric
  definitions would live in prompts and drift between answers.
- *Cube or another standalone semantic layer:* capable, but a separate server and a second place
  for definitions, for a single-user DuckDB project.

## D-026 · Tested package versions pinned in a constraints file · Accepted (after step 10)

**Context.** The scheduled refresh failed four times from 22 October 2026 with no change to the
code or the data: each run installed the newest packages, and pandas 3.1 / DuckDB 2.0 changed how
a missing number comes back (`pd.NA`) and how query results are read (`fetchone()`). The code was
fixed to work on both the old and the new versions, but any later release could do the same.

**Decision.** `constraints.txt` holds the exact version of every installed package (188, direct
and indirect), frozen from an environment where all tests pass with data. CI, the refresh and the
README install with `pip install -c constraints.txt -e ".[dev]"`. `pyproject.toml` keeps its
ranges: they say which versions are *compatible*; the constraints file says which were *tested*.
Packages only needed on Windows are ignored on Linux, so one file serves both.

**Upgrading** is a deliberate step: install without `-c` in a fresh environment, run the tests
with data, then regenerate the file. A failure then shows up during an upgrade, not in a
scheduled run.

**Alternatives considered.**
- *Newest packages on every run (as before):* finds breaking changes early, but as failures of
  the refresh, which is meant to show the data, not the ecosystem.
- *Exact pins in `pyproject.toml`:* mixes compatibility with the tested set, and does not pin the
  indirect packages that broke here.
- *A lock tool (uv, pip-tools, Poetry):* better tooling and hashes, but one more program to
  install for a single-user project; pip constraints do the job.
