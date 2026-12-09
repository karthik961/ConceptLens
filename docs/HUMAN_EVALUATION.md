# Human Qualitative Evaluation

## Review procedure

A complete, case-by-case human qualitative evaluation was conducted by the project author on all 96 saved final evaluation responses. The author personally examined the generated feedback and cited educational passages, reviewed the preliminary machine-generated annotations, corrected ratings where necessary, and returned the reviewed material. Human judgment was the final authority in the review process.

The evaluation used archived model outputs rather than newly generated answers. Two ordinal dimensions were assessed:

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Citation support | Unsupported or contradictory | Partial or tangential support | Fully supports the central claim |
| Factual feedback | Materially wrong or contradictory | Partly sound, with a substantive issue | Materially sound judgment and explanation |

Citation support is not applicable to the 21 uncited responses; the 75 cited responses are the denominator for citation support. Factual feedback is rated across all 96 cases.

## Recorded results

| Metric | Result |
|---|---|
| Assessment agreement (automatic exact matching against author-reviewed expected labels) | 77/96 (80.2%) |
| Fully supported citations | 52/75 (69.3%) |
| Partially supported citations | 19/75 |
| Unsupported citations | 4/75 |
| Fully sound factual feedback | 72/96 (75.0%) |
| Partially sound factual feedback | 17/96 |
| Materially problematic factual feedback | 7/96 |

The numerical results are retained from the archived scored CSV. The complete human review is documented based on the project author's confirmation. A separately identifiable corrected scoring file or case-by-case correction log is not available in the repository, so no independently verified post-correction totals or number of changed ratings are claimed. Historical filenames and scope fields are preserved for reproducibility.

## Interpretation and limitations

The human qualitative evaluation complements automatic label agreement by examining substantive feedback quality and citation support. These two rubrics do not separately measure misconception identification or pedagogical usefulness, nor do they establish improvement in student learning.

The project author was the sole human reviewer and had access to preliminary machine-generated annotations. Potential reviewer and anchoring biases therefore remain. Independent blinded review and inter-rater agreement analysis would further strengthen the qualitative evidence.

See [final evaluation](FINAL_EVALUATION.md) and [reproducibility](REPRODUCIBILITY.md).
