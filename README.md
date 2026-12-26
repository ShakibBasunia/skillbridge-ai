# SkillBridge AI

A responsive, browser-based MVP for education-to-employment skills alignment. It demonstrates the eight workflows described in the supplied master prompt.

## Run locally

No build tools or package installation are required.

1. Extract the project folder.
2. Open `index.html` in a modern browser, or serve the folder with any static web server:

   ```bash
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

## Implemented workflows

- **F1 Skills gap dashboard:** counts unique skill occurrences across job records, calculates demand share and priority as `demand share × (1 − coverage)`, and shows the supporting job IDs.
- **F2 Job requirement extractor:** local dictionary/alias matching, simple keyword-based level inference, match evidence and transparent fixed confidence scores.
- **F3 Career coach:** compares entered skills with a selected role and produces a rule-based 12-week plan.
- **F4 Curriculum analytics:** seeded course-to-skill mapping and skill-cluster coverage summaries.
- **F5 What-if planner:** models a user-entered coverage change and links the scenario to matching job IDs.
- **F6 Graduate outcomes:** synthetic cohort summary, correct denominator treatment for the illustrative placement-rate calculation, and a stated small-cohort privacy rule.
- **F7 Employer submission:** validates and stores new employer requirements in browser local storage.
- **F8 Committee approval and audit:** proposals can be approved/rejected; actions are recorded in a local audit list.

## Important limitations

- The supplied prompt refers to a separate “complete original SkillBridge AI specification”, but that specification was not present in the uploaded text. The app therefore implements a transparent MVP based on the requirements that were actually included.
- Demo job postings, course mappings, curriculum coverage and graduate outcomes are synthetic examples. They must not be presented as real institutional findings.
- Skill extraction is deterministic dictionary matching, not an LLM. No external model or API is connected.
- State is stored in the current browser's `localStorage`. There is no server, shared database, authentication, multi-user authorization, or production audit infrastructure.
- The what-if impact is a user-entered scenario assumption, not a validated learning-outcome forecast. Committee decisions are local demo actions and do not change a real curriculum.
- The current outcome view uses a synthetic cohort of 42, so the aggregate is displayed. Individual-level records are not collected.
- This is not yet a deployed public service. No hosting credentials or deployment target were supplied.

## Data integrity notes

- Duplicate skill mentions within one posting count once for that posting.
- Demand share uses the number of postings as its denominator.
- Priority is calculated from normalized posting demand share and the seeded curriculum coverage value.
- The placement rate shown is employed divided by employed plus unemployed-and-seeking. Further study and unknown are excluded.
- A full institutional implementation should add posting expiry/recency weighting, deduplication across employers, reviewed skill taxonomy, validated course outcomes, cohort suppression on actual group sizes, server-side validation, role-based access controls and immutable audit storage.

## Reset demo state

Clear the browser's local storage for the site (key: `skillbridge-state`) to restore the seeded demo records.
