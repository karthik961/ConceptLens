# ConceptLens — Phase 3 Final Evaluation and Citation Audit

**Historical final evaluation; no post-test tuning was performed on these cases.**

**Evaluation status:** Final frozen candidate tested on 96 project-authored examples. Model judgments were compared with preassigned labels. Citation support and factual feedback were subsequently assessed through complete, case-by-case human qualitative evaluation. The author confirms reviewing all 96 outputs, inspecting the cited passages, and correcting preliminary machine-generated annotations where needed. **Human judgment was the final authority; this was a single-reviewer evaluation, not independent or blinded expert validation.**

## Frozen candidate

- Model: Qwen2.5 7B via Ollama on GMU Hopper.
- Assessment prompt: checklist variant.
- Retrieval: MiniLM + Chroma, four distinct semantic retrieval sources (`k=4`).
- Chunking: 1,100 characters, with 100-character overlap.
- Structured output and citation-ID validation: corrected feedback engine.
- Dataset: 96 project-authored question/answer examples; 48 computer science and 48 electronics; 24 in each of four expected categories. Topic-family examples are clustered, so they are not 96 independent real-world students.

## 1. Assessment agreement (primary result)

**77/96 = 80.2% exact label agreement.** This falls below the project aspiration of 85–90%. The descriptive 95% Wilson interval is **71.1%–86.9%**, which is not evidence of generalization to real student responses. Four responses abstained.

| Expected category | Exact matches | Agreement |
| --- | ---: | ---: |
| Correct | 19/24 | 79.2% |
| Incomplete | 18/24 | 75.0% |
| Incorrect | 23/24 | 95.8% |
| Off-topic | 17/24 | 70.8% |
| **Overall** | **77/96** | **80.2%** |

Subject results: computer science **38/48 = 79.2%**; electronics **39/48 = 81.2%**.

**19 disagreements:** five correct answers called incomplete; four incomplete answers called correct; two incomplete answers called incorrect; one incorrect answer called correct; four off-topic answers caused abstention; one off-topic answer was called incomplete; and two off-topic answers were called incorrect.

## 2. Citation-support audit (human qualitative evaluation)

All 96 supplied rows received preliminary machine-generated annotations before human review. The project author confirms personally checking the generated feedback and citations, correcting the annotations where necessary, and returning the reviewed material. The original archived counts are reported below; a separately identifiable correction log is unavailable. See [human evaluation provenance](HUMAN_EVALUATION.md). There were **75 responses with citations** and **21 responses without citations**. Of the uncited responses, 17 were classified off-topic and appropriately required no substantive reference citation; four were `cannot_assess` abstentions. The latter four were expected off-topic answers, so they represent unnecessary withholding rather than a citation failure.

**Scoring rubric:** `2` = the cited passages substantively support the explanation's central claim; `1` = partially supported, irrelevant extra citations, or failure to support an important assessment inference; `0` = unrelated evidence or cited evidence contradicts the feedback's key judgment. No-citation responses receive an empty support rating rather than an artificial zero.

| Citation support | Cases | Percentage of cited responses |
| --- | ---: | ---: |
| Fully supported (2/2) | **52** | **69.3%** |
| Partially supported (1/2) | **19** | **25.3%** |
| Unsupported/contradictory (0/2) | **4** | **5.3%** |
| **Total cited** | **75** | **100%** |

These are the archived ratings from an **human qualitative evaluation**, not a blinded independent expert assessment. Citation IDs being within range cannot prove passage entailment.

### Clear citation failures

- **Z03C, Z03I, Z03P (FIFO/queue):** citations refer to process/thread, mutex, race-condition, or deadlock notes rather than the FIFO ordering rule. One of these also wrongly claims the student omitted the FIFO explanation.
- **Z18I (Ohm's law):** the student wrongly says doubling resistance doubles current at fixed voltage. The feedback labels this `correct`, while its *own explanation* says current will **halve**. The cited passage contradicts the label. This is a safety-relevant consistency failure for assessment quality, even though the arithmetic concept in the explanation is correct.

### Partial-support themes

- **Z13I/Z13P, Z14C, Z18C, Z24C:** the correct core evidence is bundled with other irrelevant or tangential citations.
- **Z11P:** correct leakage observation is mislabeled incorrect, and the explanation adds an unjustified requirement about overfitting.
- **Z21P/Z23P:** the evidence supplies missing facts, but the model incorrectly credits those facts to the student's answer and labels incomplete answers correct.
- **Z06I:** cited note correctly distinguishes stack from CPU cache but does not actually explain the CPU cache's storage role.

## 3. Separate factual-feedback rating (human qualitative evaluation)

Here `2` means the response and grading interpretation are materially sound, `1` means partly useful but contains a misleading judgment, unsupported inference or terminology issue, and `0` means a materially false or contradictory feedback assessment.

| Factual-feedback rating | Responses | Share of all 96 |
| --- | ---: | ---: |
| Fully sound (2/2) | **72** | **75.0%** |
| Partially sound (1/2) | **17** | **17.7%** |
| Material issue (0/2) | **7** | **7.3%** |

This is a single-reviewer human qualitative assessment, not an independently established factual-correctness rate. It does not separately quantify misconception identification, pedagogical usefulness or learning gains. The original assessment-label agreement remains **80.2%**, not 75.0%.

Notable problematic feedback includes **Z01C, Z03C, Z09C, Z12C, and Z16C** (claiming a correct answer omitted information the student actually wrote), as well as the **Z18I** contradiction. Off-topic misclassifications and unnecessary abstentions are additional limitations.

## 4. Interpretation and decision

- The final test is **complete** and should **not be retuned** after inspecting its errors. No 85–90% claim is supported.
- Candidate retrieval and chunking improved a particular development-time FIFO citation scenario, but **did not eliminate queue-related citation failures** in the new test.
- **80.2% assessment agreement** and **69.3% fully supported citation responses in the author-reviewed audit** answer different questions; they should never be conflated.
- The results support an **educational feedback research prototype**, with provisional assessments, visible retrieved passages, and a warning that feedback can be wrong. It should **not be marketed as reliable autonomous grading**.
- Improving citation semantic entailment and student-answer coverage remains future work. This benchmark can be used for reporting mistakes, but **not for further tuning while treating it as an untouched test**.

## 5. Phase completion and next work

**Phase 3 experimental evaluation is complete**, including the author-confirmed qualitative review of the 96 saved outputs. Independent blinded raters and separate measures of misconception specificity and pedagogical usefulness would strengthen the evidence. The archived scores are retained without asserting an independently verified correction history.

**Phase 4 (completed):** The redesigned Streamlit application calls `src.feedback_engine.give_feedback` with an explicit local Ollama `qwen2.5:7b` model at temperature 0, `prompt_variant="checklist"`, and semantic retrieval `k=4` from `.chromadb_1100`. The UI displays provisional assessments, explanations, revision hints, and model-selected citations separately from other retrieved passages; it also offers demonstration examples and Markdown feedback export. The application was smoke-tested locally on a Mac with Ollama GPU inference, including multiple expected assessment categories and an Electronics example. These functional checks are **not** a new quantitative evaluation or independent verification of citation support.

**Phase 5:** Final project report and demo with reproducible run instructions, the frozen configuration, performance table, citation examples, limitations, and evidence provenance.

## Source files

- Original uploaded assessment results: `phase3_final_report_case_results.csv`
- Original uploaded citation responses and cited passage text: `phase3_final_report_citation_audit.csv`
- Original uploaded quantitative summary: `phase3_final_report_summary.json`
- Produced scored audit: `ConceptLens_Phase3_Final_Citation_Audit_AI_Reviewed.csv`
- Produced machine-readable audit metrics: `ConceptLens_Phase3_Final_Citation_Audit_Metrics.json`

The original three uploaded files were not edited. The scored CSV preserves the preliminary annotation record; the project author confirms subsequent human review and corrections. The repository does not retain a separate identifiable before/after correction log; archived numeric totals remain unchanged.

---

**Publication note:** This report describes complete, single-reviewer human qualitative evaluation, based on the author's confirmation of review and correction. The annotations are not independent expert labels; there is no inter-rater agreement estimate. The final model may behave differently in later runs.
