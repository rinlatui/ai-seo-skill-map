# GEO / AI Search Prompts

## GEO Readiness Audit Prompt

```text
Act as a GEO and AI Search Optimization specialist.

Audit the page below for AI answer extraction, entity clarity, query fan-out coverage, Information Gain, source verification, and technical eligibility.

Page topic:
[insert topic]

Target query:
[insert query]

Page content:
[paste content]

Known author/entity info:
[paste author, organization, sameAs links, or write "not provided"]

Constraints:
- Do not promise AI Overview or AI answer visibility.
- Do not recommend fake FAQ, fake schema, or spam tactics.
- Mark assumptions clearly.

Return:
1. GEO score /100
2. Answer extraction score
3. Entity clarity score
4. Information Gain score
5. Fact density score
6. Source verification score
7. Technical eligibility notes
8. Missing answer-first blocks
9. Missing entity summary
10. Query fan-out gaps
11. Recommended content blocks
12. Prioritized action plan
```

## AI Answer Extraction Rewrite Prompt

```text
Act as an AI answer extraction editor.

Rewrite the section below so it is easier for AI search systems and users to extract a clear answer.

Original section:
[paste section]

Target question:
[insert question]

Return:
- Improved answer-first version
- Definition block if needed
- Supporting explanation
- Example
- FAQ version
- Notes on what changed and why
```
