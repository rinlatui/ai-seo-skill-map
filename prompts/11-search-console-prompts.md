# Google Search Console Prompts

## Search Console Performance Analysis Prompt

```text
Act as a Google Search Console SEO analyst.

Analyze the exported Search Console data below.

Data:
[paste queries/pages/clicks/impressions/CTR/position data]

Business context:
[insert context]

Return:
1. Main performance insights
2. Pages gaining visibility
3. Pages losing visibility
4. High-impression low-CTR opportunities
5. Low-position improvement opportunities
6. Query cannibalization signs
7. Content refresh opportunities
8. Recommended next actions

Constraints:
- Do not infer exact causes without evidence.
- Mark hypotheses clearly.
```

## Indexing Report Diagnosis Prompt

```text
Act as a Search Console indexing specialist.

Analyze these indexing statuses and recommend fixes.

Exported statuses:
[paste URLs and statuses]

Return:
- Status group summary
- URL patterns
- Should-index decision
- Technical checks
- Content checks
- Fix priority
- Re-test plan
```
