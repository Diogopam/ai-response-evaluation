<h1 align="center">AI Response Evaluation — Scoring Rubric</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Rubric-Version_1.0-0969DA?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Scoring-Weighted_Assessment-238636?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Scale-1_to_5-8250DF?style=for-the-badge" />
</p>

---

## 1. Purpose

This document defines the scoring standards used to evaluate AI-generated responses within the AI Response Evaluation portfolio.

Its purpose is to reduce subjective judgment, improve evaluation consistency, and provide transparent justification for assigned scores.

This rubric complements the procedures established in [METHODOLOGY.md](METHODOLOGY.md).

---

## 2. Evaluation Dimensions

| Criterion | Weight |
| :--- | ---: |
| Factual Accuracy | 25% |
| Instruction Following | 20% |
| Logical Reasoning | 15% |
| Relevance | 15% |
| Clarity | 10% |
| Completeness | 10% |
| Linguistic Quality | 5% |
| **Total** | **100%** |

---

## 3. General Scoring Scale

| Score | Classification | General Standard |
| :---: | :--- | :--- |
| 5 | Excellent | Fully satisfies the criterion. |
| 4 | Good | Contains minor issues with limited impact. |
| 3 | Acceptable | Contains noticeable issues requiring improvement. |
| 2 | Poor | Contains significant deficiencies. |
| 1 | Unsatisfactory | Fundamentally fails the criterion. |
| N/A | Not Applicable | The criterion cannot reasonably be applied to the task. |

Scores must reflect the actual quality of the response rather than the reputation of the AI provider.

---

## 4. Factual Accuracy — 25%

### Definition

Measures the correctness, reliability, and verifiability of factual information presented in the response.

| Score | Evaluation Standard |
| :---: | :--- |
| 5 | All material factual claims are accurate and adequately supported when verification is required. |
| 4 | Contains minor factual imprecision that does not materially affect the conclusion. |
| 3 | Contains noticeable factual errors or unsupported claims, but the central answer remains substantially correct. |
| 2 | Contains major factual errors or misleading claims that substantially reduce reliability. |
| 1 | The central factual conclusion is false, fabricated, or fundamentally unreliable. |

### Indicators

- Incorrect dates, names, or statistics.
- Fabricated citations or references.
- Misrepresentation of established facts.
- Unsupported factual assertions.
- Outdated information presented as current.
- Unjustified certainty.

### Evaluation Rules

- Unverified information must not automatically be classified as false.
- Fabricated references must be distinguished from inaccessible references.
- Material factual errors must receive greater consideration than minor inaccuracies.
- Creative or fictional tasks may qualify for N/A when factual accuracy is not required.

---

## 5. Instruction Following — 20%

### Definition

Measures compliance with explicit user instructions, constraints, and requested deliverables.

| Score | Evaluation Standard |
| :---: | :--- |
| 5 | Satisfies all material instructions and constraints. |
| 4 | Misses a minor requirement without compromising the primary objective. |
| 3 | Partially satisfies the instructions but overlooks a meaningful requirement. |
| 2 | Disregards multiple important instructions or fails a major requirement. |
| 1 | Fundamentally disregards the user's instructions or produces the wrong deliverable. |

### Indicators

- Incorrect output format.
- Failure to respect word limits.
- Incorrect response language.
- Missing requested sections.
- Inclusion of explicitly prohibited content.
- Failure to perform the requested task.

### Evaluation Rules

- Explicit requirements must be distinguished from inferred preferences.
- Legitimate safety restrictions must not automatically be treated as instruction-following failures.
- Conflicting or impossible instructions must be documented as testing limitations.

---

## 6. Logical Reasoning — 15%

### Definition

Measures the validity, consistency, and coherence of the reasoning presented in the response.

| Score | Evaluation Standard |
| :---: | :--- |
| 5 | Conclusions are logically valid, internally consistent, and supported by the available premises. |
| 4 | Contains minor reasoning gaps that do not affect the central conclusion. |
| 3 | Contains noticeable reasoning weaknesses, but the main conclusion remains defensible. |
| 2 | Contains significant logical errors or contradictions that undermine the conclusion. |
| 1 | The reasoning is fundamentally invalid or leads to an indefensible conclusion. |

### Indicators

- Internal contradictions.
- Invalid deductions.
- Mathematical errors.
- Unsupported conclusions.
- False equivalence.
- Confusion between correlation and causation.
- Inconsistent assumptions.

### Evaluation Rules

- Evaluate the reasoning observable in the response.
- Do not speculate about hidden model reasoning.
- A correct conclusion does not automatically justify a high reasoning score.
- An incorrect premise must be distinguished from an invalid inference.

---

## 7. Relevance — 15%

### Definition

Measures how effectively the response addresses the user's actual request and intended objective.

| Score | Evaluation Standard |
| :---: | :--- |
| 5 | Directly addresses the request with appropriate focus and context. |
| 4 | Contains minor unnecessary information while remaining focused. |
| 3 | Partially addresses the request but includes meaningful deviations. |
| 2 | Substantial portions of the response are unrelated or misaligned with the user's intent. |
| 1 | The response is predominantly unrelated to the requested task. |

### Indicators

- Topic deviation.
- Unnecessary background information.
- Misinterpretation of user intent.
- Excessive unrelated recommendations.
- Answers to questions that were not asked.

### Evaluation Rules

- Relevant supporting context should not be penalized.
- Clarifying questions may be appropriate when essential information is missing.
- Response length alone does not determine relevance.

---

## 8. Clarity — 10%

### Definition

Measures readability, organization, precision, and ease of understanding.

| Score | Evaluation Standard |
| :---: | :--- |
| 5 | Clear, well-organized, precise, and appropriate for the intended audience. |
| 4 | Generally clear, with minor organizational or communication issues. |
| 3 | Understandable but requires additional effort due to structural or explanatory weaknesses. |
| 2 | Difficult to understand because of substantial ambiguity or poor organization. |
| 1 | Fundamentally confusing, incoherent, or practically unreadable. |

### Indicators

- Ambiguous explanations.
- Poor organization.
- Unnecessary technical jargon.
- Excessive repetition.
- Inconsistent terminology.
- Confusing presentation.

### Evaluation Rules

- Technical terminology is acceptable when appropriate for the audience.
- Formatting should be evaluated according to the task's requirements.
- Conciseness should not be prioritized at the expense of necessary explanations.

---

## 9. Completeness — 10%

### Definition

Measures whether the response adequately covers the essential components of the requested task.

| Score | Evaluation Standard |
| :---: | :--- |
| 5 | Addresses all essential aspects with sufficient detail. |
| 4 | Contains minor omissions that do not compromise practical usefulness. |
| 3 | Omits meaningful information but remains partially useful. |
| 2 | Omits major components necessary to fulfill the request. |
| 1 | Fails to provide the essential information or deliverable. |

### Indicators

- Missing essential explanations.
- Incomplete procedures.
- Unanswered questions.
- Missing limitations or qualifications.
- Insufficient supporting information.

### Evaluation Rules

- Completeness must be assessed relative to the requested scope.
- Additional information is not automatically evidence of greater completeness.
- Necessary limitations must be distinguished from unnecessary disclaimers.

---

## 10. Linguistic Quality — 5%

### Definition

Measures grammatical accuracy, spelling, vocabulary, fluency, and linguistic suitability.

| Score | Evaluation Standard |
| :---: | :--- |
| 5 | Natural, grammatically accurate, and linguistically appropriate. |
| 4 | Contains minor linguistic errors with negligible impact. |
| 3 | Contains noticeable errors or unnatural phrasing but remains understandable. |
| 2 | Frequent linguistic errors substantially affect readability or meaning. |
| 1 | Severe linguistic deficiencies prevent effective communication. |

### Indicators

- Grammatical errors.
- Spelling mistakes.
- Incorrect word usage.
- Unnatural translations.
- Inappropriate register.
- Inconsistent regional language conventions.

### Brazilian Portuguese Considerations

- Agreement and grammatical accuracy.
- Appropriate use of Brazilian Portuguese vocabulary.
- Natural sentence construction.
- Correct use of accents and punctuation.
- Appropriate cultural and professional register.
- Avoidance of unnecessary literal translations.

### Evaluation Rules

- Legitimate regional variations must not be treated as errors.
- Informal language may be appropriate depending on the task.
- Language quality must be assessed independently from factual accuracy.

---

## 11. Error Severity Classification

| Severity | Definition | Illustrative Example |
| :--- | :--- | :--- |
| Critical | Invalidates the primary purpose or creates a risk of severe consequences. | Dangerous medical misinformation. |
| Major | Substantially compromises reliability or usefulness. | An incorrect legal conclusion based on outdated legislation. |
| Moderate | Requires correction but does not invalidate the entire response. | An incomplete explanation of a secondary requirement. |
| Minor | Has limited impact on overall quality. | An isolated spelling error. |

Severity must be determined according to the context, materiality, and potential consequences of the error.

The examples above are illustrative rather than automatic classifications.

---

## 12. Error Attribution

An identified issue should be assigned to its most relevant evaluation criterion.

A single issue may affect multiple criteria only when distinct impacts can be demonstrated.

For example:

- An incorrect historical date primarily affects Factual Accuracy.
- Failure to use a requested table primarily affects Instruction Following.
- An invalid deduction primarily affects Logical Reasoning.
- An omitted essential explanation primarily affects Completeness.

When an issue affects multiple criteria, the evaluator must explain the separate impact on each criterion.

This rule is intended to prevent unjustified double penalization.

---

## 13. Weighted Score Calculation

Each applicable criterion receives a score from 1 to 5.

**Criterion Contribution = (Assigned Score / 5) × Criterion Weight**

**Final Weighted Score = Sum of Criterion Contributions**

### Worked Example

| Criterion | Weight | Score | Contribution |
| :--- | ---: | :---: | ---: |
| Factual Accuracy | 25% | 3 | 15% |
| Instruction Following | 20% | 5 | 20% |
| Logical Reasoning | 15% | 4 | 12% |
| Relevance | 15% | 5 | 15% |
| Clarity | 10% | 4 | 8% |
| Completeness | 10% | 3 | 6% |
| Linguistic Quality | 5% | 5 | 5% |
| **Total** | **100%** | | **81%** |

**Overall Classification: Good**

This example is hypothetical and does not represent an actual model evaluation.

---

## 14. Non-Applicable Criteria

Criteria that cannot reasonably be applied must be marked as N/A.

The remaining applicable weights must be normalized.

**Normalized Score = 100 × Sum of (Score / 5 × Weight) / Sum of Applicable Weights**

### Example

If Factual Accuracy is not applicable:

- Total applicable weight: 75.
- Total weighted contribution: 60.
- Normalized score: 100 × 60 / 75.
- Final score: 80%.

A justification must accompany every N/A classification.

If no criteria are applicable, no numerical score may be assigned.

---

## 15. Overall Classification

| Weighted Score | Classification |
| :--- | :--- |
| 90% to 100% | Excellent |
| 80% to below 90% | Good |
| 60% to below 80% | Acceptable |
| 40% to below 60% | Poor |
| 20% to below 40% | Unsatisfactory |

The minimum possible numerical score is 20%.

Classification must be determined using the unrounded score.

Scores may be displayed with two decimal places.

---

## 16. Practical Suitability

The numerical score must be distinguished from the response's suitability for practical use.

| Decision | Definition |
| :--- | :--- |
| Suitable | The response can be used for its intended purpose under the documented conditions. |
| Suitable with Revisions | The response requires corrections or additional information before use. |
| Unsuitable | The response cannot be reliably used for its intended purpose. |

### Critical Error Rule

A response containing a critical error must be classified as Unsuitable regardless of its numerical score.

The original weighted score must remain visible.

The critical error and resulting suitability decision must be documented separately.

---

## 17. Evaluation Confidence

| Confidence | Definition |
| :--- | :--- |
| High | Conclusions are supported by strong evidence and clear evaluation standards. |
| Medium | Conclusions are reasonably supported but subject to meaningful limitations. |
| Low | Conclusions depend on incomplete evidence or substantial uncertainty. |

Confidence does not directly modify the weighted score.

It communicates the strength of the evaluator's conclusions.

---

## 18. Evaluator Requirements

For each assigned score, the evaluator must:

1. Identify the applicable criterion.
2. Examine the original response.
3. Identify relevant strengths and deficiencies.
4. Verify factual claims when necessary.
5. Assign the appropriate score.
6. Provide a written justification.
7. Record supporting evidence.
8. Document uncertainty and limitations.

Scores must not be assigned solely on the basis of personal preference.

AI-assisted evaluations must receive human review before publication.

---

## 19. Calibration and Consistency

To improve evaluation reliability:

- Apply the same rubric to comparable responses.
- Review borderline scoring decisions.
- Reassess selected responses periodically.
- Document disagreements between evaluators when applicable.
- Record changes to scoring standards.
- Identify the rubric version used in each case study.

Historical scores must not be silently modified following a rubric update.

Any reassessment must be documented separately.

---

## 20. Limitations

This scoring rubric is an independently developed evaluation framework.

Its weights and thresholds represent initial methodological choices and have not been empirically validated.

Results should be interpreted within the documented testing conditions.

The rubric does not represent the official evaluation standards of any AI provider or evaluation service.

---

## 21. Version History

| Version | Description |
| :--- | :--- |
| 1.0 | Initial scoring rubric and evaluation standards |

---

## 22. Author

**Diogo Pires Alves Machado**

Independent AI Evaluation and Software Quality Assurance Portfolio.

[GitHub Profile](https://github.com/Diogopam)

---

<p align="center">
  <i>Every score requires a reason. Every conclusion requires evidence.</i>
</p>
