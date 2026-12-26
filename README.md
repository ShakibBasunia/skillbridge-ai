SkillBridge AI 
A responsive browser-based MVP for education-to-employment skills alignment. This release adds a redesigned product home page, dark mode, English/Bangla language switching, and a local profile experience on top of the eight demo workflows.
Run locally
No build tools or package installation are required.
Extract `skillbridge-ai.zip`.
Open `index.html` in a modern browser, or serve the folder with a static server:
```bash
   python -m http.server 8000
   ```
Visit `http://localhost:8000`.
Create a local demo profile with your name, email, organisation and role. The profile is saved in this browser. Returning users with a saved profile go directly to the workspace.
New in version 2.0
Product home page: explains the education-to-employment problem, the platform's purpose, its workflow and key modules.
Dark theme: toggle light/dark mode from the top bar. The preference is stored locally.
English/Bangla interface: switch languages from the top bar. The home page, navigation and key workspace headings and labels have translations; some detailed dynamic analytical output and explanatory text remains English.
User profile: create and edit a local profile with name, email, institution/organisation and workspace role. The profile menu supports editing and signing out.
Responsive layout: home, profile and theme controls adapt to smaller screens.
Implemented workflows
F1 Skills gap dashboard: counts unique skill occurrences across job records, calculates demand share and priority as `demand share × (1 − coverage)`, and shows supporting job IDs.
F2 Job requirement extractor: local dictionary/alias matching, simple keyword-based level inference, match evidence and transparent fixed confidence scores.
F3 Career coach: compares entered skills with a selected role and produces a rule-based 12-week plan.
F4 Curriculum analytics: seeded course-to-skill mapping and skill-cluster coverage summaries.
F5 What-if planner: models a user-entered coverage change and links the scenario to matching job IDs.
F6 Graduate outcomes: synthetic cohort summary and placement-rate denominator treatment.
F7 Employer submission: validates and stores employer requirements in browser local storage.
F8 Committee approval and audit: proposals can be approved/rejected; actions are recorded in a local audit list.
Important security and product limitations
Profile is not production authentication. It is a local browser profile gate for a demo. There is no password verification, server-side identity, account recovery, session management, or role-based authorization. Do not use it to protect real or sensitive data.
There is no backend, shared database or multi-user collaboration. Profile and workflow state are stored in the current browser's `localStorage`.
The supplied prompt referenced a separate complete original specification, but that specification was not included in the uploaded text. This MVP is based on the requirements that were actually present.
Demo job postings, course mappings, curriculum coverage and graduate outcomes are synthetic examples. They must not be presented as real institutional findings.
Skill extraction is deterministic dictionary matching, not an LLM. No external model or API is connected.
The what-if impact is a user-entered scenario assumption, not a validated learning-outcome forecast. Committee decisions are local demo actions and do not change a real curriculum.
No live job-market feed, production deployment or public GitHub repository is configured.
Data integrity notes
Duplicate skill mentions within one posting count once for that posting.
Demand share uses the number of postings as its denominator.
Priority is calculated from normalized posting demand share and seeded curriculum coverage.
The placement rate shown is employed divided by employed plus unemployed-and-seeking. Further study and unknown outcomes are excluded.
A production implementation should add posting expiry/recency weighting, cross-source deduplication, reviewed skill taxonomy, validated course outcomes, cohort suppression, server-side validation, proper authentication/authorization and immutable audit storage.
Reset demo data
Clear browser local storage for this site. Relevant keys are `skillbridge-state`, `skillbridge-profile-v2`, `skillbridge-theme`, and `skillbridge-language`.

Public website, login and registration update
The latest build starts with a public marketing homepage. It explains the SkillBridge AI purpose, problem statement, platform modules, workflow and intended user groups in English and Bangla. Visitors can open separate Log in and Register modes from the homepage.
Registration fields: name, email, institution/organisation, role and password.
Login checks the locally registered demo account.
User profile can be edited after entering the workspace.
Language and theme preferences are available from the public navigation and workspace.
Demo accounts are stored in browser LocalStorage. Passwords are not securely hashed in this frontend-only prototype. Do not use real or reused passwords. This is not production authentication.
For production, connect a backend identity provider (for example Supabase Auth), store profiles in a database, enforce role-based access on the server, and add server-side validation and audit logging.
