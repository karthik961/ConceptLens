# Human qualitative evaluation — provenance and scope

## Review procedure

On November 30, 2026, the project author confirmed that they personally reviewed the saved outputs for all 96 final evaluation cases, examined the feedback and cited passages, corrected AI-proposed qualitative annotations where necessary, and returned the reviewed material. The evaluation is therefore described as **AI-assisted, single-reviewer human evaluation**, rather than an AI-only assessment.

The evaluation used the archived outputs, not newly generated answers. Initial AI annotations supported the review of two ordinal dimensions:

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Citation support | Unsupported or contradictory | Partial or tangential support | Fully supports the central claim |
| Factual feedback | Materially wrong or contradictory | Partly sound, with a substantive issue | Materially sound judgment and explanation |

Citation support is not applicable to the 21 uncited responses; the 75 cited responses are the denominator for citation support. Factual feedback is rated across all 96 cases.

## Recorded results

- Assessment agreement (automatic exact matching against author-reviewed expected labels): 77/96 (80.2%).
- Citation support: 52/75 (69.3%) fully supported; 19/75 partially supported; 4/75 unsupported.
- Factual feedback: 72/96 (75.0%) fully sound; 17/96 partially sound; 7/96 materially problematic.

These counts are from the archived scored CSV and have not been altered in this documentation revision. The human-review procedure is documented from the author's confirmation; a separately identifiable corrected version or case-by-case correction log is not available in the repository. Accordingly, no number of changed ratings, independently verified post-correction metric, or independent rater agreement is claimed. The historical AI_Reviewed filename and original scope fields are preserved as records of the initial annotation process.

## Interpretation

The two rubrics complement automatic label agreement by examining substantive feedback quality and citation support. They do not separately measure misconception identification or pedagogical usefulness, nor do they establish improvement in student learning. The reviewer is the project author and had access to AI-proposed ratings, which introduces potential author and anchoring bias. A second, blinded reviewer and inter-rater agreement analysis would strengthen the qualitative evidence.

See [final evaluation](FINAL_EVALUATION.md) and [reproducibility](REPRODUCIBILITY.md).