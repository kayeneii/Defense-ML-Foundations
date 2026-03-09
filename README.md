# Defense-ML-Foundations
"Foundations" in this context is not generic Python tutorials. Every skill you build in the next four weeks should be directly load-bearing for defense ML projects like Probabilistic Reasoning for Intelligence Signal Monitoring (PRISM) in the future.

Here's the honest picture first: you don't need to become a software engineer. You need to become a **capable analytical programmer** — someone who can translate an operational concept into working code, debug it methodically, and know when a library is doing something wrong. That's a different and more achievable target.

---

## The Four Weeks of Foundations

### **Week 1: Python for Data Analysts**

*Goal: Stop thinking about syntax, start thinking about data*

The gap between "Python basics" and "building PRISM" isn't loops and functions — it's fluency with data structures and the pandas/numpy workflow. This week closes that gap.

**Monday – Tuesday: Numpy**
Work through these specific competencies, in this order:

- Arrays vs lists — why arrays are faster and what that means for you
- Vectorized operations — doing math on entire columns at once without loops
- Broadcasting — how numpy handles mismatched shapes
- Random number generation — you'll use this constantly for synthetic data

Don't read a textbook. Go to the [official NumPy quickstart](https://numpy.org/doc/stable/user/quickstart.html) and then immediately open a Jupyter notebook and replicate every example yourself, then modify it. Modification is the learning mechanism.

**Wednesday – Thursday: Pandas**
This is the most important tool in your stack. Focus on:

- DataFrames: creating, indexing, slicing (`loc` vs `iloc` — understand the difference deeply)
- Filtering rows by condition — you'll do this constantly
- `groupby` and `agg` — aggregating data by category
- Merging DataFrames — joining two data sources on a common key
- Handling missing data — real ISR data is full of gaps

Work through this using a concrete scenario: download a public dataset (the [ACLED conflict dataset](https://acleddata.com/) is free, openly available, and directly relevant to defense analysis). Load it into pandas and answer real questions: how many events per country per month? Which actor types appear most frequently? This keeps it operationally grounded from day one.

**Friday – Weekend: Matplotlib + Seaborn basics**

- Line plots, scatter plots, bar charts, histograms
- Subplots — showing multiple charts together
- Annotating charts — adding labels, thresholds, reference lines
- One Seaborn heatmap — you'll use this for correlation matrices in PRISM

Deliverable by end of Week 1: A Jupyter notebook that loads the ACLED dataset, cleans it, runs basic aggregations, and produces four charts with proper labels and titles. This is your first portfolio artifact — it's small but it proves you can go from raw data to analytical output.

---

### **Week 2: Probability and Bayesian Thinking in Code**

*Goal: Build the mathematical intuition that Layer 1 depends on*

This week is split between math and code equally. You cannot build a Bayesian network you don't understand — you'll just be adjusting numbers without knowing what they mean.

**Monday: Probability fundamentals in code**
Don't read a probability textbook. Instead, *simulate* the concepts:

- Simulate a coin flip 10,000 times with `numpy.random`. Plot the convergence to 0.5. This is the law of large numbers made visible.
- Simulate conditional probability: given that it rained, what's the probability the ground is wet? Build a simple joint probability table in pandas.
- Simulate Bayes' theorem manually: P(A|B) = P(B|A)·P(A) / P(B). Use a disease testing example first (standard and well-documented), then reframe it in intelligence terms: given a communications spike, what's the updated probability of adversary mobilization?

This reframing exercise is important. Do it in writing in your notebook, not just in code.

**Tuesday – Wednesday: Understanding Bayesian Networks conceptually**
Read Chapter 1 of *Probabilistic Graphical Models* (Koller & Friedman) — just the conceptual introduction, not the math proofs. Then read this specific paper: *"Bayesian Networks for Intelligence Analysis"* — search for it, there are several open-access versions from defense research institutions. Take notes on: what do nodes represent? What do edges represent? What does a Conditional Probability Table actually mean operationally?

Then draw by hand (literally, on paper) a small Bayesian network for your drone staging scenario. Don't touch code yet. What are the variables? What causes what? Where is uncertainty? This is the analytical work.

**Thursday – Friday: pgmpy first contact**

- Install `pgmpy` and build the exact network you drew by hand
- Define the DAG structure — just the edges first
- Define two or three CPTs manually — look up the pgmpy documentation carefully here
- Run a simple query: given evidence that SupplyMovement = True, what is P(ThreatElevated)?
- Change the evidence and watch the posterior change

You will hit errors. This is expected and important. When you hit an error, before Googling, read the error message carefully and write in your notebook what you think it means. Then Google. This builds debugging intuition.

**Weekend: PyMC first contact**
PyMC is more powerful but also more complex than pgmpy. This weekend is just orientation:

- Work through the official PyMC "Getting Started" tutorial exactly as written
- Understand the difference between pgmpy (discrete, exact inference) and PyMC (continuous, sampling-based) — write a one-paragraph explanation in your own words
- You don't need to build anything original yet

Deliverable by end of Week 2: A working pgmpy Bayesian network with 5–6 nodes representing your drone staging scenario, with documented CPTs and three query results that you can interpret operationally.

---

### **Week 3: Synthetic Data Generation and JSON Schemas**

*Goal: Build the data infrastructure that the entire project depends on*

This is the most underappreciated week. Every layer of AEGIS-Lite runs on synthetic data. If your synthetic data is naive, your results will be meaningless regardless of how good your models are. Real intelligence data has specific statistical properties — it's bursty, correlated, adversarially shaped — and your generator needs to reflect that.

**Monday – Tuesday: Designing data schemas**
Before writing a single line of generation code, design your data contracts:

For GEOINT proxy records, define the schema:

```
entity_id, timestamp, coordinates_lat, coordinates_lon,
entity_type, detection_confidence, sensor_id, data_age_minutes
```

For OSINT proxy records:

```
report_id, timestamp, source_type, source_credibility_prior,
entity_referenced, narrative_summary, corroboration_count, is_bot_generated
```

For Strategic Indicators:

```
indicator_id, timestamp, indicator_type, signal_strength,
associated_entity, anomaly_score
```

Write these as JSON schemas first. This forces you to think about what each field actually means operationally and what its valid range is. A `detection_confidence` of 1.7 should be impossible. A timestamp from 1995 should be impossible. Defining constraints now prevents silent errors later.

**Wednesday – Thursday: Building the generator**
Now build a Python script that generates realistic synthetic data obeying these schemas:

Key techniques to implement:

- **Temporal clustering**: bot-generated OSINT reports should appear in bursts, not uniformly distributed. Use `numpy.random.exponential` for inter-arrival times to simulate this.
- **Spatial correlation**: entities should appear near each other, not randomly scattered across a continent. Use a Gaussian cluster around a focal point.
- **Correlated signals**: when `ThreatLevel = High`, multiple indicators should fire together, not independently. Build this correlation in explicitly.
- **Adversarial injection**: add a function that injects deceptive records — high apparent credibility, but contradicting the ground truth. You'll need this for red teaming.

**Friday: JSON, CSV, and file I/O**

- Read and write your synthetic data to both JSON and CSV
- Understand when to use each: JSON for nested/hierarchical data, CSV for flat tabular data
- Write a validation function that checks records against your schema and flags violations
- This function will save you hours of debugging later

**Weekend: Version control**
Set up GitHub if you haven't already. This week's deliverable goes in a repo. Learn:

- `git init`, `git add`, `git commit`, `git push` — the basic workflow
- `.gitignore` — what not to commit (data files, environment files)
- Writing a good README — describe what the repo is, what it does, how to run it

Deliverable by end of Week 3: A synthetic data generator producing all three data types, with schema validation, adversarial injection capability, and the whole thing committed to GitHub with a clear README.

---

### **Week 4: Streamlit, Visualization, and Integration Patterns**

*Goal: Learn to surface analytical outputs to a human decision-maker*

**Monday – Tuesday: Streamlit**
Streamlit is how you'll build your dashboards. It's the fastest path from Python script to interactive interface. Work through:

- The official Streamlit tutorial (30 minutes, do it fully)
- Build a simple app that loads your synthetic data, shows a filterable table, and displays a chart
- Add a slider that changes a parameter (e.g., minimum confidence threshold) and updates the chart in real time — this is the interaction pattern you'll use throughout the project
- Add a color-coded status indicator: green/amber/red based on a threshold

This is important: Streamlit is a means, not an end. Spend two days on it, not five.

**Wednesday: Plotly**
Matplotlib is for static analysis. Plotly is for interactive dashboards:

- Line charts with hover information
- Scatter plots with color-coded categories
- A simple network graph visualization using `plotly.graph_objects` — you'll use this to display your Bayesian network

**Thursday: Modular code structure**
This is a software craft skill that will save you significant time in months 2–8:

- Understand Python modules and imports: how to split code across files and import between them
- Build a minimal project structure:

```
aegis-lite/
├── data/
│   └── generator.py
├── layer1/
│   └── bayesian_engine.py
├── dashboard/
│   └── app.py
├── tests/
│   └── test_generator.py
└── README.md
```

- Write one simple unit test using `pytest` — just test that your data generator produces the right schema. This habit becomes valuable when your pipeline has bugs at 11pm.

**Friday: Integration exercise**
Build a complete mini-pipeline that connects everything you've learned this month:

1. Generator produces 100 synthetic OSINT records
2. A simple scoring function flags records above a confidence threshold
3. The scored records feed into a Streamlit dashboard showing a ranked list with a Plotly chart
4. A sidebar slider lets you adjust the threshold and see the list update

This is a toy version of the full system. It's not impressive on its own — but building it will surface every integration problem in a low-stakes environment. Document every problem you hit and how you solved it.

Deliverable by end of Week 4: The mini-pipeline, committed to GitHub, with a Streamlit app that a non-technical person could navigate.

---

## What You Should Be Able to Do by April 1st

After these four weeks, you should be able to:

- Load, clean, filter, and aggregate a dataset without looking anything up
- Build a Bayesian network, parameterize it, and interpret query results operationally
- Generate realistic synthetic data with adversarial properties
- Surface results in an interactive dashboard
- Structure a multi-file Python project and commit it to GitHub

You will not be able to do these things perfectly. That's fine. The threshold for starting Defense ML projects is not perfection — it's *not getting blocked by foundational issues*. If you can complete each week's deliverable, you're ready.

---

## Resources (Specific, Not Generic)

Keep this list short and actually use it rather than collecting resources:

- **NumPy/Pandas**: Official documentation first, then *Python for Data Analysis* by Wes McKinney (the pandas creator) for deeper understanding
- **Bayesian thinking**: *Bayesian Methods for Hackers* — free online, code-first, no heavy math
- **pgmpy**: Official docs + the pgmpy paper (searchable, free) — the paper explains design decisions the docs don't
- **Streamlit**: Official docs only — they're genuinely excellent
- **Git**: *Pro Git* book, Chapters 1–3 only (free at git-scm.com)
- **ACLED dataset**: acleddata.com — free registration, direct download

One final note: track your hours honestly. Four weeks of evenings and weekends is roughly 60–80 hours of real work time. That's enough to hit these targets if the time is focused, but not if it's split across ten different tutorials. Depth on the deliverables beats breadth on the reading list every time.
