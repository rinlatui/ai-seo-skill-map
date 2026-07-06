# Keyword Research Prompts

## 1. Seed Keyword Expansion Prompt

```text
Act as a senior SEO strategist.

Goal:
Expand the topic below into a practical keyword universe for content planning.

Topic:
[insert topic]

Business context:
[insert business/service/product]

Target audience:
[insert audience]

Market/location:
[insert market/location or write "not location-specific"]

Constraints:
- Do not invent search volume.
- Do not claim exact difficulty unless I provide tool data.
- Group keywords by intent, not only by wording.
- Mark assumptions clearly.

Return:
1. Seed keywords
2. Informational keywords
3. Commercial investigation keywords
4. Transactional keywords
5. Local keywords if relevant
6. Problem-aware keywords
7. Comparison keywords
8. FAQ keywords
9. Suggested content hubs
10. Keywords that should NOT be targeted because of weak intent or poor fit
```

## 2. Keyword Prioritization Prompt

```text
Act as an SEO strategist.

Analyze this keyword list and prioritize it by search intent, business value, funnel stage, and required page type.

Keyword list:
[paste keyword list]

Business goal:
[insert goal]

Constraints:
- Do not invent search volume.
- If exact volume/difficulty is missing, use qualitative priority only.
- Identify cannibalization risks.

Return a table with:
- Keyword
- Intent
- Funnel stage
- Best page type
- Business value: High / Medium / Low
- Difficulty assumption: High / Medium / Low / Unknown
- Priority: P1 / P2 / P3
- Notes

After the table, provide:
- Top 5 pages to create first
- Keywords to merge into one page
- Keywords that need separate pages
```
