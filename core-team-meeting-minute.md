# Meeting Summary: Open‑Sourcing LabVIEW Icon Editor

## Purpose + Participants

| Date                           | Purpose of Meeting                                                                                       | Attendees                                                                                         | Source Tag   |
|--------------------------------|----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|--------------|
| 24 Jul 2025 (1 hr 04 min)      | Align on next steps for open‑sourcing the LabVIEW Icon Editor, release packaging, and shared CI/CD tooling | Sergio Velderrain (NI), Tim Robinson (crossrulz), Jesper Kjær Sørensen, John Medland               | 250724‑001   |

## Topics Discussed

- **Current CI layer value and R&D involvement** [250724‑001]  
- **Requirements for NI product acceptance** [250724‑002]  
- **VIPM package strategy (2023+ versus 2021 support)** [250724‑003][250724‑005][250724‑006]  
- **Technical debt in custom actions / install‑uninstall logic** [250724‑006]  
- **Git Hours metrics and badge automation** [250724‑007]  
- **Email‑notification overload & personal settings** [250724‑008]  
- **Community composite CI/CD action and new LabVIEW‑Community‑CICD org** [250724‑009][250724‑011]  
- **Ownership / hosting of CI/CD tooling (NI org vs. community)** [250724‑011][250724‑012]  
- **Open issues on Icon Editor (e.g., copy‑paste layers bug #319)** [250724‑013][250724‑014]  
- **Branch / tag cleanup needs** [250724‑018]  
- **Documentation gaps for manual install & dependencies** [250724‑019]  
- **Semantic‑versioning approach still undecided** [250724‑021]  

## Key Decisions

| # | Decision                                                                                                                                      | Supporting Tag(s)         |
|---|-----------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| 1 | Release a single VIPM package for LabVIEW 2023+ now; a separate 2021 package can follow later.                                                | 250724‑003, 005, 006       |
| 2 | Custom action uninstall/install bug is the last blocker for 2023 release; Sergio will own the fix.                                           | 250724‑006                 |
| 3 | Move generic composite CI/CD action into a new LabVIEW‑Community‑CICD repository; Tim made initial code and will be a direct contributor.     | 250724‑009, 010            |
| 4 | CI/CD tooling to remain community‑driven (hosted outside NI core repos), with NI free to contribute.                                         | 250724‑011, 012            |

## Agreements / Shared Principles

- Do not “fight VIPM”; respect its version bounds and release separate packages when necessary [250724‑005]  
- Community transparency: leverage Git Hours & badges for visible effort tracking, while acknowledging its limits [250724‑007]  
- Community CI/CD repo should serve as a neutral, central resource for anyone learning LabVIEW automation [250724‑012]  

## Action Items

| Owner               | Task                                                                                                    | Status       | Tag(s)               |
|---------------------|---------------------------------------------------------------------------------------------------------|--------------|----------------------|
| Sergio V.           | Fix custom action uninstall/install logic and release 2023 VIPM package                                  | In Progress  | 250724‑006           |
| Sergio V.           | Share the AI‑generated meeting transcript with team                                                     | Pending      | 250724‑020           |
| Sergio V.           | Clean up obsolete branches and tags in repo                                                             | To Do        | 250724‑018           |
| Tim R.              | Investigate and patch copy‑paste‑layers bug (#319) and remove invalid character bug                                | In Progress  | 250724‑013, 017      |
| John M.             | Respond to issue #319 and assist fix                                                                     | Pending      | 250724‑014           |
| John M.             | Update README/manual‑install docs once Sergio posts revised dependency steps                              | Pending      | 250724‑019           |
| Sergio V. & Tim R.  | Move composite CI/CD action to LabVIEW‑Community‑CICD repo and set contributor rights                    | Planned      | 250724‑009, 010      |
| All                 | Discuss adding README guidance on tuning GitHub email notifications                                     | Open         | 250724‑008           |

## Technical Notes

- **Git Hours badge**: workflow parses commit timestamps to estimate dev effort; excludes PR reviews & meetings, so self‑reported hours may be added separately [250724‑007]  
- **Composite CI/CD action**: validates environment, applies dependencies via a matrix job, and will be published as a reusable community action for all LabVIEW toolkits [250724‑009]  
- **Meta‑package concept**: deferred; future release may bundle version‑specific VIPM packages under a runtime‑detecting “meta package,” but not required for current 2023 launch [250724‑006]  

## Contested / Flagged Issues

| Issue                         | Current Concern                                                                                                   | Tag(s)                  |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------|-------------------------|
| Hosting of CI/CD repo         | Whether to place in NI org or independent community org; messaging risks if NI is perceived as sole authority      | 250724‑011, 012         |
| Email notification overload   | Multiple members report excessive GitHub mails; need documented guidance or defaults                               | 250724‑008              |
| Semantic versioning policy    | No decision yet on patch vs. minor bump strategy for future releases                                               | 250724‑021              |

## Tag Index

| Tag         | Concise Description                                                               |
|-------------|-----------------------------------------------------------------------------------|
| 250724‑001  | Value of ChatGPT‑assisted CI layer recognized by R&D                              |
| 250724‑002  | Need to clarify acceptance criteria for NI product inclusion                      |
| 250724‑003  | Push to release first VIPM package quickly                                        |
| 250724‑005  | Principle: don’t “fight VIPM”; ship separate 2023 vs 2021 packages                 |
| 250724‑006  | Custom‑action uninstall/install logic is final blocker                            |
| 250724‑007  | Git Hours metric introduced; context limitations noted                             |
| 250724‑008  | Concern over excessive GitHub notification e‑mails                                |
| 250724‑009  | Composite GitHub Action added to build pipeline                                   |
| 250724‑010  | Tim’s contribution: generic, reusable action foundation                           |
| 250724‑011  | Question of where CI/CD repo should live (NI vs. community)                       |
| 250724‑012  | Agreement: keep CI/CD repo community‑driven, NI welcome to help                    |
| 250724‑013  | Tim takes ownership of copy‑paste‑layers bug #319                                 |
| 250724‑014  | John volunteers to assist & respond to reporter                                   |
| 250724‑017  | Tim investigating remove invalid character bug                                             |
| 250724‑018  | Need to prune stale branches & tags                                               |
| 250724‑019  | Manual‑install/README documentation gap                                            |
| 250724‑020  | Sergio commits to sharing AI transcript                                           |
| 250724‑021  | Semantic‑versioning policy still undecided                                        |
