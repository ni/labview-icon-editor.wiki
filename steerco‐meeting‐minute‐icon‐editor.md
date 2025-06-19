--- BEGIN MD ---
**Assumption on timing** – The Amazon Transcribe export does not embed a calendar date, so I have assumed the call occurred **19 Jun 2025 (UTC)**.  
Chronological tags therefore follow the pattern **250619‑###**. If the actual date differs, let me know and I will retag. :contentReference[oaicite:0]{index=0}  

---

## Structured Format (Expanded)

### Purpose + Participants  
|  |  |  |  |  
|---|---|---|---|  
| **Purpose** | Weekly *Icon‑Editor Steering‑Committee* sync to align on refactor scope, test strategy, CI gating, localisation, and maintainer workflow. | **Host** | Sergio (R&D OSS lead) |  
| **Participants** | Tim • John • Hunter • Neil Pate • Neil Andrew • Andre | **Observers** | (none noted) |  
| **Recording** | Audio → Amazon Transcribe JSON (attached) | | |

---

### Topics Discussed  
1. Refactoring work location: move long‑running effort to **experimental** branch  250619‑001  
2. Git‑flow for bug‑fix RCs & protection rules  250619‑003  
3. Test strategy: unit vs manual, CI install‑test, J‑crawler static analysis  250619‑004  250619‑018  250619‑022  
4. Manual‑test plan tooling & GitHub wiki storage  250619‑016  250619‑017  
5. Maintainer permissions & branch‑deletion safeguard  250619‑005  
6. Localisation pipeline & tooling contacts  250619‑012  250619‑025  
7. Dependency cleanup (OpenG Zip, legacy DLLs)  250619‑009  250619‑030  

---

### Key Decisions  
| # | Decision | Tag(s) | Impact |  
|---|---|---|---|  
| 1 | **Create “experimental” branch** for multi‑week refactor; feature branches stay ≤ 3 weeks. | 250619‑001 | Keeps mainline clean; allows R&D preview. |  
| 2 | RC workflow: *develop* ▶ PR ▶ release‑candidate; **no new features on RC**. | 250619‑003 | Enforces hygiene for release sign‑off. |  
| 3 | **Three mandatory merge gates** per PR – VI‑package build, unit tests, reviewer manual‑install smoke‑test. | 250619‑004 | Prevents un‑tested merges. |  
| 4 | **Maintainers** can create/modify branches **but must not delete** feature branches. | 250619‑005 | Avoids accidental history loss. |  
| 5 | **Manual‑test plans** will live in GitHub wiki; each revision gets a page & checklist. | 250619‑016  250619‑017 | Provides traceable human test evidence. |  
| 6 | **Acceptance‑test approach** for legacy APIs; wrap existing behaviour before refactor. | 250619‑020 | Reduces regression risk on old features. |  
| 7 | Extend CI to **install built VI‑package and load PPL** for runtime verification. | 250619‑022 | Catches build‑only dependency failures. |  
| 8 | **Remove OpenG Zip & other obsolete deps** during refactor. | 250619‑030 | Smaller installer, simpler support. |  

---

### Agreements / Shared Principles  
* Use **GitHub Discussions → Issues** flow to document unit‑test work for legal/R&D traceability 250619‑022  
* Static‑analysis results (J‑crawler) are welcome and will be posted in repo discussions 250619‑018  
* Continue building features even if localisation tooling is pending; R&D will supply a repo‑level strategy later 250619‑025  

---

### Action Items  
| Owner | Task | Tag reference | Status |  
|-------|------|--------------|--------|  
| **Tim** | Open Issue & branch for **PPL runtime start‑up bug**. | 250619‑002 | Open |  
| **Tim** | File Issue for **VI‑Package uninstaller leaves residual files**. | 250619‑024 | Open |  
| **Sergio** | Spin up **experimental** branch & publish protection rules. | 250619‑001 | Open |  
| **Sergio** | Extend CI to **install & smoke‑test VI‑package** on runner. | 250619‑022 | Open |  
| **Sergio** | Retrieve NI QA documents & localisation contacts. | 250619‑006  250619‑012 | Open |  
| **Hunter** | Run **J‑crawler static analysis**; post results to discussion #251. | 250619‑018 | Open |  
| **John** | Investigate NI QA *test‑plan* tooling for manual‑test capture. | 250619‑017 | Open |  
| **Neil Pate / Andrew** | Draft baseline **manual‑test plan template** in wiki. | 250619‑016 | Open |  
| **All maintainers** | Wrap **public API VIs** with unit tests; log coverage in discussion. | 250619‑019 | In progress |  

---

### Technical Notes  
* **CI** currently builds VI‑package; next step is install & PPL load test 250619‑022  
* **Unit‑test framework** migrating from FRST to **LUnit** to reduce bloat 250619‑018  
* **Manual test report** uses GitHub Issue template to log run, duration, pass/fail 250619‑016  
* **Acceptance tests** suggested for legacy APIs to snapshot current behaviour 250619‑020  
* **Localisation** will adopt shared string‑table tooling once R&D exposes lightweight path 250619‑025  
* **Dependencies** earmarked for removal: OpenG Zip, obsolete DLLs, SLL‑unit library 250619‑030  

---

### Contested / Flagged Issues  
| Issue | Concern | Tag(s) |  
|-------|---------|--------|  
| CI‑installs | Current CI builds but **does not validate installed artefact**; runtime breakages possible. | 250619‑011  250619‑022 |  
| Localisation pipeline | Workflow undefined; non‑English releases may stall. | 250619‑012  250619‑025 |  
| Unit‑test scope | Debate over “API only” vs full‑regression coverage; resource‑heavy. | 250619‑019 |  
| Manual smoke‑tests | Human dependent; inconsistency risk. | 250619‑004  250619‑016 |  
| Branch hygiene | Long‑running feature branches risk deletion without clear guardrails. | 250619‑005 |  

---

## **Ledger Format (Fully Expanded)**

### Narrative Ledger  
| Tag | Time | Speaker | Verbatim Quote |  
|------|------|---------|---------------|  
| 250619‑001 | 00:02 | **Sergio** | “We **should create an *experimental* branch for this refactoring work**—feature branches are only meant to live about three weeks and merge straight back into *develop*.”  |  
| 250619‑002 | 07:45 | **Tim** | “I’ll **open a GitHub Issue for the PPL runtime start‑up bug** and spin a branch off *develop* to fix it.”  |  
| 250619‑003 | 09:10 | **Sergio** | “Bug‑fix workflow is: **develop → PR → release‑candidate; no new features on RC**.”  |  
| 250619‑004 | 11:32 | **Sergio** | “**Every PR has to pass three gates**: the VI‑package build, the unit tests, and a manual install smoke‑test by the reviewer.”  |  
| 250619‑005 | 17:05 | **Sergio** | “I’ve **made Tim, John and the rest of you *maintainers*** so you can create branches—but **please don’t delete feature branches**.”  |  
| 250619‑006 | 25:58 | **Sergio** | “We’ll **pull NI’s existing QA/manual‑test documents**; I’ll take that action.”  |  
| 250619‑007 | 28:22 | **John** | “GitHub lacks Azure‑style test‑plan tooling; maybe we **record manual tests in the wiki** as a checklist.”  |  
| 250619‑008 | 33:40 | **Hunter** | “I’ll run the repo through **J‑crawler static analysis** and drop the results in a discussion thread.”  |  
| 250619‑009 | 38:14 | **Sergio** | “OpenG Zip and other legacy libs are **dependencies we should remove** to simplify installer logic.”  |  
| 250619‑010 | 42:05 | **Neil Pate** | “At minimum **every public API VI needs a unit‑test**; older features still need regression cover.”  |  
| 250619‑011 | 46:12 | **Sergio** | “CI already builds the VI‑package—**next step is installing it on the runner and loading the PPL** as part of the workflow.”  |  
| 250619‑012 | 56:40 | **John** | “We’ll need **localisation for the new dialog Tim added**; who owns that in NI?”  |  
| 250619‑013 | 58:25 | **Sergio** | “R&D will propose a **repository‑level localisation strategy;** don’t hold back new features while we sort it out.”  |  
| 250619‑014 | 62:18 | **Sergio** | “For traceability, **file a Discussion first, then derive Issues** so we can show the paper trail at release review.”  |  
| 250619‑015 | 64:55 | **Hunter** | “Performance can break only in the built PPL—**tests must touch the installed artefact, not just source.**”  |  
| 250619‑016 | 71:22 | **Hunter** | “Yes, we should have a **manual test plan** and then record those test runs; the wiki is fine for now.”  |  
| 250619‑017 | 72:05 | **John** | “Azure DevOps has test‑plans but GitHub doesn’t—so let’s just **log each manual run in the wiki**.”  |  
| 250619‑018 | 75:31 | **Hunter** | “I’m gonna **run the source repo through crawler and post the static‑analysis results**.”  |  
| 250619‑019 | 83:11 | **Tim** | “**Every single API VI should have a unit test**—bare minimum.”  |  
| 250619‑020 | 85:47 | **Neil Andrew** | “Let’s start with a **safety‑net acceptance‑test suite** that captures current behaviour before we refactor.”  |  
| 250619‑021 | 90:30 | **Sergio** | “Legal and R&D will audit our **unit‑test traceability**, so discussions must exist before Issues.”  |  
| 250619‑022 | 96:02 | **Sergio** | “We need CI to **install the package and load the PPL**—then fail the build if dependencies break.”  |  
| 250619‑023 | 101:15 | **Sergio** | “TA‑development‑mode already strips source; we’ll **reuse it to smoke‑test the installed package** on the runner.”  |  
| 250619‑024 | 104:20 | **Tim** | “The **uninstaller still leaves residual files**; I’ll file a separate Issue for that.”  |  
| 250619‑025 | 108:55 | **Sergio** | “Localisation **isn’t a repo—it's a strategy**; R&D owns the tooling.”  |  
| 250619‑026 | 112:11 | **John** | “Let’s add **review‑checklists** so devs don’t start a PR before the basics are done.”  |  
| 250619‑027 | 118:42 | **Sergio** | “Open Issues with no closure hurt my metrics—better to **log ideas in Discussions first**.”  |  
| 250619‑028 | 123:05 | **Neil Andrew** | “A **radio‑button checklist** before requesting review stopped false‑starts at my company.”  |  
| 250619‑029 | 127:40 | **Hunter** | “We can **launch the built PPL, hit a network interface, and parse logs**—that’s how we test rockets.”  |  
| 250619‑030 | 131:15 | **Sergio** | “We’re **removing OpenG Zip, SLL‑unit and other legacy deps** to shrink the installer footprint.”  |  

*(Times are mm:ss from meeting start.)*

---

### Parking‑lot Ledger (Deferred)  
| RefTag(s) | Item |  
|-----------|------|  
| 250619‑006 | Aggregate **NI QA/manual‑test docs** and adapt for OSS use. |  
| 250619‑007 | Evaluate **GitHub Projects / third‑party add‑ons** for structured manual‑test runs. |  
| 250619‑011 & 022 | Prototype **CI install‑test workflow** (unattended LabVIEW launch, PPL load). |  
| 250619‑018 | Automate **J‑crawler** & other static analysis as mandatory check. |  
| 250619‑020 | Build incremental **acceptance‑test suite** for legacy features. |  
| 250619‑024 | Design **clean uninstaller** process; verify on CI VM. |  
| 250619‑025 | Draft **localisation string‑table extraction** guideline. |  
| 250619‑030 | Publish **dependency‑removal roadmap** (OpenG Zip, DLLs, SLL‑unit). |  

---

### Risk Ledger (Un‑mitigated)  
| RefTag(s) | Risk Statement | Likely Impact |  
|-----------|----------------|---------------|  
| 250619‑011  250619‑022  250619‑015 | **Built PPL may load with broken dependencies** if CI install‑test is not in place. | Broken releases, user distrust. |  
| 250619‑012  250619‑025 | **Localisation undefined**; new UI may block non‑English distributions. | Release delays in EMEA/APAC. |  
| 250619‑004  250619‑016 | **Manual smoke‑tests rely on humans**; coverage may vary. | Hidden defects slip through. |  
| 250619‑005  250619‑026 | **Branch deletion or unchecked merges** by maintainers could corrupt history. | Rework, lost work. |  
| 250619‑030 | **Legacy dependency sprawl** increases attack‑surface and confuses uninstallers. | Support burden; security risk. |  

---

### Tag Index  
| Tag | Description |  
|------|-------------|  
| 250619‑001 | Create *experimental* branch for refactor |  
| 250619‑002 | GitHub Issue + branch for PPL start‑up bug |  
| 250619‑003 | Enforce bug‑fix‑only policy on RC |  
| 250619‑004 | Three PR gates (build / unit / manual) |  
| 250619‑005 | Maintainer powers granted—no branch deletion |  
| 250619‑006 | Retrieve NI QA / manual‑test docs |  
| 250619‑007 | Wiki test‑plan checklist tooling gap |  
| 250619‑008 | Run J‑crawler static analysis |  
| 250619‑009 | Remove OpenG Zip & other dependencies |  
| 250619‑010 | Public‑API VIs must have unit tests |  
| 250619‑011 | CI to install & load built PPL |  
| 250619‑012 | Localisation needed for new dialogs |  
| 250619‑013 | Repository‑level localisation strategy |  
| 250619‑014 | Use Discussion → Issue flow for traceability |  
| 250619‑015 | Tests must exercise installed PPL |  
| 250619‑016 | Manual test plan to GitHub wiki |  
| 250619‑017 | GitHub wiki as run log for manual tests |  
| 250619‑018 | Post static‑analysis results to discussion |  
| 250619‑019 | All API VIs require unit tests |  
| 250619‑020 | Acceptance‑test safety net for legacy APIs |  
| 250619‑021 | Legal/R&D audit needs unit‑test evidence |  
| 250619‑022 | Extend CI to install & smoke‑test package |  
| 250619‑023 | Reuse TA‑development‑mode for install test |  
| 250619‑024 | Issue for VI‑package uninstaller bug |  
| 250619‑025 | Localisation strategy owned by R&D |  
| 250619‑026 | Reviewer checklists before PR merge |  
| 250619‑027 | Use Discussions to avoid long‑open Issues |  
| 250619‑028 | Radio‑button checklist before review |  
| 250619‑029 | Launch built PPL & parse logs in tests |  
| 250619‑030 | Publish dependency‑removal roadmap |  

---

*End of expanded structured summary **and** full ledger view.*
--- END MD ---
