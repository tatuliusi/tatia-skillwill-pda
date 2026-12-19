# Comprehensive Prompt: Teaching Course Repository Setup

> Copy everything below the line, fill in the `[PLACEHOLDERS]`, delete sections that don't apply, and give it to Claude in a fresh conversation.

---

## Context

I'm a lecturer at [INSTITUTION_NAME]. I'm building a teaching repository for a course I'll be delivering. The repo is my personal knowledge base — it holds everything I need to teach: the study plan, lecture notes, exercise sets, homework assignments, and classroom management materials. Students never see this repo directly; I teach from it.

**Course details:**

- **Subject:** [SUBJECT_NAME] (e.g., "Python for Data Analytics", "Web Development with JavaScript", "Database Design with SQL")
- **Institution:** [INSTITUTION_NAME]
- **Teaching language:** [LANGUAGE — e.g., "Georgian (ქართული) for all student-facing content (lectures, exercises, homework); English for repo structure, filenames, and internal notes"]
- **Duration:** [START_DATE] – [END_DATE] (~[N] calendar weeks, [N] teaching weeks + [N] orientation)
- **Credits:** [N]
- **Total hours:** [N] contact hours · [N] independent hours · [N] assessment hours = [N] total
- **Weekly schedule:**
  - [DAY1] [DURATION] (e.g., "Monday 3h: ~1.5h lecture + 1.5h practice")
  - [DAY2] [DURATION]
  - [DAY3] [DURATION]
  - [DAY4] [DURATION]
  - Total: [N]h/week

**Academic calendar — holidays and breaks:**

| Period | Dates | Impact on schedule |
|---|---|---|
| Course start | [DATE] ([DAY]) | [e.g., "Orientation is a partial week (Tue–Thu)"] |
| [HOLIDAY_1] | [DATES] | [e.g., "2 weeks off between Weeks 3 and 4"] |
| [HOLIDAY_2] | [DATE] ([DAY]) | [e.g., "Week 5: lose 1 session (3h)"] |
| ... | ... | ... |
| Course end | [DATE] | [e.g., "Last teaching day: Thu May 6"] |

**Official syllabus / curriculum outline:**

[Paste the official syllabus or curriculum here — the minimum topics the institution requires. This can be a bulleted list, a table, or a document excerpt. The study plan will cover AT LEAST everything listed here, plus enrichments that go beyond the minimum where the job market or best practices demand it.]

```
[PASTE SYLLABUS HERE]
```

**My enrichments beyond the syllabus:**

[List topics you want to add that the official syllabus doesn't require. Explain WHY each one matters — connect it to job readiness, later topics in the course, or industry standards.]

- [TOPIC_1]: [WHY]
- [TOPIC_2]: [WHY]
- ...

---

## What I Need Built

### Phase 1 — Study Plan (`syllabus/study-plan.md`)

Create a comprehensive, session-by-session study plan for the entire course. This is the master document everything else is built from.

**Structure requirements:**

1. **Course header:** subject, total hours breakdown, credits, duration, institution
2. **Course philosophy:** what goes beyond the syllabus and why; engagement approach (exercise format, homework format, scaffolding progression)
3. **Schedule overview:** session format per weekday, academic calendar table with holidays and their impact
4. **Hour distribution table:** modules, credits per module, contact hours, enriched topics, week ranges
5. **Module sections** (one per module), each containing:
   - Practice format description (where exercise sets live, difficulty tier system)
   - Homework format description (where homework lives, what's expected)
   - Dataset progression (if applicable — what data sources are used)
6. **Week sections** (one per teaching week), each containing:
   - Week title and topic summary
   - Holiday warnings if any sessions are lost that week
   - **Per-session breakdown** with:
     - Day, duration, topic title
     - Lecture portion: bullet list of specific concepts/skills taught, in teaching order
     - Practice portion: exercise set number, problem count, difficulty breakdown with specific example problems at each tier
   - **Homework assignment** at the end of each week: title, description of the deliverable, which concepts it integrates, due date
7. **Notes section:** calendar notes, enrichment summary, practice/assessment totals, dataset progression summary

**Content requirements:**

- Every lecture session gets a matching exercise set. No lecture without practice.
- Exercise sets use a 3-tier difficulty system:
  - 🟢 Easy (apply the concept directly)
  - 🟡 Medium (combine concepts, solve multi-step problems)
  - 🔴 Hard (real-world application, creative problem-solving, LeetCode-style)
- Exercise set sizes: [12–15] problems for [3h sessions], [10–12] for [2h sessions] (adjust to your session lengths)
- Homework is one project per week — cumulative, practical, builds on what was just taught
- Each module ends with a review week and an assessment
- Include a capstone / final project in the last module
- Scaffolded progression: guided exercises early → structured work in the middle → independent analysis/work later
- Number exercise sets sequentially across the entire course (Set 01, Set 02, ..., not restarting per module)
- Due dates for homework should account for holidays and breaks

**Calendar rules:**

- When a holiday falls on a teaching day, explicitly mark it (❌ [Holiday name]) and note the reduced session count for that week
- Adjust content volume for short weeks — don't try to cram a full week into 3 sessions
- Place breaks strategically (e.g., use a 2-week holiday for students to consolidate + complete a bigger homework)
- Final assessment should be before or on the last teaching day, not after

---

### Phase 2 — Repository Structure

After the study plan is complete, set up the full repository.

**Directory structure:**

```
[REPO_NAME]/
├── .gitignore
├── CLAUDE.md                           # Project rules for Claude Code
├── README.md                           # Repo overview
├── syllabus/
│   └── study-plan.md                   # The master study plan (Phase 1)
├── lectures/
│   ├── module-01/
│   │   ├── week-01-[day]-[topic-slug].md
│   │   ├── week-01-[day]-[topic-slug].md
│   │   ├── week-02-[day]-[topic-slug].md
│   │   └── ...
│   ├── module-02/
│   │   └── ...
│   └── ...
├── practicals/
│   ├── module-01/
│   │   ├── exercise-set-01-[topic-slug].md
│   │   ├── exercise-set-02-[topic-slug].md
│   │   ├── homework/
│   │   │   ├── week-01-[homework-slug].md
│   │   │   └── ...
│   │   └── ...
│   ├── module-02/
│   │   └── ...
│   └── ...
├── datasets/                           # Sample data files for exercises
│   ├── module-02/
│   │   └── ...
│   └── ...
├── solutions/                          # Answer keys (optional, for instructor reference)
│   ├── module-01/
│   │   └── ...
│   └── ...
└── resources/
    └── student-resources.md            # Curated free learning resources
```

**Naming conventions:**

- Filenames: lowercase, hyphens, descriptive slugs
- Lectures: `week-[NN]-[day]-[topic-slug].md` (e.g., `week-01-mon-setup-variables-operators.md`)
- Exercise sets: `exercise-set-[NN]-[topic-slug].md` (e.g., `exercise-set-01-variables-types-operators.md`)
- Homework: `week-[NN]-[homework-slug].md` (e.g., `week-01-personal-data-calculator.md`)
- Day abbreviations: `mon`, `tue`, `wed`, `thu`, `fri`, `sat`, `sun`

**File content standards:**

**Lecture files** must follow this structure:
```markdown
# [Lecture Title in TEACHING_LANGUAGE]

**[Week N] | [Day] | [Time range] ([Duration])**
**Lecture: [X]h | Practice: [X]h**

---

## [Section N]. [Topic] ([Duration])

### Key Concepts
- Bulleted list of what students learn

### Code Examples
- Complete, runnable examples with comments in TEACHING_LANGUAGE
- Show the concept, then show common mistakes
- Build from simple → complex within each section

### Common Mistakes
- What students typically get wrong
- The error message they'll see
- How to fix it

### Connection to [FIELD/INDUSTRY]
- Why this matters for their career / later in the course
- Brief, concrete, motivating

> **Transition:** [One sentence connecting this topic to the next section]
```

**Exercise set files** must follow this structure:
```markdown
# Exercise Set [NN] — [Topic]

## Instructions
- Work through problems in order
- 🟢 = Easy, 🟡 = Medium, 🔴 = Hard
- [Where to write solutions]
- [How to verify]

---

## 🟢 Easy

### Problem 1: [Descriptive Title]
[Clear problem statement]

**Expected output:**
```
[Exact expected output]
```

---
[... more problems ...]

## 🟡 Medium
[... problems ...]

## 🔴 Hard
[... problems ...]
```

**Homework files** must follow this structure:
```markdown
# Homework — Week [N]: [Title]

**Due date:** [DATE]
**Filename:** [expected filename]

---

## Description
[What they're building and why it matters]

## Part 1: [Section] (Required)
### Task
[Numbered steps]
### Expected Output
[Example of what good output looks like]

## Part 2: [Section] (Required)
[...]

## Part [N]: [Section] (Bonus)
[...]

## Grading Criteria
- [What you're looking for]
```

---

### Phase 3 — CLAUDE.md (Project Rules)

Create a `CLAUDE.md` at the repo root with these rules:

```markdown
# CLAUDE.md

## Project Overview
[One paragraph: what this repo is, who it's for]

## Content Language
- All student-facing content (lectures, exercises, homework): [TEACHING_LANGUAGE]
- Repo structure, filenames, commit messages, internal notes: English

## File Conventions
- Filenames: lowercase, hyphens, no spaces
- Lectures: `lectures/module-[NN]/week-[NN]-[day]-[topic].md`
- Exercise sets: `practicals/module-[NN]/exercise-set-[NN]-[topic].md`
- Homework: `practicals/module-[NN]/homework/week-[NN]-[topic].md`
- Exercise sets are numbered sequentially across the entire course

## Content Standards
- Every lecture section has: key concepts, code examples, common mistakes, real-world connection
- Exercise sets use 🟢🟡🔴 difficulty tiers
- Every problem has an expected output block
- Homework integrates that week's topics into a single project
- Code examples must be complete and runnable
- No placeholder content — every file must be ready to teach from

## Git
- Commit prefix: `feat:` for new content, `fix:` for corrections, `chore:` for structure/config
- Lowercase, one-line messages, no co-author tags
- Commit per logical unit (one lecture, one exercise set, one homework)

## Study Plan
- `syllabus/study-plan.md` is the single source of truth
- All lecture topics, exercise set descriptions, and homework assignments must match it exactly
- When generating content, follow the study plan — don't improvise topics or reorder
```

---

### Phase 4 — Content Generation Order

Generate content week by week, in this order for each week:

1. **Lecture files** (all sessions for that week) — following the study plan exactly
2. **Exercise sets** (matching each lecture) — problems must use concepts from that session's lecture, not future ones
3. **Homework** (one per week) — integrates all of that week's topics

Do NOT generate all lectures first and then all exercises. Go week by week so the content stays coherent and builds properly.

Before generating each week, re-read the study plan section for that week to ensure alignment.

---

### Phase 5 — Supporting Files

**README.md:**
```markdown
# [COURSE_NAME] - [INSTITUTION]

> [One-line description]

## Overview
[2–3 sentences about what this repo is]

## Repository Structure
[Accurate tree matching the actual directory structure]

## Tech Stack
- [Language/tools]
- [Libraries]
- [IDE]

## Status
🟢 Active — materials are added week by week.
```

**resources/student-resources.md:**
- Curated list of free resources organized by category:
  - Interactive tutorials (browser-based, no install)
  - Video courses (YouTube, free platforms)
  - Official documentation
  - Practice platforms
  - Community/forums
- Each resource: link, what it is, why it's useful
- In [TEACHING_LANGUAGE] or bilingual depending on student level

**.gitignore:**
- Virtual environments
- IDE config
- Language-specific build artifacts
- Large data files (CSV, Excel, Parquet, etc.)
- OS files
- Environment variables

---

## Execution Instructions

1. Start with Phase 1 (study plan). Get it reviewed and approved before moving on.
2. Set up the repo structure (Phase 2 directories, Phase 3 CLAUDE.md, Phase 5 supporting files).
3. Generate content week by week (Phase 4), committing after each logical unit.
4. After each module's content is complete, review for consistency: do exercise sets match lectures? Do homework assignments reference the right concepts? Are due dates correct?

Do NOT try to generate the entire course in one shot. Work module by module, week by week. This is a [N]-week course — pace the generation across multiple sessions if needed.

---

## Quality Checklist (apply to every file)

- [ ] Matches the study plan exactly (topics, order, timing)
- [ ] Code examples are complete and runnable (no `...` placeholders)
- [ ] Every exercise has a clear expected output
- [ ] Difficulty progression within each set (🟢 → 🟡 → 🔴 is real, not just labeled)
- [ ] Homework integrates multiple concepts from that week
- [ ] No forward references (don't use concepts that haven't been taught yet)
- [ ] Timing adds up (lecture + practice = session duration)
- [ ] Common mistakes section reflects real student errors, not theoretical ones
- [ ] Transitions connect topics ("we learned X, now we'll use it to do Y")
- [ ] [TEACHING_LANGUAGE] is natural, not machine-translated
