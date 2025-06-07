# Committee Meeting – 5 Jun 2025 (`250605`)

> **Tag rules** `YYMMDD-###`  
> **Label types** `I-###` idea / decision · `S-###` standalone fact  
> **Workflow** Narrative ▸ Parking-Lot ▸ Thinking-Aloud ▸ Tag Index  
> **Extend** Add row → next tag → anchor `<a name="YYMMDD-###"></a>`

---

## 1 · Narrative Minutes — decision-grade ideas

| Tag | Time | Speaker | Quote |
|-----|------|---------|-------|
| <a name="250605-001"></a>**I-001** | 00:57 | Tim | “I’m on a mission to reduce this cluster as much as **freaking** possible.” |
| <a name="250605-002"></a>**I-002** | 01:02 | Sergio | “If something makes no sense for *me*, it won’t make sense for the next dev. We rename it **now** and let the build break if it must.” |
| <a name="250605-003"></a>**I-003** | 01:13 | Petru | “Remove the outer error-case; every sub-VI already skips on error. It’s noise, not safety.” |
| <a name="250605-004"></a>**I-004** | 01:14 | Neil | “Unit-tests force us to layer the code. LUnit over Caraya; anything UI-bound gets abstracted.” |

**Decisions**

| # | Outcome | Source tag |
|---|---------|-----------|
| 1 | **Naming rule approved** — file name ≙ typedef label. | I-002 |
| 2 | **Error-case purge** — outer pass-thru frames deleted unless essential. | I-003 |
| 3 | **Testing track** — move to LUnit; Petru/Neil draft harness. | I-004 |
| 4 | **Branch policy** — core team may create branches; PR mandatory. | I-005 |

---

## 2 · Parking-Lot / Open Items

| Tag | Time | Raw line | Owner | Next step |
|-----|------|----------|-------|-----------|
| <a name="250605-006"></a>S-006 | 01:19 | “We need to talk **test**.” | Tim | Put test-approach outline in next agenda |
| <a name="250605-007"></a>S-007 | 01:24 | “I wish there was a dedicated comment box…” | Petru | Draft decoration / flat-seq guideline |
| <a name="250605-008"></a>S-008 | 01:28 | “Should we call this *core-data*?” | Neil | Rename & refactor cluster → PR |
| <a name="250605-009"></a>S-009 | 01:30 | “Permissions still block branch creation.” | Sergio | Adjust repo rule-set; confirm |

---

## 3 · Thinking-Aloud (kept for traceability)

| Tag | Time | Raw line | Interpretation |
|-----|------|----------|----------------|
| <a name="250605-073"></a>S-073 | 00:21:38 | “Loading… loading… love you, LabVIEW.” | UI lag remark; no action. |
| <a name="250605-074"></a>S-074 | 00:31:29 | “How many events even are on that list? Forty-something?” | Noting event-handler size; context only. |

---

## 4 · Tag Index

| Tag | Time | Interpretation |
|-----|------|----------------|
| 250605-001 | 00:57 | Reduce global cluster footprint |
| 250605-002 | 01:02 | Rename mis-named assets immediately |
| 250605-003 | 01:13 | Delete redundant error-frames |
| 250605-004 | 01:14 | Adopt LUnit; decouple UI for tests |
| 250605-005 | 01:17 | Branch/PR rules clarified |
| 250605-006 | 01:19 | Schedule test-strategy talk |
| 250605-007 | 01:24 | Need better comment decoration |
| 250605-008 | 01:28 | Consider “core-data” cluster rename |
| 250605-009 | 01:30 | Repo permissions still blocked |
| 250605-073 | 00:21 | Loading lag (no action) |
| 250605-074 | 00:31 | Event list feels large |

