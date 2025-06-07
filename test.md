# Committee Meeting – 5 Jun 2025 (`250605`)
<sup>[Home](#top) · [Narrative](#narrative) · [Parking-Lot](#parking) · [Thinking-Aloud](#thinking) · [Tag Index](#index)</sup>
<a name="top"></a>

---

## Quick Links
| Section | Jump |
|---------|------|
| Decision-grade Narrative | [Go ↠](#narrative) |
| Parking-Lot / Open Items | [Go ↠](#parking) |
| Thinking-Aloud Archive | [Go ↠](#thinking) |
| Tag Index | [Go ↠](#index) |

---

<a name="narrative"></a>
## 1 · Narrative Minutes — decision-grade ideas  ▲[Top](#top)

| Tag | Time | Speaker | Quote |
|-----|------|---------|-------|
| **[I-001](#I-001)** | 00:57 | Tim | “I’m on a mission to reduce this cluster as much as **freaking** possible.” |
| **[I-002](#I-002)** | 01:02 | Sergio | “If something makes no sense for *me*, it won’t make sense for the next dev….” |
| **[I-003](#I-003)** | 01:13 | Petru | “Remove the outer error-case… It’s noise, not safety.” |
| **[I-004](#I-004)** | 01:14 | Neil | “Unit-tests force us to layer the code…” |

<details> <summary><strong>Decisions (4)</strong></summary>

| # | Outcome | Source |
|---|---------|--------|
| 1 | **Naming rule approved** — file name ≙ typedef label. | [I-002](#I-002) |
| 2 | **Error-case purge** — outer pass-thru frames deleted unless essential. | [I-003](#I-003) |
| 3 | **Testing track** — move to LUnit; Petru/Neil draft harness. | [I-004](#I-004) |
| 4 | **Branch policy** — core team may create branches; PR mandatory. | I-005* |

</details>

---

<a name="parking"></a>
## 2 · Parking-Lot / Open Items  ▲[Top](#top)

| Tag | Time | Raw line | Owner | Next step |
|-----|------|----------|-------|-----------|
| [S-006](#S-006) | 01:19 | “We need to talk **test**.” | Tim | Add test outline to next agenda |
| [S-007](#S-007) | 01:24 | “I wish there was a dedicated comment box…” | Petru | Draft decoration guideline |
| [S-008](#S-008) | 01:28 | “Should we call this *core-data*?” | Neil | Rename & PR |
| [S-009](#S-009) | 01:30 | “Permissions still block branch creation.” | Sergio | Fix rule-set |

---

<a name="thinking"></a>
## 3 · Thinking-Aloud (traceability only)  ▲[Top](#top)

| Tag | Time | Raw line | Interpretation |
|-----|------|----------|----------------|
| [S-073](#S-073) | 00:21 | “Loading… loading… love you, LabVIEW.” | UI-lag remark |
| [S-074](#S-074) | 00:31 | “How many events even are on that list? Forty-something?” | Event-handler size comment |

*(Table is collapsible in GitHub — click to expand/contract)*

---

<a name="index"></a>
## 4 · Tag Index  ▲[Top](#top)

| Tag | Time | One-line meaning (my interpretation) |
|-----|------|--------------------------------------|
| <a name="I-001"></a>I-001 | 00:57 | Reduce global cluster footprint |
| <a name="I-002"></a>I-002 | 01:02 | Rename mis-named assets immediately |
| <a name="I-003"></a>I-003 | 01:13 | Delete redundant error-frames |
| <a name="I-004"></a>I-004 | 01:14 | Adopt LUnit; decouple UI for tests |
| I-005 | 01:17 | Branch/PR rules clarified |
| <a name="S-006"></a>S-006 | 01:19 | Schedule test-strategy talk |
| <a name="S-007"></a>S-007 | 01:24 | Need better comment decoration |
| <a name="S-008"></a>S-008 | 01:28 | Consider “core-data” rename |
| <a name="S-009"></a>S-009 | 01:30 | Repo permissions still blocked |
| <a name="S-073"></a>S-073 | 00:21 | Loading lag (no action) |
| <a name="S-074"></a>S-074 | 00:31 | Event list feels large |

