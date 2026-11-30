# Study Plan — Python for Data Analytics

**Total:** 203 contact hours · 38 independent hours · 9 assessment hours = 250 hours  
**Credits:** 10  
**Duration:** Dec 1, 2026 – May 8, 2027 (~22 calendar weeks, 21 teaching weeks)

## Course Philosophy

The official syllabus defines the **minimum bar**. This plan enriches each topic with the practical depth students need to actually work with data:

**Beyond the syllabus:**
- **Jupyter Notebooks** as the primary teaching environment from Day 1
- **Data structures** (lists, tuples, dicts, sets) — essential building blocks for pandas
- **Functions and file I/O** — bridge from Python basics to real data work
- **GroupBy and merge** in pandas — standard operations in any real analysis
- **Real-world datasets** from Module 2 onward (Kaggle, sports, government data)
- **Deeper statistics** — correlation, distributions, interpretation of results

**Practice format:**
- Every session has a matching exercise set (🟢🟡🔴 difficulty)
- One project homework per week (Modules 1–4)
- Exercise sets live in `/practicals/module-XX/`, homework in `/practicals/module-XX/homework/`

**Lecture format:**
- 3h sessions (Mon/Tue): ~1h lecture + ~2h practice
- 2h sessions (Wed/Thu): ~45min–1h lecture + ~1h practice
- Lectures kept under 1h; up to 1h15m only for complex material

---

## Schedule

**Academic calendar (Skillwill 2026–2027):**

| Period | Dates | Impact |
|---|---|---|
| Course start | Dec 1, 2026 (Tuesday) | Week 1 is a partial week (Tue–Thu = 7h) |
| Christmas holiday | Dec 28, 2026 – Jan 10, 2027 | 2 weeks off between Weeks 4 and 5 |
| Easter holiday | Apr 30 – May 3, 2027 | 4 days off between Weeks 20 and 21 |
| Course end | May 8, 2027 | Last teaching day: Thu May 6 |

## Hour Distribution by Module

| # | Module | Credits | Contact | Enriched Topics | Weeks |
|---|--------|---------|---------|-----------------|-------|
| 1 | Python Fundamentals | 2 | 40h | Jupyter, data structures, functions, file I/O | 1–5 |
| 2 | Data Analysis with pandas | 3 | 63h | Real datasets, groupby, merge | 6–11 |
| 3 | Numerical Computing + Statistics | 2 | 40h | Descriptive stats, correlation | 11–15 |
| 4 | Visualization | 2 | 40h | Chart selection, seaborn | 15–19 |
| 5 | Full Data Cycle (Capstone) | 1 | 20h | Complete analysis pipeline | 19–21 |
| | **Total** | **10** | **203h** | | |

---

## Module 1 — Python Fundamentals (Weeks 1–5)

**Syllabus requirements:** Variables, data types, operators, conditionals, loops, simple data processing scripts, explain code logic.

**Enrichments:** Jupyter Notebooks, lists/tuples/dicts/sets, functions, file I/O (CSV, JSON), error handling basics.

---

### Week 1 — Python Basics: Setup, Variables, Operators (Dec 1–3)

> Dec 1 is a Tuesday. Partial week (Tue/Wed/Thu = 7h).

**Tuesday 3h — Course Intro + Setup + print()**
- Course intro (30 min): what is data analytics, real job postings, course structure (5 modules), assessment format
- Why Python (15 min): brief history (Guido van Rossum, 1991), Python vs Excel/R, ecosystem overview, job market
- Setup (30 min): Python install (python.org, "Add to PATH"), VS Code or PyCharm, Jupyter/Google Colab, first `.py` file
- print() and syntax (30 min): basic output, `sep`, `end`, multiple arguments, comments (`#`), indentation concept, `.py` vs `.ipynb`
- Practice (~45 min): **Exercise Set 01** — 12 problems on print() and basic syntax
  - 🟢 1–4: print() with text, numbers, sep, end
  - 🟡 5–8: Multi-line output, comments, formatted printing
  - 🔴 9–12: Reproduce specific output patterns

**Wednesday 2h — Variables + Data Types**
- Variables (30 min): naming rules (`snake_case`), assignment with `=`, reassignment, multiple assignment (`a, b = 5, 10`), meaningful names
- Data types (20 min): `int`, `float`, `str`, `bool`, `type()`, dynamic typing, `None`
- Variables in calculations (10 min): simple arithmetic with variables, combined assignment (`+=`, `-=`)
- Practice (~1h): **Exercise Set 02** — 12 problems on variables and types
  - 🟢 1–4: Create variables, check types, print with variables
  - 🟡 5–8: Reassignment, int vs float differences, type() checks, multi-variable math
  - 🔴 9–12: Time conversion (minutes → hours), temperature converter, student profile

**Thursday 2h — input() + Operators**
- input() (20 min): getting user data, always returns `str`, `int(input(...))` pattern
- Arithmetic operators (20 min): `+`, `-`, `*`, `/`, `//`, `%`, `**`, int vs float division, precedence basics
- Comparison operators (10 min): `==`, `!=`, `>`, `<`, `>=`, `<=`
- Simple programs (10 min): combine input + variables + operators + print
- Practice (~1h): **Exercise Set 03** — 12 problems on input() and operators
  - 🟢 1–4: input() for name/age, basic arithmetic, all operator results
  - 🟡 5–8: Calculator with input, precedence puzzles, int vs float division
  - 🔴 9–12: Salary calculator, currency converter, distance formula

> **Homework Week 1:** "My Profile Card" — script using input() to collect name, age, city, hobby; computes age in days and years until 100; prints a formatted profile card. Due Dec 7.

---

### Week 2 — Strings, Conversion, Conditionals, Loops (Dec 7–10)

**Monday 3h — Strings**
- Lecture (~1h): String creation, indexing (`s[0]`, `s[-1]`), slicing (`s[start:stop:step]`), `len()`, `in`. Methods: `upper()`, `lower()`, `strip()`, `replace()`, `split()`, `join()`, `find()`, `count()`, `startswith()`, `endswith()`. f-strings: basic, number formatting (`:.2f`, `:,`, `:.1%`), expressions inside `{}`
- Practice (~2h): **Exercise Set 04** — 15 problems on strings and f-strings
  - 🟢 1–5: Indexing, slicing, len, upper/lower, basic f-string
  - 🟡 6–10: Method chaining, split/join, replace, f-string formatting
  - 🔴 11–15: Text analysis (word count, character frequency), string parsing, formatted reports

**Tuesday 3h — Type Conversion + Logical Operators**
- Lecture (~1h): Type conversion: `int()`, `float()`, `str()`, `bool()`, truthy/falsy values, common errors (`int("3.14")` → ValueError). Logical operators: `and`, `or`, `not`, truth tables, short-circuit evaluation. Full operator precedence: `**` → `* / // %` → `+ -` → comparison → `not` → `and` → `or`. Patterns: `input()` + conversion + calculation
- Practice (~2h): **Exercise Set 05** — 15 problems on conversion and logical operators
  - 🟢 1–5: Type conversions, bool() on various values, simple and/or
  - 🟡 6–10: Conversion chains, precedence puzzles, truthy/falsy checks
  - 🔴 11–15: Input validation patterns, complex boolean expressions, multi-step calculations

**Wednesday 2h — Conditionals**
- Lecture (~1h): `if`/`elif`/`else` syntax and indentation, nested conditions, complex conditions with `and`/`or`/`not`, ternary expression, truthy/falsy patterns
- Practice (~1h): **Exercise Set 06** — 12 problems on conditionals
  - 🟢 1–4: Simple if/else (even/odd, positive/negative, pass/fail)
  - 🟡 5–8: Multi-branch (grade classifier, season from month, BMI category)
  - 🔴 9–12: Nested logic (leap year, triangle validator, tax bracket calculator)

**Thursday 2h — While Loops**
- Lecture (~1h): `while` loop syntax and flow, counter pattern, accumulator pattern, `break` and `continue`, `while True` + `break`, infinite loop safeguards
- Practice (~1h): **Exercise Set 07** — 12 problems on while loops
  - 🟢 1–4: Countdown, sum 1 to N, multiplication table
  - 🟡 5–8: break/continue patterns, input validation loop
  - 🔴 9–12: Digit sum, number guessing game, interactive calculator

> **Homework Week 2:** "Personal Data Calculator" — BMI calculator with categorization, unit converter, age-to-days calculator. Due Dec 14.

---

### Week 3 — For Loops, Lists, Dictionaries (Dec 14–17)

**Monday 3h — For Loops**
- Lecture (~1h): `for` loop, `range(start, stop, step)`, nested loops, `enumerate()`, `zip()`, loop patterns (accumulator, search, filter)
- Practice (~2h): **Exercise Set 08** — 15 problems on for loops
  - 🟢 1–5: range-based loops, iterate strings, sum/factorial
  - 🟡 6–10: enumerate/zip, nested loops (multiplication table, pattern printing)
  - 🔴 11–15: FizzBuzz, prime checker, common elements between two lists

**Tuesday 3h — Lists**
- Lecture (~1h): Creating lists, indexing, slicing, methods (`append`, `insert`, `remove`, `pop`, `sort`, `reverse`, `extend`), `in`, `len`, `min`, `max`, `sum`
- Practice (~2h): **Exercise Set 09** — 15 problems on lists
  - 🟢 1–5: Create, append, access, slice
  - 🟡 6–10: Remove duplicates, find second largest, merge sorted lists
  - 🔴 11–15: Rotate list, flatten nested list, implement a simple stack

**Wednesday 2h — Tuples + Dictionaries**
- Lecture (~1h): Tuples (creation, immutability, packing/unpacking, `a, b = b, a`). Dicts (creation, `[]` and `.get()`, `keys()`, `values()`, `items()`, `update()`, `pop()`, iterating)
- Practice (~1h): **Exercise Set 10** — 12 problems on tuples and dicts
  - 🟢 1–4: Create dicts, access values, add/update keys
  - 🟡 5–8: Word frequency counter, invert a dict, merge dicts
  - 🔴 9–12: Group items by category, nested dict access

**Thursday 2h — List Comprehensions + Sets**
- Lecture (~1h): List comprehensions (basic + conditional), sets (`add`, `remove`, `|`, `&`, `-`), brief dict comprehensions
- Practice (~1h): **Exercise Set 11** — 12 problems on comprehensions and sets
  - 🟢 1–4: Rewrite loops as comprehensions
  - 🟡 5–8: Conditional comprehensions, set operations
  - 🔴 9–12: Nested comprehensions, unique element analysis

> **Homework Week 3:** "Movie Rating Analyzer" — given movie data as a list of dicts, compute stats by genre, top/bottom, format a report. Due Dec 21.

---

### Week 4 — Functions, File I/O, Error Handling (Dec 21–24)

**Monday 3h — Functions**
- Lecture (~1h): `def`, parameters vs arguments, return values (single, multiple via tuple), default arguments, keyword arguments, variable scope, one-line docstrings
- Practice (~2h): **Exercise Set 12** — 15 problems on functions
  - 🟢 1–5: Basic functions (is_even, celsius_to_fahrenheit, greet)
  - 🟡 6–10: Functions with defaults, return multiple values, recursive factorial
  - 🔴 11–15: String utility library, password strength checker

**Tuesday 3h — File I/O**
- Lecture (~1h): `open()`, `with` statement, `read()`/`readline()`/`readlines()`/`write()`, file modes. `csv.reader`/`csv.DictReader`/`csv.writer`. `json.load()`/`json.dump()`. When to use which format
- Practice (~2h): **Exercise Set 13** — 15 problems on file I/O
  - 🟢 1–5: Read text file, count lines/words, write output
  - 🟡 6–10: Read CSV with DictReader, filter rows, write filtered CSV
  - 🔴 11–15: Parse JSON, transform between formats, merge two CSV files

**Wednesday 2h — Error Handling**
- Lecture (~45min): Common errors (`SyntaxError`, `TypeError`, `ValueError`, `KeyError`, `IndexError`), reading tracebacks, `try`/`except`/`else`/`finally`, catching specific exceptions, debugging strategies
- Practice (~1h15m): **Exercise Set 14** — 12 problems on error handling
  - 🟢 1–4: Add try/except to existing code, identify error types
  - 🟡 5–8: Safe division, safe type conversion, safe dict access
  - 🔴 9–12: Debug broken scripts (find and fix bugs)

**Thursday 2h — Putting It Together**
- Lecture (~30min): Code organization — read → clean → process → output. Writing reusable, readable scripts
- Practice (~1.5h): **Exercise Set 15** — 10 mini-scripts combining multiple concepts
  - 🟢 1–3: Read file, compute stats, write report
  - 🟡 4–7: Filter + aggregate data from CSV, formatted output
  - 🔴 8–10: Multi-file processing, combine and analyze

> **Homework Week 4:** "Contact Book" — function-based program: add, search, update, delete contacts stored as a list of dicts. Must use functions and error handling. Due Jan 11 (over Christmas break).

---

### Christmas Holiday — Dec 28, 2026 – Jan 10, 2027

Two weeks off. Students complete the Week 4 homework and review fundamentals.

---

### Week 5 — Review + Assessment (Jan 11–14)

**Monday 3h — Module 1 Review**
- Review (~1h): Rapid-fire review — one example per topic, focus on connections
- Practice (~2h): **Mixed Exercise Set 16** — 15 problems spanning all Module 1 topics (combining loops + dicts + functions, file I/O + error handling, etc.)

**Tuesday 3h — Module 1 Assessment Prep**
- Practice (~3h): Timed assessment simulation — write a complete data processing script

**Wednesday 2h — Module 1 Assessment**
- **Assessment (2h):** Practical task with observation — write a data processing script demonstrating: variables and types, control flow, data structures, functions with error handling, file I/O

**Thursday 2h — Bridge to pandas**
- Preview (~1h): From Python to pandas — what changes, what stays the same. `pip install pandas`, `import pandas as pd`. Quick demo: load CSV, `.head()`, `.describe()`, `.plot()`
- Exploration (~1h): Students load a dataset and explore in notebooks — no graded exercise

---

## Module 2 — Data Analysis with pandas (Weeks 6–11)

**Syllabus requirements:** Load data from CSV/Excel, work with DataFrame and Series, filtering/sorting/transformation, handle missing data.

**Enrichments:** Real-world datasets, groupby, merge/join, pivot tables, apply/lambda, method chaining, string operations.

**Datasets:** From Week 6 onward, all exercises use **real datasets** (Kaggle Superstore, sports data, ecommerce data).

---

### Week 6 — pandas Fundamentals (Jan 18–21)

**Monday 3h — Series + DataFrames**
- Lecture (~1h): What is pandas, why it's the backbone of data analytics. Series (creation, indexing, vectorized ops). DataFrame (creation from dicts, attributes: `shape`, `dtypes`, `columns`, `index`, `values`)
- Practice (~2h): **Exercise Set 17** — 15 problems on Series and DataFrames

**Tuesday 3h — Loading Data + Exploration**
- Lecture (~1h): `pd.read_csv()` (key params: `sep`, `header`, `names`, `index_col`, `usecols`, `dtype`, `nrows`), `pd.read_excel()`, `to_csv()` with `index=False`. Exploration: `head()`, `tail()`, `sample()`, `info()`, `describe()`, `value_counts()`, `nunique()`
- Practice (~2h): **Exercise Set 18** — 15 problems on loading and exploring
  - Dataset: Kaggle Superstore Sales (the class's reference dataset for Weeks 6–9)

**Wednesday 2h — Indexing & Selection**
- Lecture (~1h): Column selection (single, multiple), `loc[]` (label-based), `iloc[]` (position-based), setting values
- Practice (~1h): **Exercise Set 19** — 12 problems on indexing and selection

**Thursday 2h — Column Operations + Sorting**
- Lecture (~1h): `sort_values()` (single/multi-column), `nlargest()`/`nsmallest()`. Adding columns (direct assignment, computed), renaming (`rename(columns={})`), dropping (`drop(columns=[])`)
- Practice (~1h): **Exercise Set 20** — 12 problems on sorting and column operations

> **Homework Week 6:** "Dataset Explorer" — load the Superstore dataset, produce a data profile report (shape, types, nulls, distributions, observations) in a Jupyter Notebook. Due Jan 25.

---

### Week 7 — Filtering, Transformations, Strings (Jan 25–28)

**Monday 3h — Boolean Indexing & Filtering**
- Lecture (~1h): Boolean indexing (single/combined conditions), `&`, `|`, `~` with parentheses, `isin()`, `between()`, `.str.contains()`, `query()`
- Practice (~2h): **Exercise Set 21** — 15 problems on filtering (using Superstore data)

**Tuesday 3h — apply() + String Operations**
- Lecture (~1h): `apply()` on columns and rows, `map()`, `replace()`, lambda with apply. `.str` accessor: `lower()`, `upper()`, `strip()`, `replace()`, `split()`, `contains()`
- Practice (~2h): **Exercise Set 22** — 15 problems on apply and string operations

**Wednesday 2h — Data Types + Dates**
- Lecture (~1h): `astype()`, `pd.to_numeric(errors='coerce')`, `pd.to_datetime()`, `.dt` accessor (`year`, `month`, `day`, `dayofweek`), date arithmetic
- Practice (~1h): **Exercise Set 23** — 12 problems on type conversion and dates

**Thursday 2h — Combining Skills Practice**
- Practice (~2h): **Exercise Set 24** — 12 problems combining filtering + sorting + columns + string ops on real data

> **Homework Week 7:** "Sports Data Analysis" — using real sports data: filter by team/position, compute per-game stats, create computed columns, clean player names. Due Feb 1.

---

### Week 8 — Missing Data + GroupBy (Feb 1–4)

**Monday 3h — Missing Data**
- Lecture (~1h): What is NaN/None, how they propagate. Detection: `isna()`, `notna()`, `isna().sum()`, `isna().mean()`. Dropping: `dropna()` (`how`, `thresh`, `subset`). Filling: `fillna()` (constant, ffill/bfill, mean/median). Strategy: when to drop vs fill
- Practice (~2h): **Exercise Set 25** — 15 problems on missing data

**Tuesday 3h — GroupBy I — Split-Apply-Combine**
- Lecture (~1h): Concept: split → apply → combine. `groupby()` (single/multiple columns). Aggregation: `sum()`, `mean()`, `count()`, `min()`, `max()`, `std()`. `size()` vs `count()`
- Practice (~2h): **Exercise Set 26** — 15 problems on groupby basics

**Wednesday 2h — GroupBy II — Advanced Aggregation**
- Lecture (~1h): `.agg()` with multiple/named functions, `transform()` (same-size output — group percentages), `filter()` (keep groups by condition)
- Practice (~1h): **Exercise Set 27** — 12 problems on advanced groupby

**Thursday 2h — Practice: Missing Data + GroupBy**
- Practice (~2h): **Exercise Set 28** — 12 problems combining missing data handling + groupby on real data

> **Homework Week 8:** "Data Cleaning Challenge" — given a messy dataset, clean it step by step, document every decision in markdown, export clean version. Due Feb 8.

---

### Week 9 — Merging, Reshaping, Integration (Feb 8–11)

**Monday 3h — Merge & Join**
- Lecture (~1h): `pd.merge()` — `how` (inner, left, right, outer), `on`/`left_on`/`right_on`, `suffixes`, `indicator=True`
- Practice (~2h): **Exercise Set 29** — 15 problems on merging (ecommerce: orders + customers + products)

**Tuesday 3h — Concat + Pivot Tables**
- Lecture (~1h): `pd.concat()` (vertical/horizontal, `ignore_index`). `pivot_table()` (`values`, `index`, `columns`, `aggfunc`, `margins`). `melt()` (wide→long)
- Practice (~2h): **Exercise Set 30** — 15 problems on concat and pivot

**Wednesday 2h — Method Chaining + Quick Plotting**
- Lecture (~1h): Method chaining (`df.query().groupby().agg().sort_values()`). `df.plot()` for quick EDA (line, bar, hist, scatter, box)
- Practice (~1h): **Exercise Set 31** — 12 problems on chaining and quick plots

**Thursday 2h — End-to-End Practice**
- Practice (~2h): **Exercise Set 32** — 8 mini-analyses combining all pandas skills

> **Homework Week 9:** "Multi-Source Integration" — merge 3 related datasets, handle mismatched keys, pivot summary, include pandas plots. Due Feb 15.

---

### Week 10 — pandas Practice + Review (Feb 15–18)

**Monday 3h — Practice Session I**
- Practice (~3h): **Exercise Set 33** — complete analysis on a new real-world dataset (load → clean → explore → analyze → visualize)

**Tuesday 3h — Practice Session II**
- Practice (~3h): **Exercise Set 34** — another complete analysis, focus on method chaining and interpretation

**Wednesday 2h — Module 2 Review**
- Review (~1h): Rapid-fire review of all pandas topics
- Practice (~1h): **Mixed Exercise Set 35** — 12 problems spanning all pandas skills

**Thursday 2h — Assessment Prep**
- Practice (~2h): Timed assessment simulation — Module 2 format

> **Homework Week 10:** "Comprehensive pandas Project" — full analysis on a dataset of choice: load → clean → analyze → visualize. Due Feb 22.

---

### Week 11 — pandas Assessment + numpy Begins (Feb 22–25)

**Monday 3h — Module 2 Assessment**
- **Assessment (2h):** Practical task — load a dataset, clean it, filter/sort/groupby/merge, handle missing data, create a pivot summary, export results
- Buffer (1h)

**Tuesday 3h — Introduction to numpy**
- Lecture (~1h): What is numpy, vectorized computation. Array creation: `np.array()`, `np.zeros()`, `np.ones()`, `np.arange()`, `np.linspace()`. Properties: `shape`, `dtype`, `ndim`. Array vs list performance (`%timeit`)
- Practice (~2h): **Exercise Set 36** — 15 problems on array creation

**Wednesday 2h — Array Indexing + Operations**
- Lecture (~1h): 1D/2D indexing and slicing, `reshape()`, `.T`. Element-wise operations (`+`, `-`, `*`, `/`). Broadcasting basics (scalar+array, 1D+2D)
- Practice (~1h): **Exercise Set 37** — 12 problems on indexing and operations

**Thursday 2h — Universal Functions + Boolean Arrays**
- Lecture (~1h): ufuncs (`np.sqrt`, `np.exp`, `np.log`, `np.abs`, `np.round`). Comparison ops on arrays → boolean arrays. `np.where(condition, x, y)`, `np.any()`, `np.all()`
- Practice (~1h): **Exercise Set 38** — 12 problems on ufuncs and boolean operations

> **Homework Week 11:** "numpy Warm-up" — create arrays from formulas, vectorized computations, compare execution times with `%timeit`. Due Mar 1.

---

## Module 3 — Numerical Computing + Statistics (Weeks 11 Tue – 15)

**Syllabus requirements:** Create and process numpy arrays, mathematical and statistical operations, interpret results.

**Enrichments:** Descriptive statistics in depth, correlation, boolean masking, random numbers, numpy + pandas integration.

**Note:** Module 3 starts Tuesday of Week 11 after the pandas assessment.

---

### Week 12 — Descriptive Statistics + Correlation (Mar 1–4)

**Monday 3h — Descriptive Statistics**
- Lecture (~1h): `np.mean()`, `np.median()`, `np.std()`, `np.var()`, `np.min()`, `np.max()`, `np.argmin()`, `np.argmax()`, `np.sum()`, `np.cumsum()`, `np.percentile()`. The `axis` parameter. When mean vs median matters
- Practice (~2h): **Exercise Set 39** — 15 problems on descriptive statistics

**Tuesday 3h — Correlation + Boolean Masking**
- Lecture (~1h): `np.corrcoef()`, interpreting correlation (strong/weak, positive/negative), correlation ≠ causation. Boolean indexing on arrays, combining conditions (`&`, `|`, `~`), `np.count_nonzero()`
- Practice (~2h): **Exercise Set 40** — 15 problems on correlation and masking

**Wednesday 2h — Random Numbers**
- Lecture (~1h): `np.random.default_rng()`, `rng.random()`, `rng.integers()`, `rng.normal()`, `rng.choice()`, `rng.shuffle()`. Seeds for reproducibility. Generating synthetic data for testing
- Practice (~1h): **Exercise Set 41** — 12 problems on random numbers and sampling

**Thursday 2h — Histograms + Binning**
- Lecture (~1h): `np.histogram()`, `np.digitize()`, weighted averages (`np.average(arr, weights=w)`), distribution shapes (normal, skewed, bimodal)
- Practice (~1h): **Exercise Set 42** — 12 problems on binning and distributions

> **Homework Week 12:** "Statistical Analysis" — given a dataset as arrays, compute descriptive stats, correlation matrix, detect outliers, write findings in a Jupyter Notebook. Due Mar 8.

---

### Week 13 — numpy + pandas Integration (Mar 8–11)

**Monday 3h — numpy + pandas Integration**
- Lecture (~1h): `.values`, `.to_numpy()`, vectorized column operations with numpy functions, `np.where()`/`np.select()` for conditional columns in pandas, performance comparison (numpy vs apply vs loops)
- Practice (~2h): **Exercise Set 43** — 15 problems on integration

**Tuesday 3h — Comprehensive Practice**
- Practice (~3h): **Exercise Set 44** — 10 scenario-based problems using numpy + pandas together (compute, interpret, explain)

**Wednesday 2h — Practice (continued)**
- Practice (~2h): **Exercise Set 45** — 8 end-to-end problems with interpretation focus

**Thursday 2h — Module 3 Review**
- Review (~1h): Rapid-fire review of all numpy + statistics topics
- Practice (~1h): **Mixed Exercise Set 46** — 12 problems spanning all numpy topics

> **Homework Week 13:** "numpy Statistical Toolkit" — full statistical analysis: descriptive stats, correlation, outlier detection, write summary. Due Mar 15.

---

### Week 14 — numpy Review (Mar 15–18)

**Monday 3h — Assessment Prep I**
- Practice (~3h): Timed assessment simulation — Module 3 format

**Tuesday 3h — Assessment Prep II**
- Practice (~3h): Additional practice, focus on interpretation (what does this correlation mean? is this outlier real?)

**Wednesday 2h — Module 3 Review (continued)**
- Review (~1h): Address remaining weak spots
- Practice (~1h): **Mixed Exercise Set 47** — 12 problems, timed

**Thursday 2h — Module 3 Assessment Prep**
- Practice (~2h): Final practice, mixed computation + interpretation

> **Homework Week 14:** None — focus on assessment prep.

---

### Week 15 — numpy Assessment + matplotlib Begins (Mar 22–25)

**Monday 3h — Module 3 Assessment**
- **Assessment (2h):** Practical task — create arrays, perform statistical operations, compute correlation, interpret results in context. Must include both computation AND written interpretation
- Buffer (1h)

**Tuesday 3h — Introduction to matplotlib**
- Lecture (~1h): `import matplotlib.pyplot as plt`, figure/axes objects (`fig, ax = plt.subplots()`), basic line plot, customization (color, linewidth, marker, label), `ax.legend()`, labels/title, `%matplotlib inline`
- Practice (~2h): **Exercise Set 48** — 12 problems on line charts
  - Multi-line comparisons, annotations, time series

**Wednesday 2h — Bar Charts**
- Lecture (~1h): `ax.bar()`, `ax.barh()`, grouped bars, stacked bars, adding value labels
- Practice (~1h): **Exercise Set 49** — 12 problems on bar charts

**Thursday 2h — Scatter Plots**
- Lecture (~1h): `ax.scatter()`, color/size/alpha for multi-variable encoding, colorbar, identifying correlation visually
- Practice (~1h): **Exercise Set 50** — 12 problems on scatter plots

---

## Module 4 — Visualization (Weeks 15 Tue – 19)

**Syllabus requirements:** Create diagrams with matplotlib/seaborn, choose appropriate visual form, interpret visual results.

**Enrichments:** Subplots and layouts, chart customization, seaborn as complement to matplotlib, chart selection decision framework.

**Note:** Module 4 starts Tuesday of Week 15. Every exercise produces a saved chart (`.png`).

---

### Week 16 — Chart Types + Customization (Mar 29 – Apr 1)

**Monday 3h — Histograms + Box Plots**
- Lecture (~1h): Histograms: `ax.hist()`, bins, overlapping. Box plots: `ax.boxplot()` — quartiles, whiskers, outliers. When to use each for distribution analysis
- Practice (~2h): **Exercise Set 51** — 15 problems on histograms and box plots

**Tuesday 3h — Heatmaps + Other Types + Customization**
- Lecture (~1h): Heatmaps: `ax.imshow()` with colorbar. Pie charts and when NOT to use them. Figure size, colors (named, hex, colormaps), fonts, grid, tick formatting/rotation, annotations (`ax.annotate()`, `ax.text()`), removing spines, `plt.style.use()`
- Practice (~2h): **Exercise Set 52** — 15 problems on heatmaps, other types, and customization

**Wednesday 2h — Subplots + Layouts**
- Lecture (~1h): `plt.subplots(nrows, ncols)`, `fig.suptitle()`, shared axes, `plt.tight_layout()`
- Practice (~1h): **Exercise Set 53** — 12 problems on subplots and layouts

**Thursday 2h — Introduction to seaborn**
- Lecture (~1h): What is seaborn, built-in themes. Distribution: `sns.histplot()`, `sns.kdeplot()`. Relational: `sns.scatterplot()`, `sns.lineplot()` with `hue`/`size`/`style`. Categorical: `sns.barplot()`, `sns.boxplot()`, `sns.violinplot()`
- Practice (~1h): **Exercise Set 54** — 12 problems on seaborn basics

> **Homework Week 16:** "Chart Collection" — one polished example of each chart type (line, bar, scatter, histogram, box plot, heatmap), saved as PNGs. Each with clear title and labels. Due Apr 5.

---

### Week 17 — seaborn + Chart Selection (Apr 5–8)

**Monday 3h — seaborn Advanced**
- Lecture (~1h): Figure-level functions: `sns.catplot()`, `sns.relplot()`, `sns.displot()` with `col`/`row` faceting. `sns.pairplot()`. `sns.heatmap()` (annotated correlation matrices). `sns.jointplot()`
- Practice (~2h): **Exercise Set 55** — 15 problems on advanced seaborn

**Tuesday 3h — Choosing the Right Chart + Interpretation**
- Lecture (~1h): Decision framework (comparison → bar, distribution → histogram/box, relationship → scatter, trend → line, composition → stacked bar). Common mistakes: 3D charts, misleading scales, truncated axes. Color accessibility: colorblind-safe palettes. How to read and interpret charts, making them self-explanatory
- Practice (~2h): **Exercise Set 56** — 15 problems on chart selection and interpretation
  - 🟢 1–5: Given data, choose the correct chart type
  - 🟡 6–10: Spot what's wrong with given (bad) charts, fix them
  - 🔴 11–15: Given a dataset, choose 3 charts that tell a complete story, write interpretation

**Wednesday 2h — End-to-End Visual Analysis**
- Practice (~2h): **Exercise Set 57** — comprehensive: explore a dataset with 5+ charts, write findings in markdown

**Thursday 2h — Practice (continued)**
- Practice (~2h): **Exercise Set 58** — given a dataset and a question, create appropriate charts, annotate, interpret

> **Homework Week 17:** "Seaborn Collection" — recreate Week 16 charts using seaborn where applicable, plus create a pairplot, faceted plot, and annotated heatmap. Due Apr 12.

---

### Week 18 — Visualization Review (Apr 12–15)

**Monday 3h — Practice Session**
- Practice (~3h): **Exercise Set 59** — full visual analysis workflow on a fresh dataset

**Tuesday 3h — Module 4 Review**
- Review (~1h): Rapid-fire review of all visualization topics
- Practice (~2h): **Mixed Exercise Set 60** — 12 problems spanning all chart types and both libraries

**Wednesday 2h — Assessment Prep**
- Practice (~2h): Timed assessment simulation

**Thursday 2h — Assessment Prep (continued)**
- Practice (~2h): Additional timed practice

> **Homework Week 18:** None — focus on assessment prep and begin browsing datasets for capstone.

---

### Week 19 — Visualization Assessment + Capstone Begins (Apr 19–22)

**Monday 3h — Module 4 Assessment**
- **Assessment (2h):** Practical task — given a dataset, create appropriate visualizations with matplotlib/seaborn, customize for clarity, choose correct chart types, write interpretation
- Buffer (1h)

**Tuesday 3h — Capstone Introduction**
- Lecture (~1h): Full data pipeline overview (load → clean → explore → analyze → visualize). Capstone requirements: real dataset, cleaning with documented decisions, pandas + numpy analysis, 3+ visualizations, written summary, Jupyter Notebook
- Workshop (~2h): Browse datasets, begin selection, discuss analysis questions

**Wednesday 2h — Dataset Selection + Plan**
- Workshop (~2h): Finalize dataset, write project outline (questions, expected steps, planned visualizations), initial data loading and exploration

**Thursday 2h — Capstone: Data Sourcing**
- Workshop (~2h): Begin loading and cleaning data, document initial observations

> **Recommended capstone datasets:**
> - Kaggle (usability ≥ 7.0): Telco Churn, World Happiness Report, Airbnb listings, Spotify tracks
> - Sports: FIFA player stats, NBA season data, Olympic history
> - Economics: World Bank indicators, Georgian National Statistics (Geostat)
> - Personal: Spotify listening history, screen time export

---

## Module 5 — Full Data Cycle: Capstone (Weeks 19 Tue – 21)

**Syllabus requirements:** Integrate pandas, numpy, and visualization. Complete data processing pipeline. Prepare structured results. Present and explain analysis.

**Format:** Entirely project-based — no exercise sets. Students work on their capstone project with instructor guidance.

---

### Week 20 — Capstone: Building the Pipeline (Apr 26–29)

**Monday 3h — Data Cleaning**
- Workshop: Clean dataset (missing data, dtypes, text standardization, duplicates), document decisions in markdown. Instructor circulates and reviews

**Tuesday 3h — Data Analysis**
- Workshop: Filtering and subsetting, groupby analysis, statistical computations, document key findings

**Wednesday 2h — Data Visualization**
- Workshop: Create visualizations for each finding, choose appropriate chart types, add titles/labels/annotations, create multi-panel summary

**Thursday 2h — Presentation Prep**
- Workshop: Structure presentation (problem → approach → findings → conclusions), write summary, practice presenting (focus on insights, not code), final polish

> **Homework:** Finalize capstone, polish visualizations, write executive summary, prepare presentation (5–8 min). Due May 4.

---

### Easter Holiday — Apr 30 – May 3, 2027

Four days off. Students finalize their capstone presentations.

---

### Week 21 — Presentations + Final Assessment (May 4–6)

> Easter break ends May 3 (Monday). This is a partial week (Tue/Wed/Thu = 7h).

**Tuesday 3h — Student Presentations**
- Each student presents their complete analysis (5–8 min): problem → approach → findings → recommendation
- Must demonstrate: data sourcing, cleaning decisions, pandas+numpy analysis, visualization
- Class Q&A after each presentation

**Wednesday 2h — Final Assessment**
- **Final Assessment (1h):** Individual practical task — given a small new dataset, perform a complete mini-analysis (load → clean → analyze → visualize → interpret)
- Wrap-up (1h): Course recap, certificate discussion

**Thursday 2h — Buffer / Overflow**
- Buffer for: presentation overflow, assessment makeup, individual feedback
- If not needed: advanced topics preview — Plotly for interactive charts, `requests` for APIs, intro to scikit-learn

---

## Notes

### Calendar
- **Dec 1, 2026 is a Tuesday** — Week 1 is a partial 3-day week (Tue/Wed/Thu)
- **Christmas break (Dec 28 – Jan 10):** Between Weeks 4 and 5. Students review and complete homework
- **Easter break (Apr 30 – May 3):** Between capstone building and presentations
- **Teaching sessions:** 10h/week in full weeks (Mon 3h + Tue 3h + Wed 2h + Thu 2h). Partial weeks noted individually

### Enrichments Beyond Syllabus
- **Jupyter Notebooks**: industry-standard environment from Day 1
- **Data structures** (lists, tuples, dicts, sets): essential for understanding DataFrames
- **Functions and file I/O**: necessary bridge to pandas data loading
- **GroupBy and merge**: standard real-world analysis operations
- **Real-world datasets**: Kaggle, sports, government data from Module 2 onward
- **Deeper statistics**: correlation, interpretation, outlier detection

### Practice & Assessment
- **Exercise sets:** ~60 structured sets + capstone project across all modules
- **Difficulty tiers:** 🟢 Easy → 🟡 Medium → 🔴 Hard in every set
- **Homework:** One take-home project per week (Modules 1–4)
- **Assessment:** Practical task with observation at the end of each module

### Datasets
- **Module 1:** Synthetic data for learning syntax
- **Module 2:** Real datasets — Kaggle Superstore (Weeks 6–9), ecommerce multi-table data (Week 9), new dataset (Week 10)
- **Module 3:** Statistical datasets — survey results, World Bank indicators
- **Module 4:** Sports, music, climate, or economic data
- **Module 5:** Student's choice for capstone
