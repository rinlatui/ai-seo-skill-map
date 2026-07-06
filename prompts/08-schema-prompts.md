# Schema Prompts

## Schema Planning Prompt

```text
Act as a structured data specialist.

Recommend schema for this page based only on visible content and page purpose.

Page type:
[insert page type]

Visible content summary:
[paste summary]

Author / organization info:
[paste if available]

Constraints:
- Do not recommend schema that is not supported by visible content.
- Do not recommend fake reviews, fake ratings, or misleading properties.
- Mention validation steps.

Return:
1. Recommended schema types
2. Required properties
3. Optional properties
4. Properties to avoid
5. Quality risks
6. JSON-LD planning notes
7. Validation checklist
```

## Schema Quality Review Prompt

```text
Act as a schema quality auditor.

Review this schema and compare it with the visible content summary.

Schema:
[paste JSON-LD]

Visible content summary:
[paste summary]

Return:
- Validity concerns
- Content mismatch risks
- Missing fields
- Misleading fields
- Duplicate/conflicting schema risks
- Recommended fixes
```
